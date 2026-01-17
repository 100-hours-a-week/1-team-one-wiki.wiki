업데이트: 2026/01/15

# **배경 (Background)**

- 프로젝트 목표 : 
유저에게 일관된 경험을 주기 위해 공통 디자인 시스템, layout을 기반으로 공통사항을 작성해보고자 한다.
유지보수가 용이하도록 프론트엔드 코드를 구성하도록 한다.
- 문제 정의:
페이지가 늘수록 컴포넌트/스타일/상태 처리 중복이 생기고 UI 일관성이 흔들린다.
    
    공통 컴포넌트 책임이 불명확하면 결합도가 올라가 수정 비용이 급증한다.
    
- 가설 :
    
    모노레포로 UI 패키지 분리(Design System 중앙 관리) → 일관성/재사용성/변경 통제 강화
    
    SOLID 기반 책임 분리 → 확장 시 변경 비용 감소, 유지보수성 향상
    
- 관련 자료 : -

# **목표가 아닌 것 (Non-goals) (Optional)**

- 반응형 디자인
- 다크모드
- 모던 브라우저만 고려하도록 한다. (저사양 브라우저는 고려 x)
- 웹접근성과 관련해서는 추후에 고려해보도록 한다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 아키텍처 개요

구분 | 기술/도구 | 버전(결정) | 사용 이유
-- | -- | -- | --
언어 | TypeScript | (TS 5+ 전제) | 데이터 구조 설계/정적 분석으로 오류를 사전에 차단하고, 복잡도 증가 시에도 안정성을 유지.
UI 라이브러리 | React | 19.2.3 (패치 버전) | 생태계/레퍼런스가 가장 크고 팀 숙련도가 높아 MVP 속도와 장기 유지보수가 유리.
프레임워크 | Next.js (Page Router) | 16.1.1 LTS | 공개 유입면을 SSG/ISR로 저비용 안정화하면서, 개인화/실시간 영역은 CSR로 명확히 분리 가능.
렌더링 전략 | SSG/ISR + CSR 분리 | (정책) | 공개(커뮤니티/랜딩/공개 리더보드)는 SEO/초기속도, 개인화/MediaPipe는 CSR로 운영 투명성 확보.
번들러 | Webpack (dev/build) | Next opt-out 경로 사용 | dev/build 번들러를 통일해 재현성과 디버깅 비용을 줄이고, Turbopack 이슈 리스크를 회피.
컴파일러 | SWC | Next 기본 | Babel 필수 요구가 없어 Next 기본 경로(SWC)로 속도/단순성/최적화를 확보.
스타일링 | Tailwind CSS | v4 | 빌드타임 스타일로 SSR/ISR 안정성이 높고, 모노레포에서도 스캔 기반으로 운영이 단순.
스타일 보조 | CVA + @apply | (도구/패턴) | Tailwind 클래스 난독성을 variants 패턴으로 정리하고 반복 스타일은 @apply로 가독성 보완.
폼 상태/검증 | React Hook Form | (latest stable) | Uncontrolled 중심으로 리렌더를 줄여 폼 성능이 좋고, 에러/검증 상태를 규칙화하기 쉽다.
입력 검증 스키마 | Zod | (latest stable) | TS 타입 추론이 강해 “스키마 = 계약”으로 운영 가능하고, RHF resolver로 폼 검증을 일관되게 묶기 좋다.
전역 상태 | Zustand | v5 | 최소 API + selector 구독으로 성능 최적화에 유리하며, 복잡한 화면(스트레칭 단계/타이머)에만 제한적으로 사용.
서버 상태(캐시/동기화) | TanStack Query | v5 | 무한스크롤/뮤테이션/재시도/무효화가 체계적이라 네트워크 변동이 큰 모바일 UX에 적합.
모노레포 | Turborepo | 2.7.4 | MediaPipe 무게 격리, 도메인 패키지 분리, 변경분만 빌드/테스트로 CI 효율을 확보.
패키지 매니저 | pnpm | (latest stable) | 모노레포 표준 조합이며 설치/디스크 효율이 좋고 phantom deps를 줄여 장기 운영 안정성이 높음.
테스트 러너(유닛/통합) | Jest | (Next 가이드 기준) | Next 호환 레퍼런스가 가장 많고 설정 마찰이 적어 운영/디버깅 리스크가 낮음.
컴포넌트 테스트 | React Testing Library + jest-dom | (latest stable) | 유저 관점 테스트에 맞고 React 생태계 표준이라 유지보수/호환성이 좋음.
Mocking | MSW | (latest stable) | 네트워크 레벨 모킹으로 TanStack Query의 재시도/캐시/동시요청 등 실제 흐름에 가깝게 검증 가능.
아키텍처 | FSD | (규칙 적용) | 협업/확장 시 레이어 책임을 강제하되, Next Page Router와 충돌 지점은 “pages는 shell only”로 봉합.


<!-- notionvc: 661fba46-fe22-4ea9-980b-31345120ea60 -->

## 1) 공통 레이아웃
<img width="436" height="460" alt="image" src="https://github.com/user-attachments/assets/253c3842-3f11-4c9f-bee7-83d7a5f9b5ae" />   

- 공통 footer 네비게이션 바 존재
    - fixed 처리

<img width="1480" height="702" alt="image" src="https://github.com/user-attachments/assets/85665563-bcfb-4101-806d-7239768e6cc9" />   

- 좌측부터 순서대로 서술
    1. 메뉴 더보기 버튼으로 클릭 시 드롭다운 메뉴가 위로 나타남 (리더보드 / 퀘스트)
    2. 통계 페이지로 이동
    3. 메인 페이지로 이동
    4. 운동 모먼트 페이지로 이동 (커뮤니티)
    5. 내 페이지로 이동

## 2) 공통 에러페이지

**404 / 5xx**처럼 “화면이 성립 안 되는” 경우는 **에러 페이지로 전환**

그 외는 **토스트 메세지/인라인**으로 해결

페이지를 불러오기 곤란한 에러 발생 시 공통 에러페이지로 리다이렉트하도록 

### 운영 원칙

에러 발생하는 지점에 따라 잡을 수 있는 캐처가 다르기 때문에 아래와 같은 분류로 에러를 처리하도록 한다. 

<img width="924" height="946" alt="image" src="https://github.com/user-attachments/assets/c4c32755-e1fc-47f9-9847-8f44e89f76fe" />   

- Next 기본 에러 페이지: `404.tsx`, `500.tsx`, `_error.tsx` 만들고 UI는 공통 컴포넌트로 통일
    - SSR 단계는 아래 방식으로 에러 처리가 불가하기 때문
- CSR 이후 핵심 쿼리 실패: 페이지 단 에러바운더리서 공통 에러 화면 렌더
    - 에러바운더리는 렌더페이즈에서 throw 된 에러만 잡는다.
    - 이를 위해 tanstack query 에서 `404/5xx`는 `throwOnError` 로 렌더에서 에러바운더리가 잡을 수 있도록 한다.
- TanStack Query: 위에서 잡는 에러 외에는 `onError` 통해 토스트/인라인으로 에러처리할 수 있도록 한다.
- Axios: 에러 분류는 status 기반으로 고정

## 3) 공통 컴포넌트 (primitive)

radix ui 를 바탕으로 우리 디자인 시스템 규칙을 씌워 일관된 랩퍼 컴포넌트로 사용할 예정이다. 

모노레포 ui 패키지로 분리하여 해당 ui 와 다른 규칙의 ui 가 생기는 것을 팀 단위 규칙으로 제한한다. 

스트레칭 패키지와 메인 앱에서의 공통 ui 를 해당 Ui 패키지를 사용하여 관리할 예정이다. 

### 개발 정책

디자인 시스템을 **컴포넌트의 복잡도**에 따라 두 가지 패턴으로 구분한다.


특성 | Flat Component | Compound Component
-- | -- | --
복잡도 | 낮음 (variant 적음) | 높음 (variant 많음, 조합 필요)
구성 | 단일 파일 | Root + Sub components
사용처 | Button, Badge, Avatar 등 | Input, Card, Dialog 등
Primitive 역할 | 직접 Flat 컴포넌트 사용 | Compound의 Sub 컴포넌트
Recipe 역할 | Flat을 직접 조합 | Compound를 조합
위치 | UI 패키지 | Domain 패키지 (Recipe만)


<!-- notionvc: 5e4da307-9617-44f2-8420-d1c47dd30ce0 -->

- **UI Package (Primitive만)**
    - Flat 컴포넌트 (Button, Badge 등)
    - Compound 컴포넌트 (Input, Card 등)
    - Radix UI 래핑
- **Domain Package (Recipe만)**
    - Primitive 조합
    - 비즈니스 로직
    - 도메인 의도 명확화
- **RenderProps**
    - 복잡한 조건부 렌더링이 필요할 때만
    - 제한적으로 사용 (기본은 JSX children)
- **Context 활용 (Compound만)**
    - Root가 상태 정의
    - Sub가 상태 구독
    - Props가 Context 우선순위


### input

<img width="1412" height="1254" alt="image" src="https://github.com/user-attachments/assets/b63d1e53-768b-4713-8697-2ddf945557dc" />


label, view, with icon, helper text 관련하여 조합하여 사용이 가능

해당 부분은 prop 으로 처리 시 가독성, 사용성 측면에서 무리가 있을 것이라고 예상 

⇒ compound component 로 유저가 필요한 컴포넌트를 조합하여 사용할 수 있도록 한다. 

prop 으로 넘기는 방식과 달리 한눈에 어떤 컴포넌트를 사용하고 있는지 알 수 있어 dx 향상에 좋다고 판단. 

### 컴포넌트 구조

**Root Component**

- `Input` (또는 `Input.Root`) - 전체 input 그룹을 감싸는 컨테이너
    - `error`: boolean
    - `disabled`: boolean
    - `size`: 'sm' | 'md' | 'lg'
    - `required`: boolean

**Form Field 관련**

- `Input.Label` - 라벨
    - radix 사용 (htmlFor 연결의 접근성을 위함)
- `Input.Control` - 실제 input이 들어가는 wrapper (스타일링 담당)
    - `hasIcon`: boolean (아이콘 여부에 따른 스타일)
    - `hasLeftIcon`: boolean
    - `hasRightIcon`: boolean
    - `isFocused`: boolean

**Input Element**

- `Input.Field` - 실제 input element
    - `type`: 'text' | 'email' | 'password' | 'number' 등
    - `placeholder`: string
    - `value`: string
    - `onChange`: (e: ChangeEvent<HTMLInputElement>) => void
    - `disabled`: boolean
    - `aria-invalid`: boolean
    - `aria-describedby`: string (helper text와 연결)

**Icon 관련**

- `Input.LeftIcon` - 좌측 아이콘
    - `children`: ReactNode (icon 컴포넌트)
    - `onClick`: () => void (선택사항)
- `Input.RightIcon` - 우측 아이콘
    - `children`: ReactNode
    - `onClick`: () => void (비밀번호 show/hide 등)

**헬퍼 텍스트**

- `Input.HelperText` - 보조 텍스트
    - `id`: string (Field의 aria-describedby와 연결)
    - `type`: 'default' | 'error' | 'success' | 'warning'
    - `children`: ReactNode

위의 primitive 컴포넌트를 이용해

`EmailInput`

`PasswordInput`

`SearchInput`

과 같은 레시피 컴포넌트로 감싸 사용하도록 한다.

### Card

card 디자인 굉장히 다양 (사진 참고)   

<img width="266" height="1476" alt="image" src="https://github.com/user-attachments/assets/abd1fc17-83a5-469d-8a38-b27364656a82" />   

개별 요소와 같은 경우는 프리미티브 컴포넌트로 ui 패키지에 위치하도록 하고, compound 컴포넌트 패턴으로 필요한 컴포넌트를 조합하여 사용할 수 있도록 한다. 

내부 구성은 다음과 같고, 이들을 레시피별로 조합하여 사용하도록 한다. 

<img width="1090" height="322" alt="image" src="https://github.com/user-attachments/assets/714558fd-a59a-4a43-9452-294650268e0b" />

`Card.Root` - 전체 카드 컨테이너

- `variant`: 'elevated' | 'outlined' | 'filled'
- `padding`: 'none' | 'sm' | 'md' | 'lg'
- `hoverable`: boolean
- `clickable`: boolean
- `onClick`: () => void

`Card.Header`- 헤더 영역

- `withBorder`: boolean
- `padding`: 'sm' | 'md' | 'lg'

`Card.Body` - 본문 영역

- `padding`: 'sm' | 'md' | 'lg'

`Card.Footer` - 푸터 영역

- `withBorder`: boolean
- `padding`: 'sm' | 'md' | 'lg'
- `justifyContent`: 'flex-start' | 'flex-end' | 'center' | 'space-between'

### 레시피 컴포넌트

- `QuestCard` - 퀘스트 카드
- `PostCard` - 피드 카드
- `StatusCard` - 현재 상태 카드
- `PlanCard` - 운동 플랜 카드

라는 레시피 컴포넌트로 감싸 사용하도록 한다. 

### textarea

- Flat Component
- 순수 HTML textarea 래핑
- CVA로 variant 관리

### button

- Flat Component
- Props로 관리

### radio

- **Radix UI** (@radix-ui/react-radio-group)
- Compound Component (Root + Item)

### avatar

- Flat Component
- 이미지 로드 실패 처리 추가

### badge

- Flat Component
- 단순 상태 표시
- 선택적 제거 기능

### progress

- Flat Component
- value prop만 필요

### checkbox

- **Radix UI** (@radix-ui/react-radio-group)
- Compound Component (Root + Item)

## 4) 공통컴포넌트 (UI 단위, 3을 조합하여 사용)

## Toggle

### 설계 방향

ON/OFF 상태를 토글하는 단순한 버튼 컴포넌트로, **Flat Component 패턴** 채택. 접근성 향상을 위해 **Radix UI**의 `@radix-ui/react-toggle` 권장.

### 컴포넌트 구조

- `Toggle` - 토글 컴포넌트
    - `pressed`: boolean
    - `onPressedChange`: (pressed: boolean) => void
    - `defaultPressed`: boolean
    - `variant`: 'default' | 'outline'
    - `size`: 'sm' | 'md' | 'lg'
    - `icon`: ReactNode
    - `label`: string
    - `disabled`: boolean

---

## Tabs

### 설계 방향

여러 콘텐츠 영역을 전환하며 표시해야 하는 복잡한 UI 패턴으로, **Compound Component 패턴** 채택. **Radix UI**의 `@radix-ui/react-tabs` 활용하여 접근성 확보. Context를 통해 탭 간 상태 공유 및 동기화.

### 컴포넌트 구조

**Root Component**

- `Tabs` (Root + Context) - 탭 컨테이너
    - `value`: string (현재 활성 탭)
    - `onValueChange`: (value: string) => void
    - `defaultValue`: string (초기 활성 탭)
    - `orientation`: 'horizontal' | 'vertical'
    - `variant`: 'default' | 'outline' | 'filled' | 'underline'
    - `size`: 'sm' | 'md' | 'lg'
    - `disabled`: boolean
    - `activationMode`: 'automatic' | 'manual'

**Sub Components**

- `Tabs.List` - 탭 목록 컨테이너
    - `orientation`: 'horizontal' | 'vertical'
    - `className`: string
    - `disabled`: boolean
- `Tabs.Trigger` - 개별 탭 트리거
    - `value`: string (필수, 식별자)
    - `label`: string
    - `icon`: ReactNode
    - `badge`: ReactNode
    - `disabled`: boolean
    - `isActive`: boolean
    - `className`: string
- `Tabs.Content` - 탭 내용
    - `value`: string (필수, 식별자)
    - `forceMount`: boolean (숨겨도 DOM에 유지)
    - `className`: string
    - `animated`: boolean

### 주요 기능

- Context를 통한 활성 탭 상태 공유
- 탭 간 동기화
- 키보드 네비게이션 지원

---

## Carousel

### 설계 방향

여러 아이템을 슬라이드 형태로 표시하는 복잡한 UI 패턴으로, **Compound Component 패턴** 채택. Radix UI 대신 자체 구현 또는 embla-carousel 활용. Context를 통해 슬라이드 위치 상태 공유.

### 컴포넌트 구조

**Root Component**

- `Carousel` (Root + Context) - 캐러셀 컨테이너
    - `currentIndex`: number
    - `onCurrentIndexChange`: (index: number) => void
    - `defaultIndex`: number (초기 슬라이드 인덱스)
    - `autoplay`: boolean
    - `autoplayInterval`: number (ms)
    - `loop`: boolean (무한 반복 여부)
    - `slidesToShow`: number
    - `gap`: number

**Sub Components**

- `Carousel.Content` - 슬라이드 컨텐츠 컨테이너
    - `className`: string
- `Carousel.Item` - 개별 슬라이드 아이템
    - `index`: number
    - `className`: string
- `Carousel.Previous` - 이전 버튼
    - `variant`: 'default' | 'outline' | 'ghost'
    - `size`: 'sm' | 'md' | 'lg'
    - `icon`: ReactNode
    - `disabled`: boolean
- `Carousel.Next` - 다음 버튼
    - `variant`: 'default' | 'outline' | 'ghost'
    - `size`: 'sm' | 'md' | 'lg'
    - `icon`: ReactNode
    - `disabled`: boolean
- `Carousel.Indicators` - 인디케이터 (점 표시)
    - `variant`: 'dots' | 'lines'
    - `position`: 'bottom' | 'top'

### 주요 기능

- Context를 통한 슬라이드 위치 공유
- 자동 재생 지원
- 무한 루프 지원
- 키보드 네비게이션

---

## Dialog

### 설계 방향

모달/다이얼로그와 같은 오버레이 UI로, 접근성(focus trap, ESC 닫기 등)이 매우 중요하여 **Radix UI**의 `@radix-ui/react-dialog` 활용. **Compound Component 패턴** 채택하여 Header, Body, Footer 등을 유연하게 조합. Context를 통해 열기/닫기 상태 관리.

### 컴포넌트 구조

**Root Component**

- `Dialog` (Root + Context) - 다이얼로그 컨테이너
    - `open`: boolean
    - `onOpenChange`: (open: boolean) => void
    - `defaultOpen`: boolean
    - `modal`: boolean (모달 여부)
    - `size`: 'sm' | 'md' | 'lg' | 'xl' | 'full'
    - `variant`: 'default' | 'centered'

**Sub Components**

- `Dialog.Trigger` - 다이얼로그 열기 트리거
    - `asChild`: boolean
- `Dialog.Content` - 다이얼로그 콘텐츠
    - `size`: 'sm' | 'md' | 'lg' | 'xl' | 'full'
    - `variant`: 'default' | 'centered'
    - `showClose`: boolean (닫기 버튼 표시 여부)
- `Dialog.Header` - 헤더 영역
    - `hasBorder`: boolean
    - `className`: string
- `Dialog.Title` - 제목
    - `level`: 1 | 2 | 3 | 4 | 5 | 6
    - `className`: string
- `Dialog.Description` - 설명
    - `className`: string
- `Dialog.Body` - 본문 영역
    - `className`: string
- `Dialog.Footer` - 푸터 영역
    - `hasBorder`: boolean
    - `className`: string
- `Dialog.Close` - 닫기 버튼
    - `asChild`: boolean

### 주요 기능

- Context를 통한 열기/닫기 상태 공유
- Focus Trap (포커스 가두기)
- ESC 키로 닫기
- 오버레이 클릭 시 닫기
- 접근성 준수 (ARIA)

---

## Popover

### 설계 방향

트리거 요소 근처에 떠 있는 컨텐츠를 표시하는 UI로, 위치 계산 및 접근성이 중요하여 **Radix UI**의 `@radix-ui/react-popover` 필수 활용. **Compound Component 패턴** 채택. Context를 통해 열기/닫기 상태 관리.

### 컴포넌트 구조

**Root Component**

- `Popover` (Root + Context) - 팝오버 컨테이너
    - `open`: boolean
    - `onOpenChange`: (open: boolean) => void
    - `defaultOpen`: boolean
    - `side`: 'top' | 'right' | 'bottom' | 'left'
    - `align`: 'start' | 'center' | 'end'
    - `sideOffset`: number
    - `alignOffset`: number
    - `modal`: boolean

**Sub Components**

- `Popover.Trigger` - 팝오버 열기 트리거
    - `asChild`: boolean
- `Popover.Content` - 팝오버 콘텐츠
    - `size`: 'sm' | 'md' | 'lg'
    - `showArrow`: boolean
    - `className`: string
- `Popover.Arrow` - 화살표 (선택사항)
    - `className`: string

### 주요 기능

- Context를 통한 열기/닫기 상태 관리
- 자동 위치 계산 (충돌 방지)
- 트리거 근처 배치
- 외부 클릭 시 닫기

---

## Tooltip

### 설계 방향

요소에 마우스를 올렸을 때 추가 정보를 표시하는 단순한 UI로, **Radix UI**의 `@radix-ui/react-tooltip` 권장. **Compound Component 패턴** 채택하되, Context는 선택사항.

### 컴포넌트 구조

**Root Component**

- `Tooltip` (Root) - 툴팁 컨테이너
    - `delayDuration`: number (ms, 표시 지연 시간)
    - `skipDelayDuration`: number (ms)
    - `side`: 'top' | 'right' | 'bottom' | 'left'
    - `align`: 'start' | 'center' | 'end'
    - `sideOffset`: number

**Sub Components**

- `Tooltip.Trigger` - 툴팁 트리거
    - `asChild`: boolean
- `Tooltip.Content` - 툴팁 콘텐츠
    - `text`: string (필수)
    - `variant`: 'default' | 'dark' | 'light'
    - `size`: 'sm' | 'md' | 'lg'
    - `showArrow`: boolean
    - `className`: string

### 주요 기능

- 마우스 호버 시 표시
- 지연 시간 설정
- 자동 위치 계산
- 접근성 준수

---

## Toast

### 설계 방향

사용자에게 일시적 알림을 표시하는 컴포넌트로, 전역 상태 관리가 필요하여 **Compound Component 패턴**(Provider + Hook) 채택. Radix UI 대신 자체 구현 또는 sonner 라이브러리 활용.

### 컴포넌트 구조

**Provider Component**

- `Toast.Provider` - 전역 토스트 컨테이너
    - `position`: 'top-left' | 'top-center' | 'top-right' | 'bottom-left' | 'bottom-center' | 'bottom-right'
    - `duration`: number (ms, 기본 표시 시간)
    - `children`: ReactNode

**Hook**

- `useToast()` - 토스트 표시 Hook
    - 반환값: `toast()` 함수

**Toast Options**

- `toast()` 함수 인자
    - `title`: string
    - `description`: string
    - `icon`: ReactNode
    - `variant`: 'default' | 'success' | 'warning' | 'error' | 'info'
    - `duration`: number (ms)
    - `action`: { label: string, onClick: () => void }

### 주요 기능

- Provider를 통한 전역 관리
- useToast Hook으로 어디서든 호출
- 자동 사라짐 (duration)
- 액션 버튼 지원
- 여러 토스트 동시 표시

## 5) 페이지별 라우팅 전략

https://news.hada.io/topic?id=24100

위 내용을 참고해서 아래와 같은 원칙을 기준으로 URL 을 구성하고자 했습니다. 

### 원칙

1. Path = 리소스/섹션(계층), Query = 상태(필터/탭/정렬/페이지)
2. 공유했을 때 재현돼야 하는 상태만 URL로
3. 민감정보(토큰/PII)는 절대 URL 금지
4. 파라미터 이름은 자기설명적으로(나중에 로그/분석/캐시에서 그대로 쓰임)
5. 캐시 키 수를 제한: 캐싱이 필요한 페이지에는 URL/파라미터에 제한된 enum만 허용

## 6) 페이지별 렌더링 전략

| 페이지 | URL | 렌더링 방식 | 이유 | 호출 api |
| --- | --- | --- | --- | --- |
| 랜딩 (공개) | / | SSG | 정적 페이지, SEO 고려 필요 | - |
| 로그인 (공개) | /login | SSG | 정적 페이지 | - |
| 회원가입 (공개) | /signup | SSG | 정적 페이지 | - |
| 회원가입 시 약관 | /legal/terms | SSG | 정적 페이지 | - |
| 앱 설치 가이드 | /guide/install | SSG | 정적 페이지 | - |
| 온보딩 - 캐릭터 선택 | /onboarding/character | SSG | 정적 페이지 | - |
| 온보딩 - 설문 | /onboarding/survey | CSR | 서버에서 설문 데이터를 받아와서 보여주는 형식임 | get `/survey` |
| 메인 페이지 | /app | CSR | 개인화 페이지 | get `/users/me` |
| 설문 수정 | /app/survey/edit (말만 수정이지 재제출임) | CSR | 서버에서 설문 데이터를 받아와서 보여주는 형식임 | get `/survey` |
| 메인 - 로그 알람 확인 |  |  |  |  |
| 메인 - 알람 설정 | /app/settings/notifications | CSR | 개인화된 폼값 | get `/users/me/alarm-settings` |
| 메인 - 내 운동 플랜 | /app/plan | CSR | 개인화된 운동 플랜을 보여줌 | get `/users/me/routines` |
| 퀘스트 페이지 | /app/quests | CSR | 개인화된 퀘스트 성공 / 진행 여부를 보여줌 | get `/me/quests?is-completed={boolean}` |
| 리더보드 페이지 | /app/leaderboard | CSR | 내 화면 기준의 무한스크롤 | get `/users/rank?limit={limitNum}&cursor={cursorToken}` |
| 통계 페이지 | /app/stats | CSR | 개인화된 페이지 | get `/me/stats/summary` |
| 스트레칭 인식 화면 | /app/stretching | CSR | 개인화, 실시간 판정 페이지 |  |
| 개인 피드 페이지 (공개) | /u/[handle] | SSR(초기) + CSR(무한스크롤) | seo 가 필요 |  |
| 게시글 목록 페이지 (공개) | /posts | SSR(초기) + CSR(무한스크롤) | seo 가 필요 |  |
| 게시글 상세 페이지 (공개) | /posts/[postId] | on-demand ISR | seo 가 필요 |  |
| 게시글 작성 페이지 | /posts/new | SSG | 정적 페이지 |  |
| 게시글 수정 페이지 | /posts/[postId]/edit | SSG + CSR | 정적 페이지 |  |

## 7) 캐시 전략

고려해야할 캐시 레이어를 다음과 같이 분류했다. 

- 프레임워크 레벨에서의 캐시
- 브라우저 캐싱으로 캐시 제어
- 서버 인스턴스에서 캐시
- 중간 인프라를 통한 캐시

위와 같은 캐시 레이어가 우리 서비스에 동작한다는 것을 인지하고, 이를 바탕으로 적용 원칙을 고려하도록 한다. 

## 8) 상태 관리 전략

- 라이브러리를 사용해서 전역 상태를 관리하게 된다면, 아래의 컨벤션을 따른다. 이는 라이브러리 사용 시 협업 상황을 가정 시 set 로직이 흩어져 관리가 어렵고, provider 기반이 아니라 출처를 찾기 어렵다고 판단했기 때문이다.
    - 흐름 통제와 변경 이유 추적을 위해 단방향 flux 패턴을 준수하도록 노력한다.
        - 이를 위해 의도를 파악할 수 있는 액션 함수로만 상태 변경이 가능하도록 한다. (redux-like 스타일 가이드 참고) [https://zustand.docs.pmnd.rs/guides/flux-inspired-practice](https://zustand.docs.pmnd.rs/guides/flux-inspired-practice?utm_source=chatgpt.com)
        - slice pattern 을 도입하여 모듈화를 하여 도메인별로 해당 store 에 대한 소유권을 명확하도록 한다.
        - reduc devtools 로 변경 로그를 기록 하도록 한다.
        - 스토어는 직접 export 하지 않고, selector 훅만 export 하도록 하여 출처 추적을 용이하게 한다.
    - ui 공통 컴포넌트와 같은 경우 라이브러리에 의존하지 않도록 한다.
    - context api 사용 시 상태 간 의존이 발생하거나, provider 중첩 등과 같은 이슈가 있을 경우 라이브러리 도입을 고려한다.


### 기능별 상태관리 전략
- 유저 정보는 TanStack Query 캐시로 대체
- Access Token은 싱글톤 모듈로 관리
- 패키지는 상태관리 라이브러리와 독립시킬 수 있음
    - ⇒ 인증 상태는 주입받아서 사용하도록 할 것
- context api + useReducer
    - 복잡한 상태가 필요한 경우에만 xState 를 도입하도록 한다.
- 우리 프로젝트에서 전역 상태 관리가 필요한 부분 (예상) : 스트레칭 화면에서 단계별로 상태를 가져야 할 때.
    - 단계마다의 흐름을 통제해야 하는 복잡한 상태를 가져서 상태 관리의 필요성이 대두된다.
    - 스트레칭 화면에서 모든 컴포넌트가 공유해야 하는 상태 (ex. 타이머)
    
    ⇒ 해당 화면 부분은 mediapipe 사용으로 성능 최적화가 중요한 부분이다. 따라서 해당 부분은 리렌더링 최적화가 가능한 zustand 를 사용하도록 한다. 
    
    특히, 흐름 제어 통제는 복잡한 상태이기 때문에 액션 함수를 고도화해서 사용하도록 한다.

## 9) 라우트 가드 전략

두가지를 고려해서 라우트 가드 전략을 구성하고자 했다. 

- 로그인 회원이 비로그인 회원을 위한 페이지로 진입했을 경우
- 로그인 한 회원이 authorization 필요한 페이지에 진입 시 권한 체크를 위한 레이어를 두도록 한다.
    - 한 페이지에서 API 요청이 여러 개 터질 때도 권한 체크 → 필요 시 refresh → 그 다음 데이터 요청 순서를 레이어로 강제해서 효율적으로 만든다.
    - 동시에 만료/401이 터져도 refresh는 딱 1번만 나가야 한다.

## 로그인 회원의 비로그인 회원 페이지 진입

인증 처리는 아래와 같이 분류할 수 있다.

- getServerSideProps
- proxy.ts
- cdn 엣지 함수 redirect 사용
- api 함수 호출 시 가드

| 방식 | 실행 위치/타이밍 | “무엇을” 막을 수 있나 | 부하 |
| --- | --- | --- | --- |
| **CDN 엣지 함수 redirect 규칙** (CloudFront Functions / Lambda@Edge 등) | **CDN 엣지에서** 오리진(Next 서버) 가기 **전** | 페이지 진입 자체(HTML 요청)를 빠르게 redirect 가능 | Next 서버로의 부하 절감 가능 |
| **getServerSideProps** | **Next 서버(Node)에서** 페이지 만들기 전 (SSR 전) | **해당 페이지 렌더 자체**를 redirect/차단 가능 | **요청마다 SSR 비용이 들어서 비용이 꽤 듦** |
| **proxy.ts** (BFF/API proxy) | **CDN 통과 이후 Next 서버(Node)에서** SSG / SSR 처리 앞단에서 | **데이터/API 접근** 차단 가능 | 페이지 진입 자체는 못 막지만 SSG, SSR 앞단에서 api 통제가 가능 |

⇒

- 결론적으로, proxy.ts 로 SSG/SSR 앞단에서의 라우트 가드 (refreshtoken 있다면 /app/* 으로 리다리엑트)
- next.js 서버 진입을 막지 못해서 서버 부하를 고려해보고자 했지만, 해당 기능은 ssg / ssr 을 사용하는 페이지에서 로그인한 회원에 대해서 리다이렉트 경로를 설정하는 경우에 한한 것이기 때문에 차이가 없을 것이라고 예상했다.

## 권한 체크 가드

후보

1. bff 로 권한 체크 후 refresh 토큰 재요청하는 로직을 레이어로 분리
    - SOLID 원칙에 부함
    - 관심사 분리 가능
    - 보안 더 좋음
    - 프론트에와 백엔드 사이 bff 라는 인터페이스를 둬서 의존성 역전 원칙 적용 가능
2. getServerSideProps로 페이지 진입 시 권한 체크
    - 관심사 분리가 제대로 되지 않을 가능성
    - **보호 페이지에 들어가는 ‘모든 페이지 요청’마다** Next 서버가 SSR을 수행한다.
    - 인증 체크가 단순하더라도 “SSR 파이프라인” 자체가 포함되므로, **가벼운 API 프록시보다 무거운 편**이 된다.

bff 로 가려고 한다. 

### 트레이드 오프 조사

- Next 서버 부하 증가
    - next 서버가 api 트래픽도 받게 된다.

### 결론

- 어차피 “권한 보호 + refresh 단일화”를 하려면 어딘가 서버에서 오케스트레이션이 필요하다.
    
    그 장소를 각 페이지(gSSP)나 클라에 분산시키는 것보다, BFF로 중앙집중하는 게 운영 안정성이 높다. 
    
- 또한 불필요한 재시도/중복 refresh가 줄어들어서, 실질적으로는
    - 백엔드로 나가는 요청 수(중복 refresh, 실패 재요청)가 감소
    - 장애 상황(만료 시점/동시 요청)에서 트래픽 폭발을 막을 수 있음
        
        → 오히려 전체 부하를 줄일 수 있다. 
        

### 운영 방안

- refresh/Access 토큰을 HttpOnly 쿠키로 관리하도록 한다.
- proxy.ts 로 쿠키 유무로 리다이렉트 처리 후, 실제 인증 처리를 위해 단일 프록시로 bff 를 구성하도록 한다.
    - 중복 구현 제거: 인증/401 처리/refresh/에러 매핑 규칙이 API별로 반복되는 것을 방지한다.
    - 정책의 중앙집중: refresh 단일화, 재시도 1회, 로깅/관측을 단일 지점에서 강제한다.
    - 초기 생산성 + 확장성: 초기에는 단일 프록시로 빠르게 구축하고, 이후 집계/가공/캐시가 필요한 일부 API만 개별 엔드포인트로 분리하도록 한다.

### 아키텍처   
<img width="8192" height="100%" alt="Untitled diagram-2026-01-15-090806" src="https://github.com/user-attachments/assets/31021a2d-890e-4ceb-9ae0-ddb7c350d53b" />




### 특이사항 - Proxy.ts

- proxy.ts 는 middleware.ts 가 16버전에서 renamed 된 기능이다.
- 엣지 런타임이 아닌, node 런타임에서 동작하기 때문에 next 서버 진입은 막지 못한다는 것을 인지하고 개발을 진행한다.
- 이를 위해 middleware.ts 를 사용하는 15로 다운그레이드하지 않은 이유는, next.js 유지 보수 관점에서 없어진 기능을 사용하는 것은 지양하고자 했기 때문이다.



## 10) tanstack query 서버 상태 관리 전략

staleTime, gcTime, refetchOnFocus 정책에 관해서는 공통 정책을 우선적으로 정의하고, 도메인별로 override 하는 방식을 선택하고자 한다. 

참고 - https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults

### 기준

- **staleTime**: “얼마 동안 **신선한 데이터**로 볼 거냐(그 동안은 자동 refetch 안 함)”
- **gcTime**: “해당 쿼리를 **메모리에 얼마나 유지**할 거냐(화면 이탈 후에도 캐시 남김)”
- **refetchOnWindowFocus**: “앱으로 돌아왔을 때 **자동 동기화**할 거냐”
- **핵심 원칙**
    - **리스트/피드(무한스크롤)**: 포커스 때 refetch하면 스크롤/목록이 흔들려서 **OFF** + 수동 refresh/명시적 invalidate
    - **설정/내정보처럼 정확도가 중요한 것**: 포커스 refetch **ON**
    - **SSG/SSR로 내려받는 공개 페이지**: hydration 직후 쓸데없는 refetch 방지 위해 staleTime을 **0이 아닌 값**으로

### 공통 기본값

- `staleTime: 30_000` (30초)
- `gcTime: 10 * 60_000` (10분)
- `refetchOnWindowFocus: false` *(기본 OFF)*
- `refetchOnReconnect: true` (PWA/모바일 끊김 고려)
- `refetchOnMount: true`
- `retry: 1`
- `suspense`: 앱 전체 default로 켜기보단 **페이지 단위로 선택 적용**

# **이외 고려사항들 (Other Considerations) (Optional)**

### typescript interface 사용 전략

util type 관리 어떻게 할 것인지

### 모노레포 관리 정책

### FSD 관리 정책

barrel export 

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

모니터링 계획 (Sentry) 금요일 클라우드팀과 논의하기로 함

# **용어 정의 (Glossary) (Optional)**