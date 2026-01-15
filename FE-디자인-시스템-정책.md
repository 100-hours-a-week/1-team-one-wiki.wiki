# 디자인 시스템 개발 정책

## 1. 디자인 토큰 (Design Tokens) 정책

### 1.1 토큰 정의 원칙

- 모든 토큰은 `src/styles/tokens.css`에 중앙 집중 관리
- 토큰 생성 방식
    - 유틸리티 클래스 생성이 필요한 토큰 → `@theme`
    - 유틸리티에 매핑할 필요가 없거나(혹은 지원 네임스페이스 밖), 계산/조합이 필요한 토큰 → `:root`(일반 CSS 변수)

## 2. @apply 사용 정책

### 2.1 @apply 사용 기준

**@apply를 사용해야 하는 경우**

- 여러 컴포넌트에서 3회 이상 반복되는 패턴
- 복잡한 상태 조합 (hover, focus, active, disabled 등)
- 재사용 가능한 레이아웃 패턴
- Tailwind로 표현 불가능한 CSS 속성 조합

### 2.2 @apply 파일 구조

- `src/styles/components.css`에 모든 @apply 클래스 관리
- 카테고리별 주석으로 그룹화 (공통 패턴, 레이아웃 패턴, 상호작용 패턴)

## 3. CVA (Class Variance Authority) 정책

### 3.1 CVA 사용 기준

**CVA를 사용해야 하는 경우**

- 3개 이상의 variant가 있는 컴포넌트
- 조건부 스타일링이 필요한 UI 컴포넌트
- 디자인 시스템의 핵심 컴포넌트 (Button, Card, Input 등)
- compound variants가 필요한 복잡한 스타일 조합

### 3.2 CVA 표준 구조

**필수 구성 요소**

1. Base styles (항상 적용)
2. Variants 정의
3. Compound variants (선택)
4. Default variants
5. TypeScript 타입 추출 (`VariantProps`)

## 4. Z-Index 토큰 설계 원칙

- Z-index는 **절대값이 아닌 상대적 레이어 시스템**으로 관리

변수로 기본값을 정의

- `base: 0`
- `above: 1`
- `below: -1`

그 다음 레이어들을 정의.

- `dropdown: 100`
- `sticky: 200`
- `modal: 2100`
- `toast: 4100`

그리고 이들을 조합해서 tailwind config 에 설정해두고 사용하도록 한다.

- `dropdownAbove = dropdown + above`
- `dropdownBelow = dropdown + below`