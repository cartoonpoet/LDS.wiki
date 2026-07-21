# Design Tokens

토큰 데이터는 `packages/tokens/src`에 있고, 시각적으로 확인하려면 Storybook의 **Tokens** 그룹(`Tokens/Colors`, `Tokens/Typography`)을 보는 게 가장 빠릅니다. 이 페이지는 데이터가 어디 있는지, 어떤 계층으로 나뉘는지를 설명합니다.

## 2단 구조: Foundation → Semantic

- **Foundation**(`src/foundation/`) — 원시 스케일. 팔레트(hex/rgba), 폰트 사이즈/굵기/자간/행간, spacing, radius, shadow.
- **Semantic**(`src/semantic/`) — foundation을 조합해 의미를 부여한 토큰. `color-roles.ts`(surface/text/border/action/status 등), `text-styles.ts`(heading/body/button 등 용도별 조합).

## Colors

- **Primitive**: `grayPalette`, `bluePalette`, `greenPalette`, `redPalette`, `yellowPalette`, `cyanPalette`, `darkPalette`, `opacityPalette` + 특수 용도 팔레트(`scourtPalette`, `bootstrapPalette`, `socialPalette`)
- **Semantic**: `semanticColorRoles.{surface,text,border,action,status,button,field,table,badge,chip,alert}` — 범용 롤(surface/text/border/action/status)은 Storybook `Tokens/Colors`에서 확인 가능. `button`/`field`/`table`/`badge`/`chip`/`alert`처럼 컴포넌트 전용 토큰은 각 컴포넌트 스토리에서 실제 적용된 모습으로 확인하세요.
- **기본값**: `defaultColorTokens` (`LdsColorTokens` 타입) — 라이트 테마 기본 accent/neutral/text 색상.
- **브랜드 프리셋**: `Guide/Theming`의 `brandPresets` (Law.ai 기본 / Green / Purple / Orange / Scourt Blue). `createLdsThemeVars()`로 런타임에 CSS 변수를 오버라이드해 브랜드별 컬러를 적용합니다.

## Typography

- **Foundation**: `fontFamilyTokens`(Pretendard 기본 / Malgun Gothic — 뷰어·메일 전용), `fontSizeScale`, `fontWeightScale`, `lineHeightScale`, `letterSpacingScale`
- **Semantic**: `textStyles` — 13개 카테고리(`display`, `heading`, `appTitle`, `appLabel`, `appBody`, `bodyParagraph`, `input`, `placeholder`, `label`, `button`, `menu`, `table`, `viewer`, `mail`), 총 80개 가까운 구체적 스타일 조합. Storybook `Tokens/Typography`에서 전부 실제 텍스트 렌더링으로 확인 가능합니다.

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
| 텍스트 기본 | `semanticColorRoles.text.primary` |
| 텍스트 제목 | `semanticColorRoles.text.heading` |
| 텍스트 보조 | `grayPalette[800]`, `grayPalette[500]` |
| 테두리 | `semanticColorRoles.border.subtle` 또는 `grayPalette[200]` |
| 액센트 파란색 | `semanticColorRoles.action.primary.default` |
| 반투명 배경 | `opacityPalette.light`(회색), `opacityPalette.primary`(파란) |
| 간격 | `themeVars.spacing.x1~x6` (4~24px) |
| 라운드 | `themeVars.radius.sm/md/lg` (4/6/8px) |
| 그림자 | `themeVars.shadow.raised`, `themeVars.shadow.focus` |

**컴포넌트 개발 시 색상을 리터럴 hex로 하드코딩하지 말고 위 토큰을 참조하세요.** 이 규칙은 컴포넌트뿐 아니라 Storybook 문서 페이지처럼 컴포넌트 chrome을 그리는 코드에도 동일하게 적용됩니다. (단, 토큰 문서 페이지가 "이 토큰의 실제 값은 `#2151ec`입니다"처럼 값 자체를 설명하는 텍스트/라벨은 예외 — 그건 하드코딩이 아니라 문서화 대상 데이터입니다.)
