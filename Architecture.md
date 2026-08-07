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
  foundation/          — 원시 스케일 (팔레트, 폰트 사이즈/굵기/자간/행간, spacing, radius, shadow)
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
  foundations/                 — field 등 여러 컴포넌트가 공유하는 저수준 유닛
  lib/                         — Portal, useFocusTrap, cx + 오버레이 공통 훅(useControllableState,
                                 useDismissibleLayer, useScrollLock, usePresence — 내부 전용, 배럴 미export)
  test/                        — 테스트 유틸(`renderWithUser`, jest-dom 셋업)
  index.ts                     — 패키지 공개 export barrel (컴포넌트 + 타입)
```

## Storybook 사이드바 구조

`apps/storybook/.storybook/preview.tsx`의 `storySort`로 최상위 그룹 순서를 `Guide → Tokens → Components`로 고정합니다.

- **Guide** — `Theming` (브랜드 컬러 커스터마이징 가이드, 프리셋 5종)
- **Tokens** — `Colors`(Semantic/Primitive/Presets), `Typography`(Foundation Scale + 13개 semantic text style 카테고리)
- **Components** — 54개 컴포넌트 각각의 스토리 (+ Template Code)

## 빌드/배포

`apps/storybook/vercel.json`의 `buildCommand`가 하나의 파이프라인으로 여러 단계를 순서대로 실행합니다:

```
pnpm --filter @lawkit/ui test        # 1. ui-v3 테스트 — 실패 시 배포 중단
&& pnpm --filter @lawkit/ui build     # 2. ui-v3 빌드
&& node scripts/publish-if-new.mjs    # 3. package.json 버전이 npm에 없으면 자동 publish
&& cd apps/storybook && pnpm run build # 4. Storybook 정적 빌드
```

- `scripts/publish-if-new.mjs`는 `NPM_TOKEN` 환경변수가 있을 때만 동작합니다(로컬에서는 스킵). `packages/ui-v3/package.json`의 `version`이 이미 npm에 배포된 버전이면 스킵하고, 아니면 그대로 publish합니다 — 즉 **버전을 올리고 커밋해서 Vercel 빌드가 돌면 그게 곧 npm publish 트리거**입니다.
- `@lawkit/ui` 버전업은 `chore: release vX.X.X [skip ci]` 형태의 커밋으로 이루어집니다.
