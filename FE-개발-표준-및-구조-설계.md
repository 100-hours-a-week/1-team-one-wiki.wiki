## 0) 목적

- Next Pages Router의 파일 기반 라우팅과 레이어 구조 충돌을 제거한다.
- `apps/web/pages/**`는 **routing-only**로 사용하고, 실제 UI/로직은 `apps/web/src/**`에서 구성한다.
- Mediapipe를 사용하는 **스트레칭 수행(세션) 화면**은 패키지로 분리한다(`packages/stretch-session`).
- 인증이 필요한 요청만 BFF(`/api/bff/**`)를 경유하고, 공개 데이터는 Real Server로 direct 호출한다.
- `proxy.ts`는 페이지 요청 단계에서 **경량 가드**로 사용한다.
- PWA(Service Worker) 설정/정책을 표준화한다.
- 포맷/린팅/SEO/테스트/로깅(Sentry)을 팀 표준으로 고정한다.

---

## 1) 아키텍처 & 폴더 구조

### 1.1 Monorepo 목표 구조

```
repo/
  apps/
    web/
      pages/                          # Next 라우팅 전용 (routing-only)
        _app.tsx
        _document.tsx
        index.tsx
        app/
          index.tsx
          stats/
            index.tsx
          plan/
            index.tsx
          community/
            index.tsx
          stretch/
            session.tsx               # 패키지 page 연결

        api/
          bff/
            [...path].ts              # Auth-only BFF (catch-all proxy)

      proxy.ts                        # Next.js 16 proxy.ts (경량 가드)
      public/
        sw.js                         # Service Worker 엔트리
        manifest.webmanifest          # PWA manifest
        icons/...

      src/                            # 실제 UI/로직(레이어 구조)
        app/
          providers/                  # Query/Auth/Sentry 등 전역 Provider
          layout/
          router-adapter/             # Next 라우트 -> screen 연결/가공(필요 시)
          monitoring/                 # sentry wrapper / logger / tracing 정책
        pages/                        # Next pages 아님 (screen composition)
        widgets/
        features/
        entities/
        shared/
          api/
            httpClient.ts
            realServerClient.ts       # 공개 API direct
            bffClient.ts              # 인증 필요 API만 /api/bff 경유
          seo/
            SeoHead.tsx
          pwa/
            registerSW.ts
          config/
            env.ts
          utils/
        styles/

      jest.config.cjs                 # Jest(Next/jest) 설정
      jest.setup.ts                   # jest-dom setup
      test/__mocks__/fileMock.js      # 정적자산 mock

      package.json
      tsconfig.json
      next.config.js

  packages/
    ui/                               # design system
      src/...
      package.json
      tsconfig.json

    stretch-session/                  # Mediapipe 수행 페이지 전용 패키지
      src/
        app/
        pages/
        widgets/
        features/
        entities/
        shared/
      package.json
      tsconfig.json

  tooling/
    eslint-config/
      package.json
      base.cjs
      next.cjs
    prettier-config/
      index.cjs
    jest-config/
      package.json
      base.cjs
      next.cjs

  prettier.config.cjs
  .prettierignore
  package.json
  pnpm-workspace.yaml
  turbo.json (optional)

```

---

## 2) `pages/` vs `src/pages/` 충돌 해결 규칙

### 2.1 Next `apps/web/pages/**`는 routing-only

- 허용: 화면 컴포넌트 import → `export default`로 그대로 내보내기
- 금지: 로직/상태/API 호출/React Query 훅 호출/스타일 구현

예시(앱 내부 도메인 화면)

```tsx
// apps/web/pages/app/stats/index.tsx
import { StatsPage } from '@/pages/stats';
export default StatsPage;
```

예시(패키지 분리된 Mediapipe 수행 화면)

```tsx
// apps/web/pages/app/stretch/session.tsx
import { StretchSessionPage } from '@stretch-session/pages/stretch-session';
export default StretchSessionPage;

```

### 2.2 레이어 역할 정의(FSD 기준)

- `app/`: 전역 Provider, Layout, ErrorBoundary, Route adapter
- `pages/`: screen composition (widgets/features 조립)
- `widgets/`: 화면에서 반복되는 큰 블록
- `features/`: 유저 행동 단위
- `entities/`: 도메인 모델 + api/model/ui
- `shared/`: 유틸/공통 hooks/httpClient/config/types/constants (상위 레이어 의존 금지)

---

## 3) Direct 호출 vs BFF(Auth-only) 분기 표준

### 3.1 원칙

- **Public/공개 데이터 → Real Server Direct**
- **Private/인증 필요 데이터 → BFF(`/api/bff/**`) 경유**

### 3.2 클라이언트 표준 위치

- `src/shared/api/realServerClient.ts`: 공개 API direct 호출
- `src/shared/api/bffClient.ts`: 인증 필요 API만 `/api/bff` 경유
- `src/shared/api/httpClient.ts`: axios 인스턴스/공통 설정

---

## 4) BFF(Auth-only) 설계 원칙 (catch-all proxy)

### 4.1 역할(엄격 제한)

- 쿠키 기반 인증 처리(쿠키→헤더 변환, 401 처리, refresh 정책 연계)
- 최소 헤더 가공/공통 에러 매핑

- 데이터 집계/조합 금지(백엔드 API shape 유지)
- 도메인 로직 금지(인증 리다이렉트용 레이어로만 유지)

### 4.2 위치

- `apps/web/pages/api/bff/[...path].ts`

---

## 5) proxy.ts 표준

- 위치: `apps/web/proxy.ts`
- 목적: `/app/*` 같은 보호 구간 진입 시 **경량 가드**
    - 예: access/refresh 쿠키 존재 여부 정도의 “가벼운 검사”
- 원칙:
    - proxy.ts에서 무거운 백엔드 호출/데이터 fetch 지양
    - 실패 시 `/login` redirect 등 네비게이션 제어

---

## 6) PWA / Service Worker 표준

### 6.1 파일 위치

- `apps/web/public/sw.js` (SW 스코프 안정성을 위해 public 루트)
- `apps/web/src/shared/pwa/registerSW.ts` (등록/업데이트 UX)
- `apps/web/public/manifest.webmanifest`

### 6.2 캐시 정책

- 정적 자산: 필요 시 cache-first
- 공개 데이터(direct real server): 정책에 따라 SW 캐시 적용 가능
- **BFF 응답(`/api/bff/**`)은 SW 런타임 캐시 금지**
    - 이유: 사용자별/권한별 데이터 혼입 가능 → 로그아웃/계정 전환 시 데이터 노출 및 인증 상태 불일치 리스크가 있음

---

## 7) Barrel Export 정책 (번들/순환참조 최소화)

### 7.1 원칙

- 슬라이스 단위 public API만 (`@/pages/stats`, `@/features/...`)
- 루트 배럴 금지 (`@/pages` 한방 export 금지, `@stretch-session` 루트 all export 금지)
- `export *` 지양(특히 상위 index 누적 금지)
- 명시 export + type export

```tsx
export { StatsPage } from './ui/StatsPage';
export type { StatsVM } from './model/types';
```

---

## 8) 순환참조 예방

- `packages/stretch-session`은 `apps/web` 내부 레이어 import 금지(독립 모듈)
- `shared`는 상위 레이어 import 금지
- `entities`는 `features/widgets/pages/app` 역참조 금지

---

## 9) TanStack Query 표준 (colocate: function/hook/key)

### 9.1 목표

- `queryKey`, `queryFn`, `useQuery/useMutation`을 **도메인 슬라이스 내부에 colocate**
- 전역 `queryKeys.ts` 같은 대형 레지스트리 금지

### 9.2 위치 규칙

- 엔티티 데이터 → `entities/<name>/api/*`
- 행동(생성/수정) → `features/<action>/api/*`

패턴:

```
<slice>/
  api/
    queries.ts       # queryKey + queryFn + useQuery
    mutations.ts     # mutationFn + useMutation
  model/
  ui/
  index.ts           # 명시 export로 public API 제공

```

### 9.3 Direct vs BFF 일관성

- Public 데이터 queryFn → `realServerClient`
- Auth 필요 queryFn → `bffClient`
- 한 파일에서 두 경로를 섞지 않도록(필요 시 파일 분리)

---

## 10) Prettier 표준

### 10.1 옵션

diff 최소화를 기준으로 선택

| 옵션 | 타입 | 값 |
| --- | --- | --- |
| printWidth | number | 100 |
| semi | boolean | true |
| singleQuote | boolean | true |
| trailingComma | string | all |
| arrowParens | string | always |
| bracketSpacing | boolean | true |
| endOfLine | string | lf |
| plugins | Array | prettier-plugin-tailwindcss |

### 10.2 설정 파일

- `tooling/prettier-config/index.cjs`

```jsx
/** @type {import("prettier").Config} */
module.exports = {
  printWidth: 100,
  semi: true,
  singleQuote: true,
  trailingComma: 'all',
  arrowParens: 'always',
  bracketSpacing: true,
  endOfLine: 'lf',
  plugins: [require('prettier-plugin-tailwindcss')],
};

```

- 루트 `prettier.config.cjs`

```jsx
module.exports = require('./tooling/prettier-config');
```

- 루트 `.prettierignore`

```
.next
dist
build
coverage
node_modules
*.min.*
pnpm-lock.yaml

```

---

## 11) ESLint 표준

### 11.1 구성

- `tooling/eslint-config/base.cjs`: 공용(React/TS/import 정렬/unused 제거/no-cycle)
- `tooling/eslint-config/next.cjs`: Next(core-web-vitals) 확장
- 워크스페이스별 `.eslintrc.cjs`는 tooling 설정을 extends

### 11.2 핵심 강제 룰

- import 정렬: `simple-import-sort`
- unused 제거: `unused-imports`
- 순환참조 감지: `import/no-cycle`(warn)
- `apps/web`에서만:
    - `src/shared` 상향 import 금지
    - `entities` 역참조 금지
    - Next `pages/**` routing-only: `@/shared/@/entities/@/features/@/widgets` import 금지

---

## 12) SEO 개발 표준 (Pages Router)

### 12.1 인덱싱 정책

| 구분 | 대표 경로 예시 | 검색 노출(의도) | `robots` 메타 권장 | `canonical` | `sitemap` 포함 | `robots.txt`(크롤링 차단) | 왜 이렇게 하나 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Public (공개/SEO 대상)** | `/`, `/guide/*`, `/legal/*`, 공개 공지/콘텐츠 | **노출해야 함** | `index,follow` | **필수** | **포함** | 보통 불필요 | 유입이 가치. 중복 URL 점수 분산 방지(캐노니컬). sitemap으로 크롤링 보장 |
| **Private (인증 필요 앱)** | `/app/*` (stats/plan/community 등) | **노출되면 안 됨** | `noindex,follow` (기본) | 선택(우선순위 낮음) | **제외** | `Disallow: /app/` | 개인화/권한 페이지는 SEO 가치 낮고 인덱싱되면 저품질/접근불가 페이지로 사이트 평가에 악영향 + 민감정보 노출 위험 |
| **Auth (로그인/회원가입)** | `/login`, `/signup` | **노출 불필요** | `noindex,follow` (기본) | 선택(우선순위 낮음) | **제외** | `Disallow` | 로그인 페이지가 검색에 뜨면 전환/브랜딩에 방해. SEO 점수는 public 콘텐츠에 집중하는 게 유리하다. |

### 12.2 구현 규칙

- SEO 설정은 routing-only `pages/**`가 아니라 실제 화면 컴포넌트(`src/pages/**` 또는 패키지 pages)에서 `next/head`로 설정
- 공용 컴포넌트: `src/shared/seo/SeoHead.tsx`

---

## 13) 테스트 개발 표준

### 13.1 테스트 분류

1. **단위 테스트(Unit)**
    - 대상: 순수 로직(유틸/계산/formatter/validator/queryKey 생성 등)
    - 특징: DOM/React 의존 최소, 빠름
    - 파일: `.test.ts`
2. **컴포넌트 테스트(Component)**
    - 대상: React 컴포넌트, hooks, user interaction
    - 도구: **React Testing Library**
    - 원칙: 사용자 관점 테스트(구현 디테일 최소화)
    - 파일: `.test.tsx`
3. **E2E 테스트**
    - 대상: 핵심 플로우(로그인/온보딩/스트레칭 세션 등)
    - 위치: `apps/web/e2e/**`
    - Jest/RTL 범위 밖이므로 E2E 러너(Cypress)는 별도 운영

### 13.2 Mocking 정책

- Unit/Component 테스트는 **실제 네트워크 의존 금지**(항상 mock)
- 시간/라우터/스토리지/MediaDevices(카메라)는 테스트에서 통제
- Mediapipe 패키지: 디바이스 의존은 mock, 상태 전환/판정 로직은 unit으로 분리

---

## 14) Jest 설정 표준 (Monorepo 공용화 + Next/jest)

### 14.1 디렉토리

```
tooling/jest-config/
  package.json
  base.cjs
  next.cjs

apps/web/
  jest.config.cjs
  jest.setup.ts
  test/__mocks__/fileMock.js

```

### 14.2 `tooling/jest-config/base.cjs`

```jsx
/** @type {import('jest').Config} */
module.exports = {
  clearMocks: true,
  restoreMocks: true,
  collectCoverageFrom: [
    '**/*.{ts,tsx}',
    '!**/*.d.ts',
    '!**/node_modules/**',
    '!**/.next/**',
    '!**/dist/**',
    '!**/build/**',
    '!**/coverage/**',
  ],
  coverageDirectory: 'coverage',
  testMatch: ['**/*.test.(ts|tsx)'],
  testPathIgnorePatterns: ['/node_modules/', '/.next/', '/dist/', '/build/', '/coverage/'],
  testEnvironment: 'jsdom',
};

```

### 14.3 `tooling/jest-config/next.cjs`

```jsx
const base = require('./base.cjs');

/** @type {import('jest').Config} */
module.exports = {
  ...base,
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  moduleNameMapper: {
    ...(base.moduleNameMapper || {}),
    '\\.(css|less|scss|sass)$': 'identity-obj-proxy',
    '\\.(png|jpg|jpeg|gif|webp|avif|svg)$': '<rootDir>/test/__mocks__/fileMock.js',
  },
};

```

### 14.4 `apps/web/jest.setup.ts`

```tsx
import '@testing-library/jest-dom';

```

### 14.5 `apps/web/test/__mocks__/fileMock.js`

```jsx
module.exports = 'test-file-stub';

```

### 14.6 `apps/web/jest.config.cjs`

```jsx
const nextJest = require('next/jest');

const createJestConfig = nextJest({
  dir: './',
});

const shared = require('@tooling/jest-config/next');

/** @type {import('jest').Config} */
const customJestConfig = {
  ...shared,
  moduleNameMapper: {
    ...(shared.moduleNameMapper || {}),
    '^@/(.*)$': '<rootDir>/src/$1',
    '^@stretch-session/(.*)$': '<rootDir>/../../packages/stretch-session/src/$1',
  },
};

module.exports = createJestConfig(customJestConfig);

```

### 14.7 scripts 표준

`apps/web/package.json`

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:ci": "jest --ci --runInBand",
    "test:coverage": "jest --coverage"
  }
}

```

---

## 15) Sentry 로깅/관측 표준 (팀 공용 dev 서버 포함)

### 15.1 환경 정의

- `local`: 개인 로컬
- `dev`: 팀 공용 dev 서버(공유 배포)
- `prod`: 운영

### 15.2 환경별 수집 정책

- local: 기본 OFF(노이즈 차단)
- dev(공용): ON(제한적) — 배포 환경에서만 재현되는 이슈 조기 발견
- prod: ON(필수) — 장애/회귀 감지

### 15.3 환경 분리 규칙

- 모든 이벤트는 `environment(local/dev/prod)`를 반드시 포함
- `release`를 반드시 포함
    - dev와 prod는 릴리즈 규칙을 분리(예: prefix로 구분)하여 혼동 방지
- dev/prod를 Sentry 프로젝트(또는 DSN)로 분리
    
    (environment 분리 + 알림 채널 분리)
    

### 15.4 민감정보 금지

- 쿠키/토큰/Authorization/PII(이메일/전화/IP 등) 수집 금지
- user는 원칙적으로 `user.id`만 사용

### 15.5 태그 표준

에러가 쌓였을 때 필터/그룹핑/대시보드 분리를 쉽게 하려고 팀이 항상 같은 키 이름/값 규칙으로 붙이는 메타데이터 규격

- **Tag**: Sentry UI에서 **필터/집계**에 최적화
    
    → 값은 짧고, 카디널리티(종류 수)가 너무 많으면 안 좋음.
    
- **Context**: 상세 정보(디버깅용) 넣기 좋음(예: queryKey 전체, payload 구조)
    
    → 길어도 됨. 대신 필터용으로 쓰긴 어려움.
    

1) 필수 태그 (모든 이벤트에 공통)

| Tag key | 예시 값 | 왜 필요한가(사용처) | 규칙 |
| --- | --- | --- | --- |
| `environment` | `local` / `dev` / `prod` | dev/prod 섞이지 않게 분리 | **필수** |
| `release` | `prod-1.3.2` / `dev-a1b2c3d` | 배포 버전별 회귀 추적 | **필수** |
| `route` | `/app/stats` | 어느 페이지에서 터졌나 | 가능하면 고정(동적 값 최소) |

2) 서비스 구조 반영 태그

| Tag key | 예시 값 | 왜 필요한가 | 규칙 |
| --- | --- | --- | --- |
| `domain` | `stretch` / `stats` / `plan` / `community` / `auth` | “어느 도메인 문제인지” 바로 분리 | 값은 **정해진 enum만** |
| `api_mode` | `direct` / `bff` | public direct vs 인증 BFF 구분 | 값은 2개로 고정 |
| `feature` | `update-goal` / `create-plan` | 사용자 행동 단위 분석 | “슬라이스 이름”처럼 고정 |

### 15.6 Direct vs BFF 관측 원칙

- Public direct 호출은 `api_mode=direct`
- Auth-only BFF 경유는 `api_mode=bff`
- BFF는 인증 레이어이므로 업스트림 오류(5xx/429/timeout)와 인증 실패 급증(401/403 spike)을 중점 관측
- queryKey 는 종류가 많기 때문에 태그로 넣지 않고, context 로 넣는다.