# 닷넷 웹폼(ASP.NET Web Forms)의 역사와 현재

닷넷 웹폼(ASP.NET Web Forms)은 2002년 2월 13일 .NET Framework 1.0과 함께 등장해 Windows 데스크톱(VB·WinForms)식 이벤트 기반 개발 경험을 웹으로 옮겨 놓은 프레임워크입니다. 2022년 8월 .NET Framework 4.8.1을 마지막으로 새 기능 개발은 멈췄지만, 지원 중인 Windows 환경에서는 여전히 보안 업데이트가 이어지고 있습니다.

---

## 1. 탄생 배경과 설계 철학

- **Classic ASP의 한계 극복**: 1990년대 후반 Classic ASP는 HTML 마크업과 VBScript 로직이 한 파일에 뒤섞여 화면이 커질수록 유지보수가 어려웠습니다. 마이크로소프트는 1990년대 말 차세대 윈도우 서비스(NGWS) 구상에서 출발해 2002년 ASP.NET Web Forms를 내놓았습니다.
- **데스크톱식 이벤트 모델**: Visual Studio 디자이너에서 버튼·그리드 같은 서버 컨트롤을 끌어다 놓고, `.aspx`(화면)와 `.aspx.cs` / `.aspx.vb`(코드 비하인드)로 코드를 나눈 뒤 `Button_Click` 같은 이벤트 핸들러를 작성하는 방식을 택했습니다.
- **상태 비저장(Stateless) 웹의 추상화**: HTTP는 원래 이전 화면 상태를 기억하지 않지만, 웹폼은 숨겨진 필드인 **ViewState**와 서버로 폼을 다시 보내는 **PostBack** 메커니즘을 통해 마치 데스크톱 앱처럼 컨트롤 상태가 유지되는 것처럼 보이게 만들었습니다.

---

## 2. 주요 버전별 변천사

| 시기 | 플랫폼 버전 | 핵심 변화 |
| --- | --- | --- |
| 2002년 2월 | .NET Framework 1.0 | ASP.NET Web Forms 최초 공개, 코드 비하인드·서버 컨트롤·ViewState 도입 |
| 2005~2006년 | .NET Framework 2.0 | 마스터 페이지(공통 레이아웃), 멤버십·역할 인증, `GridView` 등 데이터 소스 컨트롤 확충 |
| 2007~2008년 | .NET Framework 3.5 / SP1 | ASP.NET AJAX(`UpdatePanel`, `ScriptManager`) 통합으로 전체 새로고침 없는 부분 갱신 지원, LINQ 결합 |
| 2010년 4월 | .NET Framework 4.0 | `ClientIDMode` 도입으로 예측 가능한 HTML `id` 생성, `ViewStateMode` 세분화, URL 라우팅 지원 확대 |
| 2012년 8월 | .NET Framework 4.5 | 모델 바인딩(Model Binding), 비동기 페이지 처리(`async`/`await`), 번들링·축소(Bundling & Minification) 강화 |
| 2019년 4월 | .NET Framework 4.8 | 접근성 개선과 기존 4.x 앱의 제자리(in-place) 호환 업데이트 제공 |
| 2022년 8월 | .NET Framework 4.8.1 | 최신 .NET Framework 버전, 새 기능 추가 없이 Windows OS 수명 주기에 맞춘 보안 유지 단계 |

---

## 3. 전성기와 쇠퇴의 기술적 이유

- **기업 업무 시스템에서의 강점**: 사내 ERP, 회계·물류 관리, 제조 현장 화면처럼 표와 입력 폼이 많은 Windows·IIS 기반 시스템에서 빠른 개발 속도를 냈습니다. ComponentOne 같은 서드파티 그리드·차트 컨트롤 생태계도 확산을 뒷받침했습니다.
- **Ajax·모바일 시대의 구조적 마찰**: 화면이 복잡해질수록 `ViewState` 크기가 커져 전송량이 늘었고, 전체 PostBack 중심 구조는 가벼운 JSON API와 클라이언트 프레임워크(React·Vue 등) 흐름과 어긋났습니다. `UpdatePanel`로 Ajax 부분 갱신을 붙일 수는 있었지만 내부적으로는 여전히 페이지 생명주기를 타는 부담이 컸습니다.
- **현대 .NET 미이식 확정**: 마이크로소프트는 크로스 플랫폼·오픈소스 기반의 현대 .NET(.NET Core 이후 .NET 8~10)으로 무게중심을 옮기면서, `System.Web`에 깊이 묶인 ASP.NET Web Forms는 현대 .NET으로 이식하지 않는다고 확정했습니다.

---

## 4. 현재 지원 상태와 후속 선택지

- **지원 수명 주기**: .NET Framework 4.8 및 4.8.1은 별도 종료일 없이 설치된 Windows·Windows Server의 지원 기간에 따라 보안 패치를 받습니다(예: Windows Server 2016은 2027년 1월 종료). 반면 4.5.2·4.6·4.6.1은 2022년 4월 지원이 끝났고, 4.6.2는 2027년 1월 12일(태평양 시간 기준), 3.5 SP1은 2029년 1월 9일 종료 예정입니다.
- **후속 기술 갈래**: 마이크로소프트 생태계 안에서는 컴포넌트·C# 중심 UI를 잇는 **Blazor**와 페이지 단위 서버 렌더링에 맞춘 **Razor Pages**·ASP.NET Core MVC가 공식 대체 경로로 쓰이며, 기존 자산을 한 번에 바꾸기 어려운 현장에서는 4.8 계열로 런타임을 올린 뒤 화면 단위로 점진 전환하는 방식이 널리 채택됩니다.
