# CI 도입 배경
## 1. CI 필요성 및 도입 배경
### 1.1 현재 프로젝트 개요
본 프로젝트는 프론트엔드(Next.js), 백엔드(Spring Boot), AI 서버(FastAPI)로 구성되어 있으며, MVP 단계에서 BigBang 수작업 배포 방식을 채택하여 빠른 기능 검증과 MVP 서비스 출시에 집중해왔습니다.

### 1.2 기존 방식의 한계
- 코드 품질 관리: 린트, 단위 테스트 등이 일관되게 수행되지 않아 코드 병합 이후에야 오류 발견
- 테스트 누락으로 인한 배포 리스크: 수동으로 테스트를 수행해 테스트 누락으로 인한 기능 불안정성 발생
- 협업 및 가시성 부족: 누가 언제 어떤 코드 배포했는지 추적이 어렵고 배포 실패 시 원인 파악에 시간 소요
- 휴먼 에러 발생 가능성: 수작업으로 인한 배포 스크립트 명령어 오타, 환경변수 설정 누락등의 리스크 존재

### 1.3 CI 도입 필요성
- 배포 주기 단축 및 품질 유지
  - 자동화된 검증 체계 구축: PR 생성/업데이트 시 자동으로 린트, 단위 테스트, 빌드 검증 수행
  - 지속적 통합 문화 정착: 작은 단위로 자주 통합함으로써 충돌과 통합 비용 최소화
- 롤백 및 이력 추적 체계화
  - Git 기반 버전 관리 체계 확립: 각 커밋마다 CI 파이프라인 실행 이력이 남아 배포 시점 추적 용이
  - GitHub Commit Hash 및 Tag를 기준으로 언제든 이전 안정 버전으로 롤백 가능
- 개발 생산성 및 협업 효율 향상
  - 수동 배포 작업(빌드, 전송, 재시작)을 자동화하여 개발자는 기능 개발에 집중
- 향후 확장 가능성 확보
  - CI가 안정화되면 자동 배포 파이프라인(CD) 구축 용이

<br/>


## 2. CI 도구 선택 및 이유
### 최종 선정 도구 - GitHub Actions
### 선정 이유
- 이미 GitHub 기반 저장소 사용 중 이므로 별도 플랫폼 연동 없이 CI를 바로 구성 가능
- YAML 기반 설정 방식 으로 러닝커브가 낮고, 설정이 직관적이며 빠르게 테스트 가능
- Node.js(Next.js), Java(Spring Boot), Python(FastAPI) 등 다양한 런타임 환경을 공식적으로 지원 하며, 커뮤니티 제공 액션(마켓 플레이스)도 풍부
- 워크플로우를 브랜치 및 Pull Request 이벤트 기반으로 세밀하게 트리거 가능
- GitHub 내부에서 테스트 결과 확인, PR 승인 차단 등 다양한 개발 흐름과 연계 가능
- Jenkins와 달리 서버 유지보수, 보안 패치등의 운영 부담 없음

### 다른 후보군
비교 항목 | GitHub Actions | GitLab CI | Jenkins
-- | -- | -- | --
설정 복잡도 | 낮음 (YAML 기반) | 중간 (쉘 스크립트 기반) | 높음 (UI + Groovy/Pipeline)
GitHub 통합 | 네이티브 통합 | Webhook 연동 필요 | Webhook/Plugin 연동 필요
인프라 관리 | 완전 관리형 (Hosted Runner) | 자체 호스팅 또는 관리형 | 자체 서버 구축 및 관리 필요
러닝 커브 | 낮음 | 중간 | 높음
확장성 | Marketplace 액션 풍부 (수천 개) | 제한적 | Jenkins Plugin 생태계 방대
비용 | Public: 무료<br/>Private: 2,000분/월 무료 | Public: 무료<br/>Private: 400분/월 무료 | 서버 운영 비용 발생 
멀티 런타임 지원 | Node.js, Java, Python 등공식 지원 우수 | 동일하게 지원 | 동일하게 지원
PR/브랜치 연동 | 네이티브 지원 (Status Check) | Merge Request 연동 | 별도 설정 필요
알림 연동 | GitHub 알림 + 외부 연동 용이 | GitLab 알림 + 외부 연동 | 플러그인 설치 필요
테스트 결과 시각화 | GitHub UI 내 통합 표시 | GitLab UI 내 통합 표시 | Jenkins UI (별도 접속)


<br/>


## 3. CI 도입 후 기대 효과
### 도입 전 vs 도입 후 비교

항목 | 도입 전 (수작업 배포) | 도입 후 (CI 적용)
-- | -- | --
배포 소요 시간 | 20~25분 (수동 빌드, 전송, 테스트) | 5~10분 (자동 빌드, 테스트)
코드 품질 검증 | 수동 린트, 테스트 누락 가능 | 자동 린트, 테스트, 빌드 검증
테스트 커버리지 | 개발자 재량 (불완전) | PR마다 필수 실행
배포 실패 시 대응 | 15~30분 (수동 롤백) | 5분 이내 (Git 태그 기반 자동 롤백)
협업 가시성 | 낮음 (개인 작업 위주) | 높음 (PR Status Check, Discord 알림)
휴먼 에러 | 높음 (명령어 오타, 환경변수 누락) | 최소화 (자동화된 워크플로우)
통합 주기 | 불규칙 (수일~수주) | 지속적 (매 커밋/PR마다)

### 구체적 기대 효과
- 빌드 및 테스트 자동화
  - PR 생성/업데이트 시 자동으로 린트, 단위 테스트, 빌드 검증 수행
  - 통합 오류를 사전에 발견하여 품질 안정성 향상
- 개발 생산성 향상
  - 수동 배포 시간 60% 이상 감소 (25분 → 10분)
  - 개발자가 배포보다 기능 개발에 집중할 수 있는 환경 조성
  - 긴급 배포(Hotfix) 시에도 자동화된 검증으로 안정성 확보
- 빠른 피드백 루프
  - 커밋 후 5~10분 내 빌드/테스트 결과 확인
  - 문제 발생 시 즉시 수정 가능 (버전 추적으로 인한 롤백 용이)
  - 통합 주기 단축으로 충돌 최소화

--- 

<br/>

# CI 파이프라인 설계
## 1. 브랜치 전략 및 CI 트리거
### 1.1 브랜치 전략 개요
본 프로젝트는 간소화된 Git Flow 전략을 채택하여, 소규모 팀 구조에 최적화된 브랜치 관리 체계를 구축합니다.   
기존 Git Flow를 참고하되 Release 브랜치를 생략하여 복잡도를 낮추고, PR 기반 워크플로우를 통해 안전한 코드 통합을 지향합니다.

### 1.2 브랜치 전략 선택 배경
- **개발팀 구조**: 백엔드 1명, 프론트엔드 1명, AI 서버 1명으로 구성된 멀티 레포지토리 환경
- **개발 특성**: 각 개발자가 독립적인 저장소에서 작업하는 1인 체제
- **환경 구성**: Dev 브랜치에서 자체적으로 기능 통합 및 QA 수행 가능
- **Release 브랜치 생략 이유**:
    - Dev 브랜치에서 충분한 검증 가능
    - 소규모 팀에서 별도 Release 브랜치는 관리 오버헤드 증가
    - Dev 테스트 완료 후 Main으로 직접 병합하는 것이 효율적

### 1.3 브랜치 구조 및 역할

<img width="700" height="374.1" alt="CICD브랜치 전략 drawio" src="https://github.com/user-attachments/assets/6345b8a7-7c2e-4950-a4f1-1810ee6f69f4" />

   
<br/>

| 브랜치 이름 | 용도 | 병합 대상 | 브랜치 생성 기준 | CI 트리거 |
|------------|------|----------|----------------|----------|
| **`main`** | 운영 배포 기준 브랜치<br/>(Production 환경) | - | - | `pull_request`<br/>(develop → main, hotfix → main ) |
| **`develop`** | 개발 통합 및 QA 브랜치<br/>(개발/테스트 환경) | `main` | `main` | `pull_request`<br/>(feature → develop, hotfix → develop) |
| **`feature/*`** | 기능 개발 브랜치<br/>예: `feature/user-auth` | `develop` | `develop` | `push` |
| **`hotfix/*`** | 운영 긴급 버그 수정 브랜치<br/>예: `hotfix/login-bug` | `main` + `develop` | `main` | - |

### 1.4 PR 기반 워크플로우 채택 이유 
본 프로젝트는 `push` 이벤트 대신 `pull_request` 이벤트만 사용하여 CI/CD를 트리거한다.

**선택 근거:**
- **안전성 강화**: Branch Protection Rules를 통해 직접 push 차단
- **명확한 배포 시점**: PR Merge = 배포 승인으로 명확한 의사결정 지점 확보
- **추적 용이성**: 모든 변경사항이 PR 번호로 추적 가능
- **조건부 실행 가능**: `types`와 `if` 조건문으로 CI/CD 세밀하게 제어
```yaml
# Push 대신 Pull Request 사용
on:
  pull_request:
    types: [opened, synchronize, closed]
    branches: [dev, main]

jobs:
  ci:
    if: |
      github.event.action == 'opened' || 
      github.event.action == 'synchronize'
  
  cd:
    if: github.event.pull_request.merged == true
```

---
<br/>

## 2. CI 파이프라인 흐름 및 실행 정책
### 2.1 CI 파이프라인 다이어그램
- 아래 다이어그램은 PR 기반 CI 파이프라인의 전체 흐름을 나타냅니다.

```mermaid
flowchart TD

    classDef trigger fill:#4f46e5,stroke:#4338ca,stroke-width:2px,color:#ffffff,rx:10,ry:10;
    classDef process fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#1f2937,rx:5,ry:5;
    classDef decision fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#1f2937,rx:5,ry:5;
    classDef storage fill:#f3f4f6,stroke:#6b7280,stroke-width:2px,stroke-dasharray: 5 5,color:#1f2937,rx:5,ry:5;
    classDef fail fill:#fef2f2,stroke:#ef4444,stroke-width:2px,color:#991b1b,rx:5,ry:5;
    classDef success fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#065f46,rx:10,ry:10;


    %% --- [다이어그램 구조] ---
    %% 1. Feature Branch Flow (Push)
    subgraph Feature_Flow ["Feature Branch (Push)"]
        direction TB
        A(["Push to feature"]) --> B["Checkout Code"]
        B --> C{"Lint Check"}
        
        C -- Fail --> D["CI Fail / Notify Dev"]
        C -- Pass --> E["End / Fast Feedback"]
        
        note1["ESLint, Checkstyle, Flake8"] -.-> C
    end

    %% 2. Develop / Main Branch Flow (PR)
    subgraph PR_Flow ["Develop / Main Branch (PR)"]
        direction TB
        F(["PR Open / Sync"]) --> G["Checkout Code"]
        G --> H{"1. Lint Check"}
        
        H -- Fail --> Fail_End["PR Blocked"]
        H -- Pass --> I{"2. Build & Compile"}
        
        I -- Fail --> Fail_End
        I -- Pass --> J{"3. Test Unit/Integ"}
        
        J -- Fail --> Fail_End
        J -- Pass --> K["4. Artifact Upload"]
        
        K --> L[("GitHub Artifacts")]
        L --> Success_End["CI Success / Merge Ready"]
        
    end

    %% --- [연결 및 스타일 적용] ---
    
    Feature_Flow -.-> F

    %% 클래스 할당
    class A,F trigger;
    class B,G,K process;
    class C,H,I,J decision;
    class L storage;
    class D,Fail_End fail;
    class E,Success_End success;

    %% --- [서브그래프(카드) 스타일: 흰색 배경 + 둥근 모서리 + 그림자 효과(획)] ---
    style Feature_Flow fill:#ffffff,stroke:#e5e7eb,stroke-width:3px,rx:20,ry:20,color:#374151
    style PR_Flow fill:#ffffff,stroke:#e5e7eb,stroke-width:3px,rx:20,ry:20,color:#374151
```



### 2.2 파이프라인 개요
CI 파이프라인은 코드 품질 검증과 통합 안정성 확보를 목적으로 합니다. <br/>
Lint → Build → Test → Artifact Upload 순서로 진행되며, 모든 단계 통과 시에만 PR 병합이 가능합니다. 

#### 빌드 산출물 저장 전략
현재 단계에서는 GitHub Artifacts를 사용하여 빌드 산출물을 저장합니다.<br/>
선택 배경:
- 현재 단순한 인프라 구조: SSH 기반 GCP 단일 인스턴스로 수동 배포
- CI/CD 통합 고려: 향후 CD 파이프라인 구축 시 동일 워크플로우 파일에서 Artifacts를 다운로드하여 배포
- 간편한 접근: GitHub Actions 내장 기능으로 별도 인증 불필요

> 향후 확장 계획<br/>
> 컨테이너 기반 배포로 전환 시점에는 도커 이미지 저장을 GCS/AR과 같은 외부 서비스를 사용해 저장할 예정입니다.


#### 1) Lint (코드 품질 검증)

- 실행 시점: 가장 먼저 실행 (빠른 실패 전략)
- 도구: ESLint (Next.js), Checkstyle (Spring Boot), Flake8 (FastAPI)
- 목적: 코드 스타일 규칙 위반을 조기 발견하여 불필요한 빌드/테스트 방지
- 실패 시: 즉시 파이프라인 중단, PR 병합 차단

#### 2) Build (컴파일 및 산출물 생성)

- 실행 시점: Lint 통과 후
- 작업 내용:
  - 의존성 설치 (npm ci, gradle build, pip install)
  - 컴파일 및 빌드 검증
  - 배포 가능한 산출물 생성
- 목적: 코드가 정상적으로 빌드 가능한지 검증
- 실패 시: 파이프라인 중단, PR 병합 차단

#### 3) Test (기능 검증)
- 실행 시점: Build 통과 후
- 작업 내용:
  - Unit Test 실행 (Jest, JUnit, Pytest)
  - Integration Test 실행 (선택적)
- 목적: 코드 변경이 기존 기능을 손상시키지 않는지 검증
- 실패 시: 파이프라인 중단, 테스트 실패 원인 수정 필요, PR 병합 차단

#### 4) Artifact Upload (산출물 저장)

- 실행 시점: Test 통과 후
- 작업 내용:
  - GitHub Artifacts에 빌드 산출물 업로드
- 목적: CD 단계에서 동일 산출물 재사용, 빌드 재현성 확보
- 보관 기간: 90일 (GitHub 기본 정책)

<br/>

### 2.3 PR 발생 시 공통 CI 흐름
- Trigger
  - `develop`, `main` 브랜치 대상으로 Pull Request 발생
  - 이벤트: `opened`, `synchronize`
- 실행 단계
  - Checkout → Lint → Build → Test → Artifact Upload
- 결과 처리 
  - CI 실패 시 PR 병합 차단 (Branch Protection Rule)
  - CI 성공 시 Artifacts 업로드 완료, 병합 가능 상태

### 2.4 브랜치별 CI 파이프라인 정의
**develop 브랜치 파이프라인**
항목 | 내용
-- | --
트리거 | Pull Request
주요 단계 | Checkout → Lint → Build → Test → Artifact Upload
목적 | 기능 통합 품질 점검 및 QA 환경 대응
- 여러 feature 브랜치에서 병합되는 코드를 사전에 검증
- 개발/테스트 환경 기준의 안정성 확보

<br/>

**main 브랜치 파이프라인**
항목 | 내용
-- | --
트리거 | Pull Request
주요 단계 | Checkout → Lint → Build → Test → Artifact Upload
목적 | 운영 환경 반영 전 최종 안정성 검증
- `main` 브랜치는 **운영 배포 기준 브랜치**
- PR 병합 전 모든 검증 단계를 통과해야 병합 가능

<br/>

**feature 브랜치 파이프라인 (예외적 Push 허용)**   
> feature 브랜치는 개발 중 빠른 피드백을 위한 보조 CI 성격으로 운영합니다.
   
항목 | 내용
-- | --
트리거 | Push
주요 단계 | Checkout → Lint (Lint만 실행)
목적 | 개발 중 코드 스타일 오류 조기 발견

### 설계 의도
- feature 브랜치는 운영/통합 품질 검증 대상이 아님
- 각 개발자가 로컬 테스트를 수행하되, Lint 오류와 같은 단순 실수를 빠르게 인지하기 위한 보조 수단
- PR 기반 CI 흐름을 방해하지 않도록 최소한의 단계만 실행

> ⚠ feature 브랜치의 Push 기반 CI는 예외적인 개발 편의 기능이며,   
> 실질적인 품질 검증은 반드시 PR 기반 CI에서 수행됩니다. <br/>
> 개발자가 push 전 로컬 검증(Lint, Test) 습관이 정착되면 feature CI는 제거할 수 있습니다.

### 2.5 운영 시 유의사항
- 본 CI 구조는 **각 파트 1인 개발 체제**에 맞춰 단순화된 설계입니다.
- `develop → main` PR이 이미 생성되어 리뷰 및 검증이 진행 중인 상태라면,
    - 동일 기능에 대해 `feature → develop` PR을 추가로 생성하지 않습니다.
    - 이는 QA 범위 혼선 및 롤백 복잡도 증가를 방지하기 위함입니다.
- 모든 운영 배포는 **main 브랜치 PR 병합을 통해서만 수행**됩니다.

---
<br/>

## 3. CI 각 파트별 YAML 파일
### 3.1 Frontend
- 향후 CI-CD 파일 통합을 고려해 push 기반의 feature ci는 별도 파일로 분리했습니다.
- 유닛 테스트(임시: Jest) 및 통합 테스트(혹은 E2E)에 관한 자세한 설정은 프론트엔드 파트 담당자와 협의 후 최종 완성 예정입니다.
- Lint 도구: ESLint
  - 코드 품질 및 잠재적 오류 검사, 스타일 및 포매팅 검사 등을 검사합니다.

#### frontend-ci.yml
```yaml
name: Frontend CI

on: 
  pull_request:
    types: [opened, synchronize]
    branches: [dev, main]

jobs:
  ci: # PR 대상: Full CI (Lint → Build → Test → Artifact)
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Node.js 환경 설정 (캐싱 포함)
      - name: Setup Node.js
        uses: actions/setup-node@v5
        with:
          node-version: '20'
          cache: 'npm' # node_modules 캐싱

      # 3. 의존성 설치
      - name: Install dependencies
        run: npm ci 

      # 4. Next.js 빌드 캐시 복원
      - name: Restore Next.js build cache
        uses: actions/cache@v4
        with:
          path: |
            .next/cache
          key: ${{ runner.os }}-nextjs-${{ hashFiles('package-lock.json') }}-${{ hashFiles('src/**.[jt]s', 'src/**.[jt]sx') }}
          restore-keys: |
            ${{ runner.os }}-nextjs-${{ hashFiles('package-lock.json') }}-
            ${{ runner.os }}-nextjs-

      # Phase 1: Lint (점진적 개선 방식 - max warnings를 줄여 나간다.)
      # 외부 라이브러리, 테스트 파일 등은 .eslintrc.js에서 추가 설정
      - name: Run ESLint
        run: npm run lint -- --max-warnings 100 # Next.js 내장 ESLint 설정 사용

      # Phase 2: Build
      - name: Build Next.js application
        run: npm run build

      # Phase 3: Test
      - name: Run unit tests
        run: npm test -- --passWithNoTests
      
      # Phase 4: Artifact Upload
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: frontend-${{ github.sha }}
          path: |
            .next/standalone
            .next/static
            public
          retention-days: 90
          compression-level: 6
```
#### frontend-feat-ci.yml
```yaml
name: Feature Branch CI

on:
  push:
    branches:
      - 'feature/**'

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Node.js 환경 설정 (캐싱 포함)
      - name: Setup Node.js
        uses: actions/setup-node@v5
        with:
          node-version: '20'
          cache: 'npm'

      # 3. 의존성 설치
      - name: Install dependencies
        run: npm ci

      # Phase 1: Lint (점진적 개선 방식 - max warnings를 줄여 나간다.)
      # 외부 라이브러리, 테스트 파일 등은 .eslintrc.js에서 추가 설정
      - name: Run ESLint
        run: npm run lint -- --max-warnings 100
```

<br/>

### 3.2 Backend
- 향후 CI-CD 파일 통합을 고려해 push 기반의 feature ci는 별도 파일로 분리했습니다.
- 유닛 테스트(임시: JUnit, Mockito 선정) 및 통합 테스트에 관한 자세한 설정은 백엔드 파트 담당자와 협의 후 최종 완성 예정입니다.
- Lint 도구: Checkstyle
  - 코드 레이아웃 및 포맷팅, 네이밍 컨벤션, 코드 품질 문제(예: 사용하지 않는 import) 등을 검사합니다.

#### backend-ci.yml
```yaml
name: Backend CI

on:
  pull_request:
    types: [opened, synchronize]
    branches: [dev, main]

jobs:
  ci: # PR 대상: Full CI (Lint → Build → Test → Artifact)
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. JDK 환경 설정 (캐싱 포함)
      - name: Setup JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
          cache: 'gradle' # 의존성: ~/.gradle/caches, ~/.gradle/wrapper 캐싱

      # 3. Gradle 실행 권한 부여
      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      # 4.Gradle 빌드 캐시 (선택적, 더 빠른 빌드)
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v3 # 빌드 캐싱

      # Phase 1: Lint (Checkstyle)
      # 추가적인 Checkstyle 설정 파일이 있어야 한다.
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain checkstyleTest
        continue-on-error: true  # 초기엔 경고만 (점진적 개선)

      # Phase 2: Build
      - name: Build with Gradle
        run: ./gradlew clean build -x test

      # Phase 3: Test (TODO: 테스트 작성 후 활성화)
      # - name: Run unit tests
      #   run: ./gradlew test

      # Phase 4: Artifact Upload
      # plane.jar 생성/저장 안하는 것은 build.gradle에서 설정
      - name: Upload JAR artifact
        uses: actions/upload-artifact@v4
        with:
          name: backend-${{ github.sha }}
          path: build/libs/*.jar
          retention-days: 90
          compression-level: 0  # JAR는 이미 압축됨
```
#### backend-feat-ci.yml
```yaml
name: Feature Branch CI

on:
  push:
    branches:
      - 'feature/**'

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. JDK 환경 설정 (캐싱 포함)
      - name: Setup JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
          cache: 'gradle'

      # 3. Gradle 실행 권한 부여
      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      # Lint (Checkstyle)
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain checkstyleTest
        continue-on-error: true  # 초기엔 경고만 (점진적 개선)
```

<br/>

### 3.3 AI 
- 향후 CI-CD 파일 통합을 고려해 push 기반의 feature ci는 별도 파일로 분리했습니다.
- 유닛 테스트(임시: Pytest) 및 통합 테스트에 관한 자세한 설정은 AI 파트 담당자와 협의 후 최종 완성 예정입니다.
- Lint 도구: Flake8
  - 코드 스타일 가이드(PEP 8) 준수 여부, 논리적 오류, 복잡도 등을 검사합니다.

#### 현재 빌드 과정(캐싱) 및 빌드 산출물이 없는 이유
Python(FastAPI)은 인터프리터 언어로, Java나 Next.js와 달리 컴파일 및 빌드 과정이 불필요합니다. 소스코드(.py 파일)를 그대로 실행하므로, CI 단계에서 빌드 산출물이 생성되지 않습니다.
- pip 캐싱만 사용: requirements.txt 캐싱
- 빌드 캐시 불필요: 컴파일 단계가 없어 Frontend/Backend와 달리 추가 빌드 캐싱 미사용

#### 주의할 점
Pytorch나 TensorFlow 같은 AI 라이브러리는 용량이 매우 크기 때문에 (보통 700MB ~ 2GB 이상), GitHub Actions의 `cache: pip`를 무작정 사용하면 오히려 Cache를 저장하고 복원하는 시간이 패키지 설치 시간보다 더 오래 걸리는 상황이 발생할 수 있습니다.
- pip install torch를 그냥 하면 CUDA 관련 라이브러리가 포함된 수 GB짜리 버전을 다운로드하기 때문.
- 더군다나 GitHub Actions의 기본 Runner에는 GPU가 없다.
- CI에서는 학습이 아니라 코드 문법 검사나 간단한 기능 테스트만 하므로 CPU 버전만 설치하면 캐시 없이도 빠르게 설치 가능.

<details>
<summary>
우리가 사용할 `requirements.txt`를 분리하는 방법 외 몇가지 방법들을 찾아봤습니다.
</summary>

1. CI 스크립트에서 PyTorch만 따로 설치합니다.

```YAML
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-python@v5
    with:
      python-version: '3.11'
      cache: 'pip' # 일반 라이브러리 캐싱용

  # 1. 무거운 PyTorch는 CPU 버전으로 따로 설치 (캐시 안 타도 됨)
  - name: Install CPU-only PyTorch
    run: |
      pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu

  # 2. 나머지 의존성 설치
  - name: Install dependencies
    run: pip install -r requirements.txt
```

2. 라이브러리가 다 포함된 Docker 이미지를 사용하면 따로 설치하는 단계가 필요 없어집니다.
```YAML
name: AI CI
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    # 이미 PyTorch가 깔려있는 이미지를 사용
    container: pytorch/pytorch:2.1.0-cuda11.8-cudnn8-runtime
    
    steps:
      - uses: actions/checkout@v4
      
      # Python 설정 및 pip install torch 과정 생략 가능!
      # 프로젝트에 필요한 가벼운 라이브러리만 추가 설치
      - name: Install other dependencies
        run: pip install -r requirements.txt --no-cache-dir
        
      - name: Run Tests
        run: pytest
```

3. 최근에는 `pip`를 대신해 `uv`라는 패키지 매니저가 떠오르고 있습니다. `pip`보다 10~100배 빠르기 때문에, 캐시를 복원하는 시간보다 `uv`로 새로 다운로드해서 설치하는게 더 빠를 수도 있습니다. 사용하는 라이브러리를 확인하고, 실험을 통해 더 빠른 것을 사용하도록 합니다.

```YAML
steps:
  - uses: actions/checkout@v4
  
  - name: Install uv
    run: curl -LsSf https://astral.sh/uv/install.sh | sh

  - name: Install dependencies
    # pip 대신 uv pip 사용 (시스템 파이썬에 설치 시 --system)
    run: uv pip install --system -r requirements.txt
```

방법 | 핵심 컨셉 | 장점 (Pros) | 단점 (Cons) 
-- | -- | -- | -- 
별도 파일 분리 | requirements-ci.txt를 따로 만듦 | CI에 필요한 것만 명시하므로 가장 가볍고 통제가 쉬움 | 파일이 2개가 되므로 동기화(Sync) 관리가 귀찮음 (버전 불일치 위험) 
스크립트 설치 | YAML에서 pip install ... --cpu 실행 | 별도 파일 없이 코드 한 줄로 해결 가능| 의존성 덮어쓰기 주의가 필요
Docker 이미지 | 라이브러리가 포함된 컨테이너 사용 | 초기화 속도 0초 (설치 과정 없음). 로컬/서버/CI 환경 완벽 일치 | 이미지가 너무 크면(수 GB) Image Pull 시간이 오래 걸림
uv 사용 | pip 대신 초고속 uv 사용 | 압도적인 설치 속도 (캐시 없어도 빠름). 설정이 매우 간단함 | 아직은 낯선 도구.

</details>


#### 향후 확장 계획
Docker 컨테이너화 시에는 Dockerfile 기반 이미지 빌드 후 산출물을 저장하는 단계가 CI에 추가될 예정입니다.

<br/>


#### ai-ci.yml
```yaml
name: AI Server CI

on:
  pull_request:
    types: [opened, synchronize]
    branches: [dev, main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Python 환경 설정 (캐싱 포함)
      - name: Setup Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip' # requirements.txt 기반 pip 캐싱

       # 3. 의존성 설치
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

       # Phase 1: Lint (Flake8)
      - name: Run Flake8
        run: flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
        continue-on-error: true

      # Phase 2: Test (TODO: 테스트 전략 협의 후 활성화)
      # - name: Run unit tests
      #   run: pytest tests/ -v
```
#### ai-feat-ci.yml
```yaml
name: Feature Branch CI

on:
  push:
    branches:
      - 'feature/**'

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Python 환경 설정 (캐싱 포함)
      - name: Setup Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      # 3. 의존성 설치
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # Lint (Flake8)
      - name: Run Flake8
        run: flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
        continue-on-error: true
```

---
<br/>

# CI 결과 활용 방안 및 추가 확장 계획
## 1. CI 결과 활용 방안
### 1.1 PR 병합 제어 (Branch Protection Rules)
설정 방법:
- GitHub Repository → Settings → Branches
- Branch protection rules 추가 (develop, main 각각 설정)
- Require status checks to pass before merging 체크
- Status checks 선택: ci (각 파트의 CI 워크플로우)
효과:
CI 실패 시 "Merge" 버튼 자동 비활성화로 불안정한 코드 병합 차단
모든 검증 단계(Lint, Build, Test) 통과 후에만 병합 가능

### 1.2 알림 연동
GitHub 기본 이메일 알림
- 설정: Settings → Notifications → Actions
- 효과: CI 실패 시 담당자에게 이메일 자동 발송 (별도 설정 불필요)

Discord Webhook 연동
- 팀 협업 효율을 위해 Discord 채널에 실시간 알림 전송
- 예시
```yaml
# CI 워크플로우 마지막에 추가
- name: Discord Notification
  if: always()
  uses: sarisia/actions-status-discord@v1
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK }}
    title: "CI Build - ${{ github.repository }}"
    description: "Branch: ${{ github.ref }} | Status: ${{ job.status }}"
    color: ${{ job.status == 'success' && '0x00ff00' || '0xff0000' }}
```

<br/>

## 2. CI의 한계
- **테스트의 종류와 한계:**
    - **단위/통합 테스트 (현재):** 코드의 논리(Logic)만 검증합니다. "함수가 잘 계산하는가?", "DB에 쿼리가 나가는가?" 정도입니다.
    - **E2E (End-to-End) 테스트 (부재):** 실제 사용자가 브라우저를 켜서 로그인하고 결제하는 '전체 시나리오'를 검증하는 것입니다. 현재 이게 없으므로, **"로그인 버튼이 CSS 때문에 가려져서 못 누르는 상황"** 같은 건 CI가 못 잡습니다.
        
- **환경 불일치 (Environment Parity):**
    - **CI 환경:** 매번 새로 설치되는 깨끗한 Ubuntu, 데이터가 거의 없는 가짜 DB.
    - **운영 환경:** 데이터가 수백만 건 쌓인 DB, 네트워크 지연(Latency)이 있는 실제 망, 메모리가 빡빡한 `e2-medium` 인스턴스.
    - **문제:** CI에서는 0.1초 만에 끝난 쿼리가, 운영 환경에서는 데이터가 많아서 타임아웃(Timeout)이 날 수 있습니다.

> 현재 CI 파이프라인은 단위 및 통합 테스트 위주로 구성되어 있어 비즈니스 로직의 정합성은 검증할 수 있으나, 실제 사용자 환경에서의 UI 인터랙션이나 대용량 데이터 처리 성능을 검증하는 데는 한계가 있음을 인지하고 있습니다.

- **안정성 선택 시:** E2E 테스트(Cypress/Playwright)를 다 짜고, Staging 서버를 따로 둬서 똑같이 테스트해야 합니다. 배포 한 번 하는 데 1시간 걸리고, 개발보다 테스트 작성에 시간이 더 듭니다. **(MVP 단계에선 독)**
- **속도 선택 시 (현재):** "일단 핵심 로직만 맞으면 배포하자." 버그가 나갈 확률은 높지만, 기능을 고객에게 보여주는 속도가 2배 빠릅니다.
    
> 초기 시장 진입을 위한 빠른 MVP 검증이 최우선 목표이므로, 과도한 테스트 커버리지 확보보다는 **'빠른 배포와 피드백 루프'**를 선택했습니다. 이에 따라 발생하는 잠재적 운영 리스크는 **사후 모니터링 및 신속한 롤백 체계**로 보완하는 전략을 수립했습니다.

보완책 시나리오
| **구분**    | **시나리오 (If)**                       | **대응 (Then)**                                                | **도구**                           |
| --------- | ----------------------------------- | ------------------------------------------------------------ | -------------------------------- |
| **에러율**   | "최근 5분간 HTTP 5xx 응답률이 **3%**를 초과하면" | 1. Discord 긴급 알림 발송<br>2. (가능하면) 자동 롤백 스크립트 실행 | Prometheus, CloudWatch, Actuator |
| **지연 시간** | "API 응답 속도(p99)가 **2초**를 넘기면"       | 1. 성능 저하 알림 발송<br>2. 최근 배포된 버전 의심 및 롤백 검토      | APM (Datadog, Pinpoint)          |
| **서버 상태** | "CPU 사용률이 **90%** 이상 5분 지속되면"       | 1. OOM 경고 알림<br>2. 인스턴스 재부팅                    | GCP Monitoring                   |



<br/>

## 3. 향후 확장 계획
### 3.1 CD(지속적 배포) 구축
현재 단계: CI만 구축 (빌드 산출물은 GitHub Artifacts에 저장)
확장 방향:
- Phase 1: GitHub Artifacts 기반 자동 배포
  - 같은 워크플로우 yaml 파일 내에 CD 부분 추가
- 예시
```yaml
# PR 병합 시 CD 트리거
deploy:
  if: github.event.pull_request.merged == true
  runs-on: ubuntu-latest
  needs: ci
  steps:
    - name: Download Artifact
      uses: actions/download-artifact@v4
      
    - name: Deploy to Server
      run: |
        scp -r artifacts/ user@server:/app/
        ssh user@server "systemctl restart app"
```
- Phase 2: Docker 기반 컨테이너 배포
  - Docker 이미지 빌드 → 빌드 산출물을 ECR/GCR과 같은 레지스트리 활용