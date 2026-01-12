
## 1. CD 필요성 및 도입 배경
### 1.1 현재 프로젝트 개요
본 프로젝트는 CI(지속적 통합) 구축을 완료하였으며, 현재는 빅뱅 방식의 수동 배포를 통해 서비스를 운영하고 있습니다. CI를 통해 코드 품질은 자동으로 검증되지만, 배포는 여전히 수작업에 의존하고 있어 품질 검증과 실제 서비스 반영 사이에 단절이 존재했습니다.

### 1.2 기존 방식의 한계
- **수동 배포의 비효율**: SSH 접속 → 코드/빌드 산출물 서버 전송 → 서비스 재시작 등 반복 작업으로 20분 이상 소요
- **배포 실패 시 복구 시간**: 수동 롤백으로 15~30분 소요되며, 장애 시간 증가
- **배포 일관성 부족**: 개발자마다 다른 배포 스크립트 사용으로 환경 차이 발생 가능
- **배포 이력 추적 어려움**: 누가 언제 무엇을 배포했는지 자동화된 기록 부재
- **긴급 배포(Hotfix) 부담**: 수동 작업으로 인한 심리적 부담 및 실수 가능성

### 1.3 CD 도입 필요성
- **배포 자동화 및 신속성 확보**
    - PR 병합 시 자동으로 빌드 산출물을 서버에 배포
    - 수동 개입 최소화로 배포 시간 단축 (20분 → 5분)
- **배포 안정성 및 일관성 보장**
    - 검증된 CI 산출물(Lint 및 Test 완료)만 배포하여 품질 보장
    - 동일한 배포 스크립트로 환경 일관성 유지
- **롤백 체계 자동화**
    - Git Tag 기반 버전 관리로 이전 버전 즉시 복구 가능
    - 장애 발생 시 5분 이내 롤백
- **개발자 경험(DX) 개선**
    - 코드 병합만으로 배포 완료되어 개발에 집중 가능
    - 배포 부담 감소로 작은 단위의 잦은 배포 가능

<br/>

## 2. CD 도구 선택 및 이유
### 최종 선정 도구 - GitHub Actions
### 2.1 선정 이유
- **CI와 통합 운영**: 이미 구축된 GitHub Actions CI와 동일 플랫폼 사용으로 별도 설정 불필요
- **단일 워크플로우 관리**: CI/CD를 하나의 YAML 파일에서 관리하여 유지보수 용이
- **조건부 실행 지원**: PR 병합 시에만 CD 트리거 등 세밀한 제어 가능
- **Secrets 관리**: SSH 키, API 토큰 등을 GitHub Settings에서 안전하게 저장 및 사용
- **Artifact 연동**: CI 단계에서 생성된 검증 완료 빌드 산출물을 Artifact로 전달받아 CD 단계에서 재빌드 없이 배포 (외부 저장소 없이 GitHub Actions Artifact 활용)

### 2.2 기타 CD 도구 간단 비교

도구 | 장점 | 단점 | 서비스 적합도
-- | -- | -- | --
Jenkins | 자유도, 확장성, 플러그인 풍부 | 별도 서버 설치/관리 필요, 복잡 | 현재 단일 서버 환경에는 과도함
GitLab CI/CD | GitLab과 통합 우수 | 이미 GitHub 사용 중, 플랫폼 변경 부담 | GitHub 기반 프로젝트에 부적합
ArgoCD | GitOps + Kubernetes 연동 우수 | K8s 필요, 러닝커브 있음 | 현재 Kubernetes 미사용

### 2.3 향후 확장 계획 (CD 도구)
현재는 단일 서버 기반 Big Bang 배포 환경으로, GitHub Actions 기반 CD가 가장 효율적인 선택 <br/>
향후 서비스 규모 확장 및 Kubernetes 도입 시:
- Jenkins: 복잡한 멀티 파이프라인, 커스텀 배포 로직이 필요한 경우 검토
- ArgoCD: Kubernetes 환경에서 GitOps 기반 선언적 배포가 필요한 경우 도입 고려

<br/>

## 3. CD 도입 후 기대 효과
### 3.1 도입 전 vs 도입 후 비교

항목 | 도입 전 (수동 배포) | 도입 후 (CD 적용)
-- | -- | --
배포 소요 시간 | 약 20분 (SSH 접속, 전송, 재시작) | 약 5분 (자동 배포)
배포 트리거 | 수동 (개발자가 스크립트 실행) | 자동 (PR 병합 시)
배포 일관성 | 낮음 (개발자별 스크립트 차이) | 높음 (동일한 워크플로우)
롤백 시간 | 15~30분 (수동 복구) | 5분 이내 (Git Tag 기반)
배포 이력 추적 | 수동 기록 (문서, 메시지) | 자동 기록 (GitHub Actions 로그)
휴먼 에러 | 높음 (명령어 실수, 환경변수 누락) | 최소화 (자동화)
배포 빈도 | 주 1~2회 (심리적 부담) | 하루 여러 번 (부담 없음)
긴급 배포(Hotfix) | 부담 큼 (수동 작업) | 신속 대응 (자동화)

### 3.2 구체적 기대 효과
- 배포 시간 단축
  - 수동 배포 20분 → 자동 배포 5분
  - 긴급 상황 대응 시간 감소
- 배포 안정성 향상
  - CI 검증 완료된 산출물만 배포
  - 자동화로 인한 휴먼 에러 최소화
- 개발 생산성 향상
  - 개발자의 배포 부담이 줄어 기능 개발에 집중 가능
  - 작은 단위로 자주 배포하는 초기 MVP 단계에서 테스트 용이

<br/>

## 4. 배포 전략 및 범위
### 4.1 적용 범위: Continuous Deployment

본 프로젝트는 **MVP 단계에서의 빠른 기능 검증과 시장 반응 확보**를 최우선 목표로 하여,    
`main` 브랜치에 코드가 병합되는 즉시 운영 환경에 자동 배포되는 **Continuous Deployment 방식**을 채택합니다.

### 선택 이유
- MVP 단계의 핵심은 속도와 빠른 가설 검증
- 변경 사항은 작게, 자주 배포할수록 운영 리스크 감소

다만 이는 무분별한 자동 배포가 아닌, PR 기반 코드 리뷰 + merge 승인 절차를 거친 변경 사항만 배포되는 구조로,
배포 이전 단계에서 이미 기본적인 품질 및 안정성 통제가 이루어집니다. 
<br/>

> 향후 사용자 수 증가, 서비스 안정성 요구 수준 상승, 또는 별도의 `staging` 환경이 필요해지는 시점에는 
> 운영 배포 직전에 관리자 승인 단계를 추가한 Continuous Delivery 방식으로 점진적 전환할 예정입니다.


### Continuous Deployment VS Continuous Delivery
비교 항목 | Continuous Deployment (지속적 배포) | Continuous Delivery (지속적 전달)
-- | -- | --
배포 자동화 수준 | 코드 변경 사항이 운영 환경까지 배포하는 것이 완전 자동화 | 운영 환경 배포 직전 단계까지 자동화 (수동 승인 필요)
적합한 환경 | MVP, 스타트업, 소규모 팀, 빠른 실험과 피드백이 중요한 단계 | 사용자 규모가 크거나 안정성이 특히 중요한 서비스
배포 빈도 | 매우 잦음 (하루 여러 차례 가능) | 잦지만 배포 시점은 명확히 통제
장점 | 빠른 피드백, 짧은 릴리스 사이클, 병목 최소화 | 품질 및 안정성 극대화, 운영 리스크 최소화
단점 | 자동화·모니터링이 부족하면 리스크 증가 | 승인 단계에서 배포 속도 저하 가능


<br/>

### 4.2 배포 전략: In-place Deployment (Recreate)

일반적인 무중단 배포(Blue-Green, Rolling) 대신, 서비스 중단을 최소화한 **In-place Deployment** 방식을 채택했습니다.

**선정 근거**

- **리소스 제약:** 현재 인프라는 `e2-medium` (4GB RAM) 단일 인스턴스입니다.
- **OOM 리스크 방지:** 단일 인스턴스에서 Blue-Green 배포는 비용이 그만큼 올라가니까 불가능하고, Rolling이나 Canary도 인스턴스 내부에서 포트를 여러 개 띄워야 하므로 이는 메모리 부족(Out Of Memory)으로 인한 시스템 전체 다운을 유발할 수 있습니다. (4개의 어플리케이션을 띄웠을 때 4GB 메모리 중 절반 이상 사용)
- **현실적 타협:** 수 초간의 다운타임을 감수하더라도 **서버 리소스 안정성을 최우선**으로 하는 재생성 방식을 선택했습니다.

**보완책**
- 배포 시간: 트래픽이 가장 적은 시간대(새벽 4시 등) (GitHub Actions Schedule 활용 가능)
    - 우리 서비스의 경우 스트레칭 알림 서비스이기 때문에 새벽에는 접속자가 최소일 것으로 생각 됨
- 사용자 경험: 배포 진행 중 Nginx가 "서비스 점검 중(503 Service Unavailable)" 페이지를 제공하여 사용자 혼란 방지

> 향후 확장 계획   
> 사용자 수가 증가하고 컨테이너를 사용하는 V1에는 멀티 인스턴스 환경에서는 Blue-Green, V2에는 Rolling 배포 전략을 도입할 예정입니다.


| **구분**                               | **Blue-Green 배포**                                                                                                    | **Rolling 배포**                                                                                                         | **Canary 배포**                                                                                                                 |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **핵심 개념**                            | 구버전/신버전 환경을 동시에 완벽히 구성 후 트래픽 전환                                                                                      | 서버를 하나씩(또는 그룹별로) 순차적으로 업데이트                                                                                            | 소수 유저에게 먼저 배포 후, 안정성 검증 시 점차 확대                                                                                               |
| **동작 방식**                            | 1. Green(신) 환경 배포 및 테스트<br>2. LB 설정을 바꿔 트래픽을 Blue→Green으로 **즉시 전환**<br>3. 문제없으면 Blue 제거                              | 1. 서버 A를 LB에서 제외 후 업데이트<br>2. A 투입 후 B 업데이트<br>3. 전체 완료될 때까지 반복                                                        | 1. 트래픽 5%만 신버전으로 분기<br>2. 에러/성능 모니터링<br>3. 이상 없으면 10% → 50% → 100% 확대                                                         |
| **장점 (Pros)**                        | • **가장 빠른 롤백** (트래픽만 다시 돌리면 됨)<br>• 실제 운영 환경과 동일한 환경에서 테스트 가능                                                        | • **리소스 효율** 우수 (추가 인스턴스 최소화)<br>• 배포 단계별 모니터링 용이                                                                      | • **배포 리스크 최소화** (장애 시 소수만 영향)<br>• A/B 테스트(사용자 반응 검증) 가능                                                                     |
| **단점 (Cons)**                        | • **비용 2배** (리소스 200% 필요)                                                                   | • **배포 시간**이 오래 걸림<br>• **호환성 문제** (구/신버전 공존)<br>• 배포 중 롤백이 까다로움                                                       | • **구축 복잡도** 높음 (정교한 트래픽 제어 필요)<br>• 버전 관리 및 로그 분석의 어려움                                                                       |
| **단점 보완**<br>**(해결책)** | **① 리소스 비용:**<br>클라우드 **일회성 인프라**로 배포 시에만 생성 후 삭제<br> | **① 배포 속도:**<br>**배치 사이즈**를 전체의 20~30%로 키워 진행<br><br>**② 호환성/롤백:**<br>**API Versioning** (/v1, /v2) 도입 및 실시간 헬스 체크 자동화 | **① 구축 난이도:**<br>**AWS ALB**(가중치 기반)** 활용<br><br>**② 모니터링:**<br>로그에 `version` 태그 삽입 및 **Canary 전용 대시보드** 구성 |
| **적합한 상황**                           | 장애 복구 속도가 돈과 직결되는<br><br>**대규모/금융 서비스**                                                                              | 비용 효율이 중요하고,<br><br>**하위 호환성** 관리가 잘 된 서비스                                                                             | 신규 기능의 안정성 검증이 중요한<br><br>**초기 출시 기능**이나 **대형 업데이트**                                                                          |


<br/>

## 5. CD 파이프라인 설계

### 5.1 브랜치별 배포 정책

|**브랜치 이름**|**용도**|**병합 대상**|**CD 트리거 시점**|**배포 대상 환경**|
|---|---|---|---|---|
|**`main`**|운영 배포|-|`pull_request closed` (develop → main, hotfix → main)|**Production** (운영 서버)|
|**`develop`**|개발 통합|`main`|`pull_request closed` (feature → develop, hotfix→ develop)|**Development** (개발 서버)|
|**`feature/*`**|기능 개발|`develop`|`push`|-|
|**`hotfix/*`**|긴급 수정|`main`, `develop`|-|-|

**PR 기반 워크플로우 (CI와 동일)**

- `push` 이벤트 대신 PR Merge(`closed` && `merged == true`) 이벤트를 트리거로 사용하여, 명확한 배포 승인 시점을 확보합니다.

### 5.2 파이프라인 다이어그램

<img width="823" height="297" alt="CD배포 drawio" src="https://github.com/user-attachments/assets/9c19f9c6-2ef4-42ee-bdeb-aba65c2106ff" />

_(CI 성공 후 이어지는 CD 흐름)_

1. **CI Success**: Lint/Build/Test 통과 및 Artifact Upload 완료
2. **Artifact Handover:** CI 단계 빌드 산출물인 GitHub Actions Artifact 다운로드
3. **Transfer (SCP):** 운영 서버로 빌드 산출물 (또는 소스 파일) 전송
4. **Deploy (SSH):** 기존 앱 중단 → 파일 교체 → 재시작
5. **Validate:** 헬스 체크 수행
6. **Notify:** 결과 알림

### 5.3 상세 실행 단계

Docker 미사용 환경(Java 기준 JAR/Static Files 직접 배포)에 맞춘 상세 파이프라인입니다.

#### 1) Artifact Handover (산출물 준비)

- **방식:** PR단계에서 CI Job이 성공한 후 실행되며, `dawidd6/action-download-artifact@v6`를 사용하여 빌드된 JAR 또는 정적 파일을 가져옵니다.
- **장점:** CI 단계에서 검증된 바이너리를 그대로 사용하므로, 배포 단계에서 재빌드할 필요가 없어 일관성이 보장됩니다.

#### 2) Transfer (파일 전송)

- **도구:** `scp` (Secure Copy Protocol)
- **내용:** 빌드된 산출물(`app.jar` 등)을 운영 서버의 임시 디렉터리(`/tmp/deploy`)로 안전하게 전송합니다.

#### 3) Deployment (배포 실행 - SSH)

트리거에 의해 `ci-cd.yml`파일이 실행됩니다. 이 과정은 **파일 기반 백업 및 교체** 로직을 포함합니다.

- **Step 1: Backup (롤백 대비)**
    - 현재 구동 중인 `app.jar`를 `backup/app-{YYYYMMDD_HHmm}.jar` 형태로 복사
    - 백업 파일은 최근 5개만 유지하도록 관리
- **Step 2: Replace & Restart**
    - 전송된 최신 파일을 서비스 디렉터리로 이동 (`mv /tmp/deploy/app.jar /app/`)
    - 서비스 재시작 (`systemctl restart my-service` 또는 `pm2 restart app`)

#### 4) Validation (검증)

- **Step 3: Cleanup**
    
    - 임시 파일 삭제
- **내용:** 서비스 재시작 후 `curl` 명령어로 Health Check API 엔드포인트(`/actuator/health` 등)를 호출하여 `HTTP 200 OK` 응답을 확인합니다.
    
- **실패 시:** 자동 롤백 프로세스 트리거
    
- 깃허브 태깅
    

#### 5) Notification (알림)

- 배포 성공 여부와 버전 정보를 이메일이나 Discord로 전송하여 팀원들에게 공유합니다.

### 5.4 Runtime 별 전략

각 런타임(FE, BE, AI)의 특성에 맞춰 배포 방식을 최적화하였습니다.

#### Backend (Spring Boot) CD 파이프라인

- Artifact: `app.jar`
- Transfer: SCP로 JAR 파일 전송
- Deploy:
    - Backup: 기존 JAR 백업 (`cp app.jar backup/app-{timestamp}.jar`)
    - Replace: 새 JAR로 교체
    - Restart: `systemctl restart backend`(또는 `java -jar` 재실행)

#### Frontend (Next.js) CD 파이프라인

- Artifact: `.next/standalone` (Standalone Build) + `public/` + `.next/static`
- Transfer: SCP로 압축된 빌드 파일(`frontend.tar.gz`) 전송
- Deploy:
    - Backup: 기존 배포 폴더 백업 (`mv /app/frontend /app/backup/frontend-{timestamp}`)
    - Replace: 압축 해제 및 정적 파일 배치 (`tar -xvf`)
    - Restart: PM2 프로세스 재시작 (`pm2 reload frontend`)
    - _note: Next.js Standalone 모드는 `node_modules`를 포함하므로 별도 `npm install` 없이 실행 가능_

#### AI Server (Fast API) CD 파이프라인

- Artifact: 소스 코드 (`*.py`, `requirments.txt`)
    - _AI 서버는 컴파일 과정이 없으므로 CI 단계에서 소스 코드를 아티팩트로 패키징_
- Transfer: SCP로 소스 코드 전송
- Deploy:
    - Backup: 기존 소스 폴더 백업
    - Replace: 소스 코드 덮어쓰기
    - Dependency Update: `pip install -r requirements.txt` (변경된 라이브러리만 설치)
    - Restart: `systemctl restart ai-server`

<br/>

### 프런트엔트 ci-cd.yml 파일 구성 예시
```yaml
name: Frontend CI/CD

on:
  pull_request:
    types: [opened, synchronize, closed]
    branches: [dev, main]

jobs:
  ci:
    # PR이 열리거나 업데이트될 때 실행 (병합된 경우 제외)
    if: github.event.action == 'opened' || github.event.action == 'synchronize'
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Node.js 설정 (캐싱 포함)
      - name: Setup Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20' # Next.js 호환 버전 (18 or 20 추천)
          cache: 'npm'

      # 3. 의존성 설치 (Clean Install)
      - name: Install Dependencies
        run: npm ci

      # Phase 1: Lint
      - name: Run Lint
        run: npm run lint
        continue-on-error: true

      # Phase 2: Build (Standalone)
      # next.config.js에 output: 'standalone' 설정 필수
      - name: Build Next.js
        run: npm run build

      # Phase 3: Artifact Preparation
      # Standalone 폴더는 public과 static 폴더를 기본적으로 포함하지 않으므로 수동 복사 필요
      - name: Bundle Artifacts
        run: |
          mkdir -p .next/standalone/public
          mkdir -p .next/standalone/.next/static
          
          # 정적 리소스 복사
          cp -r public/* .next/standalone/public/
          cp -r .next/static/* .next/standalone/.next/static/
          
          # 압축 (standalone 폴더 내부 내용물만 압축)
          cd .next/standalone
          tar -czf ../../frontend.tar.gz .

      # Phase 4: Artifact Upload
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v4
        with:
          name: frontend-${{ github.sha }}
          path: frontend.tar.gz
          retention-days: 7
          compression-level: 0 # 이미 tar.gz로 압축함

  cd:
    # PR이 병합(Merged)되었을 때만 실행
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃 (태깅용)
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Git Tag 생성 위해 전체 히스토리 필요함

      # 2. Artifact Download (CI에서 빌드한 파일)
      - name: Download Artifact
        uses: dawidd6/action-download-artifact@v6
        # 다른 워크플로우 실행의 Artifact도 다운로드 가능한 커스텀 액션
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          workflow: frontend-ci.yml # Artifact를 생성한 워크플로우 파일명
          pr: ${{ github.event.pull_request.number }} # PR 번호로 검색
          workflow_conclusion: success # 성공한 워크플로우만 검색
          name_is_regexp: true # Artifact 이름을 정규표현식으로 검색, ture는 패턴 매칭 가능
          name: "frontend-.*"
          path: ./artifacts

      # 3. 타임스탬프로 파일명 변경
      - name: Prepare Artifact with timestamp
        run: |
          TIMESTAMP=$(date +%Y%m%d%H%M%S)
          cd artifacts
          # frontend- 로 시작하는 폴더(아티팩트) 안으로 진입하거나 파일 확인
          # upload-artifact v4는 압축을 풀어버릴 수도 있고 파일 그대로일 수도 있음. 
          # 여기서는 tar.gz 단일 파일이므로 바로 찾음
          
          TAR_FILE=$(ls *.tar.gz | head -n 1)
          mv $TAR_FILE ../../frontend-${TIMESTAMP}.tar.gz
          cd ../..
          
          echo "TAR_FILENAME=frontend-${TIMESTAMP}.tar.gz" >> $GITHUB_ENV
          echo "DEPLOY_TIMESTAMP=$TIMESTAMP" >> $GITHUB_ENV

      # 4. 서버로 전송 (SCP)
      - name: Transfer Artifact to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          source: "frontend-${{ env.DEPLOY_TIMESTAMP }}.tar.gz"
          target: "~/frontend/releases/" # 백엔드와 동일하게 releases 폴더 사용
          strip_components: 0

      # 5. 배포 실행 (SSH + PM2 + Symlink)
      - name: Deploy via SSH
        id: deploy
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            FRONTEND_DIR="/home/jmkim990226/frontend"
            RELEASES_DIR="$FRONTEND_DIR/releases"
            # 압축을 풀 새로운 버전 폴더 (예: releases/v20240101120000)
            NEW_RELEASE_DIR="$RELEASES_DIR/v${{ env.DEPLOY_TIMESTAMP }}"
            ARTIFACT_FILE="$RELEASES_DIR/frontend-${{ env.DEPLOY_TIMESTAMP }}.tar.gz"
            CURRENT_LINK="$FRONTEND_DIR/current"

            echo "1. 새 릴리즈 폴더 생성 및 압축 해제"
            mkdir -p $NEW_RELEASE_DIR
            tar -xzf $ARTIFACT_FILE -C $NEW_RELEASE_DIR
            
            # 압축 파일은 이제 삭제 (공간 절약)
            rm $ARTIFACT_FILE

            echo "2. 심볼릭 링크 교체 (Atomic Switch)"
            # ln -sfn: 심볼릭 링크가 가리키는 곳을 강제로 변경
            ln -sfn $NEW_RELEASE_DIR $CURRENT_LINK

            echo "3. PM2 Reload (Zero Downtime)"
            # current 폴더를 기반으로 PM2 실행 (ecosystem.config.js가 있다면 더 좋음)
            # 처음 배포라면 start, 이미 있으면 reload
            cd $CURRENT_LINK
            
            if pm2 list | grep -q "frontend"; then
                pm2 reload frontend
            else
                # Next.js Standalone 실행 명령
                # 포트 변경이 필요하면 PORT=3000 환경변수 추가
                pm2 start server.js --name "frontend"
            fi
            
            echo "4. 배포 상태 확인"
            pm2 show frontend

            echo "5. 프로세스 안정화 대기"
            sleep 5

      # 6. Health Check
      - name: Health Check
        id: healthcheck
        uses: appleboy/ssh-action@v1.0.0
        continue-on-error: true
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            echo "6. Health Check"
            MAX_RETRY=10
            RETRY_COUNT=0
            
            # Next.js 기본 포트 3000 가정
            while [ $RETRY_COUNT -lt $MAX_RETRY ]; do
              if curl -f -s http://localhost:3000 > /dev/null; then
                echo "Health check passed!"
                exit 0
              fi
              
              RETRY_COUNT=$((RETRY_COUNT+1))
              echo "Retry $RETRY_COUNT/$MAX_RETRY..."
              sleep 5
            done
            
            echo "Health check failed!"
            pm2 logs frontend --lines 30 --nostream
            exit 1

      # 7. 태깅 (백엔드와 동일 로직)
      - name: Create Semantic Version Tag
        if: steps.healthcheck.outcome == 'success'
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          LATEST_TAG=$(git describe --tags --abbrev=0 --match "fe-v*.*.*" 2>/dev/null || echo "fe-v0.0.0")
          echo "Latest tag: $LATEST_TAG"
          
          # Frontend는 태그 구분을 위해 접두어(fe-) 사용 추천
          VERSION=${LATEST_TAG#fe-v}
          MAJOR=$(echo $VERSION | cut -d. -f1)
          MINOR=$(echo $VERSION | cut -d. -f2)
          PATCH=$(echo $VERSION | cut -d. -f3)
          
          PATCH=$((PATCH + 1))
          NEW_VERSION="fe-v${MAJOR}.${MINOR}.${PATCH}"
          
          echo "New version: $NEW_VERSION"
          
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          
          git tag -a $NEW_VERSION -m "Frontend Release $NEW_VERSION
          Deploy Timestamp: ${{ env.DEPLOY_TIMESTAMP }}
          Commit: ${{ github.sha }}
          PR: #${{ github.event.pull_request.number }}"
          
          git push origin $NEW_VERSION
          echo "DEPLOY_TAG=$NEW_VERSION" >> $GITHUB_ENV

      # 8. Cleanup Old Releases (백엔드와 동일 로직)
      - name: Cleanup Old Releases
        if: steps.healthcheck.outcome == 'success'
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            RELEASES_DIR="/home/jmkim990226/frontend/releases"
            echo "Cleanup old releases in $RELEASES_DIR"
            
            cd $RELEASES_DIR
            # 폴더(vYYYYMMDD...) 기준 정렬 후 5개 남기고 삭제
            ls -d v* | sort -r | tail -n +6 | xargs -r rm -rf
```

<br/>

### 백엔드 ci-cd.yml 파일 구성 예시
```yaml
name: Backend CI/CD 

on:
  pull_request:
    types: [opened, synchronize, closed]
    branches: [dev, main]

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

      # Phase 1: Lint (Checkstyle)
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
          retention-days: 14
          compression-level: 0  # JAR는 이미 압축됨

  cd:
    if: github.event.pull_request.merged == true
    # needs: ci
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃 (태깅용)
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Git Tag 생성 위해 전체 히스토리 필요함

      # 2. Artifact Download (CI에서 생성한 JAR)
      # - name: Download JAR artifact
      #  uses: actions/download-artifact@v4
      #  with:
      #    name: backend-${{ github.sha }}
      #    path: ./artifacts

      # 2. Artifact Download (변경)
      - name: Download JAR artifact
        uses: dawidd6/action-download-artifact@v6
        # 다른 워크플로우 실행의 Artifact도 다운로드 가능한 커스텀 액션
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          workflow: backend-ci.yml  # Artifact를 생성한 워크플로우 파일명
          pr: ${{ github.event.pull_request.number }}  # PR 번호로 검색
          workflow_conclusion: success # 성공한 워크플로우만 검색
          name_is_regexp: true # Artifact 이름을 정규표현식으로 검색 true는 패턴 매칭 가능
          name: "backend-.*"
          path: ./artifacts

      # 3. 타임스탬프로 JAR 파일명 변경
      - name: Prepare JAR with timestamp
        run: |
          TIMESTAMP=$(date +%Y%m%d%H%M%S)
          cd artifacts
          cd $(ls -d backend-* | head -n 1)
          JAR_FILE=$(ls *.jar | head -n 1)   
          mv $JAR_FILE ../../backend-${TIMESTAMP}.jar
          cd ../..
          echo "JAR_FILENAME=backend-${TIMESTAMP}.jar" >> $GITHUB_ENV
          echo "DEPLOY_TIMESTAMP=$TIMESTAMP" >> $GITHUB_ENV

      # 4. release/ 디렉토리로 JAR 전송
      - name: Transfer JAR to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          source: "backend-${{ env.DEPLOY_TIMESTAMP }}.jar" # 전송할 파일
          target: "~/backend/release/"
          strip_components: 0 # 경로에서 제거할 디렉토리 깊이: 지금 이미 파일명만 있음
          # 0: 원본 경로 그대로 유지
          # 1: 첫 번째 디렉토리 제거 (artifacts/file.jar → file.jar)

      # 5. 배포 실행 (심볼릭 링크 방식)
      - name: Deploy via SSH
        id: deploy
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            BACKEND_DIR="/home/jmkim990226/backend"
            RELEASE_DIR="$BACKEND_DIR/release"
            NEW_JAR="$RELEASE_DIR/backend-${{ env.DEPLOY_TIMESTAMP }}.jar"
            CURRENT_LINK="$BACKEND_DIR/backend.jar"
            
            echo "1. 서비스 중지"
            sudo systemctl stop backend || true
              
            echo "2. 새 JAR로 심볼릭 링크 생성"
            ln -sf $NEW_JAR $CURRENT_LINK
            ls -lh ~/backend/backend.jar 
            
            echo "3. 서비스 시작"
            sudo systemctl start backend
      
            echo "4. 서비스 상태 확인"
            sudo systemctl status backend --no-pager
              
            echo "5. 프로세스 시작 대기"
            sleep 10

      # 6.Health Check
      - name: Health Check
        id: healthcheck
        uses: appleboy/ssh-action@v1.0.0
        continue-on-error: true
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            echo "6. Health Check"
            MAX_RETRY=10
            RETRY_COUNT=0
            
            while [ $RETRY_COUNT -lt $MAX_RETRY ]; do
              if curl -f -s http://localhost:8080/actuator/health > /dev/null; then
                echo "Health check passed!"
                exit 0
              fi
            
              RETRY_COUNT=$((RETRY_COUNT+1))
              echo "Retry $RETRY_COUNT/$MAX_RETRY..."
              sleep 5
            done
            
            # fail 시 롤백 + 디스코드 알림 추가 예정

            echo "Health check failed!"
            tail -30 /home/jmkim990226/backend/backend.log
            exit 1

      # 7. 시맨틱 버전 태그 생성
      - name: Create Semantic Version Tag
        if: steps.healthcheck.outcome == 'success'  # Health Check 성공 시에만 실행
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # 최신 태그 가져오기 (없으면 v0.0.0)
          # git describe --tags: 가장 가까운 태그 찾기
          # --abbrev=0: 커밋 해시 표시 안 함 (태그만)
          LATEST_TAG=$(git describe --tags --abbrev=0 --match "v*.*.*" 2>/dev/null || echo "v0.0.0")
          echo "Latest tag: $LATEST_TAG"
          
          # 버전 파싱
          VERSION=${LATEST_TAG#v}
          MAJOR=$(echo $VERSION | cut -d. -f1)
          MINOR=$(echo $VERSION | cut -d. -f2)
          PATCH=$(echo $VERSION | cut -d. -f3)
          
          # Patch 버전 자동 증가 (0.0.0 → 0.0.1)
          # 단 패치버전에 대해서만 가능, 메이저의 경우 수동으로 업데이트가 필요
          PATCH=$((PATCH + 1))
          NEW_VERSION="v${MAJOR}.${MINOR}.${PATCH}"
          
          echo "New version: $NEW_VERSION"
          
          # Git 설정 (커밋 작성자 정보)
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          
          # 태그 생성 및 푸시
          git tag -a $NEW_VERSION -m "Release $NEW_VERSION
          
          Deploy Timestamp: ${{ env.DEPLOY_TIMESTAMP }}
          JAR File: ${{ env.JAR_FILENAME }}
          Commit: ${{ github.sha }}
          PR: #${{ github.event.pull_request.number }}
          Merged by: ${{ github.event.pull_request.user.login }}"
          
          git push origin $NEW_VERSION
          echo "DEPLOY_TAG=$NEW_VERSION" >> $GITHUB_ENV
          echo "Tag created: $NEW_VERSION"
          
      # 8. 오래된 release/ 파일 정리 (배포 성공 시)
      - name: Cleanup Old Releases
        if: steps.healthcheck.outcome == 'success'
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            RELEASE_DIR="/home/jmkim990226/backend/release"
            
            echo "Cleanup old releases"
            
            # 최근 5개만 유지, 나머지 삭제
            cd $RELEASE_DIR
            OLD_JARS=$(ls -t backend-*.jar | tail -n +6)
            
            if [ -n "$OLD_JARS" ]; then
              echo "Removing old releases:"
              echo "$OLD_JARS" | xargs -r rm -v
            else
              echo "No old releases to clean up"
            fi
      
      # 9. Discord 알림 추가 예정 (성공/실패 모두 알림 + 커밋) 
      # - name: Notify Discord
      #  if: always()
      #  env:
      #    DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
      #    STATUS: ${{ steps.healthcheck.outcome }} # success | failure | cancelled | skipped
      #  run: |
      #    curl -s -X POST -H "Content-Type: application/json" \
      #      -d "{\"content\":\"Backend deploy ${STATUS} | commit: ${{ github.sha }}\"}" \
      #      "$DISCORD_WEBHOOK_URL"

```

### AI 서버 ci-cd.yml 파일 구성 예시
```yaml
name: AI Server CI

on:
  pull_request:
    types: [opened, synchronize, closed]
    branches: [dev, main]

jobs:
  ci:
    if: github.event.action == 'opened' || github.event.action == 'synchronize'
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Python 환경 설정 (캐싱 포함)
      - name: Setup Python 3.13
        uses: actions/setup-python@v5
        with:
          python-version: '3.13'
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

      # Phase 3: Artifact Upload (소스코드 전체)
      - name: Upload Source Code artifact
        uses: actions/upload-artifact@v4
        with:
          name: ai-${{ github.sha }}
          path: |
            **/*.py
            requirements.txt
            !.git/**
            !.github/**
            !__pycache__/**
            !*.pyc
          retention-days: 14
          compression-level: 6  # 소스코드는 압축 효과 있음

  cd:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      # 1. 코드 체크아웃 (태깅용)
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # 2. Artifact Download (CI에서 생성한 소스코드)
      - name: Download Source Code artifact
        uses: dawidd6/action-download-artifact@v6
        # 다른 워크플로우 실행의 Artifact도 다운로드 가능한 커스텀 액션
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          workflow: ai-ci.yml
          pr: ${{ github.event.pull_request.number }}
          workflow_conclusion: success
          name_is_regexp: true
          name: "ai-.*"
          path: ./artifacts

      # 3. 타임스탬프로 배포 디렉토리 준비
      - name: Prepare Deployment Package
        run: |
          TIMESTAMP=$(date +%Y%m%d%H%M%S)

          echo "=== Artifact 크기 확인 ==="
          du -sh artifacts/

          cd artifacts
          ARTIFACT_DIR=$(ls -d ai-* | head -n 1)
          cd ..
          mv artifacts/$ARTIFACT_DIR ai-${TIMESTAMP}
          echo "DEPLOY_TIMESTAMP=$TIMESTAMP" >> $GITHUB_ENV

      # 4. release/ 디렉토리로 소스코드 전송
      - name: Transfer Source Code to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          source: "ai-${{ env.DEPLOY_TIMESTAMP }}/*"
          target: "~/ai/release/"
          strip_components: 0  

      # 5. 배포 실행 (심볼릭 링크 방식)
      - name: Deploy via SSH
        id: deploy
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            AI_DIR="/home/jmkim990226/ai"
            RELEASE_DIR="$AI_DIR/release"
            NEW_RELEASE="$RELEASE_DIR/ai-${{ env.DEPLOY_TIMESTAMP }}"
            CURRENT_LINK="$AI_DIR/current"
            
            echo "1. 서비스 중지"
            sudo systemctl stop ai-server || true
            
            echo "2. 의존성 설치 (venv 용)"
            cd $NEW_RELEASE
            python3 -m venv venv
            source venv/bin/activate
            pip install --upgrade pip
            pip install -r requirements.txt
            deactivate
            
            echo "3. 새 릴리즈로 심볼릭 링크 생성"
            ln -sf $NEW_RELEASE $CURRENT_LINK
            ls -lh $CURRENT_LINK
            
            echo "4. 서비스 시작"
            sudo systemctl start ai-server
            
            echo "5. 서비스 상태 확인"
            sudo systemctl status ai-server --no-pager
            
            echo "6. 프로세스 시작 대기"
            sleep 10
      
      # 6. Health Check
      - name: Health Check
        id: healthcheck
        uses: appleboy/ssh-action@v1.0.0
        continue-on-error: true
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            echo "Health Check"
            MAX_RETRY=10
            RETRY_COUNT=0
            
            while [ $RETRY_COUNT -lt $MAX_RETRY ]; do
              if curl -f -s http://localhost:8000/health > /dev/null; then
                echo "Health check passed!"
                exit 0
              fi
              
              RETRY_COUNT=$((RETRY_COUNT+1))
              echo "Retry $RETRY_COUNT/$MAX_RETRY..."
              sleep 5
            done

            # fail 시 롤백 + 디스코드 알림 추가 예정
            
            echo "Health check failed!"
            tail -30 /home/jmkim990226/ai/ai.log
            exit 1

      # 7. 시맨틱 버전 태그 생성
      - name: Create Semantic Version Tag
        if: steps.healthcheck.outcome == 'success'
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # 최신 태그 가져오기 (없으면 v0.0.0)
          # git describe --tags: 가장 가까운 태그 찾기
          # --abbrev=0: 커밋 해시 표시 안 함 (태그만)
          LATEST_TAG=$(git describe --tags --abbrev=0 --match "v*.*.*" 2>/dev/null || echo "v0.0.0")
          echo "Latest tag: $LATEST_TAG"
          
          # 버전 파싱
          VERSION=${LATEST_TAG#v}
          MAJOR=$(echo $VERSION | cut -d. -f1)
          MINOR=$(echo $VERSION | cut -d. -f2)
          PATCH=$(echo $VERSION | cut -d. -f3)
          
          # Patch 버전 자동 증가 (0.0.0 → 0.0.1)
          # 단 패치버전에 대해서만 가능, 메이저의 경우 수동으로 업데이트가 필요
          PATCH=$((PATCH + 1))
          NEW_VERSION="v${MAJOR}.${MINOR}.${PATCH}"
          
          echo "New version: $NEW_VERSION"
          
          # Git 설정 (커밋 작성자 정보)
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          
          # 태그 생성 및 푸시
          git tag -a $NEW_VERSION -m "Release $NEW_VERSION
          
          Deploy Timestamp: ${{ env.DEPLOY_TIMESTAMP }}
          Commit: ${{ github.sha }}
          PR: #${{ github.event.pull_request.number }}
          Merged by: ${{ github.event.pull_request.user.login }}"
          
          git push origin $NEW_VERSION
          echo "DEPLOY_TAG=$NEW_VERSION" >> $GITHUB_ENV
          echo "Tag created: $NEW_VERSION"
    
      # 8. 오래된 release/ 정리
      - name: Cleanup Old Releases
        if: steps.healthcheck.outcome == 'success'
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: 22
          script: |
            RELEASE_DIR="/home/jmkim990226/ai/release"
            
            echo "Cleanup old releases"
            
            cd $RELEASE_DIR
            OLD_RELEASES=$(ls -t -d ai-* | tail -n +6)
            
            if [ -n "$OLD_RELEASES" ]; then
              echo "Removing old releases:"
              echo "$OLD_RELEASES" | xargs -r rm -rfv
            else
              echo "No old releases to clean up"
            fi
      
      # 9. Discord 알림 추가 예정 (성공/실패 모두 알림 + 커밋) 
      # - name: Notify Discord
      #  if: always()
      #  env:
      #    DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
      #    STATUS: ${{ steps.healthcheck.outcome }} # success | failure | cancelled | skipped
      #  run: |
      #    curl -s -X POST -H "Content-Type: application/json" \
      #      -d "{\"content\":\"Backend deploy ${STATUS} | commit: ${{ github.sha }}\"}" \
      #      "$DISCORD_WEBHOOK_URL"
```

<br/>

## 6. 롤백 및 장애 대응 전략

Docker 이미지가 없는 환경이므로, **파일 기반 백업 및 복구 전략**을 수립했습니다.

### 6.1 롤백 방법
### 방법1: GitHub Actions Re-run 
개요: 이전 버전의 Git Tag에 해당하는 워크플로우를 재실행하여 롤백합니다. <br/>
**절차**
1. GitHub → Code → Tags → 롤백할 버전 선택 (예: v1.2.4)
2. GitHub → Actions → 해당 버전의 워크플로우 선택
3. "Re-run all jobs" 클릭 → 자동 배포 진행

**장점**
- CI 검증 포함 (완전한 환경 재현)
- 이력 자동 기록
- 안전성 보장: 안정적으로 유지하던 이전 버전의 서버로 롤백
소요시간: 약 5분

### 방법2: 수동 파일 롤백 (긴급용)
개요: 서버에서 직접 이전 JAR 파일로 교체합니다.  <br/>
**적용 조건**:
- 완전한 실행 파일(JAR)이 서버에 보관되어 있을 때
- Critical한 백엔드 서버 장애 시

**소요 시간**: 약 30초

### 6.2 백업 파일 관리
- 타임스탬프 기반 이전 버전 JAR 파일 저장 (최대 5개)
- `release/` 디렉토리에 최근 5개 버전 자동 보관
- 파일명 형식: `backend-YYYYMMDDHHmmss.jar`
- 배포 성공 시 오래된 파일 자동 정리

<br/>

## 7. 보안 고려사항

- Secrets 관리:
  - SSH Private Key, 데이터베이스 비밀번호, JWT Secret 등 민감 정보는 GitHub Repository Settings의 Secrets에 암호화하여 저장합니다.
  - Secrets는 워크플로우 실행 시점에만 복호화되며, 로그에는 ***로 마스킹되어 노출되지 않습니다.
- **접근 제어:** 배포용 SSH Key는 해당 서버의 배포 전용 계정에만 등록하며, 방화벽(Firewall)을 통해 GitHub Actions IP 대역 또는 특정 IP만 SSH(22) 접근을 허용합니다.

<br/>

## 8. 결론 및 기대 효과

- **배포 속도 혁신:** 기존 20분 이상 소요되던 수동 배포 과정을 **5분 이내**의 완전 자동화된 프로세스로 단축했습니다.
- **안정성 확보:** `e2-medium` 단일 인스턴스의 메모리 한계를 고려한 **In-place 배포 및 파일 기반 백업 전략**으로 OOM 리스크를 차단하고 안정적인 롤백 체계를 구축했습니다.
- **개발 집중도 향상:** 반복적인 배포 작업 제거로 개발팀이 핵심 비즈니스 로직 구현에 온전히 집중할 수 있는 환경을 조성했습니다.

<br/>

## 9. 향후 확장 계획

- **Phase 1 (현재):** GitHub Artifacts + SCP 전송 + In-place 배포 (파일 기반)
- **Phase 2 (중기):** Docker 컨테이너 도입
    - GitHub Container Registry(GHCR) 또는 Google Artifact Registry(GAR) 활용
    - Docker Compose 기반 배포로 환경 일관성 강화
- **Phase 3 (장기):** 무중단 배포 및 오토스케일링
    - 트래픽 증가 시 인스턴스 증설 및 Load Balancer 도입
    - Blue-Green 또는 Rolling Update 전략 적용 가능