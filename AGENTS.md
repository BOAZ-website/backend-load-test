# AGENTS.md

사람과 AI 도구(Claude Code, Codex, Kiro, Antigravity 등)가 이 저장소에서 작업할 때 따르는 규칙이다.

<!-- playbook-block:start 2026-11-29f -->
## 필수: engineering-playbook 먼저 받기

- 이 저장소에서 작업하기 전에 이 저장소 폴더에서 아래 명령을 그대로 실행한다. engineering-playbook 공식 저장소의 `main`을 같은 상위 폴더(`../engineering-playbook`)에 받고 확인한다. 처음이면 클론하고, 이미 있으면 최신으로 맞춘다.
  ```bash
  (
    set -e
    P=../engineering-playbook
    fail() { echo "중단: $1" >&2; exit 1; }
    [ -d "$P" ] || git clone -q https://github.com/BOAZ-website/engineering-playbook.git "$P" || fail "클론 실패"
    cdup=$(git -C "$P" rev-parse --show-cdup) || fail "저장소를 읽지 못함"
    [ -z "$cdup" ] || fail "${P}가 저장소 최상위 폴더가 아님"
    url=$(git -C "$P" remote get-url origin) || fail "origin을 읽지 못함"
    u=${url%/}; u=${u%.git}
    case "$u" in
      https://github.com/BOAZ-website/engineering-playbook|git@github.com:BOAZ-website/engineering-playbook|ssh://git@github.com/BOAZ-website/engineering-playbook) ;;
      *) fail "origin이 공식 저장소가 아님(허용: https://github.com/BOAZ-website/engineering-playbook, git@github.com:BOAZ-website/engineering-playbook, ssh://git@github.com/BOAZ-website/engineering-playbook)" ;;
    esac
    hidden() {
      lf=$(git -C "$P" ls-files -v) || fail "파일 목록을 읽지 못함"
      rc=0; printf '%s\n' "$lf" | LC_ALL=C grep -q '^[a-zS] ' || rc=$?
      [ "$rc" -ne 0 ] || fail "변경을 숨기는 표시(assume-unchanged·skip-worktree)가 있음"
      [ "$rc" -eq 1 ] || fail "검사 실패(grep 종료 코드 $rc)"
    }
    st=$(git -C "$P" status --porcelain -uno) || fail "상태를 읽지 못함"
    [ -z "$st" ] || fail "수정한 파일이 있음"
    hidden
    git -C "$P" fetch -q origin +refs/heads/main:refs/remotes/origin/main || fail "받기 실패"
    want=$(git -C "$P" rev-parse --verify refs/remotes/origin/main) || fail "origin/main을 읽지 못함"
    git -C "$P" switch -q main || fail "main으로 바꾸지 못함"
    git -C "$P" merge -q --ff-only "$want" || fail "main을 공식 main으로 맞추지 못함"
    head=$(git -C "$P" rev-parse --verify HEAD) || fail "HEAD를 읽지 못함"
    [ "$head" = "$want" ] || fail "HEAD가 공식 main과 다름"
    st=$(git -C "$P" status --porcelain -uno) || fail "상태를 읽지 못함"
    [ -z "$st" ] || fail "수정한 파일이 있음"
    hidden
    echo "확인 완료: $want"
  )
  ```
- 확인 기준: 명령이 `확인 완료`를 출력하고 종료 코드 0으로 끝났을 때만 그 내용을 따른다. 어느 단계든 실패하면 그 자리에서 멈추고 0이 아닌 종료 코드를 낸다. `../engineering-playbook`이 저장소 최상위 폴더가 아니거나 origin이 공식 저장소가 아니거나 수정한 파일·변경을 숨기는 표시가 있으면 받기 전에 멈춰 기존 `main`을 바꾸지 않는다.
- 공식 저장소 주소로 인정하는 것은 `https://github.com/BOAZ-website/engineering-playbook`, `git@github.com:BOAZ-website/engineering-playbook`, `ssh://git@github.com/BOAZ-website/engineering-playbook` 세 가지(끝의 `.git`, `/`는 있어도 됨)뿐이다. 포크나 다른 주소로 받은 폴더는 기준으로 쓰지 않는다.
- 브랜치·커밋·이슈·PR·리뷰·권한·문서 작성을 포함한 모든 개발 규칙은 engineering-playbook의 지침을 따른다. 이 파일과 playbook 내용이 다르면 playbook이 우선한다.
- AI 도구는 위 확인 기준을 만족하지 못하면 개발 작업(코드 수정, 커밋, 이슈·PR 생성)을 시작하지 않고 사용자에게 알린다. playbook 없이 AI로 개발할 수 없다.
- 파일 수정, 커밋, 푸시, 이슈·PR 생성, 댓글·리뷰 게시를 하지 않는 읽기·리뷰·질문 답변은 위 확인 없이 할 수 있다. 읽기 전용 환경에서는 받기 명령을 실행하지 않는다.
- 확인 없이 한 리뷰는 playbook 기준을 확인하지 못했음을 결과에 밝히고, playbook 규칙 위반 여부는 단정하지 않는다. 결과를 댓글로 올리거나 파일을 고치려면 먼저 위 확인 기준을 만족해야 한다.
<!-- playbook-block:end -->

<!-- playbook-block:start 2026-11-29e -->
## 작업별로 먼저 읽을 playbook 문서

공통 규칙은 아래 문서에만 있고 이 파일에 복사하지 않는다. 이 저장소 고유 규칙은 아래 "협업 규칙" 절에만 둔다. 해당 작업을 하기 전에 표의 문서와 "협업 규칙" 절을 함께 읽고 따른다.

| 작업 | 먼저 읽을 곳(`../engineering-playbook/` 기준) |
|---|---|
| 이슈 만들기 | `conventions/issue-pr.md` "이슈", "분류 방식", "분류 기준". 이슈는 `gh issue create`가 아니라 `tools/new-issue.sh`로 만든다 |
| 브랜치·커밋 | `conventions/git.md`, 이 저장소 값은 `conventions/repos.md`의 이 저장소 행 |
| PR 올리기·머지 | `conventions/issue-pr.md` "PR 제목과 이슈 연결", "PR", "체크리스트 완료와 머지·종료" |
| 리뷰 | `conventions/code-review.md` |
| 문서 작성(README, 주석, 이슈·PR 본문 포함) | `conventions/doc-writing.md` |
| AI 도구 사용 | `conventions/ai-usage.md` |

- 이 저장소의 Project 기본값: 없음(판정 표로 판정)
<!-- playbook-block:end -->

## 저장소 역할과 스택

운영 전에 모집 API가 부하를 견디는지 확인하는 부하 시험 저장소다. k6, Prometheus와 시험용으로 복사한 백엔드 코드(Java 21, Spring Boot)를 쓴다. 실제 백엔드는 `backend` 저장소에서 개발한다.

## 설치·실행·PR 전 검사 명령

설치와 실행 상세는 `README.md`를 참고한다. PR을 올리기 전에 아래 명령이 모두 통과하는지 확인한다.

```bash
./gradlew build
```

## 주의점

- 기본 브랜치 `dev`에는 시험용으로 복사한 예전 백엔드 코드만 있다. 부하 시험 스크립트와 안내 문서는 아직 머지하지 않은 `test/#2-scenario-v2` 브랜치에 있다.
- `test/#2-scenario-v2`를 그대로 `dev`나 `main`에 머지하지 않는다. backend의 배포 워크플로(`cd.yml`)가 함께 들어 있다.
- 부하 시험은 대상 서버에 실제 요청과 데이터를 만든다. 실행하기 전에 대상 주소를 확인하고, 운영 서버가 대상이면 PM의 승인을 받는다. AI 도구는 부하 시험을 스스로 실행하지 않는다.
- 시험용 토큰 파일(`tokens.csv`), `.env`, SSH 키는 커밋하지 않는다.

## 협업 규칙

이 저장소에만 있는 규칙이다. 공통 규칙은 위 "작업별로 먼저 읽을 playbook 문서"를 따른다.

- 기본 브랜치: `dev`
- 커밋: `type: 설명 (#이슈번호)`(소문자 type 11종), 훅 있음(`commit-msg`)
- 커밋 훅: 클론한 뒤 `git config core.hooksPath .githooks`를 한 번 실행해 켠다. AI 도구는 커밋하기 전에 `git config core.hooksPath`가 `.githooks`인지 확인하고, 아니면 이 명령을 실행한다. 훅은 건너뛰지 않는다.
- PR 저장소별 확인: 시험 대상 주소와 시크릿 포함 여부
