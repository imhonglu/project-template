# 에이전트 작업 지침

명령은 저장소 루트에서 실행합니다. 최초 설치는 [README의 시작](README.md#시작)을 따릅니다.

## 작업 원칙

- 변경 경로의 지침을 확인하고 현재 브랜치에서 요청 범위만 수정합니다. 사용자 변경은 보존합니다.
- 커밋·푸시·풀 리퀘스트는 사용자가 요청한 경우에만 수행합니다. 풀 리퀘스트 본문은 [템플릿](.github/pull_request_template.md)의 항목을 채웁니다.
- `main`에 직접 반영하거나 Git 훅·서명을 우회하지 않습니다. 비밀정보와 로컬 환경 파일은 커밋하지 않습니다.
- 잠금 파일과 생성물은 직접 편집하지 않습니다. 원본을 수정하고 해당 도구로 재생성합니다.

## 작성 규칙

- 기존 패키지 구조를 따르고 파일·디렉터리 이름은 `kebab-case`로 씁니다. `README.md`·`AGENTS.md`·`SKILL.md`와 도구가 요구하는 이름은 유지합니다.
- 기본값과 최신 안정 버전을 우선하고 설정 기본값은 생략합니다. 비기본 선택·우회·버전 고정은 목적·유지 이유·공식 링크 순으로 주석에 적습니다. 주석 블록 위에는 빈 줄을 두되 파일 맨 위는 제외하고 객체 시작 직후는 포맷 도구를 따릅니다.
- 소개·최초 설치는 루트 README에, 패키지 사용법과 주석을 달 수 없는 설정의 근거는 해당 README에 둡니다. `mise.toml`·`package.json`·잠금 파일의 버전은 문서에 중복 기록하지 않습니다.
- 공통 규칙은 루트 `AGENTS.md`에, 하위 지침에는 상위와 다른 내용만 둡니다.

## 패키지와 검사

- 패키지 검색 경로를 바꾸면 [pnpm-workspace.yaml](pnpm-workspace.yaml)과 [vitest.config.ts](vitest.config.ts)의 `projects`를 함께 수정합니다.
- 타입 검사는 `pnpm check`의 `oxlint --type-check`에만 맡깁니다. 별도 `typecheck` 스크립트를 두거나 `fix`·Git 훅·전역 `typeCheck` 옵션에 추가하지 않습니다.
- 루트 `tsconfig.json`은 `*.config.ts`만 포함하므로 패키지별 `tsconfig.json`의 파일 범위를 확인합니다. `include`·`exclude`만으로 Oxlint의 탐색 범위를 제한할 수 없습니다.
- 첫 테스트를 추가하면 루트 `vitest.config.ts`에서 `passWithNoTests`를 제거합니다.

## 작업별 절차

### 도구·의존성 갱신 (mise)

- 일괄 갱신은 `mise run update` → `mise run setup` 순으로 실행합니다.
- `mise.toml`에서 도구 버전을 직접 바꾸면 `mise lock --platform macos-arm64` → `mise install --locked` → `mise run setup` 순으로 실행합니다. 플랫폼 추가 시 이 명령의 `--platform`과 `tasks.update`의 플랫폼 목록을 함께 갱신합니다.
- 공유 버전은 `pnpm-workspace.yaml`의 catalog에 선언하고 `catalog:`로 참조합니다. 내부 패키지는 `workspace:*`로 연결하고 진입점은 `exports`로 정의합니다. 대상 패키지의 `package.json`을 수정한 뒤 `pnpm install`로 `pnpm-lock.yaml`을 갱신합니다.

### 스킬

- 공용·외부 스킬은 `npx skills`로 관리하고 `npx skills add <출처> -a universal -a claude-code`로 추가합니다.
- 로컬 스킬은 `.agents/skills/<이름>/`에 작성하고 `.claude/skills/<이름>`에 `../../.agents/skills/<이름>`을 가리키는 상대 심볼릭 링크를 둡니다.
- 두 스킬 디렉터리는 `oxlint`·`oxfmt`·`cspell`에서, `skills-lock.json`은 `oxfmt`·`cspell`에서 제외됩니다. 변경·삭제 후 링크·형식·철자를 직접 확인합니다.
- 외부 스킬 갱신 시 `skills-lock.json`의 출처·고정 커밋과 지정한 설치 대상을 실제 파일·링크 변경과 대조합니다.

## 완료 조건

1. `pnpm fix`로 정리하되 사용자 변경이 섞이면 개별 도구로 이번 작업의 파일만 정리합니다.
2. 생성물을 재생성해 원본과 함께 반영하고 관련 문서와 대조합니다.
3. Git 훅과 별도로 `pnpm check`를 실행하고 이번 변경으로 발생한 실패를 해결합니다. 앞선 검사가 실패하면 이후 검사는 실행되지 않습니다.
4. 변경 내용·검증 결과·남은 제약을 보고하고 기존 실패와 미실행 검사의 원인을 구분합니다.
