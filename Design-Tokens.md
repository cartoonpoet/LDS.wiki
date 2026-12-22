# Design Tokens

토큰 데이터는 `packages/tokens/src`에 있고, 시각적으로 확인하려면 Storybook의 **Tokens** 그룹(`Tokens/Colors`, `Tokens/Typography`, `Tokens/Layout`)을 보는 게 가장 빠릅니다. 이 페이지는 데이터가 어디 있는지, 어떤 계층으로 나뉘는지를 설명합니다.

## 이름 규칙: Figma 이름 그대로

0.2.0부터 토큰 이름과 값은 Figma `Law-ai_Design-System`에 맞춥니다. Figma 변수 이름을 camelCase로 옮겨 씁니다 (예: Figma `color/theme/body-text` → `bodyText`, `color/filled/primary-default` → `semanticColorRoles.filled.primaryDefault`, `space/16` → `space[16]`). 새 토큰이 필요하면 Figma에 있는 이름부터 확인하세요. 예전 이름(`spacing.x1`, `radius.sm` 등)은 남기지 않았습니다 — 바꾸는 표는 `packages/ui-v3/README.md` "0.2.0 바뀐 점".

## 2단 구조: Foundation → Semantic

- **Foundation**(`src/foundation/`) — 원시 스케일. 팔레트(hex/rgba), 폰트 사이즈/굵기/자간/행간, space, radius, shadow, size(버튼 높이), duration·easing(애니메이션), breakpoint.
- **Semantic**(`src/semantic/`) — foundation을 조합해 의미를 부여한 토큰. `color-roles.ts`(surface/text/border/tint/filled/action/status 등), `text-styles.ts`(heading/body/button 등 용도별 조합).

## Colors

- **Primitive**: `grayPalette`, `bluePalette`, `greenPalette`, `redPalette`, `yellowPalette`, `cyanPalette`, `darkPalette`, `opacityPalette`, `alphaPalette` + 특수 용도 팔레트(`scourtPalette`, `bootstrapPalette`, `socialPalette`)
- **Semantic**: `semanticColorRoles.{surface,text,border,tint,icon,filled,action,status,button,field,table,badge,chip,alert}` — `filled`는 Figma `color/filled/*`(채움 색 기본·눌림·비활성)이고, 비활성 색은 테마 색을 따라가도록 `color-mix`로 만듭니다. 범용 롤(surface/text/border/action/status)은 Storybook `Tokens/Colors`에서 확인 가능. `button`/`field`/`table`/`badge`/`chip`/`alert`처럼 컴포넌트 전용 토큰은 각 컴포넌트 스토리에서 실제 적용된 모습으로 확인하세요.
- **기본값**: `defaultColorTokens` (`LdsColorTokens` 타입) — 라이트 테마 기본 accent/neutral/text 색상.
- **브랜드 프리셋**: `Guide/Theming`의 `brandPresets` (Law.ai 기본 / Green / Purple / Orange / Scourt Blue). `createLdsThemeVars()`로 런타임에 CSS 변수를 오버라이드해 브랜드별 컬러를 적용합니다.

## Typography

- **Foundation**: `fontFamilyTokens`(Pretendard 기본 / Malgun Gothic — 뷰어·메일 전용), `fontSizeScale`, `fontWeightScale`, `lineHeightScale`, `letterSpacingScale`
- **Semantic**: `textStyles` — 15개 카테고리(`display`, `heading`, `appTitle`, `appLabel`, `appBody`, `bodyParagraph`, `input`, `placeholder`, `label`, `button`, `menu`, `table`, `viewer`, `compare`, `mail`). `compare`는 문서 비교 표(ComparisonTable) 본문용입니다. Storybook `Tokens/Typography`에서 전부 실제 텍스트 렌더링으로 확인 가능합니다.

## Layout · 크기 · 애니메이션

| 토큰 | 값 |
|---|---|
| `themeVars.space[N]` | `0` `2` `4` `6` `8` `12` `16` `20` `24` `32` `40` `48` (px) |
| `themeVars.radius[N]` | `0` `2` `4` `5` `6` `8` `12` `16` (px) |
| `themeVars.size.button.{small,medium,large}` | 버튼 높이 |
| `themeVars.duration.{fast,base,slow,slower}` | 100 / 150 / 200 / 300ms |
| `themeVars.easing.{standard,linear,decelerate,emphasized,spring}` | ease / linear / ease-out / ease-in-out / 튀는 곡선 |
| `breakpointTokens` | xs 0 · sm 768 · md 992 · lg 1200 · xl 1600 — `sprinkles`의 `desktop`은 1200(Figma `lg`) |

## 테마 오버라이드 런타임

```tsx
import { lightThemeClass, createLdsThemeVars } from "@lds/tokens";

const brandTheme = createLdsThemeVars({
  color: {
    accentPrimary: "#16a34a",
    accentPrimaryHover: "#15803d",
    accentPrimaryActive: "#166534",
  },
});

<div className={lightThemeClass} style={brandTheme}>
  <Button>브랜드 컬러 적용됨</Button>
</div>
```

`themeVars`(vanilla-extract `createThemeContract`)가 CSS 커스텀 프로퍼티의 원천이고, `light-theme.css.ts`가 라이트 테마의 실제 값을 매핑합니다. `createLdsThemeVars`는 이 CSS 변수를 인라인 스타일로 오버라이드하는 런타임 헬퍼입니다.

## 컴포넌트에서 토큰 참조하는 관례

| 용도 | 토큰 |
|---|---|
| 배경 (흰색) | `semanticColorRoles.surface.canvas` |
| 페이지 배경 (회색) | `semanticColorRoles.surface.page` (Figma `color/theme/body`) |
| 텍스트 기본 | `semanticColorRoles.text.primary` |
| 텍스트 제목 | `semanticColorRoles.text.heading` |
| 텍스트 본문·라벨 (검정) | `semanticColorRoles.text.bodyText` / `themeVars.color.bodyText` |
| 텍스트 보조 | `semanticColorRoles.text.secondary`(#495057), `text.tertiary` |
| 테두리 | `semanticColorRoles.border.default`, 입력칸은 `border.input` |
| 액센트 파란색 | `semanticColorRoles.action.primary.default` |
| 채움 버튼 색 | `semanticColorRoles.filled.primaryDefault` / `primaryActive` / `primaryDisabled` |
| 반투명 배경 | `opacityPalette.light`(회색), `opacityPalette.primary`(파란) |
| 간격 | `themeVars.space[4]` ~ `themeVars.space[48]` |
| 라운드 | `themeVars.radius[4]` / `[6]` / `[8]` 등 |
| 그림자 | `themeVars.shadow.raised`, `themeVars.shadow.focus` |

**컴포넌트 개발 시 색상을 리터럴 hex로 하드코딩하지 말고 위 토큰을 참조하세요.** 이 규칙은 컴포넌트뿐 아니라 Storybook 문서 페이지처럼 컴포넌트 chrome을 그리는 코드에도 동일하게 적용됩니다. (단, 토큰 문서 페이지가 "이 토큰의 실제 값은 `#2151ec`입니다"처럼 값 자체를 설명하는 텍스트/라벨은 예외 — 그건 하드코딩이 아니라 문서화 대상 데이터입니다.)
