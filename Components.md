# Components

전부 `packages/ui-v3/src/components/`에 있고, `import { X } from "@lawkit/ui"` (모노레포 내부에서는 `@lds/ui-v3`)로 사용합니다. Storybook `Components` 그룹에서 각 컴포넌트의 실제 동작과 `Template Code`(복사용 코드 스니펫)를 확인할 수 있습니다.

## 카테고리별 목록 (2026-08 기준, 54개)

### 입력 / 폼
Input, Textarea, InputDatePicker, InputDateRangePicker, DatePicker, NumberInput, Slider, Checkbox, Radio, RadioButtonGroup, Switch, TagSelect, AutoComplete, Dropdown, FileUpload

### 버튼 / 액션
Button, ButtonGroup, ButtonTab, IconButtonGroup

### 네비게이션
Tabs, NavigationTab, Pagination, ChipsNavigation, TreeView, Breadcrumb

### 피드백 / 오버레이
Alert, Toast, SweetAlert, Modal, FloatingModal, FullScreenModal, Drawer, Popover, InfoPopover, CalendarPopover, Tooltip, ChartTooltip, Progress, Spinner, Skeleton, Collapse

### 데이터 표시
Card, DataTable, TableTree, ListGroup, Widget, Avatar, Mention, Badge, LinkBadge, Chip

### 레이아웃 / 유틸리티
Stack (HStack/VStack), Icon, QuickMenu

> 이 목록은 사람이 분류한 참고용입니다. 정확한 export 이름과 props는 항상 `packages/ui-v3/src/index.ts`와 [제품 문서 사이트](https://lds-docs.vercel.app/components)(Props 표는 소스 타입에서 자동 생성) 기준으로 확인하세요.

## 새 컴포넌트를 만들 때 따르는 파일 구조

```
packages/ui-v3/src/components/{ComponentName}/
  {ComponentName}.css.ts     — vanilla-extract 스타일
  index.tsx                  — 컴포넌트 코드
  {ComponentName}.stories.tsx — Storybook 스토리
  {ComponentName}.test.tsx   — Vitest 단위 테스트
```

컴포넌트 스타일 패턴, 테스트 패턴, Storybook 스토리 패턴, 배럴 export 방법은 [[Conventions]] 페이지에 예시 코드와 함께 정리되어 있습니다.
