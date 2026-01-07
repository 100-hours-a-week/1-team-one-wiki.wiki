# 💡 BigBang 수작업 배포 도입 배경
## 1. 서비스 현황
- 서비스 초기 단계로, 최소 기능(MVP) 개발 및 검증에 집중
- 빠른 기능 추가 및 테스트가 반복되는 짧은 개발 주기를 운영 중이며, 프로덕션 수준의 복잡한 인프라가 요구되지 않음
- MVP 단계에서만 사용할 임시 인프라 구성 예정

<br/>

## 2. BigBang 수작업 배포 방식 채택 배경
- MVP를 목표로 개발하고 테스트하는 수준의 현재 서비스는 단일 인스턴스에서 충분히 구동 가능
- 수작업 배포를 통해 배포 프로세스 전체를 단계별로 직접 경험함으로써, 구성원들이 서비스 인프라 전반에 대한 이해도와 책임 의식을 높일 수 있음
- 다양한 클라우드 리소스가 추가되면 초기에는 오히려 디버깅 포인트가 많아져 개발 속도가 느려질 수 있음
- 현재 단계에서는 오류 발생 지점을 최소화하여 빠르게 대응할 수 있도록 하는 것이 우선

<br/>

## 3. 클라우드 플랫폼 선정

### 3-1. 플랫폼 비교 및 선정 
항목 | GCP | AWS | Azure | NCloud | 근거
-- | -- | -- | -- | -- | --
무료 크레딧 | $300 (3개월) | $200 (6개월) | $200 (1개월) | ₩100,000 (3개월) | 공식 크레딧 정책
인스턴스 비용(2 vCPU, 8GB) | ~$24/월(e2-medium USD 0.0335/h) | ~$30/월(t3.medium USD 0.0416/h) | ~$70/월(D2s) | ~₩85,000/월(Standard-g2) | 공식 가격표(2026.01 기준)
시장 수요 | 중간(약 300+) | 높음(약 500+)  | 중간(약 300+) | 낮음(100 미만) | 원티드/사람인 채용공고
레퍼런스(학습,커뮤니티) | 많음 | 매우 많음 | 많음 | 제한적 | 공식 문서, GitHub 예제, StackOverflow Q/A
관리형 서비스 | 150+ 서비스 | 200+ 서비스 | 150+ 서비스 | 50+ 서비스 | 공식 서비스 카탈로그
CLI 친화성 | 높음 | 높음 | 중간 (Portal 중심) | 중간 | 공식 문서

- GCP 선택 및 근거:
  - **비용 효율성**: 무료 크레딧 $300으로 초기 단계(V1- MVP) 전체를 무료로 운영 가능하며, 크레딧 소진 후에도 인스턴스 비용이 AWS 대비 20% 저렴해 필요 시 추가 활용 가능
  - **낮은 학습 곡선**: 팀원들의 AWS 경험을 활용 가능. GCP의 Compute Engine, Cloud Storage, VPC 등 핵심 개념이 AWS의 EC2, S3, VPC와 1:1 대응되어 학습 시간 최소화
  - **AWS 마이그레이션 용이성**: GCP에서 구축한 IaaS 아키텍처(VPC 구조, 서브넷 설계, 방화벽 규칙, IAM 권한 관리)를 AWS로 거의 그대로 이전 가능하여 전환 시 재학습 비용 없음

- 타 플랫폼 미선택 이유:
  - **Azure**:
    - Windows Server 중심 설계로 Portal(GUI) 기반 워크플로우 강조. 리눅스 CLI 지원은 하지만 대부분의 설정이 Portal을 거쳐야 하여 팀의 CLI 기반 개발 환경과 불일치
    - 서비스 명명 체계가 AWS/GCP와 상이(예: Virtual Network vs VPC, App Service vs Compute Engine)하여 AWS 마이그레이션 시 추가 학습 비용 발생
    - GCP 대비 비용이 조금 더 비쌈
  - **NCloud**
    - 무료 크레딧 10만원(약 $85)으로 타 플랫폼 대비 1/3 수준이며, 관리형 서비스 종류도 제한적(50+ vs 150+)
    - 국내 플랫폼이지만 글로벌 레퍼런스가 비교적 부족(GitHub 1만 미만, Stack Overflow 질문 수백 건)으로 트러블슈팅 시 해결 사례 찾기 비교적 어려움

### 3.2 AWS 마이그레이션 계획
- GCP 금액 산정
전환 근거:
- 프로젝트 지원금 활용: AWS 100만원 지원금을 인프라 구축에 투자하여 안정적 운영 가능
- 관리형 서비스 생태계: AWS는 업계 최다 관리형 서비스(200+)를 보유하여 필요한 ECS, RDS, CloudFront 등 다양한 관리형 서비스를 즉시 활용 가능
- 아키텍처 이전 용이성: GCP에서 설계한 VPC 구조, IAM 권한 관리, 로드 밸런싱, 서브넷 구성 등의 IaaS 개념을 AWS로 직접 적용 가능하여 마이그레이션 리스크 최소화
- 시장 표준: AWS는 채용 시장에서 가장 높은 수요(500+ 채용공고)를 보이며, 가장 풍부한 레퍼런스(GitHub 100만+)를 보유하여 팀원들의 클라우드 역량 강화에 유리

<br/>

## 4. GCP 기반 단일 인스턴스 구성
### 4-1. Compute Engine: e2-medium (vCPU 2개, 메모리 4GiB)

서비스 구성요소 | 기술 스택 | 유휴 상태 | 부하 상태 | 제한 설정 | 비고
-- | -- | -- | -- | -- | --
Backend | Spring Boot | 350MB ~ 500MB | 800MB ~ 1GB+ | 1024MB (-Xmx1024m) | JVM 메모리 제한 설정 필요.
Frontend | Next.js (SSG/ISR) | 150MB ~ 250MB | 300MB ~ 600MB | 512MB | 트래픽 증가 시 Node.js 힙 메모리 증가.
AI Server | FastAPI (Python) | 40MB ~ 60MB | 80MB ~ 150MB | 200MB | LLM 모델에 GPU가 필요하니 별도의 인스턴스 필요.
Database | MySQL | 300MB ~ 400MB | 500MB ~ 800MB | 1GB (my.cnf 설정) | OS 캐시를 제외한 순수 프로세스 메모리.
System/Etc | Ubuntu + Nginx | 300MB ~ 400MB | 400MB ~ 500MB | - | OS 커널, SSH, 로깅, Nginx 등 기본 점유.
총합 (Total) | - | ~1.5GB | ~2GB ~ 3GB+ | 4GB (e2-medium) | 부하가 늘어날 시 4GB 한계에 도달함.
- Spring + Next.js + DB + AI 서버가 동시에 실행 가능한 최소한의 사양
  - 초기에는 사용자 수가 적어 충분할 것으로 예상(모니터링 이후 e2-standard-2(vCPU2, 메모리 8GiB) 업그레이드)
  - 속도가 느려지겠지만 스왑 메모리를 2GB ~ 4GB 정도 설정 필요
  - Java의 빌드는 메모리를 많이 사용하므로 로컬에서 진행해야 함
- 구성 요소: Next.js(SSR) + Spring Boot + FastAPI + DB(미정)
- 네트워크: VPC 단일 퍼블릭 서브넷, Nginx 리버스 프록시

### 4-2. Seoul(asia-northeast3) 기준 일주일 예상 견적서
항목 | 사양 및 기준 | 시간당 단가 (추정) | 1주일(168시간) 비용
-- | -- | -- | --
Compute Engine | e2-medium (2 vCPU, 4GB RAM) | $0.046 / hour | **$7.73**
Boot Disk | SSD (Balanced PD) 30GB(OS + 스왑메모리 + DB용) | 월 $3.60 수준(주당 약 $0.84) | **$0.84**
Public IP | 외부 고정/임시 IP(2024년부터 유료화됨) | $0.005 / hour | **$0.84**
Network | 트래픽 전송료 (Egress)(MVP라 트래픽 적음 가정) | $0.12 / GB | **$0.10**
합계 |   |   | **약 $9.51**

- 단일 인스턴스 기준으로 일주일에 약 $10의 비용이 청구될 것으로 예상됨

<br/>

## 5. 인프라 용량 산정

### 5-1. 병목 구간 분석 및 리스크 예측

현재 단일 인스턴스(e2-medium, 2 vCPU) 환경에서 4개의 주요 서비스(Next.js, Spring Boot, FastAPI, MySQL)를 동시에 구동할 경우, CPU 연산 능력이 가장 치명적인 병목 구간이 될 것으로 분석됨
- 부하 발생 메커니즘
  - 사용자가 회원가입/로그인 후 메인 페이지에 접속하는 1번의 행동을 할 때, 내부적으로 발생하는 트래픽은 다음과 같다.
  - 랜딩/페이지 요청: Next.js의 SSG/ISR(Incremental Static Regeneration) 수행
  - API 데이터 요청: Spring Boot를 통한 비즈니스 로직 및 DB 조회 (화면당 평균 2~3회)
  - 정적 리소스: Nginx를 통한 CSS, JS, 폰트 서빙 (하지만, 이는 영향을 주는 요청이 아니므로 제외)

사용자 1명이 페이지 전환 또는 새로고침 시 평균 2건의 부하 요청(SSR + API)을 발생시킨다고 가정

### 5-2. 한계 트래픽 시나리오

- 동시 접속자 50명이 발생 했을 때 부하는 다음과 같다.
  - 요청량(RPS): 50 (동시 접속자 수) × 2 (요청) = 100 RPS
  - 요구사항: 1초에 100건의 요청을 처리하기 위해서는, 요청 1건당 처리 시간이 20ms 이내여야 함.
  - 현실적 한계: Next.js의 렌더링과 Spring/DB 조회를 포함한 실제 응답 시간은 100ms ~ 300ms로 예상됨.
  - 결론: 요구 처리 속도(20ms)보다 실제 처리 속도(100ms+)가 현저히 느리므로, 동시 접속 50명 시점에서 서버가 fail할 가능성이 매우 높음.

### 5-3. 사용자 트래픽 패턴 및 행동 모델링

서비스의 특성(운동/스트레칭 가이드)과 타겟 유저(사무직)를 고려하여 다음과 같은 트래픽 패턴을 가정한다.
- 타겟 페르소나: 장시간 좌식 근무를 하는 사무직 근로자
- 피크 타임: 점심시간 (12:00 ~ 13:00) 및 업무 시작 전/후
- 트래픽 집중도: 일반적인 IT 서비스 기준을 적용하여, 일일 전체 트래픽의 15%가 피크 타임 1시간에 집중될 것으로 가정.
- 평균 체류 시간: 알림을 받고 스트레칭 시작 후 끝날 때까지 약 10분

### 5-4. 서비스 수용 용량 산정

앞서 분석한 기술적 한계점(동시 접속 50명)을 기준으로, 실제 서비스 가능한 사용자 규모(DAU/MAU)를 역산출

- 시간당 최대 수용 인원
  - 서버가 붕괴되지 않고 버틸 수 있는 최대 동시 접속자는 50명이며, 사용자 1명의 체류 시간은 10분이다.
  - 회전율: 60분 / 10분 = 6회전/시간
  - 피크 타임 수용 인원: 50명(동시 접속) × 6회전 = 300명/시간

- 일일 활성 사용자 (DAU) 추정
  - 가장 바쁜 1시간 동안 300명을 수용할 수 있다면, 하루 전체 수용 가능한 사용자는 다음과 같다.
  - 산출 공식: 피크타임 수용 인원 ÷ 트래픽 집중도 (15%)예상 
  - DAU: 300명 ÷ 0.15 = 2,000 DAU

- 월간 활성 사용자 (MAU) 및 고착도
  - 본 서비스는 '게이밍 요소'와 '주기적 알림'을 통해 사용자의 재방문을 적극 유도하므로, 일반적인 커뮤니티보다 높은 고착도를 가정한다. 
  - 예상된 고착도: 30% (DAU/MAU Ratio)
  - 예상 MAU: 2,000 DAU ÷ 0.3 = 약 6,600 MAU

### 5-5. 종합 결론
  - 현재 구성된 단일 인스턴스 인프라는 기술적으로 동시 접속자 50명, 일일 방문자 2,000명 규모의 트래픽을 안정적으로 처리할 수 있을 것으로 예상된다.
  - 이는 초기 MVP 검증 및 시장 진입 단계의 목표 트래픽을 소화하기에 충분한 수치이며, 향후 DAU가 2,000명을 상회하는 시점에 Scale-up 또는 Scale-out을 고려해야 한다.

---

# 📜 배포 절차 설명서
### 1. 배포 개요
- **배포 방식**: 일괄 수작업 배포 (Big Bang)
- **배포 환경**: GCP Compute Engine 인스턴스 (총 1개)
- **배포 대상**: 프론트엔드, 백엔드, AI 서버, DB 전부 단일 인스턴스에서 운영
- **접속 방식**: SSH를 통한 직접 접속 및 관리
- **도구**: SSH, Git, Nginx, Python (venv), Java (Gradle), DB (미정 - MySQL)

<br/>

### 2. 담당자 역할

역할 | 담당자 | 설명
-- | -- | --
소스 코드 준비 | 각 파트별 담당자(브라이언, 조조, 야니) | - FE: GitHub에 최신 코드 push (main 브랜치)<br/>- BE: 로컬에서 `./gradlew clean build` 실행 → JAR 파일을 클라우드 담당자에게 전달<br/>- AI: GitHub에 최신 코드 push (main 브랜치)
프론트엔드 배포 | 클라우드 담당자(미카, 제임스) | - GCE에 SSH 접속 후 `git pull origin main`<br/>- `npm install` → 의존성 설치<br/>- `npm run build` → 빌드 실행<br/>- 기존 Next.js 프로세스 종료 후 재시작<br/>- Nginx 설정 확인 (리버스 프록시)
백엔드 배포 | 클라우드 담당자(미카, 제임스) | - 로컬에서 빌드된 JAR 파일을 GCE로 전송 (scp)<br/>- GCE에서 기존 Spring Boot 프로세스 종료<br/>- 새로운 JAR 실행 (nohup)<br/>- 로그 확인 및 health check
AI 서버 배포 | 클라우드 담당자(미카, 제임스) | - GCE에 SSH 접속 후 `git pull origin main`<br/>- Python 가상환경 활성화<br/>- `pip install -r requirements.txt` 실행<br/>- 기존 Uvicorn 프로세스 종료 후 재실행
도메인 및 인프라 점검 | 클라우드 담당자(미카, 제임스) | - 도메인 연결 상태 확인<br/>- 인스턴스 리소스(CPU, 메모리, 디스크) 모니터링<br/>- 보안 그룹/방화벽 규칙 검증<br/>- SSL 인증서 상태 확인
기능 테스트 및 완료 보고 | 각 파트별 담당자(브라이언, 조조, 야니) | - 배포 완료 후 각 파트별 주요 기능 작동 여부 확인<br/>- 문제 발견 시 클라우드 담당자와 협업하여 해결

<br/>

### 3. 배포 절차

단계 | 절차 | 상세 설명
-- | -- | --
1 | 사전 점검 | - GCE 인스턴스 상태(CPU/메모리/디스크) 확인<br/>-  도메인 연결 상태 및 DNS 설정 확인<br/>- 방화벽 규칙 및 보안 그룹 검증<br/>- 기존 프로세스 상태 확인(Frontend/Backend/AI)
2 | 소스 코드 준비 | - FE: 개발자가 최신 코드를 GitHub main 브랜치에 push<br/>- BE: 개발자가 로컬에서 `./gradlew clean build -x test` 실행 → JAR 파일 생성<br/>- AI: 개발자가 최신 코드를 GitHub main 브랜치에 push
3 | GCE 접속 | 인스턴스(GCE)에 SSH 접속
4 | 백엔드 배포 | - 로컬에서 JAR 파일을 GCE로 전송:  `scp -i ~/.ssh/gcp-key ./build/libs/backend-0.0.1-SNAPSHOT.jar user@<ip>:/home/user/backend/`<br/>- GCE에서 기존 프로세스 종료:  `pkill -f 'backend-0.0.1-SNAPSHOT.jar'`<br/>- 새 JAR 실행:  `nohup java -jar backend-0.0.1-SNAPSHOT.jar > app.log 2>&1 &`<br/>- 로그 확인: `tail -f app.log`
5 | 프론트엔드 배포 | - GCE에서 최신 코드 받기:`cd ~/frontend && git pull origin main`<br/>- 의존성 설치:`npm install` <br/>- 프로덕션 빌드:`npm run build` <br/>- 기존 프로세스 종료:`pkill -f 'next'` <br/>- Next.js 서버 실행:`nohup npm start > frontend.log 2>&1 &` <br/>- 로그 확인: `tail -f frontend.log`
6 | AI 서버 배포 | - GCE에서 최신 코드 받기:  `cd ~/ai && git pull origin main`<br/>- 가상환경 활성화:  `source venv/bin/activate`<br/>- 의존성 설치: `pip install -r requirements.txt`<br/>- 기존 프로세스 종료:  `pkill -f 'uvicorn'`<br/>- FastAPI 서버 실행:  `nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ai.log 2>&1 &`<br/>- 로그 확인: `tail -f ai.log`
7 | 로그 및 상태 확인 | 각 서버 로그(nohup, uvicorn, nginx 등) 확인하여 정상 작동 여부 점검<br/>- 실행 중인 프로세스 확인 `ps aux`<br/>- 프로세스 리소스 확인 `top` <br/>- 로그 모니터링 `tail -f` <br/>- 시스템 리소스 모니터링 `free -h`, `df-h`<br/>서비스 헬스체크 `curl`로 확인
8 | 도메인 접근 확인 | FE/BE/AI 경로가 연결된 도메인 주소로 접근 가능 여부 확인 및 주요 기능 테스트 수행
9 | 완료 보고 | - 각 파트별 담당자가 기능 테스트 결과 보고<br/>- 클라우드 담당자가 최종 배포 완료 확인 후 팀 전체 공유<br/>- 배포 시간, 발생한 이슈 및 해결 방법 기록

<br/>

### 4. 예상 소요 시간 및 다운타임

구간 | 소요 시간 (예상) | 다운타임
-- | -- | --
Backend | 약 5~7분 | 약 1~3분 (JAR 재시작)
Frontend | 약 3~5분 | 약 1~2분 (SSR 재시작)0분 (정적 배포 시)
AI Server | 약 3~5분 | 약 1~3분 (Uvicorn 재기동)
사전 점검 + 검증 | 약 5분 | -
전체 합계 | - 약 20~25분 |  

- 배포 시간대 권장: 새벽 2~5시 (트래픽 최소 시간대)
- 이유: 주요 타겟 사용자(직장인 개발자)의 출퇴근·점심시간 외 시간대를 활용해 서비스 영향 최소화
<br/>

### 5. 배포 체크리스트 

구분 | 항목 | 확인
-- | -- | --
배포 전 | GCE 인스턴스 상태 확인 (CPU/메모리/디스크) |  ☐ |
  | 도메인 연결 및 DNS 전파 완료 여부 확인 |  ☐ |
  | 방화벽 설정 (80/443/8000/3306 포트 등) 정상 적용 여부 |  ☐ |
  | FE/BE/AI 코드 최산화 확인 |  ☐ |
배포 중 | BE → 로컬 빌드 JAR 전송 → 기존 프로세스 종료 → 새 JAR 실행 |  ☐ |
  | FE → git pull → npm install/build → Next.js 재시작 또는 Nginx reload |  ☐ |
  | AI → git pull → 가상환경 활성화 → pip install → Uvicorn 재실행 |  ☐ |
  | DB 실행 상태 및 연결 테스트 |  ☐ |
배포 후 | 도메인 접근 시 FE 정상 렌더링 여부 |  ☐ |
  | 주요 API 동작 확인 (회원가입, 로그인, DB 반영 등) |  ☐ |
  | AI 서버 연동 기능 테스트 |  ☐ |
  | DB 상태 및 데이터 확인 |  ☐ |

<br/>

### 6. 사용 명령어 요약
#### 📁 디렉토리 구조 (배포 담당자 로컬)
```bash
배포 담당자 로컬
└── deploy/
    ├── scripts/
    │   ├── deploy-all.sh        # 전체 배포 스크립트 
    │   ├── deploy-frontend.sh   # 프론트엔드 배포 스크립트
    │   ├── deploy-backend.sh    # 백엔드 배포 스크립트
    │   ├── deploy-ai.sh         # AI 서버 배포 스크립트
    │   ├── rollback-frontend.sh # 프론트엔드 롤백 스크립트 
    │   ├── rollback-backend.sh  # 백엔드 롤백 스크립트 
    │   └── rollback-ai.sh       # AI 서버 롤백 스크립트 
    └── README.md                # 배포 가이드
```
#### 📁 디렉토리 구조 (GCE 인스턴스)
```bash
인스턴스 (/home/user/)
├── frontend/                  # Next.js 프로젝트
│   ├── .next/                 # 빌드 결과물 (git ignored)
│   ├── node_modules/          # 의존성 (git ignored)
│   ├── package.json
│   ├── next.config.js
│   └── frontend.log           # Next.js 실행 로그
├── backend/                   # Spring Boot 백엔드
│   ├── backend.jar            # 실행 중인 JAR (심볼릭 링크)
│   ├── backend.log            # Spring Boot 실행 로그
│   └── release/               # 버전 관리
│       └── backend-20250107163045.jar
├── ai/                        # FastAPI 프로젝트
│   ├── venv/                  # Python 가상환경
│   ├── main.py
│   ├── requirements.txt
│   └── ai.log                 # FastAPI 실행 로그
└── backups/                   # 백업 디렉토리
    └── db/                    # DB 덤프 파일
```

### 🔐 파일 전송 방식: SCP
| 항목 | FTP | SCP |
| --- | --- | --- |
| **보안** | 암호화 없음 | **SSH 기반 암호화 전송** |
| **자동화 연계** | GUI 친화, 자동화 어려움 | **CLI 기반 자동화에 최적화** |
| **방화벽 설정** | Passive 모드 포트 다수 개방 필요 | **기본 22번 포트만 허용** |
| **인증 방식** | 사용자명/비밀번호 | SSH 키 페어 기반 인증
> ✅ MVP/테스트 환경에서는 보안성과 편의성을 고려하여 SCP 사용을 선택
> 
---

## 전체 배포 스크립트 (`deploy-all.sh`)
```bash
#!/bin/bash
# -e : 명령어 하나라도 실패(exit code ≠ 0)하면 즉시 스크립트 중단
# -u : 선언되지 않은 변수 사용 시 즉시 에러 (오타/누락 방지)
# -o pipefail : 파이프라인(|) 중 하나라도 실패하면 전체 실패로 처리
set -euo pipefail

echo "전체 배포 시작"

echo "[1/3] 백엔드 배포 중..."
./deploy-backend.sh

echo "[2/3] 프론트엔드 배포 중..."
./deploy-frontend.sh

echo "[3/3] AI 서버 배포 중..."
./deploy-ai.sh

echo "전체 배포 완료"
```

<br/>

## 📝 개별 서비스 배포 명령어 및 배포 스크립트
### Frontend (Next.js + SSG/ISR)
```bash
# 1. GCE 접속
ssh -i ~/.ssh/gcp-key user@<ip>

# 2. 최초 1회: 프로젝트 clone
cd ~
git clone https://github.com/<repo>.git frontend
cd ~/frontend

# 3. 배포 시작 - 최신 코드 받기
git pull origin main

# 4. 의존성 설치 (package.json 변경 시)
npm ci

# 5. 프로덕션 빌드
npm run build

# 6. 기존 Next.js 프로세스 종료
pkill -f 'next start'

# 7. Next.js SSR 서버 실행
nohup npm start > ~/frontend/frontend.log 2>&1 &

# 8. 로그 확인
tail -f ~/frontend/frontend.log

# 9. 프로세스 및 서비스 확인
ps aux | grep node
curl localhost:3000
```
**왜 Git Pull 방식?**
- Next.js는 소스 코드 + 빌드 결과물 + 의존성이 모두 필요하여 Git으로 버전 관리하는 것이 자연스러움
- `git checkout <commit-hash>`로 간편한 롤백 가능
- 서버 환경에서 직접 빌드하여 프로덕션 환경과 100% 일치 보장

<br/>

### 프론트엔드 개별 배포 스크립트 (`deploy-frontend.sh`)
```bash
#!/bin/bash

SSH_KEY="~/.ssh/gcp-key"
SERVER_USER="user"
SERVER_IP="<ip>"

echo "프론트엔드 배포 시작"

ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << 'EOF'
    echo "1. 최신 코드 가져오기..."
    cd ~/frontend
    git pull origin main
    
    echo "2. 의존성 설치..."
    npm ci
    
    echo "3. 프로덕션 빌드..."
    npm run build
    
    echo "4. 기존 프로세스 종료..."
    pkill -f 'next start'
    sleep 2
    
    echo "5. Next.js SSR 서버 시작..."
    nohup npm start > ~/frontend/frontend.log 2>&1 &
    
    sleep 3
    curl -fsS http://localhost:3000 >/dev/null
EOF

echo "프론트엔드 배포 완료!"
```

<br/>

### Backend (Spring Boot)
```bash
# 사전 조건: 서버에 ~/backend/release 디렉토리가 이미 존재해야 함 (최초 1회 생성 완료)

# === 로컬 환경 ===

# 1. 로컬에서 빌드
cd /path/to/backend
./gradlew clean build -x test

# 2. JAR 파일 서버로 전송 (타임스탬프 포함)
TIMESTAMP=$(date +%Y%m%d%H%M%S)
scp -i ~/.ssh/gcp-key \
    ./build/libs/backend-0.0.1-SNAPSHOT.jar \
    user@<ip>:~/backend/release/backend-$TIMESTAMP.jar

# === 서버 환경 ===

# 3. 서버 접속
ssh -i ~/.ssh/gcp-key user@<ip>

# 4. 기존 프로세스 종료
pkill -f 'backend.jar'

# 5. 심볼릭 링크 생성
cd ~/backend
ln -sf ~/backend/release/backend-$TIMESTAMP.jar ~/backend/backend.jar

# 6. 새 JAR 실행
nohup java -jar ~/backend/backend.jar > ~/backend/backend.log 2>&1 &

# 7. 로그 및 헬스 체크
tail -f ~/backend/backend.log
curl localhost:8080/actuator/health
```
**왜 로컬 빌드?**
- 빌드 환경이 로컬에 이미 구성되어 있음 (Gradle, JDK)
- 서버 리소스 절약 (빌드는 CPU/메모리 많이 사용)
- JAR는 완전한 실행 파일로 모든 의존성 포함

<br/>

### 백엔드 개별 배포 스크립트 (`deploy-backend.sh`)
```bash
#!/bin/bash

SSH_KEY="~/.ssh/gcp-key"
SERVER_USER="user"
SERVER_IP="<ip>"
BACKEND_JAR="./build/libs/backend-0.0.1-SNAPSHOT.jar"

# 타임스탬프 생성
TIMESTAMP=$(date +%Y%m%d%H%M%S)

echo "백엔드 배포 시작..."

# 1. 로컬 빌드
echo "1. 로컬 빌드 중..."
./gradlew clean build -x test || exit 1

# 2. JAR 파일 전송
echo "2. JAR 파일 전송 중..."
scp -i $SSH_KEY $BACKEND_JAR $SERVER_USER@$SERVER_IP:~/backend/release/backend-$TIMESTAMP.jar || exit 1

# 3. 서버에서 배포 실행
echo "3. 서버에서 배포 실행 중..."
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << EOF
    mkdir -p ~/backend/release
    
    # 기존 프로세스 종료
    pkill -f 'backend.jar' || echo "기존 백엔드 없음"
    sleep 2
    
    # 심볼릭 링크 생성
    cd ~/backend
    ln -sf ~/backend/release/backend-$TIMESTAMP.jar ~/backend/backend.jar
    
    # 새 JAR 실행
    nohup java -jar ~/backend/backend.jar > ~/backend/backend.log 2>&1 &
    
    # 프로세스 확인
    sleep 3
    curl -fsS http://localhost:8080/actuator/health >/dev/null

echo "백엔드 배포 완료!"

EOF
```

<br/>

### AI 서버 (FastAPI)
```bash
# 1. 서버 접속
ssh -i ~/.ssh/gcp-key user@<ip>

# 2. 최초 1회: 프로젝트 clone
cd ~
git clone https://github.com/<repo>.git ai
cd ~/ai

# 3. 가상환경 생성 (최초 1회)
python3 -m venv venv

# 4. 배포 시작 - 최신 코드 받기
git pull origin main

# 5. 가상환경 활성화
source venv/bin/activate

# 6. 의존성 설치 (requirements.txt 변경 시)
pip install -r requirements.txt

# 7. 기존 프로세스 종료
pkill -f 'uvicorn'

# 8. FastAPI 서버 실행
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ~/ai/ai.log 2>&1 &

# 9. 로그 및 API 문서 확인
tail -f ~/ai/ai.log
curl localhost:8000/docs
```
**왜 Git Pull 방식?**
- Python은 인터프리터 언어로 빌드 불필요
- `requirements.txt` 변경 추적 용이
- `git checkout`으로 간편한 롤백
- 가상환경(venv)으로 의존성 격리 및 관리

<br/>

### AI 서버 개별 배포 (`deploy-ai.sh`)
```bash
#!/bin/bash

SSH_KEY="~/.ssh/gcp-key"
SERVER_USER="user"
SERVER_IP="<ip>"

echo "AI 서버 배포 시작"

ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << 'EOF'
    echo "1. 최신 코드 가져오기..."
    cd ~/ai
    git pull origin main
    
    echo "2. 가상환경 활성화..."
    source venv/bin/activate
    
    echo "3. 의존성 설치..."
    pip install -r requirements.txt
    
    echo "4. 기존 프로세스 종료..."
    pkill -f 'uvicorn'
    sleep 2
    
    echo "5. FastAPI 서버 시작..."
    nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ~/ai/ai.log 2>&1 &
    
    # 프로세스 확인
    sleep 3
    curl -fsS http://localhost:8000/docs >/dev/null
EOF

echo "AI 서버 배포 완료!"
```

<br/>

## 롤백 방법
- 프론트엔드, AI 서버
  - Git 커밋 단위 롤백
  - 지정한 커밋으로 코드 되돌린 후, 재빌드(재설치) 및 재기동 
- 백엔드
  - 빌드된 JAR 파일 단위 롤백
  - release/ 디렉토리에 보관된 이전 JAR 중 선택
  - 심볼릭 링크(backend.jar)만 교체하여 즉시 롤백 가능


### 프론트엔드 롤백 스크립트(`rollback-frontend.sh`)
```bash
#!/bin/bash

# 프론트엔드 롤백 스크립트

SSH_KEY="~/.ssh/gcp-key"
SERVER_USER="user"
SERVER_IP="<ip>"

echo "프론트엔드 롤백"

# 서버에서 Git 커밋 히스토리 조회
echo "사용 가능한 커밋 히스토리:"
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << 'EOF'
    cd ~/frontend
    git log --oneline -10
EOF

read -p "롤백할 커밋 해시 입력: " COMMIT_HASH

if [ -z "$COMMIT_HASH" ]; then
    echo "커밋 해시를 입력하세요"
    exit 1
fi

# 롤백 실행
echo "롤백 실행 중"
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << EOF
    cd ~/frontend
    
    git checkout $COMMIT_HASH || exit 1
    
    npm ci
    
    npm run build
    
    pkill -f 'next start'

    nohup npm start > ~/frontend/frontend.log 2>&1 &
    
    sleep 3
		curl -fsS http://localhost:3000 >/dev/null
EOF

echo "롤백 완료"
```

<br/>

### 백엔드 롤백 스크립트(`rollback-backend.sh`)
```bash
#!/bin/bash
# 백엔드 롤백 스크립트

SSH_KEY="~/.ssh/gcp-key"
SERVER_USER="user"
SERVER_IP="<ip>"

echo "백엔드 롤백"

# 서버에서 사용 가능한 버전 목록 조회
echo "사용 가능한 백엔드 버전:"
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << 'EOF'
    ls -lt ~/backend/release/backend-*.jar | head -10 | nl
EOF

read -p "롤백할 버전 번호 입력 (1=최신, 2=이전...): " VERSION_NUM

if [ -z "$VERSION_NUM" ]; then
    echo "버전 번호를 입력하세요"
    exit 1
fi

# 롤백 실행
echo "롤백 실행 중"
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << EOF
    # 선택한 버전 찾기
    TARGET_JAR=\$(ls -t ~/backend/release/backend-*.jar | sed -n ${VERSION_NUM}p)
    
    if [ -z "\$TARGET_JAR" ]; then
        echo "해당 버전을 찾을 수 없습니다"
        exit 1
    fi
    
    echo "롤백 대상: \$TARGET_JAR"
    
    pkill -f 'backend.jar'
    sleep 2
    
    # 심볼릭 링크 재생성
    cd ~/backend
    ln -sf \$TARGET_JAR backend.jar
    
    nohup java -jar -Xmx512m ~/backend/backend.jar > ~/backend/backend.log 2>&1 &
    
    sleep 3
    curl -fsS http://localhost:8080/actuator/health >/dev/null
EOF

echo "롤백 완료"
```

<br/>

### AI 서버 롤백 스크립트(`rollback-ai.sh`)
```bash
#!/bin/bash

# AI 서버 롤백 스크립트

SSH_KEY="~/.ssh/gcp-key"
SERVER_USER="user"
SERVER_IP="<ip>"

echo "AI 서버 롤백"

# 서버에서 Git 커밋 히스토리 조회
echo "사용 가능한 커밋 히스토리:"
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << 'EOF'
    cd ~/ai
    git log --oneline -10
EOF

read -p "롤백할 커밋 해시 입력: " COMMIT_HASH

if [ -z "$COMMIT_HASH" ]; then
    echo "커밋 해시를 입력하세요"
    exit 1
fi

# 롤백 실행
echo "롤백 실행 중"
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << EOF
    cd ~/ai
    
    git checkout $COMMIT_HASH || exit 1
    
    source venv/bin/activate
    
    pip install -r requirements.txt
    
    pkill -f 'uvicorn'
    sleep 2
    nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ~/ai/ai.log 2>&1 &
    
    sleep 3
    curl -fsS http://localhost:8000/docs >/dev/null
EOF

echo "롤백 완료"
```

--- 
<br/>

# 🖼️ 수작업 배포 아키텍처 다이어그램
<img width="500" height="607.2" alt="연봉1조_빅뱅배포아키텍처 drawio (2)" src="https://github.com/user-attachments/assets/6093c42c-dd24-4bc7-b7da-f8fdcf5f9c7d" />

### 주요 구성 요소 (작성 전 예시)
- **VPC**
    - CIDR: `192.168.0.0/16`
    - 단일 VPC 내부에 1개의 퍼블릭 서브넷을 구성하여, 모든 리소스를 단일 네트워크 경계 내에서 관리
- **Public Subnet**
    - CIDR: `192.168.10.0/24`
    - GCP 리전: `asia-northeast3a`
    - 퍼블릭 서브넷에 배치된 인스턴스는 외부와 직접 통신이 가능
- **Nginx**
    - GCE 내부에 Nginx를 설치해 도메인 기반 요청에 따라 내부 애플리케이션으로 라우팅
    - 포트별 서비스 분리를 통해 하나의 인스턴스에서 여러 역할을 수행할 수 있음
    - 향후 Docker 도입 시에도 컨테이너 간의 라우팅을 담당하는 Gateway 역할을 수행하여 아키텍처의 일관성을 유지할 수 있음
    - TLS Termination으로 HTTPS 암호화와 복호화를 담당해 서버들의 CPU 사용량을 줄일 수 있음
    - 애플리케이션 서버는 비즈니스 로직 처리에 최적화되어 있어 직접적인 외부 트래픽 노출 시 보안 취약점이 될 수 있지만 Nginx를 앞단에 배치하여 애플리케이션 서버를 사설 네트워크 영역으로 격리하고, 외부 공격에 대한 1차 방어막 역할을 수행함.
    - 대안인 Apache와 비교했을 때, 스레드/이벤트 기반이라는 차이점 때문에 Nginx는 시간이 오래 걸리는 요청이 들어와도 도중에 다른 일을 비동기로 처리할 수 있다는 장점이 있음

 구분 | Apache (Thread) | Nginx (Event) | 결과 차이
-- | -- | -- | --
동시 접속 50명 시 | 스레드 50개 생성 | 프로세스 1개 유지 | 구조적 차이
메모리 점유 | 약 50MB (50 × 1MB) | 약 4MB | 12배 차이
CPU 낭비 | 컨택스트 스위칭 높음 (15%+) | 거의 없음 (< 1%) | 처리량 저하 원인
백엔드 지연 시 | 스레드가 묶여서 새 요청 거절 | 계속 새 요청 받음 | 동시성 처리 능력
결과 (e2-medium) | Memory 부족 | 안정적 유지 | 생존 여부

- **Compute Engine (FE + BE + AI + DB)**
    - 머신 유형: `g2-medium`
      - vCPU: 2개, 메모리(RAM): 4GB
    - 프론트/백엔드, AI 처리 로직, 데이터베이스가 모두 포함된 단일 VM
    - 퍼블릭 IP가 할당되어 있고, DNS를 통해 도메인으로 접근 가능
    - 사용자 요청과 개발자 배포 모두 이 인스턴스를 중심으로 이루어짐
- **DNS**
    - 사용자 요청을 퍼블릭 IP로 전달
    - 도메인 기반 접근이 가능하도록 설정
- **Cloud Storage**
    - 정적 리소스(이미지, 파일 등) 저장 용도로 연동
--- 
<br/>

# 🔎 향후 계획
### 1. 현재 방식의 한계점 및 리스크 분석
- **휴먼 에러**: 반복적인 수작업으로 인한 실수 가능성 증가
- **가용성 부족**: 단일 서버 장애 시 전체 서비스 중단
- **확장성 제약**: 트래픽 증가 시 수평/수직 확장 어려움
- **유지보수 복잡도**: 수작업 기반으로 인한 재현성 및 추적성 부족
- **테스트 자동화 미비**: 배포 전 검증 과정이 수동으로 이루어짐
- **운영 안정성 부족**: 롤백 및 백업 전략이 체계적이지 않음
- **환경 불일치**: 로컬/개발/운영 환경 간 차이로 인한 디버깅 어려움

### 2. 개선 방향

- **Docker(컨테이너화 기술)의 사용**
  - 환경 불일치와 확장성 제약을 해결하기 위해서 사용
  - 애플리케이션 뿐만 아니라 실행에 필요한 OS 라이브러리, 설정 파일, 환경 변수 등을 하나의 이미지로 빌드해 배포
  - 로컬에서 만든 이미지가 서버에서도 오류 없이 똑같이 실행됨
  - 이후 AWS로 마이그레이션을 진행할 때도 동일하게 동작함
  - 수작업 배포에서는 서버를 늘리기 위해서는 필요한 설치들을 진행해야 했지만, Docker는 이미지를 pull해서 run 명령어 한 번으로 확장이 가능
- **CI/CD 도구의 사용**
  - 사람이 손으로 진행하는 수동 배포에서는 명령어를 스크립트로 작성해두고, 특정 이벤트가 발생하면 자동으로 수행
  - 설정 파일 누락, 권한 실수 등의 휴먼 에러 방지
  - 배포 전에 테스트 코드를 돌리게 강제할 수 있어, 테스트가 실패하면 배포를 아예 막아버릴 수 있어 버그가 있는 코드가 서버에 올라가는 참사를 방지
