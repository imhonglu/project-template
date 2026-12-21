# project-template

TypeScript와 pnpm으로 여러 앱과 패키지를 한 저장소에서 개발할 수 있는 모노레포 템플릿입니다.
공통 개발 도구와 코드 품질 검사, 에이전트 스킬을 미리 구성해 두었습니다.
각 앱과 패키지의 런타임과 빌드 방식은 프로젝트에 맞게 정합니다.

## 포함된 구성

- [mise 설정](mise.toml)에서 Node.js와 pnpm 버전을 지정하고 의존성 설치와 갱신 명령을 정의합니다.
- [워크스페이스 설정](pnpm-workspace.yaml)에서 pnpm이 패키지를 찾을 경로를 지정합니다.
- [린트 규칙](.oxlintrc.jsonc)과 [포맷 규칙](.oxfmtrc.jsonc)으로 코드 오류를 검사하고 코드 형식과 import 순서를 통일합니다.
- [Knip 설정](.knip.jsonc)으로 사용하지 않는 파일과 의존성, 내보내기를 찾습니다.
- [철자 검사 설정](cspell.config.jsonc)에서 검사할 파일과 허용할 단어를 관리합니다.
- [Vitest 설정](vitest.config.ts)에서 테스트를 함께 실행할 프로젝트 경로를 지정합니다.
- Git 훅으로 [커밋할 파일](.husky/pre-commit)과 [커밋 메시지](.husky/commit-msg)를 검사합니다. [메시지 규칙](commitlint.config.ts)은 Conventional Commits를 따릅니다.
- [스킬 잠금 파일](skills-lock.json)에 에이전트 스킬의 출처와 커밋을 기록합니다.

## 시작

GitHub에서 **Use this template**을 선택해 새 저장소를 만들고 로컬에 복제합니다.
[mise](https://mise.jdx.dev/getting-started.html)를 설치한 뒤 새 저장소 루트에서 다음 명령을 순서대로 실행합니다.

### 개발 환경 설치

[mise.toml](mise.toml)을 확인하고 신뢰한 뒤 잠금 파일에 지정된 도구와 의존성을 설치합니다.

```sh
mise trust
mise install --locked
mise run setup
```

### 코드 품질 검사

```sh
pnpm check
```

코드 형식과 린트 규칙, 타입, 철자를 검사한 뒤 미사용 파일과 의존성 등을 찾고 테스트를 실행합니다.
한 단계에서 실패하면 이후 검사는 실행하지 않습니다.

현재 템플릿에는 테스트 파일이 없습니다. [Vitest 설정](vitest.config.ts)의 `projects` 패턴에 맞는 디렉터리가 있는지에 따라 결과가 달라집니다.

- 새로 복제한 저장소처럼 일치하는 디렉터리가 없으면 테스트 단계에서 `No projects were found` 오류로 실패합니다.
- 일치하는 디렉터리가 있으면 `passWithNoTests` 설정으로 테스트가 0개여도 통과합니다. 첫 테스트를 추가할 때 이 설정을 제거합니다.

## 안내

- [AGENTS.md](AGENTS.md)에서 작업 규칙과 변경 후 검증 절차를 확인합니다.
- [mise.toml](mise.toml)에서 개발 도구 버전과 갱신 명령을 확인합니다.
- [package.json](package.json)에서 검사 스크립트와 개발 의존성을 확인합니다.
- [pnpm-workspace.yaml](pnpm-workspace.yaml)에서 새 패키지를 추가할 경로를 확인합니다. 검색 경로를 바꾸면 [Vitest 설정](vitest.config.ts)의 `projects`도 함께 수정합니다.
