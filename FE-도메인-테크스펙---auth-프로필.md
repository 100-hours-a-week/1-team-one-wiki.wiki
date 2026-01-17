# **배경 (Background)**

### 목표

- 로그인/회원가입/온보딩/메인까지 **끊김 없는 플로우**
- 공통 UI 컴포넌트(Primitive/Compound) 위에 도메인 Recipe 컴포넌트로 화면 구성
    - 인증 이후 화면은 `/users/me`를 단일 진입 포인트로 삼아 **온보딩 완료 여부에 따라 라우팅** 결정

### 아키텍처 원칙

- **UI 패키지:** Primitive/Compound만 제공 (Input/Card/Button/Checkbox/Tabs 등)
- **도메인 패키지:** Primitive 조합한 Recipe(의도 있는 컴포넌트)만 제공
- 페이지는 SSG로 “shell”을 제공하고, 유저별 데이터/검증/제출은 CSR로 처리

---

# **목표가 아닌 것 (Non-goals)**

- 소셜 로그인 OAuth 는 고려하지 않는다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

# 1. 주요 페이지 / 컴포넌트 구조

## 1.1 페이지 (Pages)

### `/signup` (AUTH-002)

- **주요 기능**
    - 회원가입 폼 입력/검증
    - “이용약관 및 개인정보처리방침” 링크로 `/legal/terms` 이동
    - 회원가입 성공 시 **설치가이드 강제**: `/guide/install`
- **사용 컴포넌트(Recipe)**
    - `AuthShellLayout` (공통 헤더/여백/카드 레이아웃)
    - `SignUpForm` (RHF+Zod)
    - `AgreementRow` (필수 동의 체크 + “약관 보기” 링크)
    - `PrimaryCTAButton`
- **데이터 로딩 시점**
    - 없음(정적 shell) / 제출 시 API 호출
- **라우팅**
    - `/signup` → (`약관 보기`) → `/legal/terms` → back → `/signup`
    - `/signup` → (`가입 성공`) → `/guide/install`

---

### `/legal/terms` (AUTH-003/004)

- **주요 기능**
    - 약관/개인정보처리방침 “보기 전용”
    - 동의는 `/signup`에서 체크로 처리(약관 페이지에서 별도 상태 저장 X)
- **사용 컴포넌트**
    - `LegalDocTabs` (약관/개인정보 탭)
    - `LegalDocViewer`
- **데이터 로딩**
    - 정적 컨텐츠(SSG)
- **라우팅**
    - back → `/signup`

---

### `/guide/install` (AUTH-005)

- **주요 기능**
    - 회원가입 직후 **앱 설치(PWA) 가이드 우선 노출**
    - `beforeinstallprompt` 로 inApp 설치 버튼 추가
    - CTA로 로그인 유도
- PWA 설치 가이드 정책
    - **목표**
        - 브라우저/기기별 PWA 설치 지원 여부에 따라 **설치 CTA 또는 가이드 배너**를 노출한다.
    - **판별 순서**
        1. 이미 설치됨(standalone 실행 확인)이면 → 설치 UI 대신 **설치 완료 상태** 노출 + 다음 행동(로그인) 유도
        2. `beforeinstallprompt` 지원(이벤트 수신 가능)이면 → **“설치하기” 버튼** 노출 (클릭 시 `prompt()` 호출)
        3. 미지원(특히 iOS Safari 포함)이면 → 설치 버튼 대신 **설치 가이드 배너** 노출
            - iOS Safari: 공유 → 홈 화면에 추가 안내
            - 기타: 브라우저 메뉴의 설치/추가 경로 안내
    - **동작 원칙**
        - 설치 프롬프트는 **자동 호출 금지**, 반드시 **사용자 클릭**으로만 실행한다.
        - 설치 완료 시(`appinstalled` 또는 standalone 판별) UI를 **설치 완료 상태로 전환**한다.
- **사용 컴포넌트**
    - `InstallGuideHero`
    - `InstallSteps`
    - `PwaInstallCta`(`beforeinstallprompt` 이벤트 연계)
- **라우팅**
    - CTA → `/login`

---

### `/login` (AUTH-001)

- **주요 기능**
    - 로그인 폼 입력/검증
    - 성공 시 `/post-login` 이동(분기 전용)
- **사용 컴포넌트**
    - `LoginForm` (RHF+Zod)
    - `PrimaryCTAButton`
- **라우팅**
    - 성공 → `/post-login`

---

### `/post-login` (분기 전용)

- **주요 기능**
    - `GET /users/me` 호출 후 **온보딩 완료 여부 분기**
- **사용 컴포넌트**
    - `FullScreenLoader`(또는 minimal)
- **상태 전이/라우팅**
    - `isOnboardingCompleted=false` → `/onboarding/health-survey`
    - `true` → `/app`

---

### `/onboarding/health-survey` (ONBOARD-001)

- **주요 기능**
    - 설문 stepper: 질문→선택→다음/이전
    - 완료 후 다음 단계로 이동
- **사용 컴포넌트**
    - `OnboardingShellLayout` (progress 표시 포함)
    - `SurveyStepper`
    - `SurveyQuestionCard`
    - `OptionGrid` / `OptionChip`
- **상태**
    - 설문 응답은 `onboardingStore`에 누적 저장(클라이언트 상태)
- **라우팅**
    - 완료 → `/onboarding/notification-settings`

---

### `/onboarding/notification-settings` (ONBOARD-002)

- **주요 기능**
    - 초기 알림/루틴 설정(“알림 설정” 화면)
    - 저장 후 다음 단계
- **사용 컴포넌트**
    - `NotificationSettingsForm` (RHF+Zod)
    - `IntervalStepper`
    - `TimeRangeField`(활동시간/제외시간)
    - `RepeatDaysSelector`
- **라우팅**
    - 저장/완료 → `/onboarding/character`

---

### `/onboarding/character` (ONBOARD-003)

- **주요 기능**
    - 캐릭터 선택(확정 후 변경 불가 정책)
- **사용 컴포넌트**
    - `CharacterSelectGrid`
    - `CharacterCard`
- **라우팅**
    - 확정 → `/onboarding/result`

---

### `/onboarding/result` (ONBOARD-004)

- **주요 기능**
    - 설문 기반 분석 결과 + 생성된 플랜 안내(요약)
- **사용 컴포넌트**
    - `AnalysisSummaryCard`
    - `PlanPreviewList`
- **라우팅**
    - CTA → `/onboarding/tutorial`

---

### `/onboarding/tutorial` (ONBOARD-005)

- **주요 기능**
    - 튜토리얼 캐러셀/가이드
    - 완료 시 앱 진입
    - **메인에서 문서 아이콘으로 재진입 가능**
- **사용 컴포넌트**
    - `TutorialCarousel`
- **라우팅**
    - 완료 → `/app`
    - 재진입(파라미터): `/onboarding/tutorial?from=app` → 닫기 → `/app`

---

### `/app` (MAIN-001)

- **주요 기능**
    - 최종적으로 `/users/me`를 호출해서 메인 화면 구성
    - 우상단 종 아이콘 → 알림 로그
    - “알람 설정” → 재설정 화면
    - 문서 아이콘 → 튜토리얼 재진입
- **사용 컴포넌트**
    - `AppShellLayout` (네비/헤더)
    - `MainHeaderCard` (닉네임/레벨/exp)
    - `CharacterShowcase`
    - `QuickActions` (내 운동 플랜, 알람 설정 등)
- **데이터 로딩**
    - 진입 시 `GET /users/me`
- **라우팅**
    - 종 → `/app/settings/notifications`
    - 알람 설정 → `/app/settings/alarm-settings`
    - 문서 → `/onboarding/tutorial?from=app`

---

### `/app/settings/notifications` (MAIN-002)

- **주요 기능**
    - 알림 로그 무한스크롤
    - 진입 시 읽음 처리(POST)
- **사용 컴포넌트**
    - `NotificationsPageHeader`
    - `NotificationList` (infinite scroll)
    - `NotificationItem`
    - `InfiniteScrollTrigger`
- **데이터 로딩**
    - `GET /users/me/notifications?limit&cursor` (infinite scroll)
    - 첫 페이지 로드 후 `POST /users/me/notifications`로 읽음 처리
- **라우팅**
    - back → `/app`

---

### `/app/settings/alarm-settings` (MAIN-005)

- **주요 기능**
    - 알람 재설정(활동/제외시간, 요일, 주기 등)
    - 방해금지(DND) 설정/해제
- **사용 컴포넌트**
    - `AlarmSettingsForm` (RHF+Zod)
    - `DndPanel`
- **데이터 로딩**
    - 진입 시 `GET /users/me/alarm-settings`
    - 저장 시 `PUT /users/me/alarm-settings`
    - DND 변경 시 `PUT /users/me/alarm-settings/dnd`
- **라우팅**
    - back → `/app`

---

## 1.2 주요 컴포넌트 (Recipe 중심)

> UI primitive(Input/Button/Card…)를 조합한 “의도 있는 컴포넌트”만 도메인 레이어에 둔다.
> 

### `NotificationList`

- **역할**: 무한스크롤 + 그룹 렌더(선택) + 로딩 상태 표시
- **Props**

```tsx
interfaceNotificationListProps {
	items:NotificationItem[];
	hasNext:boolean;
	isFetchingNextPage:boolean;
	onLoadMore:() =>void;
}
```

### `AlarmSettingsForm`

- **역할**: 알람 설정 폼(조회→초기값 주입→저장)
- **Props**

```tsx
interfaceAlarmSettingsFormProps {
	defaultValues:AlarmSettingsFormValues;
	onSubmit:(values:AlarmSettingsFormValues) =>Promise<void>;
	onSetDnd:(payload:DndPayload) =>Promise<void>;
}
```

### `TutorialCarousel`

- **역할**: 튜토리얼 슬라이드
- **dynamic import 권장**(캐러셀/애니메이션 라이브러리 사용 시)

---

# 2. 상태 관리 전략 (State Management Strategy)

## 2.1 Server Cache (TanStack Query 권장)

서버에서 가져오는 데이터는 **RQ로 캐싱/갱신**, 화면 공유 상태로 사용.

- `GET /users/me` → `['users','me']`
- `GET /users/me/alarm-settings` → `['users','me','alarm-settings']`
- `GET /users/me/notifications` → `['users','me','notifications',{limit}]` (infinite)

### 캐시 업데이트 규칙

- 알림 읽음 처리 성공(POST) 시:
    - `notifications` 캐시를 optimistic update로 `isRead=true` 처리 (`setQueryData` 사용)
- 알람 저장 성공 시:
    - `invalidateQueries(['users','me','alarm-settings'])`

## 2.2 Client Global State (Zustand)

서버 저장이 아니라 “온보딩 작성 중” 같은 임시 상태를 Zustand로.

- `onboardingStore`
    - 설문 답변(ONBOARD-001)
    - 초기 알림 설정 값(ONBOARD-002)
    - 캐릭터 선택(ONBOARD-003)
    - 결과 렌더에 필요한 파생값(ONBOARD-004)
    - 튜토리얼 완료 플래그(ONBOARD-005, 필요 시)

⇒ 이 데이터는 온보딩 중간에 이탈 시에도 재접속 시 끊긴 부분부터 다시 설문조사를 할 수 있어야 한다. 따라서 zustand 의 persist middelware 를 사용해 cookie-storage 에 저장하도록 한다. 

**초기화 시점**

- 온보딩 완료 후(`/onboarding/tutorial` finish → `/app` 전환) `onboardingStore.reset()`
    - 단, “온보딩 수정” 기능이 있다면 reset 대신 서버 상태 기반으로 재구성

---

# 3. API 연동 (API Integration)

## 3.1 호출 목록/타이밍

### `GET /users/me`

- 호출 시점
    - `/post-login` 진입 시 (분기처리용)
    - `/app` 진입 시 (메인 렌더)
- 사용 목적
    - `isOnboardingCompleted` 분기 및 메인 사용자 정보 렌더
- 실패 처리
    - 401 → `/login` 리다이렉트
    - 기타 → 재시도 UI/토스트

### `GET /users/me/notifications?limit&cursor`

- 호출 시점: `/app/settings/notifications` 진입 후 infinite query
- 응답: `notifications[]`, `paging.hasNext`, `paging.nextCursor`
- UX: 첫 페이지 로딩 skeleton, 다음 페이지 로딩 하단 spinner

### `POST /users/me/notifications`

- 호출 시점: 알림 페이지 진입 후 **첫 페이지 로딩 성공 직후 1회**
- payload: `{ lastNotificationTime: <가장 최신 createdAt> }`
- 실패 처리: 토스트만(리스트는 유지)

### `GET /users/me/alarm-settings`

- 호출 시점: `/app/settings/alarm-settings` 진입 시
- 목적: 폼 초기값 주입

### `PUT /users/me/alarm-settings`

- 호출 시점: 알람 설정 저장 클릭 시

### `PUT /users/me/alarm-settings/dnd`

- 호출 시점: DND 설정/해제 변경 시

---

# 4. 라우팅 / 가드 (Routing)

## 4.1 분기 단일화

- 로그인 성공 후 무조건 `/post-login`으로 이동
- `/post-login`만이 `/users/me`를 통해 온보딩/앱 분기를 결정

## 4.2 접근 제어(Guard) 규칙

- Private routes:
    - `/onboarding/*`, `/app*`
- 가드 규칙
    1. 인증 실패(401) → `/login`
    2. `isOnboardingCompleted=false`인데 `/app` 접근 → `/onboarding/health-survey` redirect
    3. `true`인데 `/onboarding/*` 접근 → `/app` (재수행 방지)

---

# 5. 폼 처리 및 유효성 검증 (RHF + Zod)

## 5.1 Auth 폼

- `/login` : email/password
- `/signup` : (프로젝트 가입 필드) + 필수 약관 체크
    - 필드마다의 에러를 helpertext 로 처리해야 함.
    - `zodResolver` 로 검증
    - section 이 많기 때문에 `useFormContext` 를 도입하도록 한다.

## 5.2 알림/알람 설정 폼

- `/onboarding/notification-settings` (초기 설정)
- `/app/settings/alarm-settings` (재설정)
- 모두 section 이 많기 때문에 `useFormContext` 를 도입하도록 한다.

### 공통 Zod 스키마 예시

- 시간 형식(`HH:mm:ss`) 정규식
- interval 최소/최대
- repeatDays 최소 1개

> 에러 표시: Input helper text / 섹션 하단 인라인 메시지
> 

---

# 6. 렌더링 전략 (SSG/SSR/CSR) + dynamic import + Suspense

## 6.1 페이지별 렌더링

- **SSG(shell)**: `/login`, `/signup`, `/legal/terms`, `/guide/install`, `/onboarding/*`, `/app*`
- **CSR(데이터/로직)**:
    - `/post-login`: `/users/me` 호출 후 분기
    - `/app`: `/users/me`로 메인 렌더
    - `/app/settings/notifications`: infinite + POST read
    - `/app/settings/alarm-settings`: GET/PUT 설정

## 6.2 Suspense 적용 지점

- `/post-login` : `/users/me` 완료 전까지 화면 의미 없음 → 풀스크린 로더
- `/app` : `/users/me` 없으면 핵심 UI 성립 불가 → skeleton/suspense
- `/app/settings/alarm-settings` : 초기 GET 실패/로딩 처리 분리

## 6.3 dynamic import 적용 지점

- `/onboarding/tutorial` : `TutorialCarousel`을 dynamic import
- PWA 설치 CTA가 `beforeinstallprompt`  브라우저 이벤트 의존하여 `PwaInstallCta` 를 클라이언트 전용으로 분리 (`ssr: false` 옵션을 사용해 클라이언트에서만 렌더링되도록 분리)

---

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**