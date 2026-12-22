# Architecture

## 모노레포 구성

pnpm workspaces + Turborepo. `pnpm-workspace.yaml` 기준 `apps/*`, `packages/*` 전체가 워크스페이스 패키지입니다.

| 패키지 | npm 이름 | 역할 |
|---|---|---|
| `packages/ui-v3` | `@lawkit/ui` (모노레포 내부 별칭 `@lds/ui-v3`) | 퍼블리시 대상 React 18.2 컴포넌트 라이브러리 |
| `packages/tokens` | `@lds/tokens` | 테마 컨트랙트(vanilla-extract) + foundation/semantic 토큰 |
| `packages/eslint-config` | — | 공유 ESLint 설정 |
| `packages/typescript-config` | — | 공유 tsconfig (base / react-library 등) |
| `apps/storybook` | `@lds/storybook` | Storybook 문서 앱, Vercel 자동 배포 |
| `apps/docs` | — | seed-design 스타일 제품 문서 사이트 → lds-docs.vercel.app (⌘K 검색, 다크모드, `/llms.txt`, Props 자동 생성) |

## `packages/tokens` 레이어 구조

```
src/
  foundation/          — 원시 스케일 (팔레트, 폰트 사이즈/굵기/자간/행간, space, radius, shadow, size, duration, easing, breakpoint)
  semantic/            — foundation을 조합한 의미 기반 토큰 (color-roles, text-styles)
  contracts/           — vanilla-extract createThemeContract (themeVars)
  themes/              — 라이트 테마 등 실제 값 매핑 (light-theme.css.ts)
  runtime/              — 런타임에 CSS 변수를 오버라이드하는 createLdsThemeVars
  theme.runtime.ts     — createLdsThemeVars, LdsThemeInput export
  index.ts             — 패키지 공개 export barrel
```

자세한 토큰 목록은 [[Design Tokens]] 참고.

## `packages/ui-v3` 구조

```
src/
  components/{ComponentName}/
    {ComponentName}.css.ts     — vanilla-extract 스타일 (recipe/style)
    index.tsx                  — 컴포넌트 코드
    {ComponentName}.stories.tsx — Storybook 스토리
    {ComponentName}.test.tsx   — Vitest 단위 테스트
  tokens/                      — Storybook 전용 "Tokens" 문서 페이지 + 그 렌더링 헬퍼
    docHelpers.tsx              — 스와치/텍스트 스펙시먼 렌더링 헬퍼 (테스트 있음)
    Colors.stories.tsx          — Tokens/Colors 문서
    Typography.stories.tsx      — Tokens/Typography 문서
    Layout.stories.tsx          — Tokens/Layout 문서 (space · radius 등)
  foundations/                 — field 등 여러 컴포넌트가 공유하는 저수준 유닛
  lib/                         — Portal, useFocusTrap, cx + 오버레이 공통 훅(useControllableState,
                                 useDismissibleLayer, useScrollLock, usePresence — 내부 전용, 배럴 미export)
  test/                        — 테스트 유틸(`renderWithUser`, jest-dom 셋업)
  index.ts                     — 패키지 공개 export barrel (컴포넌트 + 타입)
```

## Storybook 사이드바 구조

`apps/storybook/.storybook/preview.tsx`의 `storySort`로 최상위 그룹 순서를 `Guide → Tokens → Components`로 고정합니다.

- **Guide** — `Theming` (브랜드 컬러 커스터마이징 가이드, 프리셋 5종)
- **Tokens** — `Colors`(Semantic/Primitive/Presets), `Typography`(Foundation Scale + 15개 semantic text style 카테고리), `Layout`
- **Components** — 77개 컴포넌트 각각의 스토리 (+ Template Code)

## 빌드/배포

`apps/storybook/vercel.json`의 `buildCommand`가 하나의 파이프라인으로 여러 단계를 순서대로 실행합니다:

```
pnpm --filter @lawkit/ui test        # 1. ui-v3 테스트 — 실패 시 배포 중단
&& pnpm --filter @lawkit/ui build     # 2. ui-v3 빌드
&& node scripts/publish-if-new.mjs    # 3. package.json 버전이 npm에 없으면 자동 publish
&& cd apps/storybook && pnpm run build # 4. Storybook 정적 빌드
```

- `scripts/publish-if-new.mjs`는 `NPM_TOKEN` 환경변수가 있을 때만 동작합니다(로컬에서는 스킵). `packages/ui-v3/package.json`의 `version`이 이미 npm에 배포된 버전이면 스킵합니다. 버전은 아래 main 배포가 올리므로, 브랜치 미리보기 빌드에서는 보통 스킵됩니다.
- 푸시한 커밋마다 Vercel이 `Preview – lds-storybook` · `Preview – lds-docs` 미리보기를 만듭니다 (Vercel 로그인 필요).

## npm 배포 (main)

main에 푸시되면 `.github/workflows/main-publish.yml`이 돌아갑니다.

1. `pnpm --filter @lawkit/ui test` — 실패하면 중단
2. head 커밋 메시지로 버전 올림 종류를 정함 — `[major]` → major, `[minor]` → minor, 없으면 patch
3. `packages/ui-v3/package.json` 버전을 올려 `chore: release vX.X.X [skip ci]` 커밋 + `vX.X.X` 태그를 main에 푸시
4. 빌드 후 npm publish, 텔레그램·Slack으로 결과 알림

주의할 점:

- **`package.json` 버전을 손으로 올리지 마세요.** 워크플로가 한 번 더 올립니다 (0.2.0으로 바꿔 두면 0.2.1로 나감).
- 깨지는 변경은 커밋 메시지에 `[minor]`(0.x 동안) 또는 `[major]`를 넣습니다.
- PR로 머지하면 head 커밋은 "Merge pull request …"라서, **PR 제목**(머지 커밋 본문에 들어감)이나 squash 메시지에 `[minor]`가 있어야 합니다.
- 한 번 푸시에 한 번만 올라갑니다. 버전을 나눠 내려면 PR도 나눠 머지합니다. `concurrency: main-publish`로 배포가 하나씩 차례로 돌고, 버전은 `origin/main`(앞 배포가 올린 버전) 기준으로 올리며, 빌드는 그 푸시의 커밋으로 합니다 — 연달아 머지해도 버전이 섞이지 않습니다.
- 다만 GitHub concurrency는 기다리는 작업을 하나만 둡니다. 세 개 이상을 연달아 머지하면 가운데 것은 취소되고 마지막 작업이 한 번에 냅니다.
- 이 동작은 PR #33(2026-12) 머지 후 기준입니다. 그 전에는 #31·#32가 동시에 돌아 두 변경이 0.2.0 하나로 나갔습니다.
- `publish.yml`은 수동 실행 전용입니다.
