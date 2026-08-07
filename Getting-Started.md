# Getting Started

## 요구 사항

- Node.js
- pnpm `10.32.1` (루트 `package.json`의 `packageManager` 필드에 고정)

## 설치

```bash
git clone https://github.com/cartoonpoet/LDS.git
cd LDS
pnpm install
```

## 자주 쓰는 명령어

루트에서 Turborepo로 모든 패키지에 동시 실행됩니다.

```bash
pnpm dev          # turbo run dev (persistent)
pnpm build        # turbo run build
pnpm lint         # turbo run lint
pnpm check        # turbo run check (타입 체크)
pnpm test         # turbo run test
pnpm storybook    # apps/storybook 전용 실행 (turbo --filter=@lds/storybook)
```

### Storybook만 실행

```bash
cd apps/storybook
pnpm storybook
```

기본 포트는 `6006`입니다 (`http://localhost:6006`).

### 특정 패키지만 대상으로 실행

```bash
# ui-v3 패키지 테스트만
cd packages/ui-v3
pnpm test

# 특정 컴포넌트 테스트만
npx vitest run src/components/Button/Button.test.tsx

# ui-v3 타입 체크
npx tsc --noEmit -p packages/ui-v3/tsconfig.json
```

> **주의**: `packages/ui-v3/tsconfig.json`은 `src/**/*.stories.tsx`와 `src/**/*.test.tsx`를 타입 체크 대상에서 제외합니다. 스토리/테스트 파일의 타입 오류는 이 명령으로 잡히지 않습니다 — 실제로 확인하려면 임시로 `exclude: []`인 별도 tsconfig를 만들어 확인하세요.

## 워크스페이스 구조

```
apps/
  docs/         — 제품 문서 사이트 (lds-docs.vercel.app, `pnpm --filter @lds/docs dev`)
  storybook/    — 컴포넌트 문서 + 시각 리뷰 (Vercel 자동 배포)
packages/
  ui-v3/        — 퍼블리시 대상 React 컴포넌트 라이브러리 (npm: @lawkit/ui)
  tokens/       — 테마 컨트랙트 + 시맨틱 토큰 (@lds/tokens)
  eslint-config/    — 공유 lint 설정
  typescript-config/ — 공유 tsconfig
designs/        — Figma/Zeplin 드롭존
docs/superpowers/ — 브랜치별 설계 문서(specs)·구현 계획(plans) 아카이브
scripts/        — 자동 생성 도구 (CLAUDE.md·Props 표) + npm publish 게이트
```

자세한 패키지 설명은 [[Architecture]] 참고.
