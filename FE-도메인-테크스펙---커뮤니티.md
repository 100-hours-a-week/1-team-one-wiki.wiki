# **배경 (Background)**

### 프로젝트 목표 (Objective)

로그인 여부와 관계없이 누구나 “운동 모먼트” 콘텐츠를 **빠르게 탐색**하고, 로그인 사용자는 **정책이 명확한 작성 UX**로 운동 기록을 부담 없이 공유할 수 있게 한다. 공개 페이지 특성을 살려 **검색/목록/상세의 초기 체감 속도**를 확보하고, 이미지·태그·좋아요 같은 상호작용은 **일관된 정책과 안정적인 에러 처리**로 신뢰도를 높인다.

### 핵심 결과 (Key Result)

- **KR1:** 운동 모먼트 **목록/상세의 초기 진입 체감** 개선(스켈레톤/대표 이미지/캐러셀 지연 로딩 등으로 “빈 화면 시간” 최소화)
- **KR2:** 작성 플로우에서 **정책 위반 입력(태그 규칙/이미지 제한/공백 제출 등)으로 인한 실패율 감소**
- **KR3:** 좋아요 토글을 **즉시 UI 반영(optimistic)** 하되, 실패 시 **롤백+토스트**로 정합성/신뢰도 확보
- **KR4:** 태그 기반 검색을 통해 사용자가 원하는 운동 기록을 **빠르게 재탐색**(검색 토큰화/고정 검색바/동일 UI 유지)

### 문제 정의 (Problem)

- **공개 페이지의 성능/렌더링 요구:** 비로그인 사용자도 접근하는 공개 영역이라, 목록/상세가 느리면 즉시 이탈로 이어진다. 특히 이미지(최대 10장)와 무한스크롤은 네트워크/디바이스 환경에 따라 체감 차이가 커서 **로딩 상태 설계**가 필수다.
- **작성 UX의 정책 복잡도:** 제목/본문 글자수 제한, 태그의 허용 문자·길이·개수·변환 규칙, 이미지 확장자/용량/개수/정렬/썸네일 규칙이 많다. 정책이 많을수록 사용자는 실수하기 쉬워서, **입력 단계에서 즉시 피드백(툴팁/토스트/alert)** 이 없으면 서버 에러로 이어지고 경험이 깨진다.
- **이미지 처리의 비용:** 다양한 확장자 허용(jpg/png/webp/gif/heic) + 최대 10장 + 10MB 제한 + 드래그로 순서 변경은 프론트에서 처리 비용이 크다. 무거운 기능을 한 번에 로드하면 번들/메모리/렌더링 부담이 커진다.
- **검색/탐색의 일관성:** 태그 검색은 입력 규칙(# 기반 토큰화, 최대 5개, 중복 금지 등)이 있어서, 검색 UI가 흔들리거나 상태가 초기화되면 사용자는 “검색 결과가 어디 갔지?” 같은 혼란을 겪는다.
- **좋아요의 즉시성 vs 정합성:** 좋아요는 즉시 반응해야 만족감이 있는데, 네트워크 실패 시 사용자에게 왜 원복됐는지 명확히 알려주지 않으면 신뢰도가 떨어진다.

### 가설 (Hypothesis)

공개 페이지(목록/상세)는 **초기 렌더링을 가볍게 유지**하고(이미지/캐러셀/드래그 기능은 지연 로딩), 목록은 **스켈레톤 + 무한스크롤 상태 UI**로 탐색 흐름을 끊지 않도록 하면 이탈이 줄어들 것이다. 

작성 페이지는 태그/이미지 정책을 **입력 단계에서 즉시 검증**(툴팁/토스트/alert)하고, 서버 400 응답은 **정책 메시지를 그대로 전달**해 사용자가 원인을 즉시 이해하게 하면 작성 실패율이 감소할 것이다. 

또한 좋아요는 optimistic 업데이트 + 실패 롤백을 표준화하면 상호작용 만족도를 유지하면서 정합성을 보장할 수 있다.

# **목표가 아닌 것 (Non-goals) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.
- 프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
</aside>

- 유저 팔로우 기능은 고려하지 않는다.
- 댓글 달기 기능은 고려하지 않는다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프론트엔드 구현을 위한 구체적인 기술 계획과 구조를 설명합니다.
- 주요 페이지/컴포넌트 구조, 상태 관리 전략, 컴포넌트 설계, API 연동 방식, 비동기처리, SSR 적용범위 등을 명시하여 개발의 방향성을 제시하고 코드의 일관성을 유지합니다.
</aside>

## 1) 라우트 + 상태 전이

### Public (비로그인도 접근)

- **`/moments`** : 운동 모먼트 목록(무한스크롤 + 태그검색)
- **`/moments/[postId]`** : 게시글 상세

### Auth required (로그인 필요)

- **`/moments/new`** : 게시글 작성
- **`/moments/[postId]/edit`** : 게시글 수정
    - 단, **작성자만 접근/노출**(상세에서 수정/삭제 버튼도 작성자만)

### 상태 전이(주요 플로우)

- 푸터 “운동 모먼트” 탭 → `/moments`
- `/moments` 카드 클릭 → `/moments/[postId]`
- 상세에서 태그 클릭 → `/moments?tags=%23오운완,%23스트레칭` (검색 상태 유지)
- 상세에서 작성자 클릭 → 개인피드로 이동
- `/moments`에서 “작성” 플로팅 버튼 → 로그인 상태면 `/moments/new`, 아니면 `/login` (+redirect=`/moments/new`)
- 상세에서 삭제 → 확인 모달 → 성공 시 `/moments`로 이동

---

## 2) 렌더링 전략(SSG/ISR vs CSR)

### `/moments` (목록, 공개)

- **SSG/ISR로 “페이지 셸(레이아웃/검색바/스켈레톤)”** 먼저 빠르게 렌더
- 실제 게시글 리스트는 **CSR에서 TanStack Query infiniteQuery로 무한스크롤**
- 이유: 목록은 공개라 초기 진입속도/SEO 이점 + 무한스크롤은 클라 상호작용 중심이라 CSR이 자연스러움

### `/moments/[postId]` (상세, 공개)

- **ISR로 기본 컨텐츠를 프리렌더**
- 좋아요 토글/작성자 전용 버튼 노출 같은 상호작용은 **CSR에서 덮어쓰기**
- soft delete 특성상 “없는 글”은 404로 전환(공통 에러 정책)

### `/moments/new`, `/moments/[postId]/edit` (작성/수정, 로그인 필요)

- **CSR**

---

## 3) API 매핑

### 목록/상세

- `GET /posts?limit=&cursor=&tags=` → `/moments` 무한스크롤 데이터 소스
- `GET /posts/{postId}` → `/moments/[postId]`

### 작성/수정/삭제

- `POST /posts` → `/moments/new` 등록
- `PATCH /posts/{postId}` → `/moments/[postId]/edit` 저장
- `DELETE /posts/{postId}` → 상세 “삭제” 확인 후 수행(성공 시 목록으로)

### 좋아요

- `POST /posts/{postId}/likes` → 상세/목록 공통 토글(optimistic update)

### 이미지 업로드 준비(프리사인/업로드 URL)

- `GET /posts/image-url` → 업로드 URL 발급(“presignedURL” 형태)

> 정책 반영 포인트
> 
- “확장자 불일치/유효성 위반”은 서버 400 + 서버 사유를 **alert**로 노출
- 삭제는 soft delete(서버 정책) + 태그/좋아요는 즉시 hard delete(서버 정책) → 삭제 성공 후 목록/상세 캐시 정리

---

## 4) 페이지별 요구사항을 UI/상태/예외 정리

### A. `/moments/new` (작성)

### 폼 필드 규칙

- 제목: max 50, 초과 입력 불가, `n/50`
- 본문: max 500, 이모지 가능, 초과 입력 불가, `n/500`
- 태그:
    - `#xxx` 입력 후 **스페이스바** → 태그 확정
    - 태그 1개 max 10자, 공백 불가, 이모지 불가
    - 특수문자 `_`만 허용, 단 **앞/뒤**에는 `_` 불가
    - 최대 5개, 이후 추가 입력 불가
    - i 버튼 툴팁으로 정책 설명
    - 잘못된 태그 입력 시 toast error(예: “00이 포함되면 안돼요!”)
- 이미지:
    - 파일 선택으로 추가
    - accept: `jpg/jpeg, png, webp, gif, heic/heif`
    - 최대 10장, 각 10MB 제한(초과 시 alert)
    - 4장 이상이면 슬라이드/리스트로 미리보기
    - x로 삭제, drag&drop reorder
    - 1번 이미지가 썸네일
    - 서버 저장은 webp 변환(클라에서 변환하거나 서버가 변환해도 정책 충족)

### 등록 버튼 활성화

- 제목/본문이 각각 “1글자 이상”이면 활성화
- 단, 공백만 입력 같은 케이스는 서버 400 → **서버 메시지 alert**

---

### B. `/moments/[postId]` (상세)

### 표시

- 제목, 프로필 이미지, 작성자명/레벨, 연속 스트레이트 일수, 작성 시간(상대시간 정책)
- 이미지 최대 10장 캐러셀(좌우 버튼)
- 태그 최대 5개(클릭 시 `/moments` 검색으로)
- 좋아요 수 표기 규칙(K/M 축약)

### 동작

- 작성자 영역 클릭 → 작성자 페이지로 이동
- 작성자만:
    - 수정 → `/moments/[postId]/edit`
    - 삭제 → 모달 → 확인 시 DELETE → `/moments`

---

### C. `/moments` (목록 + 태그 검색 + 무한스크롤)

### 검색 UX(태그 토큰화)

- 입력 중 `#` 기반으로 토큰 생성
- 공백 입력 시 직전 토큰 확정
- `#오운완` → `x오운완`처럼 내부 토큰 모델로 관리(너 정책)
- 태그 허용 문자: 한글/영문/숫자/`_`
- max 10자, max 5개, 중복 무시
- Enter/돋보기 클릭으로 검색 실행
- 스크롤 중에도 검색바는 상단 고정

### 리스트 UX

- 정렬 기본 최신순
- 초기 10개, page size 10
- 로딩: 스켈레톤 카드
- 결과 없음: “검색 결과가 없어요”
- 오류: 재시도 버튼

### 카드 구성

- 상단 작성자 요약(프로필/스트릭/레벨/작성자/상대시간)
- 제목 1줄 + 본문 2줄 미리보기(말줄임)
- 대표 사진(없으면 텍스트 레이아웃)
- 태그 표시(최대 5)
- 좋아요 토글(즉시 UI 반영 + 실패 시 롤백 + 토스트)

---

## 5) 상태 관리(서버 상태 vs UI 상태) — TanStack Query + 최소 로컬 상태

### React Query 키

- `['moments', { tags, sort }]` : 목록(infinite)
- `['moment', postId]` : 상세
- `['moment-like', postId]` : 좋아요 상태(옵션)

### 좋아요 optimistic update

- 목록/상세 둘 다에서:
    - `onMutate`에서 캐시를 먼저 토글(+/- count)
    - 실패 시 롤백 + 토스트 “잠시 후 다시 시도해주세요”
    - 성공 시 서버값으로 최종 동기화 (setQueryData)

---

## 6) React Hook Form 사용

작성/수정 폼은 섹션이 많고(제목/본문/태그/이미지/푸터버튼), 내부 컴포넌트로 쪼개기 쉽기 때문에: **FormProvider + useFormContext 사용**

- 상위: `useForm({ resolver: zodResolver(schema), mode: 'onChange' })`
- 하위 섹션 컴포넌트(TitleField, BodyField, TagInput, ImagePicker 등): `useFormContext()`로 register/control 접근
- 장점: props drilling 제거 + 유효성/에러/submit 상태를 한 곳에서 일관 관리

### RHF 기능 매핑

- `register` + `maxLength` + 커스텀 `validate`
    - 제목/본문: 글자수 제한 + “공백만” 같은 사전 방지 가능(그래도 서버 400 케이스는 alert 유지)
- `watch/useWatch`
    - `n/50`, `n/500` 카운터 실시간 반영
- `setError`
    - 서버가 “필드별 에러”로 내려주는 경우(회원가입처럼)와 동일하게, **작성 폼도 확장 가능**
- `useFieldArray`
    - 태그 배열 관리(추가/삭제/중복 방지)
    - 이미지도 “순서가 중요”해서 배열 모델이 잘 맞음(드래그&드롭 reorder와 궁합 좋음)
- `Controller`
    - 커스텀 입력(UI 라이브러리, drag&drop, 파일 입력) 연결할 때

## 7) 컴포넌트

## `MomentEditorForm` (MOMENT_FEED-003 작성/수정)

- **개요**
    - **역할**: 제목/본문/태그/이미지 입력 + 정책 강제 + 등록 버튼 활성화
- **Props & Interface**
    
    ```tsx
    interfaceMomentEditorValues {
    	title:string;// max 50
    	body:string;// max 500 (emoji OK)
    	tags:string[];// max 5, each max 10, 규칙 적용
    	images: {id:string;file:File;previewUrl:string }[];// max 10
    }
    
    interfaceMomentEditorFormProps {
    	mode:'create' |'edit';
    	defaultValues?:Partial<MomentEditorValues>;
    	onSubmit:(values:MomentEditorValues) =>Promise<void>;
    	isPending?:boolean;
    }
    
    ```
    
- **내부 상태 & 이벤트**
    - **RHF 상태**
        - `register` + `maxLength`로 제목/본문 제한
        - `watch('title')`, `watch('body')`로 글자수 카운터 계산
        - `useFieldArray`로 `images` 관리(삭제/순서변경)
    - **로컬 UI 상태**
        - 태그 입력 draft(`tagDraft`)
        - 이미지 슬라이더 모드 여부(4장 이상)
    - **이벤트**
        - 태그: 스페이스바로 확정, 규칙 위반 시 toast
        - 이미지: accept 필터 + 10MB 초과 시 alert + drag&drop reorder
        - 등록 버튼: title/body가 trim 후 1글자 이상일 때만 활성
        - 서버 400: 사유를 alert로 노출
- **사용 예시**
    
    ```tsx
    <MomentEditorForm mode="create" onSubmit={createMoment} isPending={mutation.isPending} />
    ```
    
- **엣지 케이스**
    - drag&drop / carousel / image 변환 로직은 무거워질 수 있음 → 해당 영역 컴포넌트 **dynamic import** 후보

---

## `MomentInfiniteFeed` (MOMENT_FEED-001 목록)

- **개요**
    - **역할**: 카드 리스트 무한 스크롤 + 상태 UI(스켈레톤/없음/오류)
- **Props & Interface**
    
    ```tsx
    interfaceMomentSummary {
    	id:string;
    	title:string;
    	bodyPreview:string;
    	thumbnailUrl?:string;
    	tags:string[];
    	author: {id:string;nickname:string;level:number;streakDays:number;avatarUrl?:string };
    	createdAt:string;
    	likeCount:number;
    	likedByMe?:boolean;
    }
    
    interfaceMomentInfiniteFeedProps {
    	fetchPage:(cursor:string |null) =>Promise<{items:MomentSummary[];nextCursor:string |null;hasNext:boolean }>;
    	onClickMoment:(id:string) =>void;
    }
    ```
    
- **내부 상태 & 이벤트**
    - `useInfiniteQuery` + sentinel(IntersectionObserver)
    - 카드 로딩: 스켈레톤
    - 좋아요 토글은 카드 내부에서 optimistic update(실패 시 롤백+토스트)
- **사용 예시**
    
    ```tsx
    <MomentInfiniteFeed fetchPage={fetchMoments} onClickMoment={(id) => router.push(`/moments/${id}`)} />
    ```
    
- **엣지 케이스**
    - 리스트가 매우 길어지면 가상화 고려(하지만 이미지가 섞이면 구현 난이도↑)

---

## `MomentDetailView` (MOMENT_FEED-002 상세)

- **개요**
    - **역할**: 상세 정보 + 캐러셀 + 태그 클릭 검색 리다이렉트 + 작성자면 수정/삭제
- **Props & Interface**
    
    ```tsx
    interfaceMomentDetail {
    	id:string;
    	title:string;
    	body:string;
    	imageUrls:string[];
    	tags:string[];
    	author: {id:string;nickname:string;level:number;streakDays:number;avatarUrl?:string };
    	createdAt:string;
    	likeCount:number;
    	likedByMe?:boolean;
    	isMine:boolean;
    }
    
    interfaceMomentDetailViewProps {
    	data:MomentDetail;
    	onClickAuthor:(authorId:string) =>void;
    	onClickTag:(tag:string) =>void;
    	onToggleLike:() =>Promise<void>;
    	onEdit?:() =>void;
    	onDelete?:() =>void;
    }
    ```
    
- **내부 상태 & 이벤트**
    - 캐러셀 현재 index: 로컬 state
    - 좋아요: optimistic update + 실패 롤백 토스트
    - 삭제: 모달 열림/닫힘 로컬 state
- **사용 예시**
    
    ```tsx
    <MomentDetailView
      data={moment}
      onClickAuthor={(id) => router.push(`/users/${id}`)}
      onClickTag={(t) => router.push(`/moments?tags=${encodeURIComponent(t)}`)}
      onToggleLike={toggleLike}
      onEdit={() => router.push(`/moments/${moment.id}/edit`)}
      onDelete={openDeleteModal}
    />
    
    ```
    
- **엣지 케이스**
    - 좋아요 수 표기(1K/1.1K/1M…)는 UI 유틸 함수로 분리 추천
    - 이미지 로딩 실패 fallback 필수

---

## `MomentTagSearchBar` (목록 상단 고정 검색)

- **개요**
    - **역할**: `#태그` 토큰화 입력 + Enter/돋보기 검색 실행 + 토큰 제거
- **Props & Interface**
    
    ```tsx
    interfaceMomentTagSearchBarProps {
    	tags:string[];// 현재 검색 태그들
    	onChangeTags:(tags:string[]) =>void;
    	onSearch:() =>void;// 엔터/돋보기 트리거
    }
    
    ```
    
- **내부 상태 & 이벤트**
    - draft 입력 텍스트 로컬 state
    - 공백 입력 시 직전 토큰 태그 확정
    - 태그 규칙(한글/영문/숫자/_ 10자, 최대 5, 중복 금지)
    - 스크롤 중에도 고정(페이지 레이아웃 책임)
- **사용 예시**
    
    ```tsx
    <MomentTagSearchBar tags={tags} onChangeTags={setTags} onSearch={refetch} />
    
    ```
    
- **엣지 케이스**
    - `#` 없이 입력된 토큰은 검색에서 무시

---

# **이외 고려사항들 (Other Considerations) (Optional)**

## 함께 논의하고 싶은 내용 (Open Questions) (Optional)