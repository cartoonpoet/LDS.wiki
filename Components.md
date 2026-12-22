# Components

전부 `packages/ui-v3/src/components/`에 있고, `import { X } from "@lawkit/ui"` (모노레포 내부에서는 `@lds/ui-v3`)로 사용합니다. Storybook `Components` 그룹에서 각 컴포넌트의 실제 동작과 `Template Code`(복사용 코드 스니펫)를 확인할 수 있습니다.

## 카테고리별 목록 (2026-12, 0.2.0 기준, 77개)

### 입력 / 폼
Input, Textarea, InputDatePicker, InputDateRangePicker, DatePicker, NumberInput, Slider, Checkbox, Radio, RadioButtonGroup, Switch, TagSelect, AutoComplete, SearchSelect, Dropdown, FileUpload, FormLabel, FormTable (FormTableRow), CustomOptionButton (FormOptionButtonGroup), BottomInput

### 버튼 / 액션
Button, IconButton, ButtonGroup, ButtonTab, IconButtonGroup

### 네비게이션
Tabs, NavigationTab, Pagination, ChipsNavigation, TreeView, Breadcrumb, Gnb, Lnb, ProgressStep (ProgressStepper)

### 피드백 / 오버레이
Alert, Callout, Toast, SweetAlert, Modal, FloatingModal, FullScreenModal, Drawer, Popover, InfoPopover, CalendarPopover, Tooltip, ChartTooltip, Progress, Spinner, Skeleton, Collapse, EmptyState

### 데이터 표시
Card, DataTable, TableTree, ListGroup, ListDetail (ListDetailItem), ComparisonTable (ComparisonTableMark), Widget, Avatar, Mention, Badge, DdayBadge, LinkBadge, Chip, IconDot, Timeline, ApprovalLine

### 레이아웃 / 유틸리티
PageLayout, Container, Grid, Box, Stack (HStack/VStack), Spacer, Divider, Icon, QuickMenu

### 0.2.0에서 바뀐 컴포넌트

- **Figma 구조에 맞춤 (깨지는 변경)** — Button(`variant` 5종 + `danger`, `iconStart`·`iconEnd`), Badge(`variant` fill·soft·outline, `shape`, `size`), Chip(`variant`, `shape`). Pagination은 `type`·`size`·`totalCount`가 추가됐고 기존 코드는 그대로 동작합니다.
- **새로 추가 (Figma에만 있던 것)** — IconButton, FormLabel, FormTable, SearchSelect, CustomOptionButton·FormOptionButtonGroup, BottomInput, ListDetail, IconDot, ProgressStep·ProgressStepper, ComparisonTable
- 예전 props를 새 props로 바꾸는 표는 `packages/ui-v3/README.md` "0.2.0 바뀐 점"(컴포넌트)에 있습니다.

> 이 목록은 사람이 분류한 참고용입니다. 정확한 export 이름과 props는 항상 `packages/ui-v3/src/index.ts`와 [제품 문서 사이트](https://lds-docs.vercel.app/components)(Props 표는 소스 타입에서 자동 생성) 기준으로 확인하세요.

## 새 컴포넌트를 만들 때 따르는 파일 구조

```
packages/ui-v3/src/components/{ComponentName}/
  {ComponentName}.css.ts     — vanilla-extract 스타일
  index.tsx                  — 컴포넌트 코드
  {ComponentName}.stories.tsx — Storybook 스토리
  {ComponentName}.test.tsx   — Vitest 단위 테스트
```

파일 외에 함께 손볼 곳:

- `packages/ui-v3/src/index.ts` — 컴포넌트 + 타입 export
- `apps/docs/src/data/component-list.ts` · `component-usage.ts` — 문서 사이트 목록·사용 예시
- `pnpm --filter @lawkit/ui docs` — `packages/ui-v3/CLAUDE.md` 다시 생성 (손으로 고치지 않음)
- `node scripts/generate-component-props.mjs` — 문서 사이트 Props 표 다시 생성

컴포넌트 스타일 패턴, 테스트 패턴, Storybook 스토리 패턴, 배럴 export 방법은 [[Conventions]] 페이지에 예시 코드와 함께 정리되어 있습니다.
