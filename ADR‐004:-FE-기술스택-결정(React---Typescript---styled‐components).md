> 작성일: 2025-11-17 | 상태: Accepted<br/>
  결정일자: 2025-01-12

## 왜 이 결정이 필요했나요?

모아동 프로젝트를 시작하면서 개발환경을 세팅해야 했다.
SPA 기반 웹 서비스를 개발할 예정이었기 때문에 초기 후보는 React, Vue, Angular였다.
여기에 더해 개발 언어도 JavaScript로 갈지, TypeScript를 도입할지, 스타일링 또한 styled-components, CSS Modules, Tailwind 등 다양한 옵션을 고민했다.

<br />

## 어떤 결정을 내렸나요?

React + TypeScript + styled-components로 시작했다. 번들러는 webpack이었다.

| 항목 | 첫 버전 (`96e85bc20`, 2025-01-05) |
| --- | --- |
| UI | `react` ^19.0.0 |
| 언어 | `typescript` ^5.7.2 |
| 스타일 | `styled-components` ^6.1.14 |
| 번들러 | `webpack` ^5.97.1 |

### React를 선택한 이유
1. 대한민국 서비스 기업에서 가장 많이 쓰는 웹 프레임워크였다
2. 당시에 가장 많이 사용되고 있는 라이브러리였다
3. 자료가 많다

<img width="1103" height="767" alt="image" src="https://github.com/user-attachments/assets/1dd532eb-5c33-481a-b2e8-2d656e5842c0" />

### TypeScript
- 런타임 에러를 컴파일 단계에서 확인할 수 있다
- API 설계 시 협업에 유리하다

### styled-components
CSS-in-JS 방식을 선택한 이유

- FE 팀원들의 숙련도가 있었다
- props 기반 동적 스타일링이 쉬웠다
- CSS 문법을 그대로 사용하기 때문에 러닝 커브가 없었다

### TailwindCSS를 선택하지 않은 이유
- 클래스 네이밍이 UI 로직 안으로 과도하게 들어와 컴포넌트 가독성을 해치는 문제가 예상되었다.
- 새로 문법을 익혀야 했다.
- 팀 내 Tailwind 경험자가 적어 초기 러닝커브가 있었다.

<br />

## 어떤 효과가 있나요?
> 이 결정으로 얻는 장점과 감수해야 할 단점

**장점:**
- styled-components는 성능 병목이 아니었다. 2026-06 라이브 사이트를 Lighthouse(모바일)로 재보니 TBT가 홈 30ms, 동아리 상세 0ms였다. 느린 원인은 이미지와 렌더 차단 리소스였고, 스타일 런타임이 아니었다.
- React 생태계를 그대로 쓸 수 있어서, 필요할 때 라이브러리를 붙이는 방식으로 확장했다(아래 "이후 바뀐 것").

**단점/트레이드오프:**
- CSR만 쓰기 때문에 서버가 그린 HTML에 동아리별 제목·OG가 없다. 크롤러용 프리렌더는 Edge Middleware로 따로 해결했다([ADR-019](https://github.com/Moadong/moadong/wiki/ADR%E2%80%90019:-%EB%A7%81%ED%81%AC-%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0%EB%8A%94-%ED%81%AC%EB%A1%A4%EB%9F%AC-%EC%9A%94%EC%B2%AD%EB%A7%8C-Edge-Middleware%EC%97%90%EC%84%9C-%EB%A7%8C%EB%93%A0%EB%8B%A4)).
- styled-components가 넓게 퍼져서 바꾸는 비용이 커졌다. 2026-10 Next.js 전환을 검토할 때 styled를 쓰는 파일이 236개였고, App Router로 옮기면 사실상 전부 클라이언트 컴포넌트가 된다. 이것도 전환을 보류한 이유 중 하나다.

<br />

## 이후 바뀐 것

| 시점 | 커밋 | 변경 |
| --- | --- | --- |
| 2025-02-10 | `b36fb8ec3` | 서버 상태 관리에 TanStack React Query 도입 |
| 2025-09-01 | `be1f3aa79` | 클라이언트 상태를 Context에서 Zustand로 이전 ([선정 이유](https://github.com/Moadong/moadong/wiki/%5BFE%5D-%EC%83%81%ED%83%9C-%EA%B4%80%EB%A6%AC-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-%EC%84%A0%EC%A0%95-%EC%9D%B4%EC%9C%A0-(Zustand))) |
| 2025-11-12 | `6d5168a3b` | 번들러로 Vite 도입. 지금 개발·빌드는 Vite가 주력이고 webpack 설정도 남아 있다 |
| 2026-05-30 | `b7b0627be` | React Compiler 적용. 수동 `memo`·`useCallback`·`useMemo`를 새로 넣지 않는다 |

<br />

## 참고 자료
- [[FE] 사용 라이브러리 정리](https://github.com/Moadong/moadong/wiki/%5BFE%5D-%EC%82%AC%EC%9A%A9-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-%EC%A0%95%EB%A6%AC)
- 첫 `package.json`: `96e85bc20` (2025-01-05)
