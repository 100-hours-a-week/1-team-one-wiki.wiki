# **배경 (Background)**

- 프로젝트 목표 : 
유저에게 일관된 경험을 주기 위해 공통 디자인 시스템, layout을 기반으로 공통사항을 작성해보고자 한다.
유지보수가 용이하도록 프론트엔드 코드를 구성하도록 한다.
- 문제 정의:
- 가설 :
모노레포로 ui 패키지를 분리하여 디자인 시스템 관리
SOLID 원칙을 기반으로 프론트엔드 코드를 구성하도록 한다.
- 관련 자료

# **목표가 아닌 것 (Non-goals) (Optional)**

- 반응형 디자인
- 다크모드
- 모던 브라우저만 고려하도록 한다. (저사양 브라우저는 고려 x)

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 아키텍처 개요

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

### input

<img width="1412" height="1254" alt="image" src="https://github.com/user-attachments/assets/b63d1e53-768b-4713-8697-2ddf945557dc" />


label, view, with icon, helper text 관련하여 조합하여 사용이 가능

해당 부분은 prop 으로 처리 시 가독성, 사용성 측면에서 무리가 있을 것이라고 예상 

⇒ compound component 로 유저가 필요한 컴포넌트를 조합하여 사용할 수 있도록 한다. 

prop 으로 넘기는 방식과 달리 한눈에 어떤 컴포넌트를 사용하고 있는지 알 수 있어 dx 향상에 좋다고 판단. 

### Card

card 디자인 굉장히 다양 (사진 참고)   

<img width="266" height="1476" alt="image" src="https://github.com/user-attachments/assets/abd1fc17-83a5-469d-8a38-b27364656a82" />   

개별 요소와 같은 경우는 프리미티브 컴포넌트로 ui 패키지에 위치하도록 하고, compound 컴포넌트 패턴으로 필요한 컴포넌트를 조합하여 사용할 수 있도록 한다. 

대신, 카드 컴포넌트 종류를 

- QuestCard - 퀘스트 카드
- PostCard - 피드 카드
- StatusCard - 현재 상태 카드
- PlanCard - 운동 플랜 카드

라는 레시피 컴포넌트로 감싸 사용하도록 한다. 

이때, 레시피 컴포넌트는 ui 패키지에 위치하면 안된다. 

내부 구성은 다음과 같고, 이들을 레시피별로 조합하여 사용하도록 한다. 

<img width="1090" height="322" alt="image" src="https://github.com/user-attachments/assets/714558fd-a59a-4a43-9452-294650268e0b" />


### textarea

### button

### radio

### avatar

### badge

### progress

## 4) 공통컴포넌트 (UI 단위, 3을 조합하여 사용)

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
| 랜딩 (공개) | / | SSG | 정적 페이지
SEO 고려 필요 | - |
| 로그인 (공개) | /login | SSG | 정적 페이지 | - |
| 회원가입 (공개) | /signup | SSG | 정적 페이지 | - |
| 회원가입 시 약관 | /legal/terms | SSG | 정적 페이지 | - |
| 앱 설치 가이드 | /guide/install | SSG | 정적 페이지 | - |
| 온보딩 - 캐릭터 선택 | /onboarding/character | SSG | 정적 페이지 | - |
| 온보딩 - 설문 | /onboarding/survey | CSR | 서버에서 설문 데이터를 받아와서 보여주는 형식임 | get `/survey` |
| 메인 페이지 | /app | CSR | 개인화 페이지 | get `/users/me` |
| 설문 수정 | /app/survey/edit
(말만 수정이지 재제출임) | CSR | 서버에서 설문 데이터를 받아와서 보여주는 형식임 | get `/survey` |
| 메인 - 로그 알람 확인 |  |  |  |  |
| 메인 - 알람 설정 | /app/settings/notifications | CSR | 개인화된 폼값 | get `/users/me/alarm-settings` |
| 메인 - 내 운동 플랜 | /app/plan | CSR | 개인화된 운동 플랜을 보여줌 | get `/users/me/routines` |
| 퀘스트 페이지 | /app/quests | CSR | 개인화된 퀘스트 성공 / 진행 여부를 보여줌 | get
`/me/quests?is-completed={boolean}` |
| 리더보드 페이지 | /app/leaderboard | CSR | 내 화면 기준의 무한스크롤 | get 
`/users/rank?limit={limitNum}&cursor={cursorToken}` |
| 통계 페이지 | /app/stats | CSR | 개인화된 페이지
 | get
`/me/stats/summary` |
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

```vbnet
(0) Page / Route Request (HTML, JS, navigation)
Browser (route navigation / page request)
   │  0-1) GET /app (또는 /app/*)
   ▼
Next.js proxy.ts  (구 middleware.ts, Edge/Network Guard)
   │  0-2) 쿠키 기반 1차 가드 (가벼운 검사)
   │       - access/refresh 쿠키 존재 여부 등
   │       - 실패: /login 으로 redirect
   │       - 성공: 요청을 통과(continue)
   ▼
Next.js Pages Router (페이지 렌더/정적자산 응답)
   │  0-3) 페이지 로드 완료
   ▼
(1) Data Fetch (TanStack Query)
Browser (TanStack Query)
   │  1-1) GET /api/bff/todos
   ▼
Next.js Pages API (BFF: /pages/api/bff/[...path].ts)
   │  1-2) access cookie 확인 → Bearer로 변환하여 백엔드 호출
   │  1-3) 401이면:
   │        refresh 단일화(single-flight)
   │        → access 재발급(Set-Cookie)
   │        → 원요청 1회 재시도
   ▼
Backend API (real server, Authorization: Bearer)

```

### 특이사항 - Proxy.ts

- proxy.ts 는 middleware.ts 가 16버전에서 renamed 된 기능이다.
- 엣지 런타임이 아닌, node 런타임에서 동작하기 때문에 next 서버 진입은 막지 못한다는 것을 인지하고 개발을 진행한다.
- 이를 위해 middleware.ts 를 사용하는 15로 다운그레이드하지 않은 이유는, next.js 유지 보수 관점에서 없어진 기능을 사용하는 것은 지양하고자 했기 때문이다.

### 9) api 연동

### 10) 폼 처리 및 유효성 검증