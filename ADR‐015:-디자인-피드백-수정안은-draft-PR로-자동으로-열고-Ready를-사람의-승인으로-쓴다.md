> 작성일: 2026-11-07 | 상태: Accepted<br/>
  결정일자: 2026-11-07

> 요약
> - 문제: 디자인 피드백 자동화는 수정 브랜치를 올린 뒤 "PR 만들기" 링크만 이슈에 남깁니다. 사람이 diff를 보고, 링크를 누르고, 본문을 붙여 넣어야 PR이 생깁니다. 최종 판단은 PR에서 하고 싶은데 PR까지 가는 길이 수동입니다.
> - 결정: 워크플로가 `GITHUB_TOKEN`으로 **draft PR을 자동으로 엽니다.** 시크릿을 쓰는 CI(`chromatic`·harry)는 draft에서 돌지 않게 막고, 사람이 **Ready for review**를 누를 때 처음 돕니다.
> - 결과: 사람이 하는 일은 "PR에서 diff·프리뷰 보고 Ready 누르기 또는 닫기" 하나가 됩니다. 사람이 보기 전에는 시크릿 옆에서 에이전트 코드를 실행하지 않는다는 #2318의 원칙은 그대로입니다.

## 왜 이 결정이 필요했나요?

디자이너가 실서비스에서 툴바(`agentation`)로 메모를 남기면 이슈가 생기고, `design-feedback.yml`이 에이전트로 스타일을 고칩니다(#2073). 11월 초 이 워크플로를 세 job으로 나눴습니다(#2318).

- `analyze`: 에이전트가 읽기 토큰만 들고 패치와 PR 문구를 파일로 남깁니다.
- `verify`: 시크릿·sudo 없이 패치를 적용해 타입체크·린트를 돌립니다.
- `publish`: 에이전트 없이 `design/<이슈번호>` 브랜치를 push하고, 이슈에 compare 링크와 "PR 만들기" 링크를 댓글로 답니다.

PR을 자동으로 열지 않은 이유는 CI입니다. PR이 열리면 사람이 diff를 보기 전에 `chromatic`(`CHROMATIC_PROJECT_TOKEN`)과 `harry-review`(Claude 토큰)가 에이전트가 쓴 코드를 시크릿과 함께 실행합니다. 이슈 본문에는 동아리 소개처럼 누구나 쓸 수 있는 화면 텍스트가 섞여 들어오기 때문에, 에이전트가 조작된 코드를 쓸 가능성을 전제로 했습니다.

2026-11-07 테스트 이슈(#2354)로 처음 끝까지 돌려 보니, 이 구조는 안전하지만 PR까지 가는 길이 길었습니다. diff 링크를 열고, PR 링크를 누르고, 접힌 본문을 복사해 붙여 넣어야 합니다. 판단은 결국 PR 화면에서 하는데, 그 화면을 사람이 손으로 만들어야 했습니다.

<br />

## 어떤 결정을 내렸나요?

**`publish` job이 `GITHUB_TOKEN`으로 draft PR을 열고, 사람이 Ready for review를 누르는 순간을 CI 실행 승인으로 씁니다.**

`GITHUB_TOKEN`으로 일으킨 이벤트는 대부분 새 워크플로 실행을 만들지 않지만, **PR의 `opened`·`synchronize`·`reopened`는 예외로 실행을 승인 대기 상태로 만듭니다.** PR에 "Approve workflows to run" 배너가 뜨고, 쓰기 권한자가 누르면 돕니다([GitHub Docs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow)). 그래서 시크릿 job을 지키는 건 토큰 규칙이 아니라 job의 `draft == false` 조건입니다. 누가 승인 대기 실행을 승인하거나 draft에서 Update branch·reopen을 눌러도 시크릿 job은 건너뜁니다. 사람이 Ready for review를 누르면 그 `ready_for_review` 이벤트는 사람이 일으킨 것이라 승인 없이 돕니다.

- `publish`는 브랜치를 push한 뒤 열린 PR이 없으면 `gh pr create --draft`로 엽니다. 제목·본문은 에이전트가 남긴 `pr-title.txt`·`pr-body.md`를 그대로 씁니다. 이슈에는 PR 링크만 답니다.
- 라벨을 다시 붙여 재실행하면, 이미 열린 PR이 Ready 상태일 때 **push보다 먼저 draft로 돌린** 뒤 브랜치를 새 결과로 덮고 제목·본문을 바꿉니다. 사람이 Ready를 눌렀던 PR이라도 코드가 바뀌면 다시 승인을 받아야 하고, 검토 안 된 코드가 Ready 상태로 올라가는 틈이 없습니다.
- 열린 PR은 이 레포 브랜치 PR만 찾습니다. `gh pr list --head`는 브랜치 이름만 봐서 포크에 같은 이름(`design/<번호>`)으로 먼저 연 PR까지 잡기 때문입니다.
- `frontend-ci`·`chromatic`의 `pull_request`에 `ready_for_review`를 더합니다. 기본 트리거(`opened`·`synchronize`·`reopened`)만으로는 Ready를 눌러도 돌지 않습니다. `harry-review`는 이미 들어 있습니다.
- 시크릿을 쓰는 job은 draft PR에서 돌지 않게 막습니다. 이 결정의 핵심 장치입니다. `chromatic`에 `draft == false` 조건을 더하고, `harry-review`의 답글 job(`harry-reply`)에도 리뷰 job과 같은 조건을 더합니다. 봇이 연 PR의 승인 대기 실행을 누가 승인하든, draft에서 사람이 Update branch·reopen·harry 스레드 답글을 하든, 시크릿 job은 검토 전 코드를 실행하지 않습니다. `frontend-ci`는 읽기 토큰만 쓰고 시크릿이 없어 draft에서도 돌 수 있습니다.
- verify job은 마크다운(`.md`) 변경이 든 패치를 거부합니다. `frontend/src` 안에도 `CLAUDE.md`가 있고, Ready 뒤 harry 같은 에이전트가 이 파일을 지시로 읽기 때문입니다.
- PR 제목·본문도 에이전트가 쓴 글이 그대로 올라갑니다. 링크 방식에서는 사람이 원문을 붙여 넣으며 봤지만, 자동으로 열면 렌더링된 화면만 봅니다. 그래서 verify가 본문 형식(표·제목·Close 줄)에 필요 없는 구문, 곧 `<`(HTML), `]:`(참조 정의·각주), `](`(링크·이미지)와 유니코드 Cf 서식 문자(태그 문자·제로폭·양방향 제어)를 통째로 거부하고, 제한 없는 Bash와 쓰기 토큰을 쥐는 `harry-rule-suggest`는 `design/*` PR에서 돌지 않게 합니다. 처음에는 숨길 자리(줄 머리 참조 정의 등)를 하나씩 막았는데 인용·목록 안 참조 정의, 링크 제목, 태그 문자로 우회돼서 형식에 없는 구문을 통째로 막는 쪽으로 바꿨습니다. 그래도 렌더러와 검사의 차이가 남을 수 있어, 피해가 큰 job을 빼는 쪽이 본 방어입니다.
- 레포 설정 **Allow GitHub Actions to create and approve pull requests**를 켭니다. 꺼져 있으면 `GITHUB_TOKEN`으로 PR을 만들 수 없습니다(2026-11-07 기준 꺼짐). 조직 설정에서 막혀 있으면 레포에서 켤 수 없으니 조직 설정부터 확인합니다.

**다른 대안들:**

- ❌ 지금처럼 링크만 달기: 안전하지만 PR을 손으로 만들어야 합니다. 이번 결정이 풀려는 문제 그대로입니다.
- ❌ harry App 토큰으로 PR 열기: 레포 설정은 안 바꿔도 되지만, App 토큰 이벤트는 워크플로를 실행하므로 PR이 열리자마자 시크릿을 쓰는 CI가 돕니다. #2318에서 막은 것을 되돌리는 셈입니다.
- ❌ ready 상태 PR을 `GITHUB_TOKEN`으로 열기: 실행이 승인 대기로 생기니 누가 승인 버튼을 누르는 순간 시크릿 CI가 돕니다. draft 조건이 막을 대상이 없어집니다. draft → Ready 전환은 "사람이 봤다"는 신호를 GitHub 기본 동작으로 줍니다.
- ❌ 모든 CI를 draft에서 막기: `frontend-ci`는 시크릿이 없어 막을 이유가 없고, 사람이 연 draft PR의 타입체크·테스트 피드백까지 사라집니다. 시크릿을 쓰는 `chromatic`·harry만 막습니다.

<br />

## 어떤 효과가 있나요?

**장점:**

- 사람은 PR 화면 하나에서 diff·Vercel 프리뷰를 보고 Ready를 누르거나 닫습니다. 링크 복사·본문 붙여 넣기가 없어집니다.
- 시크릿을 쓰는 워크플로는 Ready 뒤에서만 돕니다. 경계가 "PR을 여는 사람"에서 "Ready를 누르는 사람"으로 옮겨 갔을 뿐입니다.
- 재실행으로 코드가 바뀌면 이 브랜치를 head로 쓰는 이 레포의 Ready PR을 **대상 브랜치와 상관없이 모두** push 전과 후에 draft로 돌립니다(조회와 push 사이에 Ready가 눌릴 수 있어서). 제목·본문 수정과 새로 열기는 develop-fe 대상 PR에만 합니다.
- 승인 대기 실행은 만들어진 순간의 payload(`draft`, head 커밋)를 들고 있어, 나중에 승인되면 지금과 다른 상태를 보고 돕니다. 그래서 시크릿을 쓰는 `chromatic`·`harry-review`·`harry-reply`는 첫 단계에서 PR의 **지금** 상태를 다시 조회해, draft이거나 head가 이벤트 커밋과 다르면 시크릿을 쓰기 전에 실패로 멈춥니다. 이슈 댓글에서도 "Approve workflows to run은 누르지 마세요"로 안내합니다.
- 에이전트가 쓴 본문의 닫기 키워드(`Close #N` 등)는 이 이슈 번호만 허용합니다. 머지 때 close-issue 워크플로가 본문의 번호를 모두 닫기 때문입니다.

**단점/트레이드오프:**

- 레포 설정은 레포 전체에 걸립니다. `pull-requests: write`를 받은 다른 워크플로도 PR을 만들고 승인할 수 있게 됩니다. 기본 워크플로 권한이 `read`라 명시적으로 권한을 받은 job만 해당하고, develop-fe에는 승인을 요구하는 ruleset이 없어 승인 우회로 생기는 차이는 지금은 없습니다.
- `pr-auto-label`(`opened`)이 bot이 연 PR에서는 돌지 않습니다. 사람이 PR을 수정하면(`edited`) 그때 붙습니다.
- 사람이 연 draft PR도 이제 Ready 전에는 `chromatic`이 돌지 않습니다. Storybook 시각 검사는 Ready 뒤에 받습니다. `frontend-ci`는 Ready를 누를 때 한 번 더 돕니다.
- Vercel 프리뷰는 Actions가 아니라 Vercel 앱이 브랜치 push 때 빌드하므로 draft 단계에서도 에이전트 코드를 빌드합니다. #2318부터 이미 그랬고 이번 결정으로 바뀌지 않습니다.

<br />

## 되돌릴 조건

- draft 단계(Ready 전)에 시크릿을 쓰는 워크플로가 하나라도 실행되면 즉시 링크 방식으로 돌아갑니다. 예: 누군가 `pull_request_target`이나 draft 조건 없는 시크릿 워크플로를 추가한 경우.
- 다른 이유로 레포 설정 "Allow GitHub Actions to create and approve pull requests"를 꺼야 하면 링크 방식으로 돌아갑니다.

## 남은 일

- ~~레포 설정 켜기~~ 2026-11-07 완료. 조직 설정에서 켜면 조직의 모든 레포에 바로 적용돼서, `moadong` 외 5개 레포(`moadong-react-native`·`gitops-moadong`·`moadong-be`·`everytime-crawler`·`.github`)는 레포 설정에서 다시 껐습니다. 새 레포를 만들면 기본으로 켜진 상태일 수 있으니 확인합니다.
- main 릴리스 후 테스트 이슈로 확인: draft PR이 열리는지, 열린 직후 `frontend-ci`·`chromatic`·`harry-review`가 안 도는지, Ready 뒤에는 도는지, 재실행 시 draft로 돌아가는지.
- `sentry-fix`도 같은 링크 방식이라 결과를 보고 같은 구조로 옮길지 정합니다.
- Vercel 프리뷰 빌드 환경변수에 시크릿이 있는지는 확인하지 않았습니다. 있다면 이 결정과 별개로 #2318부터 있던 노출입니다.

## 바로잡은 것

처음(#2358)에는 `GITHUB_TOKEN`으로 연 PR은 실행 자체가 생기지 않는다고 보고 이를 승인 장치로 설명했습니다. 머지 뒤 리뷰(CodeRabbit, #2359)로 PR 이벤트는 승인 대기 실행으로 생긴다는 걸 확인해 #2360에서 바로잡았습니다. 보안이 유지된 건 리뷰(#2358)에서 추가한 draft 조건 덕분입니다.

## 참고

- #2073 디자인 피드백 → PR 자동화 도입
- #2318 에이전트를 쓰기 토큰 없이 돌리고 사람이 diff를 본 뒤 PR을 열게 함
- #2354 첫 종단 테스트 이슈
- #2357 이 결정의 구현 이슈
- #2360 리뷰 반영(전제 정정, push 전후 모든 Ready PR 되돌리기, 닫기 키워드 제한)
- [GitHub Docs: Triggering a workflow from a workflow](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow)
