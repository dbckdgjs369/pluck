# 02 · 아키텍처

## 3층 구조

```
🎛️ 패널 (UI)          ← 내가 보는 컨트롤 패널 (side panel / 탭)
      ↕ (long-lived Port)
🧠 허브 (background)   ← MV3 service worker. 레지스트리 · 라우팅 · 상태 집계
      ↕ (chrome.tabs.sendMessage)
🌐 content scripts     ← 각 원본 탭에 주입. 실제 DOM 조작
```

## 왜 허브(중앙)가 반드시 필요한가 — 크로스 오리진 문제

"탭끼리 직접 통신하면 안 되나?" 라는 질문의 답:

### 페이지 자신의 JS끼리 (확장 없이)
`BroadcastChannel`, `localStorage` storage 이벤트, `SharedWorker` 등이 있지만
**전부 same-origin(같은 출처)에서만** 작동한다. 동일 출처 정책(Same-Origin Policy) 때문.
→ 학교포털 탭 ↔ 티켓사이트 탭처럼 도메인이 다르면 **페이지 JS끼리는 절대 직접 통신 불가.**

### 우리 확장의 content script끼리
✅ 가능하다. 모든 탭에 주입된 content script는 **같은 확장 소속**이라 출처가 달라도 통신할 수 있다.
확장이 출처 경계를 넘는 특권 레이어이기 때문.

**단, 직통 채널은 없다:**
- content script는 `chrome.runtime.sendMessage`로 **background에게만** 보낼 수 있고
- 다른 탭으로 보내는 `chrome.tabs.sendMessage(tabId, …)`는 **background만** 호출 가능하다.
- 따라서 "탭 A → 탭 B"는 반드시 **A → background → B** 로 중계된다.

> 결론: 통신은 **가능**하지만 **직접이 아니라 허브를 경유**해야 한다.
> 허브는 괜한 관료주의가 아니라, **크로스 오리진을 넘는 유일한 다리이자 메시지 중계소** 그 자체다.
> (비유: 각 탭은 무전기, 허브는 중계기. 채널만 같으면 출처가 달라도 OK.)

## 허브의 내부 구성 — 4부품

허브 = MV3 확장의 background service worker. UI 없이 로직만 있는 4개 부품으로 쪼개진다.

| 부품 | 역할 | 주로 쓰는 API |
|---|---|---|
| **① 레지스트리** | 등록된 요소 목록 보관 `{id, url, selector(+fallback), type, label, 위치}` | `chrome.storage.local` |
| **② 탭 추적기** | "지금 열린 탭 ↔ 등록된 소스" 실시간 매핑 | `chrome.tabs.onUpdated / onRemoved` |
| **③ 라우터** | 패널 명령 수신 → tabId 조회 → 해당 탭에 전달 | `chrome.tabs.sendMessage` |
| **④ 상태 집계기** | 각 탭 content script의 보고를 모아 패널에 push | `chrome.runtime` Port |

UI가 없는 순수 로직 덩어리라 프레임워크가 필요 없다 — plain JS/TS 모듈로 충분.
(패널 UI는 별개. 거기엔 React/Svelte 등을 써도 된다.)

## ⚠️ MV3 최대 함정: service worker는 영속적이지 않다

MV3 service worker는 **~30초 유휴 시 잠들고 메모리 변수를 전부 잃는다.**

- ❌ `let registry = {…}` 로 워커 메모리에만 보관 → 다음 클릭 때 워커가 깨어나면 텅 비어 있음
- ✅ 레지스트리·탭 매핑 같은 상태는 **반드시 `chrome.storage`에 저장**하고, 워커가 깰 때마다 다시 읽는다

MV2 시절 background page(상시 실행)와 결정적으로 다른 점.
"왜 가끔 명령이 먹통이지?" 의 대부분이 이 문제다.

## 런타임 흐름 (input 입력 예시)

```
1. 나         → 패널: "좌석 input"에 2 입력
2. 패널       → 허브: 실행 요청(elementId)
3. 허브       → 허브: 레지스트리 조회 → {tabId:B, selector}
4. 허브       → content script(탭 B): 메시지 라우팅
5. content    → 원본 DOM: native setter로 값 세팅
6. content    → 원본 DOM: input/change 이벤트 디스패치
7. 원본 DOM   → content: 상태 변화 (MutationObserver)
8. content    → 허브: 결과 보고
9. 허브       → 패널: 해당 카드만 갱신
```

## 탭 부재 처리 ("탭은 항상 열려있다" 전제 하에서)

```
패널에서 조작
  └─ 대상 탭이 열려 있나?
       ├─ 열림 & 바인딩 OK  → 라우팅 → 즉시 실행
       └─ 닫힘 / 못 찾음    → 패널 카드에 "🔌 탭을 여세요" 비활성 표시
                              → 사용자가 탭 열면 자동 재연결
```

자동 오픈을 하지 않으므로 허브는 "열린 탭 목록"만 추적하면 된다.
봇차단·로그인 우회 같은 위험 영역을 회피한다.

## 컴포넌트별 책임 요약

| 컴포넌트 | 책임 | 안 하는 것 |
|---|---|---|
| **패널 (UI)** | 요소 카드 렌더 · 사용자 입력 수집 · 레이아웃 | DOM 직접 조작 X |
| **허브 (background)** | 레지스트리 · 탭 추적 · 라우팅 · 집계 | UI 렌더 X, DOM 직접 조작 X |
| **content script** | 요소 피킹 · selector 해석 · 프록시 실행 · 상태 감지 | 다른 탭과 직접 통신 X (허브 경유) |
