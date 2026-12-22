# LDS — Law Design System

Law Design System(LDS)은 법무 도메인 서비스(Law.ai 등)를 위한 버전 관리 가능한 UI 컴포넌트 라이브러리 모노레포입니다. 현재 트랙은 **v3**(React 18.2 대상)이며, `vanilla-extract` 기반 스타일링과 Storybook 문서화를 사용합니다.

## 빠른 링크

- [[Getting Started]] — 설치 및 개발 서버 실행
- [[Architecture]] — 모노레포 구조, 패키지 구성
- [[Design Tokens]] — 컬러/타이포그래피 토큰 체계
- [[Components]] — 전체 컴포넌트 목록
- [[Conventions]] — 코드 컨벤션
- [[Testing]] — 테스트 스택과 실행 방법

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 패키지 매니저 | pnpm (workspaces) + Turborepo |
| UI 패키지 | `packages/ui-v3` → npm `@lawkit/ui` |
| 토큰 패키지 | `packages/tokens` → `@lds/tokens` |
| 스타일링 | vanilla-extract |
| 문서화 | Storybook (`apps/storybook`) + 제품 문서 사이트 (`apps/docs`), 자동 배포: Vercel |
| 테스트 | Vitest + `@testing-library/react` |
| 컴포넌트 수 | 77개 (2026-12, 0.3.0 기준) |
| 디자인 기준 | Figma `Law-ai_Design-System` — 토큰 이름·값, 컴포넌트 구조를 이 파일에 맞춤 |
| 버전별 바뀐 점 | `packages/ui-v3/README.md`의 "0.3.0 바뀐 점" · "0.2.0 바뀐 점" |
| 제품 문서 사이트 | `apps/docs` → [lds-docs.vercel.app](https://lds-docs.vercel.app) (⌘K 검색, 다크모드, `/llms.txt`) |

## 저장소 정보

- GitHub: [cartoonpoet/LDS](https://github.com/cartoonpoet/LDS)
- Storybook (배포): `apps/storybook` → Vercel 자동 배포
- Zeplin 스타일가이드: `https://app.zeplin.io/styleguide/639bef141f03481409421455`

## AI 어시스턴트로 작업할 때

이 저장소 루트의 `CLAUDE.md`는 `HANDOFF.md` 파일이 있으면 먼저 읽으라고 안내합니다. `HANDOFF.md`는 컴퓨터를 옮겨가며 작업을 이어갈 때 최근 작업 현황을 요약해두는 핸드오프 문서로, 작업이 일단락되면 삭제해도 되는 임시 문서입니다. 이 위키는 그와 달리 **장기적으로 유지되는 프로젝트 참조 문서**입니다.
