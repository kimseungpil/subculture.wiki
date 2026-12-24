# Next.js · Nuxt.js · NestJS 완벽 비교 가이드

이름이 비슷해 자주 헷갈리지만, **Next.js**와 **Nuxt.js**는 화면과 서버를 함께 다루는 **풀스택 웹 프레임워크**이고 **NestJS**는 순수 **백엔드·API 전용 프레임워크**입니다. 셋 다 JavaScript/TypeScript 생태계에서 움직이지만 맡는 계층과 설계 철학이 뚜렷하게 다릅니다.

## 한눈에 비교하기

| 구분 | Next.js | Nuxt.js (Nuxt) | NestJS |
| :--- | :--- | :--- | :--- |
| **기반 기술** | React | Vue.js | Node.js + TypeScript (Express·Fastify 등) |
| **주요 역할** | 풀스택 웹 (SSR·SSG·API·BFF) | 풀스택 웹 (SSR·SSG·API·BFF) | 백엔드 서버·마이크로서비스·API |
| **2026년 말 현재 버전** | 16.5 (16.x 라인) | 4.7.1 (5.x 알파·나이틀리 진행) | 12.7.6 (12.x 라인) |
| **설계 철학** | React 서버 컴포넌트 중심의 유연한 구성 | 자동 임포트·모듈 중심의 빠른 생산성 | Angular·Spring을 닮은 엄격한 모듈·DI 구조 |

## 1. Next.js (React 기반 풀스택)

React만으로 앱을 만들면 라우팅, 서버 렌더링(SSR), 캐싱, 빌드를 직접 조립해야 합니다. Next.js는 이 과정을 하나로 묶어 검색엔진 최적화(SEO)와 초기 로딩 속도가 중요한 웹 서비스를 빠르게 짓도록 돕습니다.

- **서버 중심 렌더링:** App Router에서 React 서버 컴포넌트(RSC)와 Server Actions(`use server`)를 기본으로 써서, 브라우저로 내려보내는 JavaScript 양을 줄이고 데이터 변경 뒤 캐시 무효화를 서버에서 처리합니다.
- **최신 변화 (16.x):** Turbopack 번들러와 React Compiler 지원이 안정화되었고, `use cache` 지시어 기반의 Cache Components와 `proxy.ts`(기존 `middleware.ts` 대체)가 도입되었습니다. 2026년 12월 나온 16.5에서는 배포 간 캐시 재사용과 실험적 Go 라우트 핸들러(`route.go`)까지 추가되었습니다.
- **주의할 점:** 서버·클라이언트 경계와 캐시 규칙을 잘못 잡으면 디버깅이 까다롭고, 서버 컴포넌트 취약점(예: 2025년 말 `CVE-2025-55182`)처럼 프레임워크 패치 주기를 꼼꼼히 따라가야 합니다.

## 2. Nuxt.js (Vue.js 기반 풀스택)

Vue.js 생태계에서 Next.js와 정확히 같은 자리를 차지하는 프레임워크가 Nuxt입니다. 설정 파일을 길게 쓰지 않아도 폴더 구조와 규칙만으로 페이지·레이아웃·서버 API가 자동으로 연결됩니다.

- **낮은 진입 장벽과 풍부한 공식 모듈:** `@nuxt/ui`, `@nuxt/content`, `@nuxt/image`, `@nuxt/devtools` 같은 공식 모듈을 붙이면 UI·문서·이미지 최적화 구성을 빠르게 끝낼 수 있습니다.
- **최신 변화 (4.x -> 5.x 전환기):** Nuxt 3는 2026년 7월 지원이 종료되었고 현재 안정 버전은 4.7.1입니다. Vite 8(Rolldown), 타입이 보장되는 `$fetch`, Standard Schema 기반 런타임 설정 검증, 실험적 Vue Vapor 모드와 WebMCP 지원이 들어왔으며, Nitro v3를 기본으로 채택하는 Nuxt 5가 준비 중입니다.
- **주의할 점:** 자동 임포트가 편리한 대신 프로젝트가 커지면 함수나 컴포넌트가 어디서 들어왔는지 한눈에 파악하기 어려울 수 있어, Nuxt 5 방향처럼 `nuxt/server` 명시적 임포트를 미리 챙기는 편이 안전합니다.

## 3. NestJS (TypeScript 엔터프라이즈 백엔드)

앞의 둘과 달리 NestJS는 화면(HTML/UI)을 그리는 도구가 아닙니다. Java의 Spring이나 Angular처럼 모듈(`@Module`), 컨트롤러(`@Controller`), 프로바이더, 의존성 주입(DI)을 강제해 대규모 백엔드 코드가 제각각 흩어지는 것을 막습니다.

- **다중 프로토콜·엔터프라이즈 구조:** REST API뿐 아니라 GraphQL, WebSocket, RabbitMQ·Kafka 같은 메시지 큐 소비자를 일관된 계층 구조로 작성할 수 있습니다. Java/Spring 경험이 있다면 어노테이션과 DI 흐름이 매우 익숙하게 느껴집니다.
- **최신 변화 (12.x):** 2026년 8월 나온 NestJS 12(최신 12.7.6)는 ESM 전환을 본격화했고, `@Body`·`@Query`·`@Param` 데코레이터에서 Zod·Valibot 같은 Standard Schema 검증을 바로 지원합니다. 공식 `@nestjs/observe` SDK로 컨트롤러·큐 단위 추적도 기본 제공합니다.
- **주의할 점:** 데코레이터와 계층 규칙이 뚜렷해 작은 토이 API를 만들 때는 초기 보일러플레이트가 무겁게 느껴질 수 있습니다.

## 실무 조합 패턴

- **소·중규모 웹 서비스나 AI 챗·대시보드:** Next.js 또는 Nuxt.js 하나만으로 화면과 BFF(Backend For Frontend) API, AI 스트리밍 엔드포인트까지 한 번에 운영합니다.
- **업무 시스템·다중 클라이언트 환경:** 웹 화면은 Next.js나 Nuxt.js가 맡고, 인증·트랜잭션·배치·메시지 큐처럼 무거운 핵심 도메인 로직은 NestJS(또는 기존 Spring Boot 같은 백엔드)로 분리해 연결합니다.
