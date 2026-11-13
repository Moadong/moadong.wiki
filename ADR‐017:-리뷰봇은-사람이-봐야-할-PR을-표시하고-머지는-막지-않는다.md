> 작성일: 2026-11-13 | 상태: Proposed

> 요약
> - 문제: PR 검토가 harry(AI 리뷰봇)뿐입니다. 최근 머지된 PR 100건 중 사람 승인은 0건입니다.
> - 결정: 사람이 봐야 할 PR에 `👀 사람 검토 권장` 라벨과 근거를 답니다. 머지는 막지 않습니다.
> - 결과: 어떤 PR을 사람이 봐야 했고 실제로 봤는지가 기록으로 남습니다.

## 한눈에 보기

```mermaid
flowchart TD
    PR["PR 열림 · 푸시"] --> PATH["경로 규칙<br/>스크립트가 바뀐 경로를 본다"]
    PR --> HARRY["harry 판단<br/>리뷰하며 판단 기준을 본다"]
    PATH --> ANY{"하나라도 해당?"}
    HARRY --> ANY
    ANY -- 아니오 --> MERGE["머지"]
    ANY -- 예 --> LABEL["👀 사람 검토 권장 라벨<br/>+ 근거 코멘트 1회"]
    LABEL --> AUTHOR{"작성자가 정한다"}
    AUTHOR -- 봐야 한다 --> REVIEW["리뷰어를 골라 요청"]
    AUTHOR -- 잘못 붙었다 --> REMOVE["라벨을 지운다<br/>지운 기록 = 기준이 틀린 횟수"]
    AUTHOR -- 그냥 머지 --> MERGE
    REVIEW --> MERGE
    REMOVE --> MERGE
```

라벨이 붙어도 머지로 가는 길은 막히지 않습니다. 달라지는 건 그 사이에 무엇이 기록되느냐입니다.

<br />

## 왜 이 결정이 필요했나요?

2026-11-13 기준, 사람 검토를 요구하는 장치가 없습니다.

| 항목 | 상태 |
|---|---|
| 최근 머지된 PR 100건 중 사람 승인 | 0건 |
| `develop-fe`·`develop/be` 필수 리뷰·필수 체크 | 없음 |
| `main` 필수 승인 수 | 0 |
| `CODEOWNERS` | 없음 |

harry는 규칙 파일에 적힌 위반만 봅니다. 아래 세 종류는 규칙 위반이 아니어도 사람이 봐야 하고, 사고가 났을 때 누가 보고 통과시켰는지 남아야 합니다.

| 종류 | 예 | 잡는 쪽 |
|---|---|---|
| 치명적인 약점이 될 수 있는 변경 | 인증·토큰, 업로드, CI 워크플로 | 경로 규칙 |
| 코어 기술 변경 | 라우터, fetch 래퍼, 웹뷰 브리지 | 경로 규칙 |
| 기존 컨벤션에 반하는 동작 | 새 방식 도입, API 계약 변경 | harry 판단 |

<br />

## 어떤 결정을 내렸나요?

**두 판정 중 하나라도 걸리면 `👀 사람 검토 권장` 라벨과 근거 코멘트를 답니다. 머지는 막지 않습니다.**

| | 경로 규칙 | harry 판단 |
|---|---|---|
| 판정 주체 | 스크립트 | LLM |
| 실행 위치 | `pr-auto-label.yml` | `harry-review.yml` |
| 기준 | 경로 목록 | `harry-review-rules.md`의 판단 기준 |
| harry가 실패하거나 draft일 때 | 동작함 | 동작 안 함 |

### 운영 규칙

- 봇은 라벨을 붙이기만 하고 지우지 않습니다. PR 본문이나 주석으로 harry의 판단을 낮출 수 있기 때문입니다.
- 근거 코멘트는 라벨을 새로 붙일 때 한 번만 답니다.
- 잘못 붙었으면 작성자나 리뷰어가 라벨을 지웁니다. 지운 횟수가 기준이 틀린 횟수입니다.
- 리뷰어는 작성자가 고릅니다. 지정하지 않고 머지할 수 있습니다.
- `main` 대상 PR에는 붙이지 않습니다. 이미 판정을 거친 PR의 묶음이라 18건 중 15건이 걸립니다.
- harry의 도구 권한은 늘리지 않습니다. harry는 판정만 구조화 출력(`--json-schema`)으로 내고, 라벨은 뒤 단계 스크립트가 붙입니다.

### 경로 목록

테스트·스토리 파일만 바뀐 경우는 세지 않습니다. `M/`은 `backend/src/main/java/moadong/`입니다. 오른쪽 칸은 최근 머지된 PR 82건(`main` 대상 제외)에 대어 본 결과입니다.

| 묶음 | 경로 | 걸린 PR |
|---|---|---|
| 자동화 | `.github/workflows/**`<br/>`.github/scripts/**`<br/>`.github/*rules*.md` | 20 |
| 프론트 뼈대 | `frontend/src/{index.tsx,App.tsx,instrument.ts}`<br/>`frontend/src/routes/**`<br/>`frontend/src/utils/{initSDK,webviewBridge,shouldPersistQuery}.ts` | 5 |
| 프론트 인증 | `frontend/src/apis/auth/**`<br/>`frontend/src/apis/{auth,studentAuth,calendarOAuth}.ts`<br/>`frontend/src/apis/utils/**`<br/>`frontend/src/pages/AdminPage/auth/**`<br/>`frontend/src/pages/CallbackPage/**`<br/>`frontend/src/hooks/{useAuth,useLogout}.ts`<br/>`frontend/src/constants/storageKeys.ts` | 2 |
| 프론트 빌드·배포 | `frontend/config/vite.config.ts`<br/>`frontend/vercel.json`<br/>`frontend/middleware.ts` | 2 |
| 백엔드 | `M/global/{config,util}/**`<br/>`M/user/**`, `M/media/**`<br/>`M/**/entity/**`<br/>`backend/{build.gradle,Dockerfile,.infisical.json}`<br/>`backend/gradle/infisical.gradle` | 1 |
| 프론트 지원 데이터 | `frontend/src/apis/{applicants,application}.ts`<br/>`frontend/src/utils/exportApplicantsToCSV.ts` | 0 |
| **하나라도 걸림** | | **30 / 82 (37%)** |

- 자동화를 빼면 10건(12%)입니다. 이 기간에 harry·디자인 피드백·Sentry 수정 워크플로 작업이 몰려 있었습니다.
- 백엔드 PR은 82건 중 3건이라 백엔드 경로의 빈도는 이 표본으로 알 수 없습니다.

넣지 않은 것입니다.

| 후보 | 넣지 않은 이유 |
|---|---|
| 워크플로 중 덜 중요한 것만 빼기 | 시크릿도 쓰기 권한도 없는 건 `frontend-ci.yml`·`codecov.yml` 둘이고, 빼도 16건 중 1건만 줄어듭니다. 줄 수로도 못 가릅니다. `if:` 조건 한 줄이 가장 위험합니다. 그래서 워크플로는 전부 넣습니다. |
| `frontend/package.json` | 12건이 걸리지만 경로만으로는 의존성 추가와 스크립트 수정을 가를 수 없습니다. 새 라이브러리 도입은 harry 판단이 맡습니다. |
| 지원자 탭·지원서 폼 화면 폴더 | 9건·4건이 걸리지만 화면 수정이 대부분입니다. 개인정보가 오가는 요청 파일만 넣었습니다. |
| `M/fcm/**` | 47개 파일이라 넓습니다. |

### harry 판단 기준

하나라도 해당하면 권장입니다.

- 같은 일을 하는 기존 방식이 있는데 새 방식·새 라이브러리를 들여온다.
- API 요청·응답 형태를 바꾸거나, 프론트·백엔드·앱 중 둘 이상이 함께 바뀌어야 동작한다.
- 테스트를 지우거나 기대값을 바꿔서 통과시켰다.
- 데이터 삭제·형식 변경처럼 배포 뒤 되돌리기 어렵다.
- PR 본문의 "영향 범위"와 실제 diff가 닿는 범위가 다르다.

### 다른 대안들

| 대안 | 고르지 않은 이유 |
|---|---|
| ❌ 필수 체크로 머지를 막기 | PR의 96%를 한 사람이 올리고 GitHub는 자기 PR 승인을 허용하지 않습니다. 판정이 얼마나 맞는지도 아직 모릅니다. |
| ❌ harry 판단만 쓰기 | PR 본문으로 판정을 낮출 수 있고, harry가 실패하면 판정이 없습니다. |
| ❌ 경로 규칙만 쓰기 | 새 패턴 도입이나 API 계약 변경은 경로로 알 수 없습니다. |
| ❌ `CODEOWNERS` | 리뷰 요청만 가고, 왜 봐야 하는지 근거가 남지 않습니다. |
| ❌ harry에게 라벨 권한 주기 | `gh pr edit`을 허용하면 제목·본문 수정까지 열립니다. |

<br />

## 어떤 효과가 있나요?

**장점:**

- 사고가 났을 때 "권장이 붙었는가, 누가 봤는가"부터 확인할 수 있습니다.
- 경로 규칙은 LLM 비용이 없고 harry가 돌지 않아도 붙습니다.
- 기준이 틀려도 작업이 멈추지 않습니다.

**단점/트레이드오프:**

- 권장은 무시할 수 있습니다. 이 결정은 그걸 막지 않고 셉니다.
- PR 열 건 중 네 건꼴(37%)로 붙으면 라벨이 배경이 될 수 있습니다.
- 경로 목록은 사람이 관리합니다. 폴더를 옮기고 목록을 안 고치면 조용히 빠집니다.
- 경로 목록이나 harry 규칙을 고친 PR은 고친 내용으로 자신을 판정합니다. 강제로 올릴 때는 base 브랜치의 목록을 읽도록 바꿔야 합니다.

<br />

## 되돌릴 조건

| 신호 | 조치 |
|---|---|
| 라벨이 붙은 첫 20건 중 절반 넘게 사람이 지움 | 기준이 넓은 것. 걸린 경로·이유를 보고 목록을 좁힙니다. |
| 한 달 동안 라벨이 붙은 PR 중 사람 승인이 0건 | 권장이 읽히지 않는 것. 리뷰어 지정 방식을 바꾸거나 걷어냅니다. |
| 권장이 붙었는데 사람 검토 없이 머지된 PR에서 롤백·핫픽스 | 그 경로부터 필수 체크로 올리는 결정을 새 ADR로 씁니다. |

## 남은 일

- 라벨 `👀 사람 검토 권장`을 만듭니다.
- PR 1: `pr-auto-label.yml`에 경로 규칙과 근거 코멘트.
- PR 2: `harry-review-rules.md`에 판단 기준, `harry-review.yml`에 구조화 출력과 라벨 단계.
- 한 달 뒤 라벨이 붙은 PR 수, 그중 사람 승인을 받은 수, 사람이 라벨을 지운 수를 세어 이 문서에 적습니다.

## 참고

- ADR‐015 디자인 피드백 수정안은 draft PR로 자동으로 열고 Ready를 사람의 승인으로 쓴다
- `.github/workflows/harry-review.yml`, `.github/workflows/pr-auto-label.yml`, `.github/harry-review-rules.md`
