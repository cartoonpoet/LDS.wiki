# Conventions

## 코드 스타일

- **화살표 함수만 사용** — `function` 키워드로 컴포넌트/헬퍼를 선언하지 않습니다. (단, Storybook 문서 전용 파일의 내부 렌더링 헬퍼처럼 함수 선언이 이미 관례로 굳어진 영역은 예외로 취급되기도 하니, 손대는 파일의 기존 스타일을 먼저 확인하세요.)
- **옵셔널(`?`) 자제** — `org: string` (not `org?: string`). 정말 선택적인 값에만 사용합니다.
- **컴포넌트 폴더 구조** — `components/{ComponentName}/{ComponentName}.tsx` 형태가 아니라 `components/{ComponentName}/index.tsx` + `{ComponentName}.css.ts` + `{ComponentName}.stories.tsx` + `{ComponentName}.test.tsx`. (`moduleResolution: "bundler"` 환경에서 `index.tsx` 네이밍이 필요했던 히스토리가 있습니다.)
- **배럴 export** — 새 컴포넌트를 만들면 `packages/ui-v3/src/index.ts`에 컴포넌트 + 타입을 export 추가.

## 스타일링 (vanilla-extract)

```ts
import { style } from "@vanilla-extract/css";
import { recipe } from "@vanilla-extract/recipes";
import { semanticColorRoles, themeVars, grayPalette, opacityPalette } from "@lds/tokens";

// recipe = variants가 있을 때
export const root = recipe({
  base: { /* 공통 스타일 */ },
  variants: { size: { small: {}, medium: {} } },
  defaultVariants: { size: "medium" },
});

// style = 정적 스타일
export const body = style({ padding: themeVars.space[16] });
```

색상/간격/폰트는 리터럴 hex/px가 아니라 [[Design Tokens]] 페이지의 토큰을 참조하세요.

## 컴포넌트 패턴

```tsx
import type { ReactNode, HTMLAttributes } from "react";
import { cx } from "../../lib/cx";
import * as s from "./{ComponentName}.css";

export interface {ComponentName}Props extends HTMLAttributes<HTMLDivElement> { ... }

export function {ComponentName}({ className, ...rest }: {ComponentName}Props) {
  return <div className={cx(s.root({ variant }), className)} {...rest} />;
}
```

## 테스트 패턴

```tsx
import { describe, it, expect, vi } from "vitest";
import { renderWithUser, screen } from "../../test/utils";
import { ComponentName } from ".";

describe("ComponentName", () => {
  it("renders correctly", () => {
    renderWithUser(<ComponentName />);
    expect(screen.getByRole("...")).toBeInTheDocument();
  });

  it("calls callback on interaction", async () => {
    const onChange = vi.fn();
    const { user } = renderWithUser(<ComponentName onChange={onChange} />);
    await user.click(screen.getByText("..."));
    expect(onChange).toHaveBeenCalledWith("...");
  });
});
```

자세한 테스트 스택 설명은 [[Testing]] 참고.

## Storybook 스토리 패턴

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { lightThemeClass } from "@lds/tokens";

const meta: Meta<typeof Component> = {
  title: "Components/{ComponentName}",
  component: Component,
  decorators: [(Story) => (
    <div className={lightThemeClass} style={{ padding: 24, backgroundColor: "#f2f4f6" }}>
      <Story />
    </div>
  )],
  tags: ["autodocs"],
};
export default meta;

export const TemplateCode: Story = {
  name: "Template Code",
  render: () => (/* 대표 사용 예시 */),
  parameters: { docs: { source: { code: `...복붙 가능한 코드...` } } },
};
```

- **꼭 넣어야 하는 props는 meta `args`에 기본값을 두세요.** `render` 없이 `parameters`만 있는 `TemplateCode`와 autodocs 문서 페이지는 `args`로 컴포넌트를 그리므로, 기본값이 없으면 `rows.map`처럼 undefined에서 오류가 나 페이지가 죽습니다 (0.3.0 ComparisonTable에서 실제로 났던 문제).
- 모든 컴포넌트 스토리는 첫 스토리로 `TemplateCode`("Template Code"로 표시)를 두어, JSDoc에 묻힌 사용 예시를 Storybook 사이드바에서 바로 복사할 수 있게 합니다.
- Storybook 사이드바 최상위 그룹 순서는 `Guide → Tokens → Components`로 고정되어 있습니다 (`apps/storybook/.storybook/preview.tsx`의 `storySort`).

## 커밋 컨벤션

```
feat: {컴포넌트명} 컴포넌트 개발
fix: {내용} 수정
refactor: {내용} 리팩터
docs: {내용} 문서 추가
test: {대상} 테스트 추가
ci: {내용} CI 설정
chore: release vX.X.X [skip ci]
```

깨지는 변경은 제목 끝에 `[minor]` 또는 `[major]`를 붙입니다 — main 배포가 이 표시로 버전을 올립니다 ([[Architecture]]의 "npm 배포 (main)" 참고).

## 문서/작업 이력 아카이브

`docs/superpowers/specs/`에 기능별 설계 문서(`YYYY-MM-DD-<주제>-design.md`), `docs/superpowers/plans/`에 구현 계획(`YYYY-MM-DD-<주제>.md`)이 쌓입니다. 과거에 비슷한 작업을 어떻게 설계·계획했는지 참고할 때 먼저 확인하세요.
