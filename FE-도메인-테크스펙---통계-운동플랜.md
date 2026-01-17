# **배경 (Background)**

- 프로젝트 목표 (Objective): 사용자가 설문 기반으로 개인화된 운동 플랜을 빠르게 확인·재생성할 수 있도록 하고, 플랜 생성 과정에서의 불안/이탈을 줄이며, 생성 완료 이후에는 최신 플랜을 안정적으로 반영하는 UX를 제공한다.
    - 핵심 결과 (Key Result) 1: 플랜 재생성 플로우(설문 제출→플랜 반영) 완료까지의 체감 대기 시간 감소(“생성중” 상태에서의 불확실성 최소화)
    - 핵심 결과 (Key Result) 2: 플랜 재생성 도중 이탈률 감소(“생성중” 구간에서 이전 플랜 열람 가능 + 명확한 상태 안내)
    - 핵심 결과 (Key Result) 3: 플랜 관련 UI/상태/데이터 갱신 로직을 분리하여 컴포넌트 재사용성 및 테스트 용이성 확보(플랜 카드, 로딩/배너, 재생성 컨트롤 등)
- 문제 정의 (Problem):
    - 비동기 생성 UX의 불확실성: 플랜이 설문 제출 직후 즉시 생성되기 때문에, 사용자는 “지금 뭐가 진행 중인지/언제 끝나는지”를 알기 어렵고 이탈 가능성이 높다.
    - 최신 데이터 정합성: 서버가 생성 상태를 내려주지 않는 구조에서는 “생성 완료”를 프론트가 데이터 변화로 판단해야 하며, 푸시 알림이 도착하지 않거나 앱이 닫혀있을 때 최신 플랜 반영이 지연/누락될 수 있다.
    - 상태 관리 복잡도: “이전 플랜 열람 가능 + 새 플랜 생성중 표시 + 완료 시 자동 갱신”을 동시에 만족하려면 클라이언트 UI 상태와 서버 데이터 캐시 경계가 명확해야 한다.
    - 설문 수정 플로우의 예외성: “설문 수정”은 사실상 ‘처음부터 재설정’이며, 이탈 시 persist 저장을 하지 않는 정책 때문에 일반 온보딩과 다른 흐름/상태 규칙이 필요하다.
- 가설 (Hypothesis): 플랜 도메인에서 완료 감지 필드(planId/updatedAt)를 도입하고, 생성중 상태를 클라이언트 상태 머신으로 관리하며, 푸시 기반 invalidate + 생성중 폴링 fallback + 진입 refetch로 갱신을 보강하면, 플랜 재생성 경험이 안정화되고 이탈이 감소하며, 화면/상태/데이터 로직이 분리되어 유지보수성이 높아질 것이다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- heat-map calendar 는 v1 시 ui 라이브러리를 사용하도록 하고, 차차 자체 디자인 시스템으로 편입시키도록 한다. 
(v1 에서는 해당 부분을 직접 구현하지 않도록 한다. )
    - 이때, 자체 디자인 시스템 편입은 해당 라이브러리 업데이트 주기 수, 현재 사용하고 있는 프레임워크 / 라이브러리와의 호환성을 기준으로 판단하도록 한다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

# Plan 도메인 (/app/plan)

## 1) 라우팅 & 진입점

- **페이지**
    - `/app/plan` : 내 운동 플랜 (MAIN-003)
- **진입**
    - `/app`(MAIN-001)에서 “내 운동 플랜” 버튼 클릭 → `/app/plan`
- **연결(설문 수정)**
    - `/app/plan` 우상단 “설문 수정” 클릭 →
        - `/onboarding/health-survey?mode=reset&return=/app/plan`
        - 의미:
            - `mode=reset`: 설문을 **처음부터 새로** 작성(수정 UX지만 실질은 재온보딩)
            - `return`: 완료 후 복귀 목적지
            - 이 경로에서는 zustand persist 저장 금지

## 2) 핵심 UX 규칙

- 설문 제출 시 **즉시 플랜 재생성 요청 시작**
- 플랜 재생성 중에도:
    - **바로 이전 플랜을 열람 가능**해야 함 (플랜 재생성 중에 스트레칭 시작할 수도 있기 때문)
    - 동시에 “새 플랜 생성중” 표시(배지/스피너/상태 텍스트)
- 새 플랜 생성 완료 시:
    - **푸시 알림**으로 “생성 완료” 통지
    - 페이지는 최신 플랜으로 갱신되어야 함

## 3) 상태 전이 (클라이언트 관리; 서버가 상태 미제공)

서버가 “GENERATING” 같은 상태를 안 내려주므로, `/app/plan`은 클라이언트 상태 머신을 둔다.

### 상태 정의

- `idle`: 최신 플랜 표시
- `regenerating`: 새 플랜 생성 요청 후 “생성중”
- `ready`: 새 플랜 갱신 완료(토스트/배지 후 idle 복귀)
- `timeoutOrError`: 일정 시간 내 갱신 실패(재시도 유도)

### 전이

1. `/app/plan` 진입 → `fetchPlan()` 성공 → `idle`
2. “설문 수정” → 설문 페이지 이동
3. 설문 submit → `regenerating` 전환 + 재생성 API 호출 시작
4. `regenerating` 동안
    - UI: 이전 플랜 렌더 유지 + 생성중 표시
    - 데이터: 아래 **갱신 정책(푸시+폴링)** 수행
5. 새 플랜 감지(변경 감지 필드 기반) → `ready` → `idle`
6. 타임아웃/에러 → `timeoutOrError` (버튼: “다시 불러오기”, “재시도”)

## 5) 데이터 갱신 정책 (푸시 + 폴링 fallback)

푸시가 “항상” 보장되지 않으므로(권한 거부/백그라운드/OS 정책/iOS 제약 등) **종료 보장**을 위해 fallback이 필요하다.

### 정책

- `regenerating` 진입 시:
    1. **푸시 수신**(가능한 환경) → 즉시 `invalidate + refetch`
    2. **폴링 fallback**: `5초 간격 refetch`를 최대 60~120초만 수행
        - `planId` 변경 감지되면 즉시 중단
    3. **페이지 재진입/포커스 복귀** 시 `refetchOnMount/refetchOnFocus`로 최신화

### 왜 폴링이 필요한가?

- 푸시는 유실/미지원/거부 케이스가 있어서, 폴링이 없으면 “생성중”이 지속될 수 있음.
- 폴링은 **생성중 상태의 종료를 보장하는 안전장치**다.

## 6) 상태 관리 경계 (TanStack Query vs Zustand)

### React Query(서버 상태)

- 플랜 조회: `['plan','current']`
- 재생성 트리거 mutation(설문 제출): `['plan','regenerate']` (실제로는 mutation key/함수)
- 성공/완료 감지 시 `invalidateQueries(['plan','current'])`

### Zustand(클라이언트 UI 상태)

- `planUiStore`
    - `regenState: 'idle' | 'regenerating' | 'ready' | 'timeoutOrError'`
    - `regenStartedAt: number | null`
    - `lastPlanId: string | null` (변경 감지용)
- **persist 사용 여부**
    - `regenState`는 세션성 → 일반적으로 persist 불필요
    - “설문 수정 플로우”에서는 **persist 저장 금지**

## 7) 설문 수정 → 플랜 재생성 연결 정책

- `/onboarding/health-survey?mode=reset`
    - submit 성공 시:
        - planUiStore를 `regenerating`으로 세팅
        - `/app/plan`로 `router.replace(return)`
        - `/app/plan`에서 즉시 최신화 사이클 시작(푸시/폴링)
        - 이때 폴링은 `refetchInterval` 속성을 통해, 상태가 regenerating 상태일 때만 수행하도록 한다.

## 8) 렌더링 전략(Next.js Page Router 16)

- `/app/plan`: **CSR**
    - 개인화 데이터 + 재생성 상태 + 상호작용 기반
- dynamic import 우선순위
    - 플랜 페이지 자체는 우선순위 낮음(텍스트 위주)
    - 다만 “운동 플랜 리스트 렌더가 매우 길고 무거워지면” 세부 섹션을 분리 가능

---

# Stats 도메인 (/app/stats)

## 1) 라우팅 & 진입

- **페이지**
    - `/app/stats` : 통계 보기 (STATS-001)
- **진입**
    - 하단 네비(또는 메인 진입) → `/app/stats`

## 2) 화면 구성

- 상단 요약 카드(연속 달성, 투데이)
- 이번주 성공 현황(주간 고정)
- 월 이동(좌/우)
- 잔디(히트맵)
- 건강상태 추이(라인 차트)
- 반응 속도 챌린지(랭킹/게이지)

## 3) 데이터 로딩 & 상호작용

- `/app/stats` 진입 시:
    - 기본: “현재 월” 기준 데이터 조회
- 월 이동 클릭 시:
    - 해당 월로 query key 변경 → 캐시 재사용/재조회

## 4) 렌더링 전략

- `/app/stats`: **CSR**
    - 이유: 사용자 개인 데이터 + 월 이동/필터/상호작용 많음
- SSG/SSR 사용 x
    - 개인화라 캐싱 이점이 거의 없고, 인증/세션/데이터 신선도 요구가 더 큼

## 5) dynamic import & Suspense

통계는 보통 “차트/히트맵” 때문에 번들이 커지기 쉬움.

- **차트(라인 차트)**: dynamic import
    - 로딩 동안 스켈레톤/플레이스홀더
- **잔디(히트맵/캘린더)**: 구현체가 무거우면 dynamic import 결정하도록 한다.
- **게이지/랭킹 컴포넌트**: 라이브러리 의존성이 크면 분리하도록 한다.

---

# Plan/Stats 공통: “푸시 → invalidate” 정책 정리

## 정책

- plan 에서는 푸시 수신 시, 해당 도메인의 Query를 **invalidate**해서 최신 데이터를 받는다.
- Stats 의 갱신 주기는 v1, v2, v3 때마다 달라지므로, 이에 따라 staleTime 을 조정하도록 하여 추가적이 api 요청을 최소화하도록 한다.
- 단, 푸시는 미보장 환경이 있으므로:
    - Plan의 “생성중” 같은 **종료가 필요한 상태**에는 폴링 fallback을 둔다.

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

## “새 플랜 완료” 감지용 필드 제안 to backend

 **`planId` 또는 `planVersion`**

- 이유: 서버가 상태를 안 주는 상황에서 “완료”를 가장 확실하게 판정 가능
- 프론트 로직: `이전 planId`와 `새 조회 planId`가 달라지면 완료

# **용어 정의 (Glossary) (Optional)**