# Testing

현재 규모: **86개 테스트 파일 / 약 650개 테스트** (2026-12, 0.2.0 기준). 전체 실행은 오래 걸리니(WSL에서 15~20분), 작업 중에는 `npx vitest run --maxWorkers=3 <경로>`로 손댄 컴포넌트만 돌리세요.

## 스택

- **Vitest** + `@testing-library/react` + `@testing-library/user-event` + `jsdom`
- 공통 헬퍼: `packages/ui-v3/src/test/utils.tsx`
  - `renderWithUser(ui, options)` — `render()` + `userEvent.setup()`를 함께 반환
  - `render`, `screen`, `within`, `waitFor`를 `@testing-library/react`에서 재노출
- `packages/ui-v3/src/test/setup.ts`에서 `@testing-library/jest-dom/vitest`를 전역 등록 (`toHaveStyle` 등 매처가 import 없이 바로 사용 가능)

## 실행

```bash
# 전체 (turbo)
pnpm test

# ui-v3 패키지만
cd packages/ui-v3
pnpm test

# 특정 파일만
npx vitest run src/components/Button/Button.test.tsx

# watch 모드
npx vitest
```

## 무엇을 테스트하는가

- **컴포넌트**: 렌더링 결과, 사용자 상호작용에 따른 콜백 호출, 접근성 롤/라벨 — 실제 DOM을 렌더링해서 검증 (mock 최소화).
- **문서 전용 렌더링 헬퍼**(`packages/ui-v3/src/tokens/docHelpers.tsx` 등): 데이터를 받아 그리는 순수 프레젠테이셔널 컴포넌트도 동일한 스택으로 테스트합니다.
- **`.stories.tsx` 파일 자체**: 별도 테스트 파일을 만들지 않는 것이 관례입니다 — 스토리는 데이터를 조립해 헬퍼/컴포넌트에 꽂아 넣기만 하는 조립 코드이고, 그 안의 실제 로직은 헬퍼 쪽 테스트가 이미 커버합니다. 검증은 타입 체크 + Storybook 육안 확인으로 대신합니다.

## 전수 타입체크 (2026-08 해결됨)

빌드용 `tsconfig.json`은 여전히 스토리/테스트를 exclude하지만(배포 산출물 보호),
**`tsconfig.check.json`**(exclude 해제)이 추가되어 `pnpm --filter @lawkit/ui check`가
스토리/테스트 포함 전수 타입체크를 수행합니다. 이 과정에서 숨어 있던 오류 24건이 수정됐습니다.
아래는 과거 기록입니다.

## (과거 기록) tsconfig가 스토리/테스트를 타입 체크에서 제외함

`packages/ui-v3/tsconfig.json`:

```json
{
  "include": ["src"],
  "exclude": ["src/**/*.stories.tsx", "src/**/*.test.tsx"]
}
```

즉 `npx tsc --noEmit -p packages/ui-v3/tsconfig.json`은 `.stories.tsx`/`.test.tsx` 파일의 타입 오류를 **잡지 못합니다**. 실제로 이 제외 설정 때문에 `AutoComplete.stories.tsx`, `Theming.stories.tsx`에 있던 기존 타입 오류(예: `themeInput.color?.accentPrimary`처럼 유니언 타입에서 존재하지 않는 프로퍼티에 접근하는 코드)가 오랫동안 드러나지 않고 있었습니다.

스토리 파일의 타입을 실제로 확인하고 싶다면, 임시 tsconfig로 우회하세요 (커밋하지 말 것):

```bash
cd packages/ui-v3
cat > tsconfig.storycheck.json <<'EOF'
{ "extends": "./tsconfig.json", "exclude": [] }
EOF
npx tsc --noEmit -p tsconfig.storycheck.json
rm tsconfig.storycheck.json
```

이 제외 설정 자체를 없애거나, 스토리/테스트 전용 타입 체크를 CI에 별도로 추가하는 것도 고려해볼 만합니다 (아직 반영되지 않음).

## CI 게이트

`apps/storybook/vercel.json`의 `buildCommand`가 `pnpm --filter @lawkit/ui test`를 가장 먼저 실행합니다 — 테스트가 실패하면 Storybook 배포와 npm publish 모두 중단됩니다. 자세한 배포 파이프라인은 [[Architecture]] 참고.
