# CI 자동 검증

## 목적

GitHub Actions 워크플로와 셸 스크립트의 오류를
머지 전에 발견하고, 변경 파일에 따라 필요한 검사만 실행한다.

## 구성

- actionlint 1.7.12: GitHub Actions 워크플로 검사
- ShellCheck 0.11.0: 셸 스크립트와 커밋 훅 검사
- dorny/paths-filter v4: 변경 파일 분류

설정 파일: `.github/workflows/ci.yml`

## 실행 조건

- `test` 또는 `main` 대상 PR을 생성하거나 다시 열면 실행된다.
- 열린 PR의 작업 브랜치에 새 커밋을 push하면 PR 검사가 다시 실행된다.
- PR이 없는 작업 브랜치에 push만 해서는 실행되지 않는다.

## 검사 선택 기준

| 변경 파일                                      | 실행할 검사   |
| ---------------------------------------------- | ------------- |
| `.github/workflows/` 내부 파일                 | Workflow 검사 |
| `.github/scripts/*.sh`, `.githooks/` 내부 파일 | Shell 검사    |
| `.github/workflows/ci.yml`                     | 두 검사 모두  |
| 문서만 변경                                    | 두 검사 생략  |

선택된 검사는 해당 종류의 파일 전체를 검사한다.

## 검증 기록

### 1. 정상 코드 검사

- 방법: 초기 개발 중 작업 브랜치의 push와 PR 실행을 함께 확인했다.
- 예상: Workflow 검사와 Shell 검사가 통과한다.
- 결과: push와 PR 실행에서 두 검사 모두 통과했다.

### 2. 오류 감지

- 방법: `.github/scripts/ci-failure-demo.sh`에 아래 코드를 추가했다.

  ```bash
  #!/usr/bin/env bash
  message="CI failure demo"
  echo $message
  ```

- 예상: 큰따옴표가 빠진 변수 사용을 ShellCheck가 감지한다.
- 결과: 3번째 줄에서 SC2086을 감지하고 Shell 검사가 실패했다.

### 3. 정상 복구

- 방법: 오류 감지용 스크립트를 삭제하고 push했다.
- 예상: Shell 검사가 다시 통과한다.
- 결과: 전체 검사가 통과했다.

### 4. CI 설정 변경 시 검사 선택

- 방법: 변경 파일 분류 기능을 `ci.yml`에 추가하고 push했다.
- 예상: 변경 파일 확인 후 두 검사를 모두 실행한다.
- 결과: 변경 파일 확인과 두 검사 모두 통과했다.

### 5. 문서만 변경할 때 검사 생략 (초기 push 검증)

- 방법: 이 문서만 변경한 커밋을 push한다.
- 예상:
  - push 실행: 변경 파일 확인은 통과하고 두 검사는 Skipped로 표시된다.
  - PR 실행: PR 전체에 `ci.yml` 변경이 있으므로 두 검사를 실행한다.
- 결과: 문서만 변경한 push에서 변경 파일 확인은 통과하고,
  Workflow 검사와 Shell 검사는 모두 Skipped로 표시됐다.

## 초기 검증에서 확인한 push와 PR의 비교 범위

- push: push 직전 커밋과 비교한 변경분을 사용한다.
- PR: 대상 브랜치와 비교한 PR 전체 변경분을 사용한다.

따라서 같은 커밋에서도 push와 PR의 검사 선택 결과가 다를 수 있다.
현재 CI는 PR에서만 실행하며, 이 차이는 초기 push 검증에서 확인했다.

## PR 실패 알림

- PR 검사 중 하나라도 실패하면 GitHub Actions가 실패한 검사 이름과 실행 로그 링크를 댓글로 남긴다.
- 같은 PR에서는 기존 알림 댓글을 수정해 중복을 막는다.
- 오류를 수정해 모든 검사가 통과하면 기존 댓글을 복구 안내로 바꾼다.
- 댓글 쓰기 권한이 없는 외부 저장소의 fork PR에서는 이 작업을 실행하지 않는다. 검사 결과는 PR의 Checks에서 확인할 수 있다.

### 실제 검증

- 임시 셸 스크립트에 `echo $message`를 넣어 [Shell 검사 실패](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/actions/runs/46717074393)를 확인했다.
- GitHub Actions가 PR에 `Shell 검사`와 실행 링크가 담긴 실패 댓글을 작성했다.
- 임시 파일을 제거한 뒤 [PR 검사 통과](https://github.com/SOPT-all/39-STUDY-WEB-OPTIMUS/actions/runs/46717305317)를 확인했다.
- 같은 댓글이 복구 안내로 수정됐고, 임시 파일은 최종 변경 사항에 남지 않았다.

## 필수 검사와 배포

- `main`과 `test`를 대상으로 하는 `PR checks` 규칙에서 PR 경유와 검사 통과를 요구한다.
- 필수 검사는 `변경 파일 확인`, `Workflow 검사`, `Shell 검사`, `check`다.
- `main`의 첫 화면, 발표 HTML 또는 배포 워크플로가 바뀌면 GitHub Pages 배포를 실행한다.
- 배포 파일은 `docs/index.html`과 `docs/*-presentation.html`이다. Markdown 문서는 저장소에만 남긴다.
- 배포 워크플로는 `.github/workflows/deploy-docs.yml`이다.
- 실제 배포를 사용하려면 저장소 Settings → Pages → Build and deployment → Source를 `GitHub Actions`로 설정한다.
- 배포 성공 여부와 공개 주소는 `main`에 반영된 뒤 Actions의 `Deploy docs` 실행에서 확인한다.
