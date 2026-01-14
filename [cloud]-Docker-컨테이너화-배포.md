# 1. Docker 도입 배경
## 1.1 기존 배포 방식의 한계
현재 서비스는 GitHub Actions 기반의 CI/CD 파이프라인을 통해 테스트, 빌드, 배포 절차가 자동화되어 있다.
전체 배포 흐름은 아래와 같다:
- 로컬 코드 작성 → PR 기반 GitHub Actions 트리거
- 테스트 및 빌드 → 애플리케이션 파일(jar, 정적 파일 등) 생성
- 인스턴스에 SCP로 빌드 산출물(소스 파일) 전송
- SSH를 통해 인스턴스 접근 → systemd 서비스 재시작 → 헬스 체크

### 문제점
- 단일 서버(Single Point of Failure, SPOF) 구조의 한계
  - FE, BE, AI, DB 등 모든 서비스가 단일 인스턴스에 설치되어 동작 → 서버 한 대의 장애가 곧 전체 서비스의 중단으로 직결
  - 리소스 경쟁 및 성능 저하 → 특정 서비스의 과부하가 다른 서비스에도 영향을 미치는 구조
- 환경 일치 및 의존성 관리의 불안정성
  - CI/CD 자동화로 반복 작업과 휴먼 에러는 감소했지만, 서버 환경 자체는 여전히 수동 관리
    - Java 17, Python 3.11, Node.js, PostgreSQL 등 여러 런타임과 패키지가 직접 설치되어 혼재
  - 이에 따라 로컬과 운영 환경 간의 차이로 개발 환경에서는 문제 없던 코드가 운영 배포 후 예상하지 못한 실행 오류가 나타나는 경우 발생
- 3-Tier 구조 도입의 필요성
  - 현재는 Presentation(FE), Application(BE, AI), Data(DB, Cache) 계층이 물리적으로 분리되지 않은 모놀리식 구조
    - **장애 격리 불가**: Backend에서 메모리 누수 발생 시, 같은 서버의 Frontend까지 영향
    - **독립적인 확장 불가**: AI 추론 요청이 급증해도 AI 서버만 scale-out 불가능
    - **서비스별 보안 정책 적용 불가**: Frontend는 외부 노출이 필요하지만, Database는 완전 격리가 필요
  - 각 계층을 물리적으로 분리하여 티어별 자원 할당, 장애 대응, 확장 전략을 독립적으로 설계할 필요
- 확장성과 자원 관리의 비효율
  - **서비스별 리소스 제어 불가**: 모든 서비스가 서버의 CPU/메모리를 공유하므로, AI 추론 요청이 급증하면 Backend API 응답까지 느려지는 현상 발생
  - **수평 확장(Scale-out) 불가**: 트래픽 증가 시 서버를 통째로 복제해야 하므로 비효율적

<br/>

## 1.2 Docker 도입 이유 (단일/다중 인스턴스 공통)
Docker 도입은 단순히 트래픽 증가에 대한 대응이 아니라, **MVP → 운영 단계 전환** 시점에 요구되는 **배포 재현성(불변 산출물), 빠른 복구/롤백, 운영 표준화, 확장 준비성**을 확보하기 위한 선택이었다.

초기 MVP 단계에서는 단일 인스턴스에서의 수동 배포(SCP + SSH + systemd)만으로도 기능 검증과 개발 반복이 가능했다.
그러나 런칭 직전/직후부터는 배포 실패, 환경 차이, 복구 지연이 개발 불편이 아니라 **서비스 품질 저하 및 사용자 이탈**로 직결된다.   
    
이에 따라 본 서비스는 (1) 실제 운영 단계 전환 시점(v1 직후)에 Docker를 도입하고,   
이후 (2) 단일 인스턴스 환경에서도(특히 Dev에서) 여러 서비스를 컨테이너로 함께 운영하며 배포 단위를 표준화하고,   
(3) 멀티 인스턴스(3-Tier/ASG)로 전환하는 상황에서도 컨테이너 기반 운영을 유지하는 전략을 선택했다.

→ 즉, 우리 서비스에서 Docker는 단순히 인스턴스 수를 늘리기 위한 기술이 아니라, 단일/다중 인스턴스 모두에서 멀티 서비스를 동일한 방식으로 배포, 운영하기 위한 표준 배포 단위로 채택되었다.

<br/>
     
### 1.2.1 도입 트리거: MVP → 운영 단계 전환 시점에서 발생하는 구조적 한계
#### 실사용자 유입 시작 → 장애 대응이 ‘즉시성’을 요구하는 문제로 전환

- 런칭 초기 목표는 MAU 100 / DAU 30 / 피크 시간 4~5명 수준으로, 절대적인 트래픽 자체는 크지 않다. [빅뱅 설계 - 트래픽 예측](https://github.com/100-hours-a-week/1-team-one-wiki/wiki/%5Bcloud%5D-%EB%B9%85%EB%B1%85-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84#5-%EB%8F%99%EC%8B%9C-%EC%A0%91%EC%86%8D%EC%9E%90-%EC%88%98-%EC%82%B0%EC%A0%95)
- 그러나 본 서비스는 **알림 기반 반복 사용(습관 형성)** 구조를 가지므로, 짧은 장애나 응답 지연도 사용자 신뢰 저하 및 이탈로 이어질 가능성이 높다.
- 기존 단일 인스턴스 수동 배포(SCP + SSH + systemd)는 서버 상태(설치 패키지, 설정, 실행 옵션)에 따라 결과가 달라질 수 있고, 장애 발생 시 어떤 상태로 되돌려야 하는지가 명확하지 않아 복구 속도와 재현성이 떨어지는 구조이다.

→ 💡 운영 단계에서는 문제 발생 가능성보다 “문제 발생 시 얼마나 빨리, 확실하게 복구할 수 있는지”가 더 중요하며, 이를 위해 불변 산출물(Immutable Artifact) 기반 배포가 필수라고 판단했다.

> 불변 산출물 기반 배포란, 서버에 들어가서 상태를 수정하는 방식이 아니라      
> 항상 동일한 실행 결과를 보장하는 산출물(예: Docker Image)을 배포 단위로 사용하고,     
> 문제가 생기면 서버를 고치는 것이 아니라 이전 산출물을 다시 실행하여 복구하는 운영 방식이다.

<br/>      

### 1.2.2 단일 인스턴스(멀티 서비스 운영)에서 컨테이너를 배포 단위로 삼아야 하는 이유
단일 인스턴스라 하더라도(Dev/스테이징에서 FE/BE/AI 등 여러 서비스를 함께 띄우는 경우 포함), 운영 관점에서는 아래와 같은 문제가 반복적으로 발생한다.

#### 1) 환경 차이 문제는 자동화 여부가 아니라 “배포 단위”의 문제
- CI/CD가 자동화되어도, 서버에 Java/Node/Python을 직접 설치하고 운영하면 런타임 버전, 라이브러리, OS 패키지 상태가 누적되며 시간이 지날수록 서버는 눈송이 서버(snowflake server)가 된다.
- 이 상태에서는 같은 커밋을 배포했는데도 결과가 달라지는 문제가 발생할 수 있다.

→ 💡 컨테이너 이미지는 런타임/의존성을 포함한 실행 환경 자체를 고정하므로, 단일 서버에서도 배포 재현성과 장애 재현/복구의 명확성이 확보된다.

#### 2) 빠른 롤백/복구가 파일 교체보다 단순해진다
- 기존 방식: systemd 중지 → JAR 교체 → 재시작 → 실패 시 수동 롤백(설정/의존성 상태까지 고려 필요)
- 컨테이너 방식: 새 이미지 실행 → Health Check 실패 시 이전 이미지 태그로 즉시 되돌림

→ 💡 운영에서 중요한 것은 단순히 배포를 잘 하는 것보다 **실패했을 때 즉시 되돌릴 수 있는가**이며, 컨테이너는 이 복구 경로를 이미지 태그 단위로 단순화한다.

#### 3) 단일 서버에서 리소스 간섭을 줄이고 운영 단위를 분리할 수 있다
- 하나의 인스턴스에 여러 서비스(FE/BE/AI/DB 등)가 공존하면, 순간 부하가 다른 서비스에 전파될 수 있다.
- 컨테이너는 서비스 단위로 실행/재시작 단위를 분리하고, 필요 시 CPU/메모리 제한으로 간섭을 완화할 수 있다.

→ 💡 단일 인스턴스에서 컨테이너는 멀티 서비스 운영의 기본 운영 단위로서 의미가 있다.

> 눈송이 서버(Snowflake Server)란, 시간이 지날수록 수동 설정·패치·임시 수정이 누적되어  
> 어떤 과정을 거쳐 만들어졌는지 정확히 재현할 수 없고 같은 설정으로 다시 만들 수 없는 서버를 의미한다.      
> 이로 인해 장애 발생 시 고치는 방식의 운영이 불가피해지고, 재현 가능한 배포와 자동 복구가 어려워진다.

<br/>      
   
### 1.2.3 멀티 인스턴스(3-Tier/ASG) 전환 시에도 ‘애플리케이션’이 아니라 ‘컨테이너’를 띄워야 하는 이유
멀티 인스턴스 전환은 **물리적 격리(장애 전파 방지/보안/독립 확장)** 에 효과적이다.    
하지만 인스턴스만 늘리고 애플리케이션을 “직접 설치/실행”하는 방식이면, 오히려 운영 리스크가 커질 수 있다.

#### 1) 인스턴스 수가 늘수록 표준화 실패 확률이 증가
- 각 인스턴스마다 Java/Node/Python 런타임 설치
- 환경 변수, 실행 옵션, 배포 절차가 서버마다 미묘하게 달라질 가능성
- 설정 누락/버전 불일치/패키지 충돌이 누적

→ 💡 멀티 인스턴스 환경에서 중요한 것은 서버를 더 띄우는 것이 아니라 새 인스턴스가 떠도 똑같이 동작하는 배포 단위가 준비되어 있는가다.   

#### 2) Auto Scaling의 본질은 새 서버를 고치는 것이 아니라 “같은 것을 빠르게 복제하는 것”
- ASG는 인스턴스를 자동으로 늘려주지만, 인스턴스 부팅 후 런타임 설치/환경 설정/버전 고정이 필요하면 Scale-out을 자동이 아니라 복잡한 초기화 스크립트에 의존하게 된다.

→ 💡 컨테이너를 배포 단위로 삼으면, ASG 환경에서도 “이미지 pull → 실행 → 헬스체크”라는 **동일한 표준 흐름**을 유지할 수 있다.

#### 3) AMI 기반 표준화보다 배포 단위가 작고 빠르다
- AMI로도 표준화는 가능하지만, OS까지 포함한 배포 단위는 무겁고 갱신 주기가 길어진다.
- 애플리케이션 변경이 잦은 서비스에서는 OS 레벨 이미지보다 **애플리케이션 단위로 가볍게 버전 관리되는 컨테이너 이미지가 더 적합하다.**

<br/>

### 결론: Docker는 단일/멀티 인스턴스 모두에서 운영 단계 전환을 위한 필수 기반
따라서 Docker 도입은 대규모 트래픽 대응만을 위한 선택이 아니라, 실제 사용자 유입이 시작되는 시점에서 요구되는 아래 사항들을 확보하기 위한 필수적인 기반 기술로 판단하였다.
- **재현 가능한 배포(불변 산출물)**
- **빠르고 안전한 롤백/복구**
- **단일 인스턴스에서도 서비스 단위 운영 표준화**
- **멀티 인스턴스(3-Tier/ASG) 환경에서도 동일한 배포 흐름 유지**
- **확장 가능 구조에 대한 사전 준비**

이에 따라 본 서비스는 MVP 기능 완성 후 운영 전환 단계에서 Docker를 도입하고, 단일 인스턴스 운영에서도 컨테이너를 배포 단위로 표준화한 뒤, 멀티 인스턴스 기반 3-Tier 구조로 전환하는 단계에서도 동일한 컨테이너 기반 배포 전략을 유지한다.

<br/>

## 1.3 Docker 도입 기대 효과
### 1) 배포 결과의 완전한 일관성 확보 
- **Before**
  - 코드만 Git으로 관리
  - 실행 환경(Java/Node/Python, OS 패키지, 실행 옵션)은 서버 상태에 의존
- **After**
  - 코드 + 런타임 + 의존성 + 실행 옵션을 하나의 Docker Image로 고정
  - 어떤 버전이 배포되었는지가 이미지 태그로 명확하게 식별됨

→ 💡 배포 단위가 파일(jar, build 결과물)이 아니라 **실행 가능한 환경 자체**가 됨

### 2) 배포·롤백·복구 경로의 단순화
- **Before**
  - 서비스 중지 → 파일 교체 → 재시작
  - 실패 시 설정/의존성 상태까지 고려한 수동 복구 필요
- **After**
  - 새 이미지 실행 → 헬스 체크
  - 실패 시 **이전 이미지 태그 재실행만으로 즉시 복구**

→ 💡 장애 대응 시 서버를 고치는 작업이 아니라 이미지를 교체하는 작업으로 복구 경로가 단순화됨
    
### 3) 서비스 단위 운영 및 장애 격리 가능
- 각 서비스(FE / BE / AI / Vector DB)가 컨테이너 단위로 분리됨
- 특정 서비스 장애 발생 시:
  - 다른 서비스에 미치는 영향 최소화
  - 해당 컨테이너만 재시작/교체 가능

→ 💡 운영 단위가 서버에서 서비스로 내려옴

### 4) 확장 방식의 변화: 서버 복제가 아닌 서비스 단위 확장
- **Before**
  - 트래픽 증가 → 서버 전체를 복제
  - 리소스 사용 비효율 발생
- **After**
  - 필요한 서비스 컨테이너만 scale-out
  - Auto Scaling Group / ECS / 이후 Kubernetes로 자연스럽게 확장 가능

→ 💡 확장의 단위가 서버가 아닌 **컨테이너(서비스)** 로 전환됨


<br/>


항목 | 도입 전 (기존 수동 배포) | 도입 후 (Docker 기반)
-- | -- | --
실행 환경 | 서버에 직접 설치 | Docker 이미지 기반(모든 의존성 포함)
배포 방식 | SCP + SSH + systemd 재시작 | Docker 이미지 pull + run
환경 구성 | 수동으로 설치 및 관리 | Dockerfile 기반으로 자동화(코드로 관리)
버전 관리 | 코드만 Git으로 관리 | 실행 환경까지 이미지로 버전 관리
롤백 | 이전 파일 재배포 필요 | 이전 이미지 태그 실행만으로 가능
확장 대응 | 새 서버마다 셋업 필요 | 이미지로 즉시 확장 가능
리소스 제어 | 없음 | CPU/메모리 제한 가능 (컨테이너 단위)


--- 
<br/>

# 2. 컨테이너화 대상 및 범위
## 2.1 서비스 구성 요소
현재 서비스는 다음과 같은 주요 구성 요소로 이루어져 있으며, 각 컴포넌트는 독립적으로 운영되거나 서로 간 연동되는 구조

구성 요소 | 설명 | 현재 배포 방식
-- | -- | --
프론트엔드 (Next.js) | 정적/동적 웹 UI 제공 | 인스턴스 내 pm2로 실행 (SSR+ISR+CSR+SSG)
백엔드 (Spring Boot) | 비즈니스 로직, REST API | 인스턴스 내 systemd로 JAR 실행
인공지능 (FastAPI) | AI 로직 존재 | 인스턴스 내 systemd로 실행
인공지능 (vLLM) | LLM 모델 API 제공 | RunPod 클라우드에서 독립 실행
DB(PostgreSQL) | 주 데이터 저장소 | 인스턴스 내 직접 설치
ChromaDB | VectorDB 운동 플래닝 생성 | AI 서버와 함께 인스턴스 내 직접 실행

<br/>

## 2.2 컨테이너화 대상 선정 이유
### 2.2.1 컨테이너화 대상 선정 기준
본 서비스에서는 모든 구성 요소를 무조건 컨테이너화하지 않고, 다음 기준에 따라 컨테이너화 여부를 판단하였다.
- 애플리케이션 코드 변경 주기가 잦고 배포/롤백 빈도가 높은가
- 실행 환경(런타임, 라이브러리) 표준화가 중요한가
- 서비스 단위로 독립적인 확장/재시작이 필요한가
- 데이터 영속성·고가용성·백업 등 운영 부담이 큰 컴포넌트인가
이 기준에 따라 애플리케이션 계층은 컨테이너화, 상태 저장 및 고가용성이 중요한 데이터 계층은 관리형 서비스를 우선 고려하였다.


### 2.2.2 프론트엔드(Next.js)
#### 선정 이유:
- Node.js 런타임, 패키지 버전을 Docker 이미지로 고정하여 환경 차이 제거
- SSR/ISR 서버 역시 컨테이너로 관리하여 실행 환경을 표준화
- 현재 pm2로 프로세스 관리 중이나, Docker의 자동 재시작 및 헬스 체크로 대체 가능
  - pm2는 프로세스 관리 도구로서 유효하지만, 실행 환경(Node.js 버전, 빌드 결과, 런타임 설정)을 배포 단위로 고정하는 데에는 한계가 있음
#### 기대 효과:
- 이미지 단위 배포로 재배포 시간 단축 
- 특정 버전으로의 즉시 롤백 가능 (이미지 태그 변경만으로)  
- Auto Scaling Group 연계 시, 트래픽 증가에 따라 Frontend 컨테이너만 독립 확장 가능
- Next.js 빌드 산출물(.next 폴더)을 이미지에 포함하여 빌드 환경 일관성 확보

<br/>
 
### 2.2.3 백엔드(SpringBoot)
#### 선정 이유:
- Java 17 런타임과 Gradle 빌드 결과를 이미지에 포함하여 빌드/실행 환경 일관성 확보
- 현재 systemd 방식 대비 장점:
  - JAR 파일 직접 교체 시 발생하는 설정 누락, 실행 옵션 차이 제거
  - 환경 변수, JVM 옵션을 Dockerfile 또는 Compose에서 명시적으로 관리
- 컨테이너 단위 배포를 통해 Blue-Green / Canary 배포 전략 적용 용이
#### 기대 효과:
- 배포 단계 단순화: `docker run backend` 한 줄로 배포 완료
- 롤백 시간 단축: 5~10분 → 30초 (이전 이미지 실행만으로 복구)
- 멀티 스테이지 빌드로 이미지 크기 최적화 (빌드 도구 제외, 실행 파일만 포함)

<br/>   

### 2.2.4 인공지능 서버 (FastAPI)
#### 선정 이유:
- Python, PyTorch, AI 관련 라이브러리 등 의존성 관리 난이도가 높은 환경을 이미지로 통합
- 로컬/운영 환경 간 라이브러리 충돌 및 버전 이슈 제거
#### 기대 효과:
- AI 요청량 증가 시 FastAPI 컨테이너만 독립적으로 Scale-out 가능
- Backend API와 리소스 경쟁 없이 안정적인 추론 환경 확보 (CPU/메모리 제한 설정)

<br/>

### 2.2.5 ChromaDB (벡터 데이터베이스)
#### 선정 이유:
- 현재는 FastAPI 서버와 같은 인스턴스에서 실행 중이나, 다음과 같은 문제 발생:
  - **리소스 경쟁**: ChromaDB의 벡터 검색 작업이 메모리를 많이 사용하여 FastAPI 성능 저하
  - **독립적인 확장 불가**: AI 서버를 scale-out하면 ChromaDB도 함께 복제되어 데이터 불일치 가능성
  - **장애 전파**: FastAPI 서버 재시작 시 ChromaDB도 함께 중단
#### 컨테이너화 방식:
- FastAPI와 별도의 독립 컨테이너로 분리
- Volume을 마운트하여 데이터 영속성 확보
#### 기대 효과:
- AI 서버와 독립적으로 운영 가능 (재시작 시 서로 영향 없음)
- 벡터 데이터 저장소를 별도 관리하여 데이터 안정성 향상

<br/>

## 2.3 컨테이너화 제외 대상 이유
### 데이터베이스 (PostgreSQL)
- 사용자 정보 및 핵심 서비스 데이터 저장소로 데이터 안정성과 보안이 최우선
- 데이터 특성상 JSON 형태의 데이터 활용 빈도가 높고, 향후 스키마 변경 및 확장 가능성 존재
- 팀 내 PostgreSQL 운영 및 튜닝 숙련도가 상대적으로 낮은 상황에서 직접 컨테이너로 운영 시 부담 증가:
  - 백업 및 복구: 백업 주기 및 방법 직접 설정
  - 고가용성: Master-Replica 구성, 자동 페일오버 설정
  - 패치 및 보안: PostgreSQL 보안 패치 적용 시 서비스 중단 최소화 필요
  - 모니터링: Slow Query, Connection Pool, Disk I/O 등 지속적인 모니터링
#### 관리형 서비스 (RDS) 선택 근거:
| 비교 항목 | 컨테이너 직접 운영 | RDS (관리형 서비스) |
|----------|------------------|-------------------|
| **월 비용** | EC2(t3.medium)x2 + EBS + 백업 S3: 대략 ~$80 | db.t3.medium (Multi-AZ): 대략 ~$110 |
| **운영 부담** | 백업, 패치, 장애 대응 직접 관리 | AWS 완전 관리 (Zero 운영) |
| **고가용성 구성** | Master-Replica 수동 설정, 페일오버 스크립트 작성 | Multi-AZ 자동 페일오버 (1~2분) |
| **보안 패치** | 수동 적용 (서비스 중단 위험) | 자동 패치 (유지보수 기간 설정) |

> 인프라 비용만 비교 시 컨테이너 직접 운영이 더 저렴하나, 실서비스 수준의 고가용성·백업·장애 대응을 구현하려면 운영 인력 투입이 필수적이다.   
> 소규모 팀 환경에서 DB 운영에 투입되는 시간 비용(월 5~10시간)과 장애 대응 부담을 고려하면, RDS가 더 합리적이라고 판단했다.     따라서 **운영 안정성과 장기적 비용 효율**을 우선하여 RDS를 선택했다.

<br/>

> 단, 테스트 환경이나 로컬 개발 환경에서는 컨테이너 기반 PostgreSQL을 활용하여
> 개발 편의성과 환경 일관성을 확보하고, 운영 환경에서는 관리형 서비스를 사용하는 전략을 채택한다.

---
<br/>

# 3. 시스템 구조 및 설계
## 3.1 아키텍처 다이어그램
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/85371963-aba1-4007-8855-a158313d6ed1" />


### 3.1.1 3-Tier + AI 모델 분리 아키텍처 요약
본 서비스는 계층별 역할 분리와 확장성을 고려한 3-Tier 아키텍처를 기반으로 설계되었으며, GPU 집약적인 LLM 모델은 외부 클라우드로 분리하였다.

국내 개인정보 보호 관련 법령(정보통신망법과 개인정보보호법)은 Web–App–Data 계층 분리를 직접적으로 강제하지는 않지만,
외부 접근 통제, 내부망 분리, 개인정보처리시스템 보호를 강하게 요구한다.   
   
이러한 요구사항을 가장 명확하고 검증 가능하게 충족하는 구조가 역할과 네트워크 경계가 분명한 3-Tier 아키텍처이기 때문에 채택했다.

계층 | 위치 | 구성 요소 | 역할
-- | -- | -- | --
Web Tier | Private Subnet | Next.js 컨테이너 | 사용자 요청 처리 (SSR/ISR/CSR/SSG)
App Tier | Private Subnet | Spring Boot, FastAPI 컨테이너 | 비즈니스 로직 및 AI 추론 요청 처리
Data Tier | Private Subnet | RDS (PostgreSQL), ChromaDB | 데이터 영속성 및 벡터 검색
LLM Tier | RunPod Serverless (외부) | vLLM (GPU 기반) | 대규모 언어 모델 추론

**설계 원칙**:

- **Subnet 분리**: 보안 경계와 접근 경로를 정의하기 위한 계층 단위 분리
- **같은 Subnet 내 서비스 공존**: 동일 신뢰 구역(App / Data)에서는 서브넷을 공유
- **서비스(인스턴스) 분리**: 확장, 장애 격리, 배포 단위를 명확히 하기 위한 분리
- **접근 제어 원칙**: 모든 통신은 Security Group으로 필수 경로만 허용

→ Subnet은 신뢰 경계를 정의하고,Security Group은 서비스 단위의 세밀한 접근 제어를 담당하며, Network ACL은 서브넷 단위의 추가적인 네트워크 차단 규칙으로 보조적으로 활용할 수 있다.

### Public Subnet – Public ALB
**배치 이유**
- 인터넷에서 유입되는 유일한 인바운드 진입점
- 외부 노출 범위를 ALB로 한정하여 내부 서비스 직접 접근 차단
- 경로 기반 라우팅(`/api/*`, `/*`)을 통해 Frontend와 Backend 요청을 초기에 분리
- ALB는 Public Subnet에 위치하되, Target Group은 Private Subnet의 서비스로 구성하여 내부 리소스의 공인 IP 노출을 방지

<br/>

### Private Subnet 1 – Web Tier (Frontend 전용)
**분리 이유**
- ALB가 직접 트래픽을 전달하는 내부 서비스로, 외부 요청이 최초로 도달하는 계층
- Backend 및 Data Tier로의 침투 경로를 Frontend Subnet을 분리해 한 단계 더 제한
  - Frontend는 App/Data Tier와 신뢰 수준이 다른 계층(Web Tier)으로 분류
- 보안그룹 Inbound: ALB → Frontend (Port 3000)

<br/>

### Private Subnet 2 – App Tier (Backend + AI Server)
Backend(Spring Boot)와 AI API(FastAPI)는 동일 Subnet에 배치하되, 서비스는 분리하였다.

#### 같은 Subnet에 배치한 이유
- 둘 다 외부 직접 접근이 불가능한 내부 처리 계층(App Tier)
- 사용자 요청을 처리하고 Data Tier에 접근하는 동일한 신뢰 구역
- Backend-AI 간의 내부 통신이 잦아 통신 효율 증대(레이턴시 최소화)
- 서브넷 분리로 얻는 추가 보안 이득보다, Security Group을 통한 명확한 통신 경로 제한이 더 효과적
    
> Subnet은 신뢰 경계(App Tier)를 정의하는 단위로 사용하고, 실제 접근 제어는 Security Group으로 강제한다.

#### 서비스(인스턴스) 분리 이유
- Backend와 AI는 역할, 리소스 사용, 확장 기준이 명확히 다름
  - Backend: 다수의 경량 비즈니스 요청 처리
  - AI API: 백엔드에 비해 상대적으로 적지만 무거운 연산 및 외부 LLM 호출
- AI 처리 지연이나 장애가 Backend 요청 처리에 전파되지 않도록 격리
- 배포 및 스케일 정책을 독립적으로 운영하기 위함

<br/>

### Private Subnet 3 – Data Tier (PostgreSQL + ChromaDB)
PostgreSQL과 ChromaDB는 **동일 Data Tier로 묶되, 인스턴스는 분리**하였다.

#### 같은 Subnet에 배치한 이유
- 모두 외부 접근이 차단된 데이터 저장 계층
- App Tier에서만 접근되는 동일한 신뢰 경계(Data Tier)
- Data Tier를 단일 보안 영역으로 관리하여 네트워크 정책 및 접근 경로를 단순화

> 같은 Subnet에 위치하더라도, 데이터 저장소 간 접근은 Security Group으로 명확히 차단한다.

#### 인스턴스 분리 이유
**서비스 성격 차이 (관리형 vs 비관리형)**

- PostgreSQL은 AWS RDS(관리형 서비스)로 운영하기로 결정
  - 고가용성, 백업, 장애 복구, 패치 관리가 AWS에 의해 관리됨
- ChromaDB는 AWS에서 관리형 서비스가 제공되지 않아
  - EC2 인스턴스 기반으로 직접 운영 필요

→ 운영 방식이 근본적으로 달라 단일 실행 환경으로 통합할 수 없음

**워크로드 특성 차이**
- PostgreSQL: 트랜잭션 중심의 RDBMS 워크로드
- ChromaDB: 벡터 검색 중심의 메모리·디스크 집약적 워크로드
→ 리소스 경합 방지 및 성능 예측 가능성 확보

> Data Tier는 개인정보가 영구 저장되는 최고 민감 영역으로, App Tier에서만 접근 가능하도록 엄격히 제한된다.

<br/>


### 3.1.2 구성 요소 사용 근거
#### NAT Gateway
- **목적**: Private Subnet의 FastAPI 서버가 외부 RunPod 클라우드의 LLM 모델과 통신하기 위해 사용
  - NAT Gateway는 기본적으로 다른 대안들에 비해 비용이 높은 편이다. 먼저 가능한 여러 대안 탐색: 
    - 대안1: NAT Instance 직접 구성
      - 확장성에 제한, 인스턴스 수가 늘어남에 따라 네트워크 병목 등 운영 부담 증가, 장애 대응 필요
      - 초기 비용은 비교적 저렴하지만 확장에 따라 NAT Gateway와 차이가 크지 않을 수 있다.
    - 대안2: Bastion Proxy
      - 매우 저렴하다. 하지만 그만큼 성능 제한이 크고, SPOF, 복잡한 설정 필요
    - 대안3: VPC Endpoint/Session Manager 활용
      - AWS 클라우드 외부와 통신이라 활용 불가
    - 대안4: Lambda Proxy 활용한 Runpod 통신
      - 트래픽 많아질 경우 NAT보다 비용이 높아질 수 있고 초기 설정 복잡도 증가, 무엇보다 이중 콜드 스타트가 되어 성능에 제약이 좀 더 커질 것으로 예상
  - NAT Gateway는 시간당 프로비저닝 비용과 데이터 처리 비용 두 가지로 구성이되어 트래픽 처리량에 따라 과금이 되는 구조이다.
    - 현재 본 서비스의 구조상 NAT Gateway를 통해 LLM 모델과 통신하는 횟수는 사용자당 주 1~2회 예상되어 실제 데이터 전송량은 크지 않을 것으로 보인다.
    - 해당 LLM과의 통신을 제외한 나머지 배포를 위한 외부 통신은 VPC Endpoint(ECR, S3)를 활용해 NAT Gateway의 사용을 최대한 줄이는 방향으로 선택
  - 트래픽이 많지 않은 상황에서 FastAPI 서버가 증가함에 따라 관리 부담이 커질 수 있는 직접 구성 방식이나, AWS 생태계 외부 서비스라 활용할 수 없는 VPC Endpoint 대신, 다른 지점에서 VPC Endpoint를 적극 활용해 NAT Gateway 사용을 최소화하고 LLM 통신에만 NAT Gateway를 사용하는 것이 확장성과 운영 안정성 측면에서 가장 합리적이라 판단

<br/>

#### CloudFront
- **목적**: Next.js SSR 페이지 캐싱 및 정적 자산 전송 개선
- 현재 글로벌 서비스를 대상으로 하는 것은 아니다.
- 주요 사용 이유
  - Frontend에서 일부 페이지는 `getServerSideProps` 방식으로 SSR을 진행하는데, 이 방식은 매 요청마다 서버에서 렌더링을 수행하며 Next.js 자체적으로 캐싱을 하지 않는다.
    - Cache-Control 헤더를 통해 CDN에서 캐시를 제공해야 할 프론트 측 요구사항 존재
    - SSR 렌더링은 특성상 매번 새롭게 렌더링해야 하기 때문에 트래픽이 순간적으로 몰릴 경우 서버 부하가 급증하고 응답 속도가 과도하게 느려질 수 있다.
  - SSR 뿐만 아니라 ISR/CSR/SSG 방식을 모두 혼용해서 사용하기 때문에 이러한 다양한 렌더링 방식에서 CloudFront의 캐싱을 추가 활용 가능
- 부가 기능: CDN을 사용함에 따라 SSL/TLS 종료를 앞단에서 처리할 수 있다.
- 추가적으로 커뮤니티 기능까지 있는 서비스에서 다중 이미지 지원도 하고 있기에 이를 S3에서 활용하게 되는데 이 역시 추가적으로 CDN을 통해 이미지 전송 속도를 개선하고 S3 데이터 전송 비용도 절감할 수 있다.

<br/>

#### Auto Scaling Group (ASG)
- **목적**: 트래픽 변화에 따른 자동 확장 및 무중단 배포 지원
- 주요 사용 이유
  - 트래픽 증가에 대한 자동 대응
    - 런칭 초기 MAU 100 수준의 트래픽이지만, 사용자 증가에 따라 점진적으로 확장 가능한 구조 필요
    - CPU/메모리 사용률 기반 자동 스케일링으로 점진적 증가하는 트래픽에 어느정도 대응 가능
    - 최소 2대 ~ 최대 10대 범위 내에서 탄력적 운영
  - Instance Refresh를 통한 무중단 배포
    - ASG의 Instance Refresh 기능은 관리 중인 모든 인스턴스를 새 버전으로 교체
    - Launch Template의 UserData 스크립트에 ECR 이미지 pull 로직 정의
    - Rolling 방식으로 인스턴스를 순차 교체하여 무중단 배포 구현
    - MinHealthyPercentage: 100% 유지 → 기존 인스턴스가 healthy 상태를 유지하다가 새 인스턴스가 정상 기동되면 교체
  - 고가용성 확보를 위한 확장 기반 마련
    - 현재는 단일 AZ 구성이지만, ASG를 활용하면 향후 Multi-AZ 전환 시 설정 변경만으로 자동 분산 배치 가능
    - 헬스 체크 기반 자동 복구 (unhealthy 인스턴스 자동 교체)
    - Multi-AZ 전환 시 가용 영역 장애에도 서비스 지속성 확보

→ 💡 ASG는 단순한 확장 도구가 아니라, 배포 자동화와 향후 고가용성 확장을 동시에 준비하는 핵심 인프라 구성 요소

<br/>

### 3.1.3 단일 AZ 전략 및 Multi-AZ 전환 계획
**현재 구성: 단일 AZ**

본 서비스는 초기 운영 단계에서 단일 가용 영역 구성을 채택했으며, 향후 서비스 성숙도에 따라 Multi-AZ로 전환할 계획이다.

> **AWS EC2 공식 SLA:**
> - 단일 AZ: **99.5%** (월 3.6시간 다운타임 허용)
> - Multi-AZ: **99.99%** (월 4.3분 다운타임 허용)
> - 비용 차이: 약 **26% 증가** (주로 RDS/데이터 전송 $25+/월)

#### 1) 본 서비스에서 발생할 수 있는 실제 장애 패턴에 기반한 우선순위 설정
런칭 초기 단계의 장애 현실:
- AZ 전체 장애와 같은 인프라 레벨 장애는 발생 빈도가 매우 낮고 예측이 어렵다.
  - 정확한 통계는 제공되지 않으나 리전은 2~3년에 1~2회, AZ 단위는 조금 더 빈번하다고 한다.
  - 특히 서비스 런칭 초기 단계에서 단기간 내 AZ 장애를 직접 경험할 가능성은 상대적으로 낮다고 판단했다.
- 애플리케이션 레벨 장애:
    - 코드 버그 크래시: 주 1~2회
    - 배포 실패/롤백: 월 2~3회
    - 인스턴스 장애: 월 1~2회

→ 초기 단계에서는 드물게 발생하는 AZ 장애보다 빈번하게 발생하는 애플리케이션 장애가 실제 다운타임의 90% 이상을 차지     
→ 따라서 Multi-AZ 구성에 추가적인 비용을 투자하기보다, 코드 안정화, 테스트 자동화, 배포 프로세스 개선에 리소스를 집중하는 것이 가용성 향상에 훨씬 효과적

<br/>

#### 2) 단일 AZ에서도 확보 가능한 가용성
**ASG + 헬스 체크만으로 대응 가능한 장애:**
- 인스턴스 장애 → ASG 자동 교체 (3~5분 복구)
- 애플리케이션 크래시 → 헬스 체크 기반 재시작 (1~2분 복구)
- 배포 실패 → Instance Refresh 롤백 (30초~1분 복구)

**대응 불가능한 장애:**
- AZ 전체 장애 (물리적 데이터센터 장애) → Multi-AZ 필수    

→ 단일 AZ + ASG 구성으로도 99.5% 가용성 달성 가능하며, 초기 단계에서 실제로 발생하는 대부분의 장애에 충분히 대응

<br/>

#### 3) Multi-AZ 전환 계획
**전환 트리거:** 다음 하나 이상 충족 시 Multi-AZ 전환 검토   
1. **SLA** 99.99%+ 보장 요구
    - B2B 전환 또는 기업 고객 확보 시 99.9%+ 가용성 보장 요구
    - 서비스 내 유료 요금제 도입으로 서비스 중단이 직접적인 매출 손실로 연결되는 시점
2. **사용자 증가로 인한 장애 영향도 확대**
    - 피크 시간대 동시 접속자가 지속적으로 300명 이상 유지
    - 또는 서비스 중단 1시간당 예상 손실이 Multi-AZ 월 비용을 초과하는 시점

**예상 시점**: v2 커뮤니티 기능 완료 및 SEO 최적화로 자연 유입이 증가하는 시점     
**전환 방식:** ASG Launch Template의 Subnet 설정 변경만으로 즉시 전환 가능

#### 결론
단일 AZ는 초기 단계의 실제 위험(코드 버그 > AZ 장애)에 대응하면서도 비용 효율성을 유지하는 합리적 선택이라 판단했고, 향후 서비스 성장 시 설정 변경만으로 Multi-AZ 전환이 가능하도록 아키텍처 기반을 확보했다.

<br/>

### 3.1.4 부하 테스트를 진행해 한계 수용량 분석
#### 1) 기존 단일 인스턴스의 한계 분석

부하 테스트 결과 요약
- **100 VUs (안정):** RPS 73.6, Latency 70ms. 시스템 리소스가 여유로우며 매우 쾌적함.
- **500 VUs (과부하):** RPS 241, Latency 994ms. 병목 발생.

|**지표**|**100 VUs (안정)**|**500 VUs (과부하)**|**증감률**|**해석**|
|---|---|---|---|---|
|**VUs**|100명|500명|**5배**|입력 부하 증가|
|**RPS**|73.6/s|241.1/s|**3.3배**|처리량이 부하 증가를 따라가지 못함|
|**p95 Latency**|70.9ms|994.2ms|**14배**|대기열(Queue) 적체 심화|

단일 인스턴스의 최대 처리량은 약 240 RPS 내외이며, 동시 접속자가 200명을 초과하는 순간부터 사용자 경험이 저하되었다.

#### 2) 다중 인스턴스로의 확장
스케일 아웃 적용 후 성능 개선 효과 및 새로운 한계점을 측정해보았다.

- 확장 효율성 분석

| **구분**          | **단일 인스턴스 (Limit)** | **다중 인스턴스 (Stable)** | **다중 인스턴스 (Limit)** | **개선 효과**           |
| --------------- | ------------------- | -------------------- | ------------------- | ------------------- |
| **Target VUs**  | 500명 (Fail)         | **1,000명 (Pass)**    | 1,500명 (Fail)       | 수용 인원 **2배 이상** 확보  |
| **Max RPS**     | 241 req/s           | **669 req/s**        | 742 req/s           | 처리량 **약 2.8배** 증가   |
| **p95 Latency** | 994ms               | **119ms**            | 713ms               | 동일 부하 대비 응답속도 대폭 개선 |

다중 인스턴스 전환을 통해 **동시 접속자 1,000명**까지는 **p95 Latency 120ms** 이내의 고성능을 유지할 수 있음을 확인했다.

하지만 다중 인스턴스 환경에서도 트래픽이 1,500명을 넘어서면서 성능 저하가 시작되었고, 2,000명에서는 서비스 불능 상태에 근접했다.

|**구분**|**1,000 VUs (안정)**|**1,500 VUs (지연)**|**2,000 VUs (포화)**|**증감 분석**|
|---|---|---|---|---|
|**RPS**|669 req/s|742 req/s|**758 req/s**|**760선에서 물리적 천장에 도달**|
|**p95 Latency**|**119ms**|713ms|**1,390ms**|부하는 2배이나 지연은 **11배** 폭증|
|**Median Latency**|38ms|576ms|**1,150ms**|일반 사용자도 1초 이상 대기 발생|

- VUs를 1,500에서 2,000으로 33% 늘렸음에도 처리량(RPS)은 고작 2% 증가(742→758)에 그쳤다.
- 이는 클러스터의 CPU 또는 I/O 리소스가 **100% 소진**되었음을 의미한다.

**결론**
현재 인프라 아키텍처의 안정적인 수용 한계는 동시 접속자 1,000명 (RPS 670)이다. 1,200명까지는 버틸 수 있으나, 1,500명 이상부터는 사용자 이탈이 우려되는 성능 저하가 발생한다.

#### 3) 실제 클라우드 환경과의 차이점
하지만 현재 부하테스트는 로컬에서 진행한 것으로 클라우드 인프라 환경을 대변하기에는 부족한 점이 많다.
- 로컬 Docker 환경의 통신은 네트워크 지연이 없지만, 클라우드는 물리적 거리가 존재해 네트워크 지연이 발생한다.
- 사용한 로컬 환경은 SSD를 사용해 초당 입출력이 100,000 IOPS 이상을 넘어가지만, 클라우드 RDS의 gp3는 대략 3,000 IOPS 정도로 30배 정도의 차이가 난다.
- 우리가 사용할 t3 인스턴스는 부하가 몰리면 Burst가 가능하지만, 크레딧이 고갈되는 순간 CPU의 성능이 급격기 하락한다.
- ALB 자체도 갑자기 트래픽이 증가ㅏㅎ면 스케일링하는 데 시간이 걸려 에러가 발생할 수 있다.

이 모든 것들을 고려하여 실제 클라우드 환경에서 견딜 수 있는 부하를 보수적으로 생각할 필요가 있다.

구분 | 로컬 테스트 환경 | AWS 운영 환경 (t3.medium) | 예상 보정값 (현실)
-- | -- | -- | --
Network Latency | 0.05ms | 1~3ms (AZ 내부) | 응답 속도에 +20~50ms 추가
Disk IOPS | 100,000+ | 3,000 (gp3 기본) | DB 쓰기 성능 1/10 토막 예상
CPU Performance | 지속 가능 (Stable) | 크레딧 기반 (Burstable) | 지속 부하 시 성능 급락 위험
Throughput (RPS) | 100% (기준) | 약 60~70% 수준 | 처리량 30% 하향 조정 필요

<br/>

## 3.2 Docker 기반 배포 전략
### 3.2.1 개요 및 이미지 빌드 전략
각 서비스(FE, BE, AI)의 실행 환경을 컨테이너로 격리하여 배포합니다. GitHub Actions CI 파이프라인과 연동하여, 소스 코드 변경 시 자동으로 Docker Image를 빌드하고 레지스트리(ECR)에 푸시하는 전략을 취합니다.

1. 한 번 빌드된 이미지는 수정하지 않으며, 설정 변경이 필요할 경우 새 이미지를 빌드하여 교체합니다.
2. 아티펙트 주입: 빠른 배포를 위해서 CI 서버(GitHub Actions)가 빌드하고 결과물만 Docker에 넣는다.

### 3.2.2 Dockerfile 작성 규칙
모든 서비스의 Dockerfile은 다음 4가지 최적화 규칙을 준수하여 작성되었습니다.

1. 베이스 이미지 최적화: 
    - 전략: alpine 또는 slim 태그가 붙은 경량화 OS 사용.
    - 선택:
        - Java: `openjdk:17` (470MB) → `temurin:17-jre-alpine` (170MB, -64%)
        - Node: `node:20` (1GB) → `node:20-alpine` (50MB, -95%)
        - Python: `python:3.10` → `python:3.10-slim`
          - Note: Python은 Alpine 사용 시 `musl-libc`와 표준 `glibc` 간의 호환성 문제로 numpy, pandas 등 C 확장 모듈 빌드에 실패하거나 성능 저하가 발생할 수 있어, 호환성이 뛰어난 Debian 계열의 Slim 이미지를 채택했습니다.
    - 효과:
        - 표준 이미지 대비 평균 70~90%의 용량 절감
        - ECR 스토리지 비용 절감 및 Auto Scaling 시 노드 초기화(Image Pull) 속도 개선.

    - 왜 Alpine인가요?
        - 장점: 이미지 크기가 매우 작아 배포(Pull/Push) 속도가 빠르고, 저장소 비용이 절약됩니다. 또한, OS에 포함된 패키지가 적어 보안 취약점(CVE) 노출 가능성이 줄어듭니다.
        - 단점: 표준 C 라이브러리인 glibc 대신 musl-libc를 사용합니다. 이로 인해 C/C++ 바인딩이 필요한 일부 라이브러리(예: Python의 Numpy, Java의 일부 네이티브 라이브러리)에서 호환성 문제나 성능 저하가 발생할 수 있습니다.
        - 대안: 호환성 문제가 발생하면 Debian Slim 이미지를 선택합니다.
   
2. 빌드 전략 이원화

언어별 특성에 맞춰 Artifact Injection과 Multi-stage Build 방식을 혼용하여 안정성을 고려했습니다.
- Type A: Artifact Injection (Java, Node.js)
    - 방식: CI(GitHub Actions) 환경에서 빌드 및 테스트가 완료된 결과물(Jar, Standalone 폴더)을 도커 이미지로 복사(COPY)만 수행합니다.
    - 장점: 도커 빌드 시간을 단축하며, CI 툴의 캐싱 기능을 활용할 수 있습니다.
    - 전제: Java(JVM)와 Node.js는 크로스 플랫폼 호환성이 뛰어나 외부 빌드 결과물을 그대로 사용해도 안전합니다.

- Type B: 이미지 레이어 캐싱
    - 방식: 소스 코드와 requirements.txt만 복사한 후, 도커 컨테이너 내부에서 pip install을 수행합니다.
    - 이유: Python의 주요 AI 라이브러리(PyTorch, Numpy 등)는 OS 의존적인 C 바이너리를 포함합니다. CI 서버(Ubuntu)에서 빌드한 가상환경(venv)을 그대로 복사할 경우, 컨테이너(Debian Slim)와의 OS 불일치로 인해 런타임 오류(GLIBC Not Found 등)가 발생할 수 있습니다.
    - 해결: 도커 내부 빌드를 통해 빌드 환경과 실행 환경을 일치시켜 안정성을 확보했습니다.

3. 레이어 캐싱 효율화
  - 전략: 변경이 잦은 소스 코드(COPY . .)보다 변경이 적은 의존성 설치(COPY requirements.txt 등)를 Dockerfile 상단에 배치합니다.
  - 효과: 소스 코드 수정으로 인한 재배포 시, 무거운 AI 라이브러리 설치 과정을 생략하여 빌드 속도를 최적화했습니다.

4. 보안 및 권한 관리 (Security Context)
    - 전략: 최소 권한 원칙에 따라 컨테이너 내부에서 root 계정 사용을 엄격히 제한합니다.
    - 적용:
        - Java: nobody (시스템 기본 비특권 계정) 사용.
        - Node.js: nextjs (전용 비특권 계정) 생성 및 할당.
    - 효과: 컨테이너가 침해당하더라도 공격자가 호스트 시스템의 루트 권한을 획득하는 것을 방지합니다.

5. 서비스 별 컨테이너 명세

| 구분 | 컨테이너 이미지 | 역할 및 주요 설정 | 통신 방식 |
| -- | -- | -- | -- |
| FE | `node:20-alpine` | Next.js Standalone <br/> - `.next/standalone`으로 경량화 실행 <br/> - 정적 리소스 서빙 최적화 | In: ALB (Port 3000) <br/> Out: Backend |
| BE | `eclipse-temurin:17-jre-alpine` | Spring Boot API <br/> - Graceful Shutdown 적용 <br/> | In: FE (Port 8080) <br/> Out: AI, S3, Postgre RDS (Port 5432) |
| AI | `python:3.11-slim` | Fast API Server <br/> - LLM(RunPod) 요청 중계 및 전처리 <br/> - 벡터 유사도 기반 연산 <br/> GPU 불필요 (CPU 추론/중계용) | In: BE (Port 8000) <br/> Out: NAT Gateway (RunPod Serverless) |
| Vector | `chromadb/chroma:latest` | Vector Search <br/> - 임베딩 데이터 저장소 | In: AI Server (Port 8000) <br/> Out: None(폐쇄망) |

### 3.2.3 서비스별 Dockerfile 상세
1. Backend (SpringBoot)
```DockerFile
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# 3. CI에서 빌드된 JAR 파일을 바로 복사
COPY app.jar app.jar

# 4. 보안 및 실행 설정
# 보안을 위해 nobody 유저 사용
USER nobody

# urandom을 사용해 서버 시작 속도를 단축
ENTRYPOINT ["java", "-Djava.security.egd=file:/dev/./urandom", "-jar", "app.jar"]
```

2. Frontend (Next.js Standalone)
```DockerFile
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV production
# 텔레메트리(정보수집) 비활성화
ENV NEXT_TELEMETRY_DISABLED 1

# 보안을 위해 non-root 유저 생성 및 사용
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# CI에서 생성된 Standalone 결과물 폴더들을 그대로 복사
COPY public ./public
COPY .next/static ./.next/static
COPY .next/standalone ./

USER nextjs

EXPOSE 3000
ENV PORT 3000

# server.js가 Standalone 모드의 진입점임
CMD ["node", "server.js"]
```

3. AI Server (Fast API) 멀티스테이징
```Dockerfile
FROM python:3.11-slim AS runner
WORKDIR /app

# 1. 의존성 파일만 먼저 복사 (캐싱 활용을 위해)
COPY requirements.txt .

# 2. 도커 안에서 설치 (OS 호환성 확보)
# --no-cache-dir 옵션으로 이미지 크기 줄이기
RUN pip install --no-cache-dir -r requirements.txt

# 3. 소스 코드 복사 (이게 바뀌어도 위 단계는 캐싱됨)
COPY . .

# 환경변수 설정 (버퍼링 없이 로그 즉시 출력)
ENV PYTHONUNBUFFERED=1

EXPOSE 8000
```

4. Vector DB (ChromaDB)
```YAML
services:
  chroma-db:
    image: chromadb/chroma:latest  # 공식 이미지 사용
    container_name: chroma-db
    ports:
      - "8000:8000"
    volumes:
      # 컨테이너가 죽어도 데이터가 살아남도록 호스트와 연결
      # 운영 환경에서는 EBS 볼륨 마운트 권장
      - ./chroma_data:/chroma/chroma
    environment:
      - IS_PERSISTENT=TRUE
```

### 3.2.4 환경별 인프라 전략
운영 환경과 개발 환경의 논리적 아키텍처 일치성을 보장하기 위해 Docker Compose를 활용하여 AWS VPC 네트워크 구조를 시뮬레이션합니다. (논리적인 구조는 동일하게 하되, 인스턴스의 스펙만 최소화)

1. 환경별 구성 비교

| 구분 | 운영 환경 (Production)| 개발 환경 (Develop / Mini-Prod)| 비고 |
| -- | -- | -- | -- |
| 아키텍처 | 3-Tier VPC (Private Subnet) | Docker Networks (Bridge Driver) | 네트워크 격리 정책 사전 검증 |
| 로드밸런서 | Public ALB | Nginx | 라우팅 규칙 동일화 |
| 서버 구조 | Multi EC2 + ASG | Single EC2 | 개발 서버는 트래픽 분산이 필요 없음 |
| 서버 개수 | Auto Scaling (최소 2대 ~ 최대 10대) | Auto Scaling (최소 1대 고정) | 고가용성 필요 없음 |
| DB | AWS RDS (Multi-AZ) | Docker Container on EC2 | 개발 비용 절감 |

2. 비용 효율화 전략

개발 서버는 업무 시간 외(새벽 2시 ~ 오전 9시)에는 리소스를 점유할 필요가 없으므로, AWS Instance Scheduler나 간단한 Lambda 함수를 사용하여, ASG의 `Desired Capacity`를 0으로 만들고, 아침에는 다시 1로 만든다.

- 월간 예상 비용 비교 (AWS us-east-1 기준)
    - 운영 서버: ALB($16) + RDS t3.micro($18) + EC2 t3.small 1대($15) + t3.medium 2대($60) ≈ $109/월
    - 개발 서버: Spot Instance t3.medium 1대($10) + EBS($5) + Scheduling 적용(-30%) ≈ $10.5/월
    - 인프라 통합 및 Spot 인스턴스 활용을 통해, 월 약 80% 이상의 인프라 비용을 절감할 수 있습니다.

3. 하나의 인스턴스에서 모든 서비스를 실행하는 docker-compose 파일
```YAML
version: '3.8'

# [네트워크 시뮬레이션]
# AWS의 VPC 및 Subnet 격리 효과를 냄
networks:
  public_net:  # Public Subnet (외부 노출용)
    driver: bridge
  private_net: # Private Subnet (내부 통신용 - FE/BE/AI)
    driver: bridge
  data_net:    # DB Subnet (데이터용 - BE/AI/DB)
    driver: bridge

volumes:
  postgres_data:
  chroma_data:

services:
  # 1. Public ALB Simulation (Nginx)
  # 외부 요청을 받아 FE와 BE로 라우팅하는 역할
  alb:
    image: nginx:alpine
    container_name: public-alb
    ports:
      - "80:80"   # HTTP 요청 수신
      - "443:443" # HTTPS 요청 수신
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - frontend
      - backend
    networks:
      - public_net
      - private_net

  # 2. Frontend (Next.js)
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: frontend
    restart: always
    environment:
      # 브라우저용 API 주소 (Public Nginx를 타야 함)
      - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL:-http://localhost/api}
      # SSR용 내부 API 주소 (Docker 내부망으로 백엔드 직통)
      - INTERNAL_API_URL=http://backend:8080
    networks:
      - private_net

  # 3. Backend (Spring Boot)
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: backend
    restart: always
    environment:
      - SPRING_PROFILES_ACTIVE=dev
      # DB 연결 (Data Net)
      - DB_HOST=postgres
      - DB_PORT=5432
      # AI 서버 연결 (Private Net)
      - AI_API_URL=http://ai-server:8000
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - private_net # 프론트/AI와 연결
      - data_net    # DB와 연결


  # 4. AI Server (FastAPI)
  ai-server:
    build:
      context: ./ai
      dockerfile: Dockerfile
    container_name: ai-server
    restart: always
    environment:
      # 외부 RunPod 연결 (NAT Gateway 역할은 호스트가 수행)
      - RUNPOD_API_KEY=${RUNPOD_API_KEY}
      # 벡터 DB 연결 (Data Net)
      - CHROMA_HOST=chroma-db
      - CHROMA_PORT=8000
    networks:
      - private_net # 백엔드와 연결
      - data_net    # Chroma와 연결

  # 5. Database (PostgreSQL)
  postgres:
    image: postgres:15-alpine
    container_name: postgres
    restart: always
    environment:
      - POSTGRES_USER=myuser
      - POSTGRES_PASSWORD=mypassword
      - POSTGRES_DB=mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U myuser -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - data_net

  # 6. Vector DB (ChromaDB)
  chroma-db:
    image: chromadb/chroma:latest
    container_name: chroma-db
    restart: always
    volumes:
      - chroma_data:/chroma/chroma
    environment:
      - IS_PERSISTENT=TRUE
    networks:
      - data_net
```
4. nginx.conf 파일
```conf
events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    upstream frontend_upstream {
        server frontend:3000; # Docker Service Name 사용
    }

    upstream backend_upstream {
        server backend:8080;  # Docker Service Name 사용
    }

    server {
        listen 80;
        server_name localhost;

        # 1. API 요청은 백엔드로 (Spring Boot)
        location /api/ {
            proxy_pass http://backend_upstream;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        # 2. 그 외 모든 요청은 프론트엔드로 (Next.js)
        location / {
            proxy_pass http://frontend_upstream;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```


<br/>

### 3.2.5 컨테이너 레지스트리 선정: ECR (AWS Elastic Container Registry)
#### 목적: Docker 이미지 저장 및 배포를 위한 Private 레지스트리 선택
컨테이너 기반 배포를 위해서는 빌드된 Docker 이미지를 저장하고 운영 서버에서 pull할 수 있는 레지스트리가 필요하다. 주요 선택지로는 Docker Hub와 AWS ECR이 있으며, 본 서비스는 AWS 인프라 기반으로 구성되어 있어 ECR을 선택

비교 항목 | Docker Hub | ECR
-- | -- | --
비용 | $40+/월 (NAT Gateway 필요) | $8+/월 (VPC Endpoint)
인증 방식(보안) | Docker 로그인 (Username/Password) | IAM Role 기반 자동 인증 및 세밀한 제어 가능
성능 | 인터넷 경유 (느림) | AWS 내부 네트워크 (빠름)
보안 | Public 인터넷 노출 | VPC 내부, 완전 격리

    
#### 선정 근거: 
#### 1) AWS와의 강력한 호환성 및 관리 단순화
- Docker Hub 사용 시: Docker Hub 계정, Access Token 등 추가 관리 포인트 발생
- ECR 사용 시: IAM Role 기반 인증으로 별도 자격 증명 없이 자동 인증

#### 2) 불필요한 외부 통신 트래픽 비용 절약
- 현재 배포 대상인 Frontend/Backend ASG는 Private Subnet에 위치
- ECR + VPC Endpoint 사용 시: 트래픽이 AWS 내부 네트워크를 경유
- 외부 통신 위한 선택지
  - NAT Gateway: 월 $40+
  - NAT Instance: 저렴하지만 SPOF, 확장성 제한, 운영 부담 증가
  - 본 서비스는 이미 FastAPI → RunPod LLM 통신을 위해 NAT Gateway를 구성했지만, Docker 이미지 배포를 위해 NAT 트래픽을 추가로 소비하는 것은 비효율적
> ECR은 내부적으로 S3를 사용하므로 S3 VPC Endpoint를 활성화하면 이미지 레이어 다운로드 시 인터넷을 경유하지 않습니다.

####  결론
ECR 선택은 단순한 비용 절감(월 약 $35~40 절감)을 넘어서, 관리 복잡도 감소, 보안 강화, 배포 속도 향상을 동시에 달성하는 합리적 선택이었다. 특히 AWS 기반 인프라에서 IAM 기반 통합 인증과 VPC Endpoint를 통한 내부망 통신은 운영 안정성과 보안 측면에서 큰 이점을 제공한다.

---
<br/>

# 4. CI/CD 워크플로우 예시 및 롤백 전략
### 예시: Backend CI/CD with Docker
- 선정한 레지스트리 ECR 활용
- 인스턴스 ARM64를 활용하기 위해 QEMU + Buildx 설정 추가
- ASG Instance Refresh 활용 (무중단 배포 포함)

### 특징: 장애 대응 및 롤백 전략
#### 1) 이미지 태그 기반 롤백
- 모든 배포는 커밋 SHA 기반 이미지 태그로 식별 (backend:abc1234, backend:latest)
- 장애 발생 시 이전 버전 이미지 태그로 즉시 롤백 가능

#### 2) ASG Rolling 방식 무중단 롤백
- MinHealthyPercentage: 100 설정으로 기존 인스턴스 유지하며 순차 교체
- 새 버전 배포 실패 시:
  - 헬스체크 실패한 인스턴스 자동 종료
  - 기존 정상 인스턴스는 계속 트래픽 처리
  - 사용자 영향 최소화 (무중단)

#### 3) ECR 이미지 보관 정책
- 최근 10개 이미지 태그 유지 (Lifecycle Policy)
  - 최근 배포 이력 추적 가능
  - 필요 시 과거 버전으로 즉시 롤백 가능


```yaml 
name: Backend CI/CD

on:
  pull_request:
    types: [opened, synchronize, closed]
    branches: [dev, main]

env:
  ECR_REGISTRY: ${{ secrets.ECR_REGISTRY }} # ECR 레지스트리 주소
  ECR_REPOSITORY: backend
  AWS_REGION: us-east-1

jobs:
  ci: # PR 대상: Full CI (Lint → Build → Test → Artifact)
    # closed는 제외 (병합 시에는 CD만 실행)
    if: github.event.action == 'opened' || github.event.action == 'synchronize' # || github.event.action == 'closed'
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

      # Phase 1: Lint (Checkstyle) - 코드 스타일 및 정적 분석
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
          name: backend-jar-${{ github.sha }}  # 아티팩트 이름 (커밋 SHA로 고유하게 식별)
          path: build/libs/*.jar               # 업로드할 JAR 파일 경로
          retention-days: 14
          compression-level: 0  # JAR는 이미 압축됨

  build-and-push:
    needs: ci  # ci Job이 성공적으로 완료되어야 실행
    if: github.event.action == 'opened' || github.event.action == 'synchronize'
    runs-on: ubuntu-latest

    steps:
      # 1. 코드 체크아웃 (Dockerfile 사용 위해)
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. 이전 Job에서 빌드한 JAR 파일 다운로드
      - name: Download JAR Artifact
        uses: actions/download-artifact@v4
        with:
          name: backend-jar-${{ github.sha }}  # ci Job에서 업로드한 아티팩트 다운로드
          path: build/libs                     # 다운로드 위치 (Dockerfile에서 참조)

      # 3. QEMU 설정 (멀티 플랫폼 빌드를 위한 CPU 에뮬레이터)
      # AMD64 머신에서 ARM64 이미지를 빌드하기 위해 필요
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v3

      # 4. Docker Buildx 설정 (멀티 플랫폼 빌드 지원)
      # 여러 아키텍처(AMD64, ARM64)를 동시에 빌드할 수 있게 해줌
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # 5. AWS 자격 증명 설정
      # ECR에 접근하기 위한 AWS 계정 인증
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      # 6. Amazon ECR 로그인
      # Docker 이미지를 ECR에 푸시하기 위해 로그인
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      # 7. Docker 이미지 빌드 및 ECR 푸시
      # 멀티 플랫폼(AMD64 + ARM64) 이미지 빌드
      - name: Build and Push Docker Image
        uses: docker/build-push-action@v5
        with:
          context: .                              # 빌드 컨텍스트 (현재 디렉토리)
          file: Dockerfile                        # 사용할 Dockerfile
          push: true                              # 빌드 후 ECR에 푸시
          platforms: linux/arm64                  # AWS 인스턴스에서 ARM64로 사용하기 위함
          provenance: false                       # 불필요한 메타데이터 파일 생성 방지
          tags: |
            ${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ github.sha }}
            ${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:latest
          # 태그 설명:
          cache-from: type=gha
          cache-to: type=gha,mode=max             # GitHub Actions 캐시에 레이어 저장

  deploy:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃 (태깅용)
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. AWS 자격 증명 설정
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      # 3. docker-compose.yml을 S3에 업로드
      # ASG의 새 인스턴스가 시작될 때 UserData 스크립트에서 이 파일을 다운로드하여 사용
      - name: Upload docker-compose to S3
        run: |
          aws s3 cp ./docker-compose.yml s3://${{ secrets.S3_BUCKET }}/docker-compose.yml
          # aws s3 cp ./Dockerfile s3://${{ secrets.S3_BUCKET }}/Dockerfile

      # 4. ASG Instance Refresh 시작
      # Auto Scaling Group의 모든 인스턴스를 새 버전으로 교체 (무중단 배포 - 롤링)
      # Launch Template 로직 예시: 새 인스턴스가 뜰 때(UserData 실행 시)
      # 1) S3에서 docker-compose.yml 다운로드
      # 2) (필요하면) .env도 Parameter Store에서 가져오기
      # 3) docker compose up -d 실행
      # 4) 이 compose가 ECR에서 backend:latest 또는 특정 태그를 pull
      # 5) 헬스체크 통과하면 기존 인스턴스가 내려감
      - name: Start ASG Instance Refresh
        run: |
          aws autoscaling start-instance-refresh \
            --auto-scaling-group-name ${{ secrets.ASG_NAME }} \
            --strategy Rolling \
            --preferences '{"MinHealthyPercentage": 100, "InstanceWarmup": 100}'
          # 새 인스턴스가 Healthy 상태가 되면 이전 인스턴스 종료

  #9. Discord 알림 (성공/실패 여부 알림)
  # notify:
  #  name: Notify Discord
  #  needs: [ ci, build-and-push, deploy ]
  #  if: always()
  #  runs-on: ubuntu-latest
  #  steps:
  #    - name: Send Discord notification
  #      env:
  #        DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
  #        STATUS: |
  #          CI=${{ needs.ci.result }},
  #          BUILD=${{ needs.build-and-push.result }},
  #          DEPLOY=${{ needs.deploy.result }}
  #      run: |
  #        curl -sS -X POST -H "Content-Type: application/json" \
  #          -d "{\"content\":\"Backend CI/CD finished\\n${STATUS}\\ncommit: ${{ github.sha }}\"}" \
  #          "$DISCORD_WEBHOOK_URL

```


--- 
<br/>

# 5. 개선 및 확장 계획
### 5.1 실시간 모니터링 및 알림 체계 강화

- **모니터링**
  - Prometheus, Grafana 등을 도입하여 CPU, 메모리, 요청 수, 응답 시간 등 서비스/인프라 메트릭을 실시간 시각화
  - Backend, AI 서버 등 서비스 단위 성능 추이 분석을 통해 병목 구간 사전 파악
- **에러 및 로그 추적**
  - Sentry, APM 등을 활용해 애플리케이션 레벨 오류(Stack Trace, Runtime Error) 수집
  - 로그 및 메트릭 데이터 분석을 통한 지속적인 성능 개선
- **알림 체계**
  - 장애 및 임계치 초과 시 Slack/Discord 등 협업 툴로 즉시 알림 전송
  - CI/CD 파이프라인 실패, 배포 실패, 인프라 이벤트에 대한 자동 알림 구성

<br/>

### 5.2 ECS + Fargate 기반 오케스트레이션 도입 (중간 확장 단계)

현재 EC2 + ASG 기반 컨테이너 운영은 비교적 단순하지만,   
서버(OS, Docker, UserData, AMI) 관리 부담이 존재한다는 한계가 있다.   
이에 따라 Kubernetes 도입 이전 단계로 ECS + Fargate 전환을 우선 고려한다.   

- **서버리스 컨테이너 운영**
  - EC2 인스턴스 관리 없이 컨테이너(Task) 단위로 실행
  - OS 패치, AMI 관리, Docker 런타임 관리 부담 제거
- **서비스 단위 확장 및 장애 격리**
  - Frontend / Backend / AI 서버를 ECS 서비스 단위로 분리
  - 특정 서비스 트래픽 증가 시 해당 서비스만 독립적으로 Scale-out 가능
- **배포 및 운영 자동화**
  - ALB + ECS 연동을 통한 자동 헬스체크 및 롤링 배포
  - 필요 시 롤링, 블루/그린 무중단 배포 고도화
- **비용 및 운영 효율**
  - 트래픽 변동에 따라 Task 단위로 자원 사용 → 과도한 인스턴스 유지 비용 감소
  - 개인/소규모 팀 환경에서 Kubernetes 대비 학습·운영 비용이 낮음

<br/>

### 5.3 Kubernetes 기반 클라우드 네이티브 아키텍처 확장

서비스 규모가 더 커지고 배포/운영 요구가 복잡해질 경우, Kubernetes 기반 아키텍처로의 확장을 고려한다.

- **고급 오케스트레이션 요구 대응**
  - 복잡한 배포 전략(Canary, Progressive Delivery)
  - 다양한 워크로드(API, 배치, AI 추론, 비동기 작업 등) 통합 운영
- **표준화된 생태계 활용**
  - Kubernetes 표준 리소스 및 오픈소스 생태계 활용
  - 서비스 메시, HPA, 커스텀 컨트롤러 등 확장 가능성 확보
- **멀티 환경/확장성 대응**
  - 향후 멀티 클라우드 또는 온프레미스 환경 확장 가능성 고려

<br/>

### 5.4 GitOps 기반 운영 자동화

인프라 및 애플리케이션 배포를 선언형으로 관리하기 위해 GitOps 도입을 계획한다.

- ArgoCD, Helm 등을 활용해
  - 모든 배포 상태를 Git 저장소 기준으로 관리
  - 배포 이력 추적 및 롤백 단순화
- CI는 이미지 빌드/테스트에 집중하고, CD는 GitOps 도구가 클러스터 상태를 자동 동기화하는 구조로 발전

