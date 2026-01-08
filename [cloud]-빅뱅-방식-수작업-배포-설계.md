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
> 비교 대상 선정 <br/>
> 글로벌 클라우드 시장은 AWS(30%), Azure(20%), GCP(15%)가 전체의 약 65% 이상을 차지하고 있으며, <br/>
> Alibaba, Oracle 등 기타 업체는 각 5% 미만의 점유율을 보이고 있다. <br/>
> 시장 점유율 상위 3개 플랫폼(AWS, Azure, GCP)과 초기 국내 서비스이기에 국내 대표 클라우드 서비스인 NCloud를 비교 대상으로 선정하였다.<br/>

항목 | GCP | AWS | Azure | NCloud | 근거
-- | -- | -- | -- | -- | --
무료 크레딧 | $300 (3개월) | $200 (6개월) | $200 (1개월) | ₩100,000 (3개월) | 공식 크레딧 정책
인스턴스 비용(2 vCPU, 8GB) | ~$31/월(e2-medium USD 0.0429/h) | ~$30/월(t3.medium USD 0.0416/h) | ~$70/월(D2s) | ~₩85,000/월(Standard-g2) | 공식 가격표(2026.01 기준)
시장 수요 | 중간(약 300+) | 높음(약 500+)  | 중간(약 300+) | 낮음(100 미만) | 원티드/사람인 채용공고
레퍼런스(학습,커뮤니티) | 150K+(StackOverflow)<br/>GitHub ★ 5K+ 레포 다수  | 400K+(StackOverflow)<br/>GitHub ★ 10K~50K 레포 다수 | 200K+(StackOverflow)<br/>GitHub ★ 5K~20K 레포 다수  | 1K 미만(StackOverflow)<br/>GitHub ★ 1K 미만  | 공식 문서, GitHub, StackOverflow Q/A
관리형 서비스 | 150+ 서비스 | 200+ 서비스 | 150+ 서비스 | 50+ 서비스 | 공식 서비스 카탈로그
CLI 친화성 | 높음 | 높음 | 중간 (Portal 중심) | 중간 | 공식 문서

- GCP 선택 및 근거:
  - **비용 효율성**: 무료 크레딧 $300으로 초기 단계(V1- MVP) 전체를 무료로 운영 가능하며, 크레딧 소진 후에도 인스턴스 비용이 AWS 대비 20% 저렴해 필요 시 추가 활용 가능
  - **AWS 마이그레이션 용이성**: GCP에서 구축한 IaaS 아키텍처(VPC 구조, 서브넷 설계, 방화벽 규칙, IAM 권한 관리)를 AWS로 거의 그대로 이전 가능하여 전환 시 재학습 비용 없음

- 타 플랫폼 미선택 이유:
  - **Azure**:
    - Windows Server 중심 설계로 Portal(GUI) 기반 워크플로우 강조. 리눅스 CLI 지원은 하지만 대부분의 설정이 Portal을 거쳐야 하여 팀의 CLI 기반 개발 환경과 불일치
  - **NCloud**
    - 무료 크레딧 10만원(약 $85)으로 타 플랫폼 대비 1/3 수준이며, 관리형 서비스 종류도 제한적(50+ vs 150+)
    - 국내 플랫폼이지만 글로벌 레퍼런스가 비교적 부족(GitHub 1K 미만, Stack Overflow 질문 수백 건)으로 트러블슈팅 시 해결 사례 찾기 비교적 어려움

<br/>

### 3.2 AWS 마이그레이션 계획
- GCP 크레딧 사용량

항목 | 사양 및 기준 | 시간당 단가 (추정) | 1주일(168시간) 비용
-- | -- | -- | --
Compute Engine | e2-medium (2 vCPU, 4GB RAM) | $0.046 / hour | **$7.73**
Boot Disk | SSD (Balanced PD) 30GB(OS + DB) | 월 $3.60 | **$0.84**
Public IP | 외부 고정 IP(인스턴스 1개) | $0.005 / hour | **$0.84**
Network | 트래픽 전송료 (Egress)(MVP라 트래픽 적음 가정) | $0.12 / GB | **$0.10**
합계 |   |   | **약 $9.51**

- Seoul(asia-northeast3) 기준으로 일주일 동안 약 $10의 비용이 청구될 것으로 예상됨.

항목 | 사양 및 기준 | 산출 근거 | 1주일(168시간) 비용
-- | -- | -- | --
Compute Engine | e2-medium × 4대 | $7.73 × 4 | **$30.92**
Boot Disk | SSD 30GB × 4대 | $0.84 × 4 | **$3.36**
Public IP | 외부 IP × 4개 | $0.84 × 4 | **$3.36**
Network | 인스턴스 간 통신 | 여유분 반영 | $0.50
2주 차 합계 |   |   | 약 $38.14

- 서비스 안정성 확보 및 역할 분리를 위해 차주에 4개의 인스턴스로 분리 확장 시, 리소스 비용은 약 4배 증가할 것으로 예상됨.
- 잔여 크레딧 계산
  - 총 제공 크레딧: $300
  - 예상 지출 합계: $47.65 ($9.51 + $38.14)
  - 잔여 크레딧: 약 $252.35
- 현재 LLM 모델 서빙은 GPU 가성비가 뛰어난 RunPod의 Serverless GPU를 주력으로 사용할 계획이나 다음과 같은 리스크에 대비해 GCP 크레딧을 보존한다.
  1. RunPod의 비용 불확실성: Serverless 특성상 트래픽 폭주 시 과금 예측이 어렵고, 초기 예산 30만원이 부족할 수 있음.
  2. RunPod 사용이 불가능하거나 예산 초과 시, 남겨둔 GCP 크레딧($252)을 활용하여 GCP Cloud Run으로 즉시 전환하여 서비스 중단을 방지함.
- 결론: GCP 크레딧은 단순 인프라 비용이 아닌, 서비스 연속성을 보장하기 위한 보험 성격으로 운용한다.


### AWS로의 전환 근거:
- 프로젝트 지원금 활용: AWS 100만원 지원금을 인프라 구축에 투자하여 안정적 운영 가능
- 시장 표준: AWS는 채용 시장에서 가장 높은 수요(500+ 채용공고)를 보이며, 가장 풍부한 레퍼런스(GitHub 100만+)를 보유하여 팀원들의 클라우드 역량 강화에 유리

<br/>

## 4. GCP 기반 단일 인스턴스 구성
- Compute Engine: e2-medium (vCPU 2개, 메모리 4GiB)

서비스 구성요소 | 기술 스택 | 유휴 상태 메모리 사용량 | 비고
-- | -- | -- | --
Backend | Spring Boot | 350MB ~ 500MB | JVM 메모리 제한 설정 가능.
Frontend | Next.js (SSG/ISR) | 150MB ~ 250MB | 트래픽 증가 시 Node.js 힙 메모리 증가.
AI Server | FastAPI (Python) | 40MB ~ 60MB | LLM 모델은 별도의 GPU 인스턴스로 서빙.
Database | MySQL | 300MB ~ 400MB | OS 캐시를 제외한 순수 프로세스 메모리.
System/Etc | Ubuntu + Nginx | 300MB ~ 400MB | OS 커널, SSH, 로깅, Nginx 등 기본 점유.
총합 (Total) | - | ~1.5GB | 선택한 인스턴스 메모리인 4GB를 넘지 않음.

- Spring + Next.js + DB + AI 서버가 동시에 실행 가능한 최소한의 사양
  - 초기에는 사용자 수가 적어 충분할 것으로 예상 ([검증](#6.-부하-테스트를-통한-인프라-한계-검증-및-결론))
  - Java의 빌드는 메모리를 많이 사용하므로 로컬에서 빌드를 진행해야 함
- 구성 요소: Next.js(SSG/ISR) + Spring Boot + FastAPI + DB(미정)
- 네트워크: VPC 단일 퍼블릭 서브넷, Nginx 리버스 프록시

<br/>

## 5. 인프라 용량 적합도 계산

### 5-1. 사용자 모객 목표 및 MAU 예측
서비스 런칭 초기(MVP) 단계의 목표 월간 활성 사용자(MAU)를 100명으로 설정하였으며, 이에 대한 구체적인 모객 경로는 다음과 같다.
- **내부 유입**
  - 카카오 부트캠프 내부 인원(120명)을 대상으로 홍보하여, 전환율 50%인 60명 확보 예상.
- **외부 유입**
  - IT 메이커 커뮤니티 '디스콰이어(Disquiet)' 런칭을 통해 얼리어답터 40명 추가 확보 예상.
- Total MAU 100명 예상

### 5-2. 일일 활성 사용자 (DAU) 도출
MAU 100명을 기반으로 일일 방문자(DAU)를 산출하기 위해 서비스 특성을 고려한 고척도를 적용한다.
- **고착도 가정**: 30%
  - 서비스 특성상 스트레칭은 일회성 이벤트가 아닌, 매일 반복해야 하는 건강 습관 형성 서비스이다.
  - 게이밍 요소(경험치, 리더보드)와 하루 수차례 발송되는 스트레칭 권장 알림이 사용자의 재방문을 강력하게 유도한다.
- **DAU 산출 결과**
  - 100 MAU × 30% = 30 DAU
  - 즉, 하루 평균 30명의 사용자가 서비스를 이용할 것으로 예측된다.

### 5-3. 피크 타임 부하 분석
서버 리소스가 가장 많이 필요한 시점의 트래픽을 산정하기 위해 사용자 행동 패턴을 분석한다.
- **타겟 페르소나**: 장시간 앉아서 근무하는 사무직 개발자 및 직장인.
- **행동 패턴**: 업무 중에는 접속이 어렵고, 자유로운 점심시간(12:00~13:00) 또는 업무 시작 전후에 사용량이 급증하는 패턴이 예상 됨.
- **피크 집중도 선택**: 일반적인 IT 서비스의 피크 집중도(10%)보다 높은 15%를 적용하여 산정함.
- **시간당 최대 접속자**: 30 DAU × 15% = 4.5명/Hour
가장 바쁜 점심시간 1시간 동안 약 **4~5명**이 접속할 것으로 예상된다.

### 5-4. 동시 접속자 및 인프라 부하 예측
시간당 방문자 수만으로는 실제 서버가 받는 물리적 부하를 정확히 산정할 수 없으므로, 사용자의 체류 시간을 고려한 실질적 리소스 점유율을 분석한다.
- **회전율 산정**
  - 서버의 리소스는 사용자가 접속을 종료하면 즉시 반환되어 재사용 가능하다.
  - 따라서 동일한 리소스를 1시간 동안 얼마나 재활용할 수 있는지를 계산한다.
  - 사용자가 한 번 접속 시 스트레칭 가이드를 따라 하고 종료하는 평균 시간을 10분으로 가정한다.
  - 시간 당 회전율: 60분/10분 = 6회전
- **순간 동시 접속자 수**
  - 서버의 메모리 부족이나 CPU 과부하는 누적 인원이 아닌 동시간대 접속 인원에 의해 결정된다.
    - 시간 당 접속하는 인원 / 시간 당 처리할 수 있는 인원 = 4.5/6 = 0.75명
  - 즉, 피크 타임에도 평균적으로 1명 미만의 사용자가 접속해 있으며, 대부분의 시간 동안 서버는 유휴 상태를 유지할 것으로 예측된다.

### 5-5. 종합 결론
- **서버 부하 상태**: 피크 타임에도 평균적으로 0~1명이 접속해 있는 상태이다.
- **인스턴스 적합성**: 현재 최소한으로 구성된 e2-medium 인스턴스는 동시 접속 30~50명까지 처리가 가능한 사양이다. 예측된 부하 대비 약 40배 이상의 여유 용량을 확보하고 있다.
- **결론**: 현재의 트래픽 규모에서 오버 프로비저닝을 피하고 비용 효율성을 극대화하기 위해, 더 높은 사양의 인스턴스는 불필요하며 현재의 단일 인스턴스 구성이 최적이다.


## 6. 부하 테스트를 통한 인프라 한계 검증 및 결론
앞서 산출된 트래픽 예측치(이론값)와 실제 인프라의 수용 능력(실측값)을 비교 검증하기 위해, Docker 환경에서 리소스 제한을 적용한 스트레스 테스트를 수행하였다.

[[단일 인스턴스 부하테스트 상세 보기 | [cloud]-단일-인스턴스-부하테스트]]

### 6-1. 테스트 결과 요약

- 최대 처리량: e2-medium 단일 인스턴스 환경에서 최대 1,650 RPS의 처리량을 기록함.
- 최대 동시 접속자: 3,000 VUs(가상 사용자) 부하 시점까지 에러율 0%를 유지하며 데이터 처리에 성공함.
- 병목 지점 식별: 동시 접속자 2,000명을 초과하는 시점부터 CPU 사용량이 임계치(100%~)에 도달함을 확인. 이는 향후 트래픽 급증 시 메모리보다 CPU 연산 능력이 먼저 서비스의 한계 요인이 됨을 시사함.

### 6-2. 실제 운영 환경 고려
실제 배포 환경에서는 AI 추론을 담당하는 FastAPI와 리버스 프록시 Nginx가 추가되므로, 가용 리소스(CPU)는 테스트 환경보다 줄어들 것으로 예상된다. 이로 인해 실제 한계점은 테스트 결과인 3,000명보다 낮아질 수 있으며, CPU 포화로 인한 Latency 증가 가능성이 존재한다.

### 6-3. 최종 결론
도입 타당성 확보 테스트에서 확인된 **CPU 병목 현상(Risk)**에도 불구하고, 현재 인스턴스 선정은 매우 합당하다.

- 안전 마진(Safety Margin) 확보: 우리가 예측한 피크 타임 동시 접속자는 약 0.75명이다. 설령 추가 리소스(AI 등)로 인해 서버 수용력이 테스트 결과(3,000명)의 1/10인 300명으로 줄어든다고 가정하더라도, 이는 예측 트래픽 대비 400배 이상의 여유 용량이다.
- 비용 효율성: 현재 트래픽 규모에서 상위 인스턴스로의 스케일 업은 불필요한 비용 지출이다.
- 대응 전략: 서비스 초기에는 비용 효율적인 e2-medium 단일 인스턴스로 운영하되, 모니터링을 통해 CPU 점유율 추이를 관찰하며 스케일 아웃(Scale-out) 시점을 결정하는 전략이 유효함을 확인하였다.

---

<br/>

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
프론트엔드 배포 | 클라우드 담당자(미카, 제임스) | - GCE에 SSH 접속 후 `git pull origin main`<br/>- npm ci → 의존성 설치<br/>- `npm run build` → 빌드 실행<br/>- 기존 Next.js 프로세스 종료 후 재시작<br/>- Nginx 설정 확인 (리버스 프록시)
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
5 | 프론트엔드 배포 | - GCE에서 최신 코드 받기:`cd ~/frontend && git pull origin main`<br/>- 의존성 설치: `npm ci` <br/>- 프로덕션 빌드:`npm run build` <br/>- PM2 재시작: `pm2 reload frontend` <br/>-  상태 확인: `pm2 list` <br/>- 로그 확인: `pm2 logs frontend --lines 50`
6 | AI 서버 배포 | - GCE에서 최신 코드 받기:  `cd ~/ai && git pull origin main`<br/>- 가상환경 활성화:  `source venv/bin/activate`<br/>- 의존성 설치: `pip install -r requirements.txt`<br/>- 기존 프로세스 종료:  `pkill -f 'uvicorn'`<br/>- FastAPI 서버 실행:  `nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ai.log 2>&1 &`<br/>- 로그 확인: `tail -f ai.log`
7 | 로그 및 상태 확인 | 각 서버 로그(nohup, uvicorn, nginx 등) 확인하여 정상 작동 여부 점검<br/>- 실행 중인 프로세스 확인 `ps aux`<br/>- 프로세스 리소스 확인 `top` <br/>- 로그 모니터링 `pm2 logs`, `tail -f` <br/>- 시스템 리소스 모니터링 `free -h`, `df-h`<br/>서비스 헬스체크 `curl`로 확인
8 | 도메인 접근 확인 | FE/BE/AI 경로가 연결된 도메인 주소로 접근 가능 여부 확인 및 주요 기능 테스트 수행
9 | 완료 보고 | - 각 파트별 담당자가 기능 테스트 결과 보고<br/>- 클라우드 담당자가 최종 배포 완료 확인 후 팀 전체 공유<br/>- 배포 시간, 발생한 이슈 및 해결 방법 기록

<br/>

### 4. 예상 소요 시간 및 다운타임

구간 | 소요 시간 (예상) | 다운타임
-- | -- | --
Backend | 약 5~7분 | 약 1~3분 (JAR 재시작)
Frontend | 약 3~5분 | 약 1~2분 (Node.js 서버 재시작)0분 (정적 배포 시)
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
  | FE/BE/AI 코드 최신화 확인 |  ☐ |
배포 중 | BE → 로컬 빌드 JAR 전송 → 기존 프로세스 종료 → 새 JAR 실행 |  ☐ |
  | FE → git pull → npm ci → npm run build → PM2 재시작 |  ☐ |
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
│   ├── .next/                 # 빌드 결과물 
│   ├── node_modules/          # 의존성 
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

<br/>

## 📝 개별 서비스 배포 명령어 및 배포 스크립트
### Frontend (Next.js + SSG/ISR)
```bash
# 사전 조건: 
# Node, PM2, Git은 미리 설치되어 있어야 한다.

# 1. GCE 접속
ssh -i ~/.ssh/gcp-key user@<ip>

# 2. 프로젝트 디렉토리로 이동
cd ~/frontend

# 3. 최신 코드 받기
git pull origin main

# 4. 의존성 설치 (package.json 변경 시)
npm ci

# 5. 프로덕션 빌드
npm run build

# 6. PM2 무중단 재시작
pm2 reload frontend

# 7. 상태 및 로그 확인
pm2 list
pm2 logs frontend --lines 50 --nostream

# 8. 헬스체크
curl localhost:3000
<ip>:3000번 브라우저 직접 확인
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
    
    echo "4. PM2 무중단 재시작..."
    pm2 reload frontend
    
    echo "5. 프로세스 시작 대기..."
    sleep 5
    
    echo "6. PM2 상태 확인..."
    if pm2 list | grep -q "frontend.*online"; then
        echo "프로세스 실행 중"
        pm2 list | grep frontend
    else
        echo "프로세스 시작 실패!"
        echo "로그 확인:"
        pm2 logs frontend --lines 30 --nostream
        exit 1
    fi
    
    echo "7. 헬스체크..."
    for i in {1..10}; do
        if curl -fsS http://localhost:3000 > /dev/null 2>&1; then
            echo "헬스체크 성공!"
            break
        else
            if [ $i -eq 10 ]; then
                echo "헬스체크 실패! (10회 시도)"
                echo "최근 로그:"
                pm2 logs frontend --lines 30 --nostream
                exit 1
            fi
            echo "대기 중... ($i/10)"
            sleep 2
        fi
    done
EOF

if [ $? -eq 0 ]; then
    echo "프론트엔드 배포 성공!"
    echo "접속 URL: http://$SERVER_IP:3000"
    echo "배포 시간: $(date '+%Y-%m-%d %H:%M:%S')"
else
    echo "프론트엔드 배포 실패!"
    exit 1
fi

echo "프론트엔드 배포 완료"
```

<br/>

### Backend (Spring Boot)
```bash
# 사전 조건: 
# 서버에 ~/backend/release 디렉토리가 이미 존재해야 함 (최초 1회 생성 완료)
# java가 설치되어 있어야 함

# === 로컬 환경 ===

# 1. 로컬에서 빌드
./gradlew clean build -x test

# 2. JAR 파일 서버로 전송 (타임스탬프 포함)
TIMESTAMP=$(date +%Y%m%d%H%M%S)
scp -i ~/.ssh/gcp-key \
    ./build/libs/backend-0.0.1-SNAPSHOT.jar \
    user@<ip>:~/backend/release/backend-$TIMESTAMP.jar

# === 서버 환경 ===

# 3. 서버 접속
ssh -i ~/.ssh/gcp-key user@<ip>

# 4. 서버에서 실행
cd ~/backend

# 5. 기존 프로세스 종료
pkill -f 'backend.jar'

# 6. 최신 파일의 타임스탬프 자동 추출
LATEST_JAR=$(ls -t ~/backend/release/backend-*.jar | head -1)

# 7. 심볼릭 링크 생성
ln -sf $LATEST_JAR ~/backend/backend.jar

# 8. 확인
ls -lh backend.jar

# 9. JAR 실행
nohup java -jar ~/backend/backend.jar > ~/backend/backend.log 2>&1 &

# 10. 프로세스 확인
sleep 5
ps aux | grep backend.jar | grep -v grep

# 11. 로그 확인
tail -20 ~/backend/backend.log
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
BACKEND_JAR="../backend-0.0.1-SNAPSHOT.jar"

# 타임스탬프 생성
TIMESTAMP=$(date +%Y%m%d%H%M%S)

echo "백엔드 배포 시작"

# 1. 로컬 빌드(백엔드 개발자가 실행)
# echo "1. 로컬 빌드 중..."
# ./gradlew clean build -x test || exit 1

# 2. JAR 파일 전송
echo "2. JAR 파일 전송 중... (backend-$TIMESTAMP.jar)"
scp -i $SSH_KEY $BACKEND_JAR $SERVER_USER@$SERVER_IP:~/backend/release/backend-$TIMESTAMP.jar || {
    echo "파일 전송 실패!"
    exit 1
}
echo "파일 전송 완료"

# ===== 서버 환경 =====

# 3. 서버에서 배포 실행
echo "3. 서버에서 배포 실행 중..."
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << 'EOF'
    echo "[서버] 배포 프로세스 시작"
    
    # 기존 프로세스 종료
    echo "기존 프로세스 종료 중..."
    pkill -f 'backend.jar' && echo "기존 프로세스 종료됨" || echo "기존 프로세스 없음"
    sleep 3
    
    # 프로세스 종료 확인
    if ps aux | grep 'backend.jar' | grep -v grep > /dev/null; then
        echo " 프로세스가 아직 실행 중, 강제 종료..."
        pkill -9 -f 'backend.jar'
        sleep 1
    fi
    
    # backend 디렉토리로 이동
    cd ~/backend
    
    # 최신 JAR 파일 자동 탐지
    LATEST_JAR=$(ls -t ~/backend/release/backend-*.jar | head -1)
    echo "최신 파일: $LATEST_JAR"
    
    # 심볼릭 링크 생성
    echo "심볼릭 링크 생성 중..."
    ln -sf $LATEST_JAR ~/backend/backend.jar
    ls -lh ~/backend/backend.jar
    
    # 새 JAR 실행
    echo "새 JAR 실행 중..."
    nohup java -jar ~/backend/backend.jar > ~/backend/backend.log 2>&1 &
    
    # 프로세스 시작 대기
    echo "프로세스 시작 대기 (5초)..."
    sleep 5
    
    # 프로세스 확인
    echo "프로세스 확인 중..."
    if ps aux | grep 'backend.jar' | grep -v grep > /dev/null; then
        echo "프로세스 실행 중"
        ps aux | grep 'backend.jar' | grep -v grep | awk '{print "PID: " $2}'
    else
        echo "프로세스 시작 실패!"
        echo "로그 확인:"
        tail -20 ~/backend/backend.log
        exit 1
    fi
    
    # 헬스체크
    echo "  → 헬스체크 중..."
    for i in {1..10}; do
        if curl -fsS http://localhost:8080/actuator/health > /dev/null 2>&1; then
            echo "헬스체크 성공!"
            break
        else
            if [ $i -eq 10 ]; then
                echo "헬스체크 실패! (10회 시도)"
                echo "최근 로그:"
                tail -30 ~/backend/backend.log
                exit 1
            fi
            echo "대기 중... ($i/10)"
            sleep 2
        fi
    done
    
    echo "  [서버] 배포 완료!"
EOF

# 배포 결과 확인
if [ $? -eq 0 ]; then
    echo "백엔드 배포 성공!"
    echo "접속 URL: http://$SERVER_IP:8080"
    echo "헬스체크: http://$SERVER_IP:8080/actuator/health"
    echo "배포 시간: $(date '+%Y-%m-%d %H:%M:%S')"
else
    echo "백엔드 배포 실패!"
    exit 1
fi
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
    
    echo "4. 기존 프로세스 종료 중..."
    pkill -f 'uvicorn' && echo "기존 프로세스 종료됨" || echo "기존 프로세스 없음"
    sleep 2
    
    # 프로세스 종료 확인
    if ps aux | grep 'uvicorn' | grep -v grep > /dev/null; then
        echo "프로세스가 아직 실행 중, 강제 종료..."
        pkill -9 -f 'uvicorn'
        sleep 2
    fi
    
    echo "5. FastAPI 서버 시작..."
    nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ~/ai/ai.log 2>&1 &
    
    echo "6. 프로세스 시작 대기..."
    sleep 3
    
    # 프로세스 확인
    echo "7. 프로세스 확인 중..."
    if ps aux | grep 'uvicorn' | grep -v grep > /dev/null; then
        echo "프로세스 실행 중"
        ps aux | grep 'uvicorn' | grep -v grep | awk '{print "PID: " $2}'
    else
        echo "프로세스 시작 실패!"
        echo "로그 확인:"
        tail -20 ~/ai/ai.log
        exit 1
    fi
    
    echo "8. 로그 확인..."
    tail -20 ~/ai/ai.log
    
    echo "9. 헬스체크..."
    for i in {1..10}; do
        if curl -fsS http://localhost:8000/health > /dev/null 2>&1; then
            echo "헬스체크 성공!"
            break
        else
            if [ $i -eq 10 ]; then
                echo "헬스체크 실패! (10회 시도)"
                echo "최근 로그:"
                tail -30 ~/ai/ai.log
                exit 1
            fi
            echo "대기 중... ($i/10)"
            sleep 2
        fi
    done
EOF

if [ $? -eq 0 ]; then
    echo "AI 서버 배포 성공!"
    echo "접속 URL: http://$SERVER_IP:8000"
    echo "헬스체크: http://$SERVER_IP:8000/health"
    echo "배포 시간: $(date '+%Y-%m-%d %H:%M:%S')"
else
    echo "AI 서버 배포 실패!"
    exit 1
fi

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
- 롤백 실행 시점
  - 시스템/애플리케이션 배포 직후 오류 발생 시
  - 특정 기능 업데이트로 인한 문제 발생 시
  - 데이터베이스 변경 후 데이터 무결성 이슈 발생 시

### 프론트엔드 롤백 스크립트(`rollback-frontend.sh`)
```bash
#!/bin/bash

# 프론트엔드 롤백 스크립트

#!/bin/bash
SSH_KEY="~/.ssh/gcp-key"
SERVER_USER="user"
SERVER_IP="<ip>"

echo "프론트엔드 롤백"

# 서버에서 Git 커밋 히스토리 조회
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
    
    echo "1. $COMMIT_HASH로 체크아웃..."
    git checkout $COMMIT_HASH
    
    echo "2. 의존성 설치..."
    npm ci
    
    echo "3. 빌드..."
    npm run build
    
    echo "4. PM2 무중단 재시작..."
    pm2 reload frontend
    
    echo "5. 헬스체크..."
    sleep 5
    curl -fsS http://localhost:3000 >/dev/null || {
        echo "롤백 실패!"
        exit 1
    }
    
    pm2 list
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

# 현재 배포 버전 확인
echo "현재 배포 버전:"
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << 'EOF'
    cd ~/backend
    if [ -L backend.jar ]; then
        CURRENT=$(readlink backend.jar)
        echo "$CURRENT"
    else
        echo "심볼릭 링크 없음"
    fi
EOF

# 사용 가능한 버전 목록 조회
echo "사용 가능한 백엔드 버전 (최신 10개):"
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << 'EOF'
    ls -lt ~/backend/release/backend-*.jar | head -10 | nl -v 1 -w 2 -s '. '
EOF

# 롤백할 버전 선택
read -p "롤백할 버전 번호 입력 (1=최신): " VERSION_NUM
if [ -z "$VERSION_NUM" ]; then
    echo "버전 번호를 입력하세요"
    exit 1
fi

# 숫자 확인
if ! [[ "$VERSION_NUM" =~ ^[0-9]+$ ]]; then
    echo "숫자만 입력하세요"
    exit 1
fi

# 확인
read -p "정말 버전 $VERSION_NUM으로 롤백하시겠습니까? (y/N): " CONFIRM
if [ "$CONFIRM" != "y" ]; then
    echo "롤백 취소됨"
    exit 0
fi

# 롤백 실행
echo "롤백 실행 중..."
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP << EOF
    # 선택한 버전 찾기
    TARGET_JAR=\$(ls -t ~/backend/release/backend-*.jar | sed -n ${VERSION_NUM}p)
    
    if [ -z "\$TARGET_JAR" ]; then
        echo "해당 버전을 찾을 수 없습니다"
        exit 1
    fi
    
    echo "롤백 대상: \$TARGET_JAR"
    
    # 기존 프로세스 종료
    echo "기존 프로세스 종료 중..."
    pkill -f 'backend.jar' && echo "기존 프로세스 종료됨" || echo "기존 프로세스 없음"
    sleep 2
    
    # 프로세스 종료 확인
    if ps aux | grep 'backend.jar' | grep -v grep > /dev/null; then
        echo "프로세스가 아직 실행 중, 강제 종료..."
        pkill -9 -f 'backend.jar'
        sleep 1
    fi
    
    # 심볼릭 링크 재생성
    echo "심볼릭 링크 생성 중..."
    cd ~/backend
    ln -sf \$TARGET_JAR backend.jar
    ls -lh backend.jar
    
    # 새 JAR 실행
    echo "새 JAR 실행 중..."
    nohup java -jar ~/backend/backend.jar > ~/backend/backend.log 2>&1 &
    
    # 프로세스 시작 대기
    echo "프로세스 시작 대기 (5초)..."
    sleep 5
    
    # 프로세스 확인
    echo "프로세스 확인 중..."
    if ps aux | grep 'backend.jar' | grep -v grep > /dev/null; then
        echo "프로세스 실행 중"
        ps aux | grep 'backend.jar' | grep -v grep | awk '{print "PID: " \$2}'
    else
        echo "프로세스 시작 실패!"
        echo "로그 확인:"
        tail -20 ~/backend/backend.log
        exit 1
    fi
    
    # 헬스체크
    echo "헬스체크 중..."
    for i in {1..10}; do
        if curl -fsS http://localhost:8080/actuator/health > /dev/null 2>&1; then
            echo "헬스체크 성공!"
            break
        else
            if [ \$i -eq 10 ]; then
                echo "헬스체크 실패! (10회 시도)"
                echo "최근 로그:"
                tail -30 ~/backend/backend.log
                exit 1
            fi
            echo "대기 중... (\$i/10)"
            sleep 2
        fi
    done
    
    echo "롤백 완료!"
    echo "롤백된 버전: \$TARGET_JAR"
    echo "현재 실행: \$(readlink ~/backend/backend.jar)"
EOF

if [ $? -eq 0 ]; then
    echo "백엔드 롤백 성공!"
    echo "접속 URL: http://$SERVER_IP:8080"
    echo "헬스체크: http://$SERVER_IP:8080/actuator/health"
else
    echo "백엔드 롤백 실패!"
    exit 1
fi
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
