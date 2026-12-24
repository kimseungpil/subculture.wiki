# Ajax 기반 웹 통신·비동기 라이브러리 총정리

Ajax(`XMLHttpRequest` 및 이후 `fetch()` API)가 등장한 이래, 브라우저 간 호환성 문제를 감추고 비동기 통신·캐싱·타입 안전성·부분 DOM 갱신을 돕는 수많은 라이브러리가 세대별로 발전해 왔습니다.

---

## 1. 세대별 한눈에 비교

| 세대 | 대표 라이브러리 | 기반 엔진 | 핵심 역할과 특징 |
| --- | --- | --- | --- |
| **1세대 (초기 호환성)** | Prototype.js, MooTools, Dojo, YUI | `XMLHttpRequest` | 브라우저별 XHR 차이를 감추고 콜백 기반 요청 단순화 |
| **2세대 (Web 2.0 표준)** | jQuery (`$.ajax`), Zepto, Reqwest | `XMLHttpRequest` | 간결한 API와 JSONP·DOM 조작 결합으로 대중화 견인 |
| **3세대 (Promise 범용 HTTP)** | Axios, SuperAgent, isomorphic-fetch, whatwg-fetch | `XMLHttpRequest` / `fetch()` | 브라우저·Node.js 공용, 인터셉터·자동 JSON 파싱·취소 지원 |
| **4세대 (경량 Fetch 래퍼)** | Ky, redaxios, wretch, ofetch | `fetch()` (일부 XHR) | 번들 크기 최소화, 재시도·타임아웃·오류 처리 기본 내장 |
| **5세대 (서버 상태·캐시 관리)** | TanStack Query, SWR, RTK Query | 임의 비동기 함수 (`fetch`/Axios) | 캐싱, 중복 제거, 백그라운드 재검증, 낙관적 업데이트 |
| **6세대 (스키마·타입 안전 RPC)** | Apollo Client, urql, tRPC, openapi-fetch | `fetch()` | GraphQL 질의 또는 TypeScript·OpenAPI 스키마 기반 자동 타입 추론 |
| **7세대 (HTML-over-the-wire)** | htmx, Hotwire Turbo, Unpoly, Alpine AJAX | `XMLHttpRequest` / `fetch()` | JSON 대신 서버가 만든 HTML 조각을 비동기로 받아 부분 교체 |

---

## 2. 1~2세대: 브라우저 호환성과 Web 2.0 전성기

초기에는 인터넷 익스플로러의 `ActiveXObject("Microsoft.XMLHTTP")`와 다른 브라우저의 `window.XMLHttpRequest` 구현 차이를 개발자가 직접 분기해야 했습니다.

- **Prototype.js (`Ajax.Request`, `Ajax.Updater`)**: 2005년 등장해 초기 Rails 생태계와 함께 널리 쓰였으며, 응답 HTML을 지정한 DOM 요소에 바로 끼워 넣는 `Ajax.Updater`로 부분 갱신 패턴을 알렸습니다.
- **Dojo Toolkit (`dojo.xhrGet` / `dojo.request`)**: 대규모 엔터프라이즈 웹 앱을 겨냥해 비동기 통신, Deferred(초기 Promise 개념), UI 위젯을 한데 묶어 제공했습니다.
- **YUI (Yahoo! User Interface Library, Connection Manager)**: 야후가 공개한 라이브러리로, 크로스 브라우저 XHR 래핑과 타임아웃·파일 업로드 보조 기능을 체계적으로 정리했습니다.
- **MooTools (`Request`, `Request.JSON`, `Request.HTML`)**: 객체지향 스타일로 요청 형식별 클래스를 분리해 깔끔한 코드를 지향했습니다.
- **jQuery (`$.ajax`, `$.get`, `$.post`, `$.getJSON`, `.load`)**: 가장 널리 보급된 Ajax 도구로, `Deferred` 도입과 JSONP 지원, DOM 선택자와의 자연스러운 결합 덕분에 사실상 한 시대의 표준이 되었습니다.
- **Zepto.js**: 모바일 웹 전성기에 jQuery와 유사한 API를 훨씬 작은 용량으로 제공하기 위해 등장한 경량 라이브러리입니다.

---

## 3. 3세대: Promise 기반 범용 HTTP 클라이언트

SPA(Single Page Application)와 Node.js 서버 사이드 렌더링(SSR)이 확산되면서, DOM 조작 라이브러리에서 독립된 전용 HTTP 클라이언트가 주류가 되었습니다.

- **Axios**: 브라우저에서는 `XMLHttpRequest`(최신 버전은 fetch 어댑터도 지원), Node.js에서는 `http` 모듈을 사용하는 대표 HTTP 클라이언트입니다. 요청·응답 인터셉터, 자동 JSON 직렬화·역직렬화, 업로드·다운로드 진행률(`onUploadProgress`), `AbortController` 기반 요청 취소, XSRF 쿠키 헤더 자동 전달 기능을 갖추고 있습니다.
- **SuperAgent**: 메서드 체이닝(`.get().query().set().send()`) 문법으로 가독성을 높인 범용 HTTP 클라이언트로, 브라우저와 Node.js 양쪽에서 오랫동안 쓰였습니다.
- **whatwg-fetch / isomorphic-fetch / cross-fetch**: 표준 `fetch()` API가 구형 브라우저나 Node.js 환경에 없던 시기에 동일한 `fetch()` 인터페이스를 쓰게 해 준 폴리필·래퍼 계열입니다.

---

## 4. 4세대: 모던 `fetch()` 기반 초경량 래퍼

표준 `fetch()`가 모든 주요 브라우저와 Node.js 런타임에 기본 내장되면서, 무거운 호환 계층을 덜어내고 `fetch()`의 불편한 점(4xx/5xx 응답에서 예외를 던지지 않음, 타임아웃·재시도 보일러플레이트 등)만 보완하는 도구가 인기를 얻었습니다.

- **Ky**: 브라우저와 최신 런타임의 `fetch()` 위에 얹은 경량 클라이언트로, HTTP 오류 상태 자동 예외 처리, 지수 백오프 재시도, 타임아웃, `prefixUrl`, 훅(hooks), `.json()` 단축 메서드를 제공합니다.
- **ofetch**: UnJS 생태계(Nuxt 등)에서 쓰이는 범용 `fetch` 래퍼로, 응답 본문 자동 파싱, 쿼리 파라미터 직렬화, 재시도, SSR 환경의 내부 요청 최적화를 지원합니다.
- **wretch**: 불변(immutable) 체이닝 API와 미들웨어 구조를 채택해 `fetch()` 호출 코드를 짧고 선언적으로 유지해 줍니다.
- **redaxios**: Axios와 거의 같은 API 표면을 유지하면서 내부 구현을 표준 `fetch()`로 대체해 번들 크기를 크게 줄인 라이브러리입니다.

---

## 5. 5세대: 서버 상태(Server State) 관리·캐싱 라이브러리

단순히 "요청을 보내고 응답을 받는 것"을 넘어, 비동기로 가져온 서버 데이터의 캐시 수명·중복 요청 제거·재검증·낙관적 업데이트를 전담하는 계층입니다. 내부 전송 도구는 `fetch()`나 Axios를 자유롭게 끼워 넣습니다.

- **TanStack Query (구 React Query)**: React뿐 아니라 Vue, Svelte, Solid, Angular 어댑터를 제공합니다. 쿼리 키 기반 캐싱, `staleTime`/`gcTime` 제어, 창 포커스·네트워크 재연결 시 자동 재검증, 무한 스크롤(`useInfiniteQuery`), 변이(Mutation) 및 롤백을 포함한 낙관적 업데이트가 강점입니다.
- **SWR**: Vercel이 만든 React 훅 라이브러리로, HTTP 캐시 전략인 `stale-while-revalidate`(오래된 캐시를 먼저 보여 주고 백그라운드에서 최신 데이터로 갱신)를 직관적인 API로 구현했습니다.
- **RTK Query**: Redux Toolkit에 내장된 데이터 페칭·캐싱 도구로, 엔드포인트 정의만으로 캐시 태그 무효화(tag invalidation)와 상태 동기화를 자동화합니다.

---

## 6. 6세대: GraphQL·스키마·타입 안전 RPC 클라이언트

백엔드와 프런트엔드 사이의 계약(Contract)을 타입 시스템으로 묶어 런타임 오타와 응답 불일치를 줄이는 계열입니다.

- **Apollo Client**: GraphQL 생태계의 대표 클라이언트로, 정규화(normalized) 캐시, 쿼리·뮤테이션·구독(Subscription), 로컬 상태 통합 기능을 제공합니다.
- **urql**: Apollo Client보다 가볍고 확장 가능한 exchange(미들웨어) 파이프라인 구조를 갖춘 GraphQL 클라이언트입니다.
- **tRPC**: TypeScript 모노레포·풀스택 환경에서 별도 코드 생성 없이 백엔드 프로시저 타입을 클라이언트 비동기 호출에 그대로 추론시킵니다.
- **openapi-fetch**: OpenAPI(Swagger) 명세에서 생성한 TypeScript 타입을 표준 `fetch()` 호출에 얹어, 런타임 오버헤드를 거의 늘리지 않고 경로·파라미터·응답 타입을 검증합니다.

---

## 7. 7세대: HTML-over-the-wire (하이퍼미디어 재해석)

JSON을 받아 브라우저에서 DOM을 다시 조립하는 대신, 서버가 렌더링한 **HTML 조각**을 비동기로 받아 문서 일부만 교체하는 흐름입니다. 초기 Ajax의 본래 아이디어에 가장 가깝습니다.

- **htmx**: 별도 JavaScript 코드를 거의 쓰지 않고 `hx-get`, `hx-post`, `hx-target`, `hx-swap` 같은 HTML 속성만으로 임의 요소에서 비동기 요청과 부분 DOM 교체를 수행합니다.
- **Hotwire Turbo (Turbo Drive / Frames / Streams)**: Ruby on Rails 진영에서 출발했으나 백엔드 언어와 무관하게 쓸 수 있으며, 링크 이동 가로채기, 프레임 단위 부분 갱신, 다중 영역 스트림 업데이트를 지원합니다.
- **Unpoly**: 기존 서버 렌더링 HTML 앱에 점진적으로 적용해 모달·레이어·부분 페이지 갱신과 부드러운 화면 전환을 더합니다.
- **Alpine AJAX**: 경량 선언형 UI 라이브러리 Alpine.js에 HTML 부분 요청·교체 지시자를 결합한 도구입니다.

---

## 8. 상황별 선택 기준 요약

- **기존 레거시 유지보수**: 이미 도입된 jQuery `$.ajax` 또는 Axios 인터셉터 구성을 유지하되, 신규 모듈부터 `AbortController` 기반 취소 규칙을 통일합니다.
- **가벼운 신규 웹·모바일 프런트엔드**: 내장 `fetch()` 또는 Ky·ofetch 같은 소형 래퍼로 번들 부담을 줄입니다.
- **목록·필터·상세 화면이 많은 업무용 SPA**: TanStack Query나 SWR로 캐시 무효화와 재검증 로직을 일원화합니다.
- **API 명세 기반 협업(Java/Spring·Go·Python 백엔드 + TS 프런트엔드)**: OpenAPI 명세와 `openapi-fetch`를 결합해 DTO 불일치를 빌드 단계에서 잡아냅니다.
- **서버 템플릿(Thymeleaf, JSP, Razor, Django, Rails 등) 중심 서비스**: 무거운 SPA 전환 대신 htmx나 Hotwire Turbo로 필요한 영역만 비동기 갱신합니다.
