# 에이전트 작업 지침

명령은 루트 기준입니다.

- 변경 경로의 지침을 확인하고 사용자 변경을 보존하며 현재 브랜치에서 요청 범위만 수정합니다.
- 커밋·푸시·PR은 사용자 요청 시에만 진행합니다. `main` 직접 반영·Git 훅/서명 우회·비밀정보 및 로컬 환경 파일 커밋은 금지합니다.
- 버전 관리 밖(홈·설정 등)에 상시 운영·자동화 스크립트를 임의로 생성하지 않습니다(저장소 도구 편입 또는 사전 승인).

## 작성 규칙·패키지

- 파일·디렉터리명은 `kebab-case`(도구 지정명 제외)로 씁니다.
- 비기본 선택·우회·버전 고정 주석은 위에 빈 줄을 두고 목적·유지 이유·공식 링크 순으로 적습니다. 버전은 `mise.toml`·`package.json`·잠금 파일에서만 관리합니다.
- 패키지 검색 경로를 바꾸면 [pnpm-workspace.yaml](pnpm-workspace.yaml)과 [vitest.config.ts](vitest.config.ts)의 `projects`를 함께 수정합니다.
- 타입 검사는 `oxlint --type-check`에만 맡깁니다(별도 `typecheck`·`fix`·훅·전역 `typeCheck` 금지). 패키지별 `tsconfig.json` 범위를 확인합니다.
- 첫 테스트를 추가하면 루트 `vitest.config.ts`에서 `passWithNoTests`를 제거합니다.

### 도구·의존성 갱신 (mise)

- 일괄 갱신은 `mise run update` → `mise run setup` 순으로 실행합니다. `mise.toml` 직접 수정 시 `mise lock --platform macos-arm64` → `mise install --locked` → `mise run setup` 순으로 실행합니다(플랫폼 추가 시 `tasks.update`도 함께 갱신).
- 공유 버전은 `pnpm-workspace.yaml`의 `catalog:`로, 내부 패키지는 `workspace:*`와 `exports`로 연결하고 `package.json` 수정 후 `pnpm install`로 잠금 파일을 갱신합니다.

### 스킬

- 공용·외부 스킬은 `npx skills add <출처> -a universal -a claude-code`로 추가하고, 로컬 스킬은 `.agents/skills/<이름>/` 작성 후 `.claude/skills/<이름>`에 `../../.agents/skills/<이름>` 상대 심볼릭 링크를 둡니다.
- 스킬 디렉터리(`.agents/skills/**`·`.claude/skills/**`, 린트·포맷·철자 제외)와 `skills-lock.json`(포맷·철자 제외) 변경 후 링크·형식·철자와 출처·고정 커밋·설치 대상을 직접 확인합니다.

## 완료 조건

파일 변경 시 이번 작업 파일 `pnpm fix` → 생성물 재생성(잠금 파일 등 직접 편집 금지)·문서 대조 → 로컬 `pnpm check` → 변경·검증·기존 실패·미실행 제약 보고 순으로 진행합니다.
