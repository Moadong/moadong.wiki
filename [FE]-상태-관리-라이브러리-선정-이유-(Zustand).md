> 작성일: 2026-12-09 | 결정일자: 2025-09-01

모아동은 서버에서 오는 데이터를 React Query가 맡는다. 남는 클라이언트 상태는 "여러 화면이 같이 쓰는 작은 값"(검색어, 선택한 카테고리, 관리자 `clubId`)뿐이다. 그래서 상태 관리 도구는 **Provider 없이 붙일 수 있고, 컴포넌트가 필요한 값만 구독할 수 있는지**를 기준으로 골랐다.

<br />

## Zustand

- 검색창은 모든 페이지의 헤더에 있다. 그래서 검색 상태는 라우트를 넘어 공유돼야 하고, 키를 누를 때마다 바뀐다.
- 기존 Context는 Provider의 `value` 객체 전체를 구독한다. 그래서 검색어를 쓰지 않는 컴포넌트까지 글자마다 다시 렌더됐다. Zustand는 셀렉터로 필요한 값만 구독한다.
- 값을 바꾸기만 하는 곳은 `getState()`로 구독 없이 접근한다. (예: 카테고리 버튼이 검색을 초기화할 때)
- `persist` 미들웨어로 새로고침 뒤 복원을 직접 짜지 않는다.
- 코드가 적고 Provider가 필요 없다. `devtools` 미들웨어로 Redux DevTools도 쓸 수 있다.

<br />

## 비교한 대안

| 후보 | 고르지 않은 이유 |
| --- | --- |
| Context 유지 | 구독 단위가 Provider의 `value` 전체라서, 쓰지 않는 필드가 바뀌어도 렌더된다 |
| Redux | 보일러플레이트와 추가 패키지가 많다. 상태가 작은 모아동에는 무겁다 |
| Recoil | 업데이트가 멈췄다. 마지막 배포는 `0.7.7`(2024-02)이고 저장소는 2025-01에 보관(archived)됐다 |
| Jotai | atom 단위 구독이라 리렌더 문제는 같이 풀리지만, 당시 참고 자료가 적었다 |

<br />

## 결과

Context에서 Zustand로 세 번에 나눠 옮겼다.

| 상태 | 커밋 | 결과 |
| --- | --- | --- |
| 검색 | `8d0efd6f0` (2025-09-01) | 검색창에 5글자를 입력하는 동안 `MainPage` 렌더 **5번 → 0번** |
| 카테고리 | `a2f39fdfb` (2025-09-06) | 손으로 짠 sessionStorage 동기화(52줄)를 `persist` + sessionStorage(34줄)로 교체 |
| 관리자 `clubId` | PR #1412 (2026-04-11) | `AdminClubContext` 135줄과 Provider를 걷어내고, 컴포넌트 9곳을 셀렉터 훅으로 교체. SSE 연결은 `useApplicantSSE`로 분리 |

렌더 횟수는 각 커밋을 체크아웃해 `MainPage`에 `console.log`를 넣고, 엔터 없이 글자만 입력하며 셌다.

카테고리 Context에 있던 `storage` 이벤트 리스너는 다른 탭의 변경을 받으려던 코드였다. 그런데 sessionStorage는 탭끼리 공유되지 않아서 이 리스너는 실제로 실행되지 않았다. `persist`로 옮기면서 지웠고, 잃은 기능은 없다.

<br />

## 쓸 때 지킬 것

- **셀렉터 없이 꺼내지 않는다.** `useSearchStore()`처럼 통째로 꺼내면 `set`마다 새 상태 객체가 만들어져서, Context와 똑같이 글자마다 렌더된다(측정으로 확인). 필드별 훅(`useSearchKeyword` 등)으로만 꺼낸다.
- **`persist` 값은 캐시다.** 관리자 `clubId`에 `persist`를 붙이면서 서버 확인을 뺐다가(`7836747d2`, 2026-09-11) 16일 뒤 서버 값으로 다시 맞추도록 되돌렸다(`2ff52b79e`, 2026-09-27). 저장된 값이 맞는지는 서버가 정한다.
- **저장 구조를 바꾸면 `version`을 올리고 `migrate`를 쓴다.** `persist`는 저장된 값과 코드 기본값을 얕게 합친다. 키 이름이나 값의 타입을 바꾸고 버전을 그대로 두면, 사용자 브라우저에 남은 옛 값이 새 코드에 그대로 들어간다.
- 서버 데이터는 Zustand에 넣지 않는다(React Query). 컴포넌트 하나만 쓰는 상태는 `useState`로 둔다.

<br />

## 참고 자료

- 선정 당시 비교 글: [zustand로 정한 이유](https://honorable-cough-8f9.notion.site/zustand-260aad232096808e919be3c73f448ec7)
- 스토어: `frontend/src/store/` (`useSearchStore`, `useCategoryStore`, `useAdminClubStore`)
