# 📄 수동 롤백 & 장애 대응 통합 가이드
## 목차
### Part 1: 긴급 대응 (Quick Reference)
- [1.1 긴급 연락 체계](#11-긴급-연락-체계)
- [1.2 빠른 롤백 명령어 시트](#12-빠른-롤백-명령어-시트)
  - [1.2.1 Backend 롤백](#121-backend-롤백)
  - [1.2.2 Frontend 롤백](#122-frontend-롤백)
  - [1.2.3 AI 롤백](#123-ai-롤백)
- [1.3 장애 대응 플로우차트](#13-장애-대응-플로우차트)

### Part 2: 상세 롤백 가이드
- [2.1 Backend 롤백](#21-backend-롤백)
- [2.2 Frontend 롤백](#22-frontend-롤백)
- [2.3 AI 롤백](#23-ai-롤백)
- [2.4 GitHub Actions 재실행 롤백](#24-github-actions-재실행-롤백)

### Part 3: 장애 알림 시스템
- [3.1 장애 분류 체계](#31-장애-분류-체계)
  - [3.1.1 장애 정의](#311-장애-정의)
  - [3.1.2 장애 심각도 분류](#312-장애-심각도-분류)
  - [3.1.3 서비스별 장애 정의](#313-서비스별-장애-정의)
  - [3.1.4 장애/비장애 판단 기준](#314-장애비장애-판단-기준)
- [3.2 감지 시스템 구축](#32-감지-시스템-구축)
  - [3.2.1 현재 구축된 시스템](#321-현재-구축된-시스템)
  - [3.2.2 Alert Rules 추가 작성](#322-alert-rules-추가-작성)
  - [3.2.3 모니터링 서버 장애 시 대응](#323-모니터링-서버-장애-시-대응)
- [3.3 심각도별 대응 절차](#33-심각도별-대응-절차)
  - [3.3.1 전체 프로세스 플로우](#331-전체-프로세스-플로우)
  - [3.3.2 Critical 장애 대응](#332-critical-장애-대응)
  - [3.3.3 High 장애 대응](#333-high-장애-대응)
  - [3.3.4 Medium/Low 장애 대응](#334-mediumlow-장애-대응)

### Part 4: 사후 조치
- [4.1 롤백 후 조치사항](#41-롤백-후-조치사항)
  - [4.1.1 즉시 조치](#411-즉시-조치)
  - [4.1.2 근본 원인 분석](#412-근본-원인-분석-복구-후-1시간-이내)
  - [4.1.3 Incident Report](#413-incident-report-복구-후-24시간-이내)
  - [4.1.4 버전 정리](#414-버전-정리)

---

# Part 1: 긴급 대응 (Quick Reference)
| ⏱️ 예상 소요: 5분 이내 | 긴급 상황 시 이 섹션만 참조

## 1.1 긴급 연락 체계
### 권한 체계
**Primary** (24시간 대응)
- DevOps/인프라 담당자 (Mika)
- DevOps/인프라 담당자 (James)

**Secondary** (근무 시간 09:00~18:00)
> ⚠️ 파트 대표자만 해당 파트에 대해 판단 및 롤백 실행
- Backend 파트 대표자 (Brian)
- Frontend 파트 대표자 (Jojo)
- AI 파트 대표자 (Yanni)

   
### 대응 원칙

장애 등급 | 대응 담당 | 대응 방식
-- | -- | --
Critical | Primary 담당자 | 즉시 대응 (근무 시간 외 포함)<br/>연락 불가 시: 다른 Primary 담당자 대응
High | Primary 담당자 | 우선 대응, Secondary 협업 가능
Medium 이하 | 해당 파트 Secondary | 파트 담당자 주도, 필요 시 Primary 협업 요청

### 긴급 연락망
1순위: Discord @담당자 역할 멘션, DM (Primary 담당자)   
2순위: 팀 비상 연락망 (전화)

### 권한 관리
- SSH 키 보유자: Primary 담당자 (필수), Secondary 담당자 (권장)
- 서버 접속 권한: Ubuntu sudo 권한
- 롤백 스크립트 실행 권한: 모든 권한 보유자

<br/>

## 1.2 빠른 롤백 명령어 시트
### 1.2.1 Backend 롤백
**1. 현재 버전 확인**
```bash
ls -lh ~/backend/backend.jar
```

**2. 사용 가능한 이전 버전 확인**
```bash
ls -lht ~/backend/release/
```

**3. 롤백 실행**
```bash
# 서비스 중지
sudo systemctl stop backend

# 심볼릭 링크를 이전 버전으로 변경 (타임스탬프 수정 필요)
ln -sf ~/backend/release/backend-YYYYMMDDHHMMSS.jar ~/backend/backend.jar

# 서비스 시작
sudo systemctl start backend
```

**4. Health Check**
```bash
sleep 10
curl -f http://localhost:8080/api/actuator/health
# (권장) 외부 접근 경로 Health Check (Nginx/도메인)
curl -f https://raisedeveloper.com/api/actuator/health
```

<br/>

### 1.2.2 Frontend 롤백
> 🚨 **긴급 상황**: 방법 A 사용 (빠름)  
> **일반 상황**: 방법 B 사용 (안전)    

#### 방법 A: 백업 디렉토리 복원 (빠름)
**1. 사용 가능한 백업 확인**
```bash
ls -lht ~/frontend/ | grep app_backup
```

**2. 롤백 실행**
```bash
# NVM 환경 로드
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# PM2 중지
pm2 stop frontend

# 현재 앱 격리
mv ~/frontend/app ~/frontend/app_failed_$(date +%Y%m%d%H%M%S)

# 백업 복원 (타임스탬프 수정 필요)
cp -r ~/frontend/app_backup_YYYYMMDDHHMMSS ~/frontend/app

# PM2 재시작
pm2 restart frontend
```

**3. Health Check**
```bash
sleep 10
curl -f http://localhost:3000
```

#### 방법 B: tar.gz 재압축 해제 (권장)

**1. 사용 가능한 버전 확인**
```bash
ls -lht ~/frontend/release/
```

**2. 롤백 실행**
```bash
# NVM 환경 로드
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# PM2 중지
pm2 stop frontend

# 현재 앱 격리
mv ~/frontend/app ~/frontend/app_failed_$(date +%Y%m%d%H%M%S)

# 새 디렉토리 생성
mkdir -p ~/frontend/app

# 압축 해제 (타임스탬프 수정 필요)
tar -xzf ~/frontend/release/frontend-YYYYMMDDHHMMSS.tar.gz -C ~/frontend/app

# 애플리케이션 경로 찾기 및 PM2 재시작
cd ~/frontend/app
ACTUAL_APP_DIR=$(find . -name "server.js" -type f | head -n 1 | xargs dirname)
cd $ACTUAL_APP_DIR
pm2 restart frontend
```

**3. Health Check**
```bash
sleep 10
curl -f http://localhost:3000
```

<br/>

### 1.2.3 AI 롤백
> ⚠️ **중요**: AI 서비스는 가상환경(venv)을 공유하므로 **의존성 동기화 필수**   

#### 방법 A: 백업 디렉토리 복원 (빠름)

**1. 사용 가능한 버전 확인**
```bash
ls -lht ~/ai/release/ | grep ^d
```

**2. 롤백 실행**
```bash
# 서비스 중지
sudo systemctl stop ai-service

# 심볼릭 링크 변경 (타임스탬프 수정 필요)
ln -sfn /home/ubuntu/ai/release/YYYYMMDDHHMMSS /home/ubuntu/ai/current

# 의존성 동기화 (필수!)
source ~/ai/venv/bin/activate
uv pip install -r ~/ai/current/requirements.txt

# 서비스 시작
sudo systemctl start ai-service
```

**3. Health Check**
```bash
sleep 10
curl -f http://localhost:8000/api/v1/health
```

#### 방법 B: zip 아티팩트 기반 복구 (안전)

**1. 사용 가능한 zip 확인**
```bash
ls -lht ~/ai/release/*.zip
```

**2. 롤백 실행**
```bash
# 변수 설정 (타임스탬프 수정 필요)
TARGET_TIMESTAMP="YYYYMMDDHHMMSS"
TARGET_DIR="/home/ubuntu/ai/release/$TARGET_TIMESTAMP"
ZIP_FILE="/home/ubuntu/ai/release/ai-app-$TARGET_TIMESTAMP.zip"

# 서비스 중지
sudo systemctl stop ai-service

# 기존 폴더 백업 (존재 시)
if [ -d "$TARGET_DIR" ]; then
    mv "$TARGET_DIR" "${TARGET_DIR}_corrupted"
fi

# 압축 해제
mkdir -p "$TARGET_DIR"
unzip -q "$ZIP_FILE" -d "$TARGET_DIR"

# 심볼릭 링크 변경
ln -sfn "$TARGET_DIR" /home/ubuntu/ai/current

# 의존성 동기화
source ~/ai/venv/bin/activate
uv pip install -r ~/ai/current/requirements.txt

# 서비스 시작
sudo systemctl start ai-service
```

**3. Health Check**
```bash
sleep 10
curl -f http://localhost:8000/api/v1/health
```

> **상세 절차는 Part 2 참조**: 각 단계별 설명과 예시 출력 확인

<br/>

## 1.3 장애 대응 플로우차트
**Step 1: 심각도 확인**
- **Critical**: 5분 이내 대응
- **High**: 15분 이내 대응
- **Medium**: 1시간 이내 대응

**Step 2: 배포 이력 확인**
```bash
# 최근 배포 시간 확인
ls -lht ~/backend/release/ | head -5    # Backend
ls -lht ~/frontend/release/ | head -5   # Frontend
ls -lht ~/ai/release/ | head -5         # AI
```

**배포 후 1시간 이내인가?**
- **YES** → 🔴 **즉시 롤백** (Part 1.2로 이동)
- **NO** → Step 3으로

**Step 3: 에러율 확인**

**5xx 에러율이 30% 이상인가?**
- **YES** → 🔴 **즉시 롤백** (Part 1.2로 이동)
- **NO** → Step 4로

**Step 4: 서비스 상태 확인**

**서비스가 완전히 다운되었는가?**
```bash
# Backend
sudo systemctl status backend

# Frontend
pm2 status frontend

# AI
sudo systemctl status ai-service
```

- **YES + 원인 불명** → 🔴 **즉시 롤백** (Part 1.2로 이동)
- **YES + 배포 이력 없음** → 🟡 **재시작 시도** (Step 5로)
- **NO** → Step 6으로

**Step 5: 재시작 시도 (10분 이내)**
```bash
# Backend
sudo systemctl restart backend

# Frontend
pm2 restart frontend

# AI
sudo systemctl restart ai-service
```

**재시작 후 5분 관찰**
- 정상 복구 → 로그 분석 (Part 4.1)
- 재발 → 🔴 **즉시 롤백** (Part 1.2로 이동)

**Step 6: 리소스 확인**

**메모리/CPU가 90% 이상인가?**
```bash
# 리소스 확인
top -bn1 | head -20
free -h
df -h
```

- **YES** → 🟡 **재시작 시도** (Step 5로)
- **NO** → Step 7로

**Step 7: 상황 파악 및 판단 (15분 이내)**

1. **Grafana 메트릭 추이 확인** (최근 10분)
2. **서버 로그 확인**
```bash
   # Backend
   sudo journalctl -u backend.service --since "10 minutes ago" -p err -n 50
   
   # Frontend
   pm2 logs frontend --lines 50 --err
   
   # AI
   sudo journalctl -u ai-service.service --since "10 minutes ago" -p err -n 50
```
3. **외부 서비스 상태 확인** (DB, Redis 등)
4. **일시적 spike vs 지속적 문제 판단**
   - 일시적 → 🟢 **모니터링 계속** (10분 관찰)
   - 지속적 → 🟡 **롤백 또는 재시작**

> 📝 **상세 대응 절차**: Part 3.3에서 심각도별 상세 대응 방법 확인

---
<br/>

# Part 2: 상세 롤백 가이드

## 2.1 Backend 롤백
### 전제 조건 (시스템 구조 이해)

**배포 구조**
- **실행 파일**: `/home/ubuntu/backend/backend.jar` (심볼릭 링크)
- **실제 배포 파일**: `/home/ubuntu/backend/release/backend-YYYYMMDDHHMMSS.jar`
- **버전 관리**: 최근 최대 5개 버전 유지
- **서비스 관리**: `systemd (backend.service)`

**동작 원리**
1. GitHub Actions가 새 JAR 파일을 `release/` 디렉토리에 배포
2. 배포 스크립트가 `backend.jar` 심볼릭 링크를 새 파일로 변경
3. systemd가 심볼릭 링크를 통해 애플리케이션 실행
4. 롤백 시 심볼릭 링크만 이전 버전으로 변경하면 됨

---

### Step 1: 서버 접속 및 상황 파악
```bash
# 현재 실행 중인 .jar 파일 버전 확인 (심볼릭 링크 연결)
ls -lh ~/backend/backend.jar
```

**예시 출력:**
```bash
lrwxrwxrwx 1 ubuntu ubuntu 55 Jan 27 15:17 /home/ubuntu/backend/backend.jar 
-> /home/ubuntu/backend/release/backend-20260127151719.jar
```

---

### Step 2: 사용 가능한 이전 버전 확인
```bash
# release 디렉토리의 JAR 파일 목록 (시간 역순 정렬)
ls -lht ~/backend/release/
```

**예시 출력:**
```bash
-rw-rw-r-- 1 ubuntu ubuntu 116M Jan 27 15:17 backend-20260127151719.jar  ← 현재 실행 중
-rw-rw-r-- 1 ubuntu ubuntu 116M Jan 27 15:10 backend-20260127151031.jar  ← 이전 버전
-rw-rw-r-- 1 ubuntu ubuntu 116M Jan 27 14:56 backend-20260127145650.jar
-rw-rw-r-- 1 ubuntu ubuntu 116M Jan 27 14:29 backend-20260127142925.jar
-rw-rw-r-- 1 ubuntu ubuntu 116M Jan 27 07:44 backend-20260127074500.jar
```

**안정 버전 선택 기준:**
1. **배포 직후 장애**: 바로 이전 버전 선택 (`backend-20260127151031.jar`)
2. **최근 여러 배포 문제**: 2~3개 이전 버전 선택
3. **확실한 안정 버전**: Git 태그와 비교하여 검증된 버전 선택

---

### Step 3: 안정 버전 선택 및 롤백 실행
```bash
# 1. 현재 서비스 실행 중지
sudo systemctl stop backend

# 2. 심볼릭 링크를 이전 안정 버전으로 변경
ln -sf ~/backend/release/backend-20260127151031.jar ~/backend/backend.jar

# 3. 변경 확인
ls -lh ~/backend/backend.jar

# 4. 서비스 재시작
sudo systemctl start backend
```

**⚠️ 주의사항:**
- 서비스를 먼저 중지한 후 심볼릭 링크 변경
- `ln -sf`에서 절대 경로 사용 권장
- 타임스탬프를 정확히 입력 (복사-붙여넣기 권장)

---

### Step 4: 서비스 상태 및 Health Check 수행
```bash
# 1. 서비스 상태 확인
sudo systemctl status backend

# 2. Health Check (10초 대기 후)
sleep 10
curl -f http://localhost:8080/api/actuator/health
```

**Health Check 실패 시:**
```bash
# 로그 확인
sudo journalctl -u backend.service --since "1 minute ago" -n 100

# 일반적인 원인:
# - DB 연결 실패
# - 환경 변수 누락
# - 포트 충돌 (8080 포트 사용 중)
```

---

### Step 5: 문제 버전 격리
```bash
# 사후 원인 파악을 위해 삭제하지 않고 이름 변경
cd ~/backend/release
mv backend-20260127151719.jar backend-20260127151719.jar.failed
```

**격리 이유:**
- 즉시 삭제하지 않고 `.failed` 확장자로 보관
- 사후 분석 시 문제 버전 디버깅 가능
- Part 4.1에서 아카이빙 또는 완전 삭제

---

### 롤백 검증 체크리스트

- [ ] 심볼릭 링크가 올바른 버전을 가리키는가?
- [ ] `systemctl status backend`가 `active (running)`인가?
- [ ] Health Check가 `{"status":"UP"}`를 반환하는가?
- [ ] 실제 API 엔드포인트가 정상 응답하는가? (브라우저/Postman 테스트)
- [ ] Prometheus에서 메트릭 수집이 재개되었는가?
- [ ] 문제 버전이 `.failed`로 격리되었는가?

<br/>

## 2.2 Frontend 롤백
### 전제 조건 (시스템 구조 이해)

**배포 구조**
- **실행 디렉토리**: `/home/ubuntu/frontend/app`
- **배포 파일**: `/home/ubuntu/frontend/release/frontend-YYYYMMDDHHMMSS.tar.gz`
- **백업 디렉토리**: `/home/ubuntu/frontend/app_backup_YYYYMMDDHHMMSS`
- **버전 관리**: 최근 최대 5개 버전 유지 (tar.gz + 백업)
- **서비스 관리**: `PM2 (frontend)`

**동작 원리**
1. GitHub Actions가 빌드된 Next.js를 tar.gz로 압축하여 배포
2. 배포 스크립트가 기존 `app` 디렉토리를 `app_backup_YYYYMMDDHHMMSS`로 백업
3. 새 tar.gz를 `app` 디렉토리에 압축 해제
4. PM2가 `app` 디렉토리의 애플리케이션 실행
5. 롤백 시 백업 디렉토리를 복원하거나 tar.gz를 재압축 해제

**롤백 방법 선택 가이드**
- **방법 A (백업 복원)**: 빠른 복구가 필요한 긴급 상황
- **방법 B (tar.gz 재압축)**: 백업 손상 우려 시 또는 확실한 복구가 필요한 경우

---

### Step 1: 서버 접속 및 상황 파악
```bash
# PM2 프로세스 상태 확인
pm2 status
```

**예시 출력:**
```bash
┌─────┬────────────┬─────────┬─────────┬─────────┬──────────┬────────┬──────┬───────────┬──────────┬──────────┐
│ id  │ name       │ mode    │ ↺       │ status  │ cpu      │ memory │      │           │          │          │
├─────┼────────────┼─────────┼─────────┼─────────┼──────────┼────────┼──────┼───────────┼──────────┼──────────┤
│ 0   │ frontend   │ fork    │ 3       │ online  │ 0.2%     │ 456 MB │      │           │          │          │
└─────┴────────────┴─────────┴─────────┴─────────┴──────────┴────────┴──────┴───────────┴──────────┴──────────┘
```

```bash
# 현재 실행 중인 애플리케이션 디렉토리 확인
ls -lht ~/frontend/app
```

---

### Step 2: 사용 가능한 이전 버전 확인

#### 백업 디렉토리 확인
```bash
ls -lht ~/frontend/ | grep app_backup
```

**예시 출력:**
```bash
drwxr-xr-x 5 ubuntu ubuntu 4.0K Jan 28 00:10 app_backup_20260128001033  ← 최근 백업
drwxr-xr-x 5 ubuntu ubuntu 4.0K Jan 27 15:28 app_backup_20260127153027
drwxr-xr-x 5 ubuntu ubuntu 4.0K Jan 27 13:18 app_backup_20260127131912
drwxr-xr-x 5 ubuntu ubuntu 4.0K Jan 27 11:13 app_backup_20260127111440
drwxr-xr-x 5 ubuntu ubuntu 4.0K Jan 27 06:34 app_backup_20260127063513
```

#### tar.gz 파일 확인
```bash
ls -lht ~/frontend/release/
```

**예시 출력:**
```bash
-rw-rw-r-- 1 ubuntu ubuntu 33M Jan 28 00:09 frontend-20260128001026.tar.gz  ← 현재 배포
-rw-rw-r-- 1 ubuntu ubuntu 33M Jan 27 15:28 frontend-20260127153018.tar.gz  ← 이전 버전
-rw-rw-r-- 1 ubuntu ubuntu 33M Jan 27 13:18 frontend-20260127131901.tar.gz
-rw-rw-r-- 1 ubuntu ubuntu 33M Jan 27 11:13 frontend-20260127111429.tar.gz
-rw-rw-r-- 1 ubuntu ubuntu 33M Jan 27 06:34 frontend-20260127063504.tar.gz
```

**안정 버전 선택 기준:**
1. **배포 직후 장애**: 바로 이전 백업 또는 tar.gz 선택
2. **백업 손상 우려**: tar.gz 사용 (GitHub Actions 검증 완료)
3. **확실한 안정 버전**: PM2 재시작 이력과 비교하여 안정 시점 확인

---

### Step 3: 롤백 방법 선택

#### 방법 A: 백업 디렉토리 복원 (빠름, 1~2분)

**장점:**
- 압축 해제 시간 불필요
- 빠른 복구 (1~2분)

**단점:**
- 백업 디렉토리 손상 시 실패 가능
- 파일 권한 문제 가능성

**실행:**
```bash
# 1. NVM 환경 로드
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# 2. PM2 프로세스 중지
pm2 stop frontend

# 3. 현재 앱 격리
mv ~/frontend/app ~/frontend/app_failed_$(date +%Y%m%d%H%M%S)

# 4. 안정 버전 백업을 현재 앱으로 복원 (타임스탬프 수정 필요)
cp -r ~/frontend/app_backup_20260127153027 ~/frontend/app

# 5. PM2 재시작
pm2 restart frontend
```

**⚠️ 주의사항:**
- `cp -r`로 전체 디렉토리 복사
- NVM 환경 로드 필수 (Node.js 경로 설정)
- 백업 디렉토리 타임스탬프 정확히 입력

---

#### 방법 B: tar.gz 재압축 해제 (권장, 3~5분)

**장점:**
- 원본 배포 파일에서 복원 (100% 신뢰)
- GitHub Actions 검증 완료된 버전
- 백업 손상과 무관

**단점:**
- 압축 해제 시간 소요 (3~5분)
- 경로 찾기 단계 필요

**실행:**
```bash
# 1. NVM 환경 로드
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# 2. PM2 프로세스 중지
pm2 stop frontend

# 3. 현재 앱 격리
mv ~/frontend/app ~/frontend/app_failed_$(date +%Y%m%d%H%M%S)

# 4. 새 디렉토리 생성
mkdir -p ~/frontend/app

# 5. 안정 버전 tar.gz 압축 해제 (타임스탬프 수정 필요)
tar -xzf ~/frontend/release/frontend-20260127153018.tar.gz -C ~/frontend/app

# 6. 애플리케이션 경로 찾기 및 이동
cd ~/frontend/app
ACTUAL_APP_DIR=$(find . -name "server.js" -type f | head -n 1 | xargs dirname)
cd $ACTUAL_APP_DIR

# 7. PM2 재시작
pm2 restart frontend
```

---

### Step 4: 서비스 상태 및 Health Check 수행
```bash
# 1. 서비스 상태 확인
pm2 status frontend
```

```bash
# 2. PM2 로그 확인 (에러 없는지)
pm2 logs frontend --lines 20
```

```bash
# 3. Health Check (10초 대기 후)
sleep 10
curl -f http://localhost:3000
```

**Health Check 실패 시:**
```bash
# PM2 에러 로그 확인
pm2 logs frontend --err --lines 50

# 일반적인 원인:
# - Node.js 버전 불일치 (NVM 환경 미로드)
# - 포트 충돌 (3000 포트 사용 중)
# - 환경 변수 누락 (.env 파일)
# - 잘못된 경로에서 PM2 실행
```

---

### Step 5: 문제 버전 격리
```bash
# tar.gz 파일 격리
cd ~/frontend/release
mv frontend-20260128001026.tar.gz frontend-20260128001026.tar.gz.failed

# 실패한 앱 디렉토리는 Step 3에서 이미 app_failed_*로 이동됨
# 필요 시 추가 격리
cd ~/frontend
ls -lht | grep app_failed  # 실패 디렉토리 확인
```

**격리 이유:**
- tar.gz와 디렉토리 모두 보관하여 사후 분석
- Part 4.1에서 아카이빙 또는 완전 삭제

---

### 롤백 검증 체크리스트

- [ ] `pm2 status frontend`가 `online`인가?
- [ ] PM2 로그에 에러가 없는가?
- [ ] `curl http://localhost:3000`이 200 응답하는가?
- [ ] 브라우저에서 실제 페이지가 정상 로딩되는가?
- [ ] Nginx를 통한 외부 접속이 정상인가? (있는 경우)
- [ ] PM2 `restarts` 횟수가 증가하지 않는가? (5분 관찰)
- [ ] 문제 버전이 `.failed`로 격리되었는가?

<br/>

## 2.3 AI 롤백
### 전제 조건 (시스템 구조 이해)

**배포 구조**
- **실행 파일**: `/home/ubuntu/ai/current` (심볼릭 링크)
- **실제 배포 디렉토리**: `/home/ubuntu/ai/release/YYYYMMDDHHMMSS`
- **압축 파일**: `/home/ubuntu/ai/release/ai-app-YYYYMMDDHHMMSS.zip`
- **가상 환경**: `/home/ubuntu/ai/venv` (모든 배포 버전이 공유)
- **서비스 관리**: `systemd (ai-service.service)`

**동작 원리**
1. GitHub Actions가 FastAPI 애플리케이션을 zip으로 압축하여 배포
2. 배포 스크립트가 zip을 `/home/ubuntu/ai/release/YYYYMMDDHHMMSS` 디렉토리에 압축 해제
3. `current` 심볼릭 링크를 새 디렉토리로 변경
4. 공유 가상환경(`venv`)에서 `requirements.txt` 의존성 설치
5. systemd가 심볼릭 링크를 통해 애플리케이션 실행
6. 롤백 시 심볼릭 링크를 이전 버전으로 변경하고 **의존성 동기화 필수**

**⚠️ 중요: 가상환경 공유 구조**
- 모든 배포 버전이 하나의 `venv`를 공유
- 롤백 시 코드만 변경하면 의존성 버전 불일치 발생 가능
- **반드시 `requirements.txt` 재설치 필요**

**롤백 방법 선택 가이드**
- **방법 A (백업 디렉토리)**: 빠른 복구가 필요한 긴급 상황
- **방법 B (zip 재압축)**: 배포 디렉토리 손상 시 또는 확실한 복구가 필요한 경우

---

### Step 1: 서버 접속 및 상황 파악
```bash
# 현재 실행 중인 버전(심볼릭 링크) 확인
ls -lh ~/ai/current
```

**예시 출력:**
```bash
lrwxrwxrwx 1 ubuntu ubuntu 38 Jan 28 03:21 /home/ubuntu/ai/current
-> /home/ubuntu/ai/release/20260128032137
```

```bash
# 서비스 상태 확인
sudo systemctl status ai-service
```

---

### Step 2: 사용 가능한 이전 버전 확인

#### 배포 디렉토리 확인
```bash
# release 디렉토리의 배포 파일 목록 (시간 역순 정렬)
ls -lht ~/ai/release/ | grep ^d
```

**예시 출력:**
```bash
drwxrwxr-x 5 ubuntu ubuntu 4.0K Jan 28 03:21 20260128032137  ← 현재 실행 중
drwxrwxr-x 5 ubuntu ubuntu 4.0K Jan 27 07:48 20260127074756  ← 이전 버전
drwxrwxr-x 5 ubuntu ubuntu 4.0K Jan 27 07:23 20260127072141
drwxrwxr-x 7 ubuntu ubuntu 4.0K Jan 26 15:10 20260126151006
drwxrwxr-x 7 ubuntu ubuntu 4.0K Jan 26 13:37 20260126133701
```

#### zip 파일 확인
```bash
# release 디렉토리의 압축 파일 목록 (시간 역순 정렬)
ls -lht ~/ai/release/*.zip
```

**예시 출력:**
```bash
-rw-rw-r-- 1 ubuntu ubuntu 157K Jan 28 03:21 ai-app-20260128032137.zip  ← 현재 배포
-rw-rw-r-- 1 ubuntu ubuntu 157K Jan 27 07:47 ai-app-20260127074756.zip  ← 이전 버전
-rw-rw-r-- 1 ubuntu ubuntu 157K Jan 27 07:20 ai-app-20260127072141.zip
-rw-rw-r-- 1 ubuntu ubuntu 221K Jan 26 15:00 ai-app-20260126151006.zip
-rw-rw-r-- 1 ubuntu ubuntu 221K Jan 26 13:35 ai-app-20260126133701.zip
```

**안정 버전 선택 기준:**
1. **배포 직후 장애**: 바로 이전 버전 선택 (`20260127074756`)
2. **의존성 문제 의심**: 크게 달라지기 전 버전 선택
3. **확실한 안정 버전**: Git 태그와 비교하여 검증된 버전 선택

---

### Step 3: 롤백 방법 선택

#### 방법 A: 백업 디렉토리 복원 (빠름, 2~3분)

**장점:**
- 디렉토리가 이미 존재하여 빠른 복구
- 압축 해제 시간 불필요

**단점:**
- 디렉토리 손상 시 실패 가능
- 파일 권한 문제 가능성

**실행:**
```bash
# 1. 서비스 중지
sudo systemctl stop ai-service

# 2. 심볼릭 링크를 이전 안정 버전 디렉토리로 변경 (타임스탬프 수정 필요)
ln -sfn /home/ubuntu/ai/release/20260127074756 /home/ubuntu/ai/current

# 3. 변경 확인
ls -lh ~/ai/current

# 4. 의존성 패키지 롤백 (가상환경 공유 구조 대응)
# 이전 버전의 requirements.txt로 패키지를 다시 맞춤
source ~/ai/venv/bin/activate
uv pip install -r ~/ai/current/requirements.txt

# 5. 서비스 재시작
sudo systemctl start ai-service
```

**⚠️ 의존성 동기화가 중요한 이유:**
```bash
# 예시 시나리오:
# v1.0 배포 시: fastapi==0.109.0 설치 (venv에 설치됨)
# v1.1 배포 시: fastapi==0.110.0 설치 (venv 업데이트)
# v1.1 롤백 시: 코드는 v1.0이지만 venv는 fastapi==0.110.0 상태
# → 버전 불일치로 런타임 에러 발생 가능

# 따라서 롤백 시 requirements.txt 재설치 필수!
```

---

#### 방법 B: zip 아티팩트 기반 복구 (권장, 3~5분)

**장점:**
- 원본 배포 파일에서 복원 (100% 신뢰)
- GitHub Actions 검증 완료된 버전
- 디렉토리 손상과 무관

**단점:**
- 압축 해제 시간 소요 (3~5분)

**실행:**
```bash
# 1. 복구할 대상 날짜 변수 지정 (타임스탬프 수정 필요)
TARGET_TIMESTAMP="20260127074756"
TARGET_DIR="/home/ubuntu/ai/release/$TARGET_TIMESTAMP"
ZIP_FILE="/home/ubuntu/ai/release/ai-app-$TARGET_TIMESTAMP.zip"

# 2. 서비스 중지
sudo systemctl stop ai-service

# 3. 기존 폴더가 있다면 충돌 방지를 위해 백업 (선택)
if [ -d "$TARGET_DIR" ]; then
    mv "$TARGET_DIR" "${TARGET_DIR}_corrupted"
fi

# 4. 디렉토리 생성 및 압축 해제
mkdir -p "$TARGET_DIR"
unzip -q "$ZIP_FILE" -d "$TARGET_DIR"

# 5. 심볼릭 링크 교체
ln -sfn "$TARGET_DIR" /home/ubuntu/ai/current

# 6. 의존성 패키지 동기화
# 가상환경은 공유되므로, 복구된 버전의 requirements.txt로 다시 설치해야 함
source ~/ai/venv/bin/activate
uv pip install -r ~/ai/current/requirements.txt

# 7. 서비스 재시작
sudo systemctl start ai-service
```

**스크립트 활용 권장:**
```bash
# ~/rollback-ai.sh로 저장하여 재사용
chmod +x ~/rollback-ai.sh
./rollback-ai.sh 20260127074756  # 타임스탬프를 인자로 전달
```

---

### Step 4: 서비스 상태 및 Health Check 수행
```bash
# 1. 서비스 상태 확인
sudo systemctl status ai-service --no-pager
```

```bash
# 2. Health Check (10초 대기 후)
sleep 10
curl -f http://localhost:8000/api/v1/health
```

**Health Check 실패 시:**
```bash
# 로그 확인
sudo journalctl -u ai-service.service --since "2 minutes ago" -n 100

# 일반적인 원인:
# - Vector DB 연결 실패
# - RunPod API Key 문제
# - 의존성 버전 충돌 (requirements.txt 미설치)
# - 포트 충돌 (8000 포트 사용 중)
# - 환경 변수 누락 (.env 파일)
```

---

### Step 5: 문제 버전 격리
```bash
# 디렉토리 격리
cd ~/ai/release
mv 20260128032137 20260128032137.failed

# zip 파일 격리
mv ai-app-20260128032137.zip ai-app-20260128032137.zip.failed
```

**격리 이유:**
- 디렉토리와 zip 모두 보관하여 사후 분석
- 특히 의존성 문제 디버깅 시 `requirements.txt` 비교 필요
- Part 4.1에서 아카이빙 또는 완전 삭제

---

### 롤백 검증 체크리스트

- [ ] 심볼릭 링크가 올바른 버전을 가리키는가?
- [ ] `systemctl status ai-service`가 `active (running)`인가?
- [ ] Health Check가 정상 응답하는가?
- [ ] 실제 AI API 엔드포인트가 정상 응답하는가? (추천/검색 등)
- [ ] Vector DB 연결이 정상인가?
- [ ] RunPod API 호출이 정상인가?
- [ ] Prometheus에서 메트릭 수집이 재개되었는가?
- [ ] 의존성이 올바르게 설치되었는가? (`pip list` 확인)
- [ ] 문제 버전이 `.failed`로 격리되었는가?


<br/>

## 2.4 GitHub Actions 재실행 롤백
> **사용 시기**: 특정 Git 태그 버전으로 정확하게 복구해야 하는 경우

### ⚠️ 중요 제약사항

**Artifact 보관 기간: 14일**
- 14일이 지난 태그는 Artifact가 만료되어 이 방법 사용 불가
- Artifact 만료 시 **Part 2.1~2.3 서버 직접 롤백** 사용 필수

---

### 2.4.1 태그 버전 확인

**Step 1: GitHub에서 안정 버전 태그 식별**
```bash
# 로컬에서 태그 목록 확인
git fetch --tags
git tag -l --sort=-version:refname
```

**예시 출력:**
```bash
v0.0.3  ← 현재 배포 (실패)
v0.0.2  ← 안정 버전 (롤백 대상)
v0.0.1
```

**Step 2: GitHub UI에서 해당 태그의 Actions 찾기**

1. GitHub 저장소 → `Actions` 탭 클릭
2. 워크플로우 선택 (예: Backend CD, Frontend CD, AI CD)
3. 해당 태그의 성공한 워크플로우 실행 찾기
4. Artifact 유효성 확인 (14일 이내)

---

### 2.4.2 Deploy Job 재실행

**Step 1: 워크플로우 실행 상세 페이지 진입**
- 안정 버전(v0.0.2)의 성공한 워크플로우 실행 클릭
- 상태가 ✅ Success인지 확인

**Step 2: Deploy Job 재실행**
1. 우측 상단 `Re-run jobs` 드롭다운 클릭
2. `Re-run all jobs` 실행

**Step 3: 배포 진행 모니터링**
- GitHub Actions 로그 실시간 모니터링
- Discord 알림 확인

**Step 4: 배포 완료 후 서버 검증**
```bash
# Backend: 심볼릭 링크 확인
ls -lh ~/backend/backend.jar

# Frontend: PM2 상태 확인
pm2 status frontend

# AI: 심볼릭 링크 확인
ls -lh ~/ai/current

# Health Check
curl -f http://localhost:8080/api/actuator/health  # Backend
curl -f http://localhost:3000                      # Frontend
curl -f http://localhost:8000/api/v1/health        # AI
```

---
<br/>

# Part 3: 장애 알림 시스템

## 3.1 장애 분류 체계
### 3.1.1 장애 정의

**장애(Incident)란?**    
서비스 품질에 부정적인 영향을 미치는 비정상적인 상태를 의미하며, 사용자 경험 저하, 기능 불가, 또는 시스템 불안정을 초래하는 상황

**비장애(Non-Incident)**
- 의도된 4xx 에러 (인증 실패, 잘못된 요청 등)
- 정상적인 비즈니스 로직 처리 결과
- 계획된 유지보수 (사전 공지된 downtime)

---

### 3.1.2 장애 심각도 분류

| 등급 | 정의 | 영향 범위 | 대응 시간 | 알림 채널 |
|---|---|---|---|---|
| **Critical** | 서비스 전체 중단 또는 핵심 기능 완전 불가 | 전체 사용자 | **즉시 (5분 이내)** | Discord (긴급) + 담당자 호출 |
| **High** | 주요 기능 장애 또는 성능 심각 저하 | 다수 사용자 | **15분 이내** | Discord (긴급) |
| **Medium** | 일부 기능 저하 또는 리소스 경고 | 일부 사용자 | **1시간 이내** | Discord (일반) |
| **Low** | 모니터링 경고, 잠재적 문제 | 영향 미미 | **24시간 이내** | Discord (일반) |

**대응 원칙:**
- **Critical**: 즉시 롤백/우회가 가능하면 조치 먼저, 분류는 사후
- **High 이하**: 관측/확인 후 조치

---

### 3.1.3 서비스별 장애 정의

#### Backend (Spring Boot) 장애

**Critical 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| 서비스 완전 다운 | `up{job="spring-boot-backend"} == 0` (1분간) | Prometheus가 메트릭 수집 실패 | 전체 API 불가 |
| Health Check 실패 | `{"status":"DOWN"}` 또는 컴포넌트 DOWN | DB, DiskSpace 등 핵심 컴포넌트 실패 | 일부 또는 전체 기능 불가 |
| 5xx 에러 폭발 | 1분간 5xx 에러율 30% 초과 ⚠️ | 대부분의 요청 실패 | 사용자 대부분 서비스 이용 불가 |

> ⚠️ **에러율 계산 시 주의**: 트래픽이 매우 적을 때(예: 초당 1~2 요청) 오탐 가능성 있음. 최소 요청 수 조건 추가 예정

**High 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| 5xx 에러율 높음 | 5분간 5xx 에러율 10% 초과 | 10번 중 1번 이상 서버 에러 | 다수 사용자 간헐적 오류 |
| 응답 시간 심각 지연 | P95 응답 시간 5초 이상 (5분간) | 상위 5% 요청 5초 이상 소요 | 사용자 체감 성능 심각 저하 |
| JVM Heap 메모리 위험 | Heap 사용률 80% 이상 (5분간) | OutOfMemoryError 발생 임박 | 애플리케이션 크래시 가능성 |
| DB Connection Pool 고갈 | Active connections 80% 이상 | DB 연결 대기 또는 타임아웃 | DB 관련 작업 지연/실패 |

**Medium 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| 5xx 에러 발생 | 5분간 5xx 에러율 5% 초과 | 20번 중 1번 이상 서버 에러 | 일부 사용자 오류 경험 |
| 응답 시간 지연 | P95 응답 시간 3초 이상 (3분간) | 상위 5% 요청 3초 이상 소요 | 일부 사용자 체감 성능 저하 |
| JVM Heap 메모리 경고 | Heap 사용률 60% 이상 (5분간) | 메모리 부족 가능성 | 잠재적 성능 저하 |

---

#### Frontend (Next.js / PM2) 장애

**Critical 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| 프로세스 완전 중단 | `pm2 status` 결과 'stopped' 또는 'errored' | Node.js 프로세스 미실행 | 전체 웹 서비스 불가 |
| 프로세스 반복 재시작 | 5분간 restarts 3회 이상 증가 | 프로세스 지속 크래시 | 간헐적 서비스 불가 |
| 연속 Health Check 실패 | `curl http://localhost:3000` 연속 3회 실패 | 프로세스 살아있지만 응답 불가 | 사용자 접속 불가 |

**High 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| 5xx 응답 반환 | HTTP 500/502/503 응답 발생 | 서버 내부 오류 또는 Upstream 연결 실패 | 특정 페이지/기능 불가 |
| 프로세스 메모리 과다 사용 | 프로세스 메모리가 서버 총 메모리의 50% 이상 | 메모리 누수 가능성 | 프로세스 크래시 위험 |

**Medium 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| 프로세스 메모리 경고 | 프로세스 메모리가 서버 총 메모리의 30% 이상 | 메모리 사용량 증가 추세 | 잠재적 성능 저하 |
| 응답 시간 지연 | 평균 응답 시간 3초 이상 | SSR/API 처리 지연 | 사용자 체감 성능 저하 |

> 💡 **참고**: 4GB 서버 기준 50% = 2GB, 30% = 1.2GB

---

#### AI (FastAPI / RAG) 장애

**Critical 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| 서비스 완전 다운 | `up{job="fastapi-ai-service"} == 0` (1분간) | Prometheus가 메트릭 수집 실패 (프로세스 종료) | AI 기능 전면 불가 |
| 필수 의존성 연결 실패 | `{"status":"DOWN"}` 또는 Vector DB/RunPod 연결 실패 | 서버는 살아있지만 실제 기능 불가 | 검색/생성 기능 수행 불가 |
| 5xx 에러 폭발 | 1분간 5xx 에러율 30% 초과 | 코드 내부 오류 또는 외부 API 변경 | 사용자 요청 대부분 실패 |

**High 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| Upstream 장애 전파 | 외부 API 호출 실패율 10% 이상 (HTTP 502/504) | RunPod 서버 다운 또는 Vector DB 쿼리 실패 | 사용자는 AI 고장으로 인식 |
| RAG 응답 심각 지연 | P95 응답 시간 30초 이상 (타임아웃 임박) | Vector DB 검색 지연 또는 RunPod Cold Start | 타임아웃 발생, 사용자 이탈 |
| Connection Pool 고갈 | Open Connections 80% 이상 | 외부 응답 대기로 소켓 점유 | 신규 요청 수락 불가 |

> 💡 **참고**: AI 서비스는 RunPod Cold Start로 인해 정상적으로도 20~30초 소요 가능. 타임아웃 설정에 따라 임계치 조정 필요.

**Medium 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| RAG 응답 지연 | P95 응답 시간 15초 이상 | 처리 시간 증가 | 사용자 체감 성능 저하 |
| 외부 API 재시도 급증 | 5분간 Retry 횟수 급증 | RunPod/Vector DB 간헐적 불안정 | 응답 시간 불규칙 |
| 비정상 Payload 증가 | 400 Bad Request 비율 10% 이상 | 클라이언트 데이터 형식 문제 | 일부 요청 실패 |

---

#### 인프라 (Node Exporter) 장애

**Critical 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| 서버 완전 다운 | `up{job="node-exporter"} == 0` (1분간) | 서버 응답 없음 (하드웨어/네트워크 문제) | 모든 서비스 불가 |
| CPU 과부하 | CPU 사용률 90% 이상 (5분간) | CPU 리소스 고갈 | 전체 시스템 응답 불가 |
| 메모리 고갈 | 가용 메모리 5% 미만 | OOM Killer 동작 가능성 | 프로세스 강제 종료 위험 |
| 디스크 공간 고갈 | 디스크 사용률 90% 이상 | 디스크 공간 부족 | 로그/DB 쓰기 실패, 크래시 |

**High 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| CPU 과부하 경고 | CPU 사용률 80% 이상 (10분간) | CPU 리소스 부족 | 응답 시간 지연 |
| 메모리 부족 경고 | 가용 메모리 10% 미만 | 메모리 부족 위험 | Swap 사용 증가, 성능 저하 |
| 디스크 공간 부족 경고 | 디스크 사용률 80% 이상 | 디스크 공간 부족 위험 | 로그 누적 시 문제 발생 가능 |

---

#### 배포 (CI/CD) 장애

**Critical 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| Production Health Check 실패 | main 브랜치 병합 후 배포 완료 but Health Check 실패 | 새 버전에 문제 있어 서비스 다운 | 서비스 완전 중단 |

**High 장애**

| 장애 | 조건 | 의미 | 영향 |
|---|---|---|---|
| Production 배포 단계 실패 | main 브랜치 병합 후 배포 단계 실패 | Artifact 전송/SSH 연결 실패 | 이전 버전 실행 중 (서비스 정상) |
| Development 배포 실패 | dev 브랜치 병합 후 CD 실패 | DEV 환경 배포 실패 | 개발/테스트 지연 |

---

### 3.1.4 장애/비장애 판단 기준

**장애로 분류되는 기준**
- 5xx 에러 (서버 내부 오류)
- 배포 실패
- 외부 서비스 연결 실패 (DB, Redis 등)
- Health Check 실패
- 프로세스/서비스 다운
- 응답 시간 임계치 초과
- 리소스 고갈 (CPU, 메모리, 디스크)

**비장애로 분류되는 기준**
- **401 Unauthorized**: 의도된 인증 검증 로직 (예: `/auth/login` 실패)
- **404 Not Found**: 의도적으로 구현하지 않은 경로
- **400 Bad Request**: 클라이언트 입력 검증 실패
- **403 Forbidden**: 의도된 권한 검증 로직
- **비즈니스 로직 에러**: 정상적인 비즈니스 규칙 처리 (예: "이미 신청한 이벤트입니다")

---

### 참고: PromQL 메트릭 예시

**Backend 메트릭**
```promql
# 서비스 다운
up{job="spring-boot-backend"} == 0

# 5xx 에러율 (최소 요청 수 조건 포함)
(
  sum(rate(http_server_requests_seconds_count{status=~"5..",job="spring-boot-backend"}[1m]))
  /
  sum(rate(http_server_requests_seconds_count{job="spring-boot-backend"}[1m]))
) > 0.30
AND
sum(rate(http_server_requests_seconds_count{job="spring-boot-backend"}[1m])) > 1

# P95 응답 시간
histogram_quantile(0.95, rate(http_server_requests_seconds_bucket[5m]))

# JVM Heap 메모리 사용률
jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"}

# DB Connection Pool 사용률
hikaricp_connections_active / hikaricp_connections_max
```

**Frontend 메트릭**
```promql
# 프로세스 메모리 사용률 (서버 총 메모리 대비)
process_resident_memory_bytes{job="node-exporter",instance="frontend-server"} 
/ 
node_memory_MemTotal_bytes{job="node-exporter",instance="frontend-server"}
```

**인프라 메트릭**
```promql
# CPU 사용률
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))

# 메모리 가용률
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# 디스크 사용률
1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})
```

<br/>

## 3.2 감지 시스템 구축
### 3.2.1 현재 구축된 시스템

#### CI/CD 실패 알림 (구축 완료)

- 시스템: GitHub Actions + Discord Webhook
- 트리거: CI/CD 파이프라인 실패 (Build, Test, Deploy)
- 알림 채널: Discord
- 커버 범위: 배포 장애

**현재 동작:**
- PR 대상 CI (Build/Test) 실패 → Discord 알림
- 병합 후 CD (Deploy/Health Check) 실패 → Discord 알림

**알림 정보:**
- Repository
- Merge To (dev/main)
- Triggered By
- Commit/PR 제목
- Actions Log 링크

---

#### 메트릭 수집 시스템 (구축 완료)

**시스템**: Prometheus + Grafana + Alertmanager + Discord Webhook

**위치**: 별도 모니터링 서버 (VM: `raisedeveloper-monitoring`)

**구성:**
```
~/monitoring/
├── prometheus/
│   ├── prometheus.yml        # Prometheus 설정
│   └── alert.rules.yml       # Alert 규칙 정의
├── alertmanager/
│   └── alertmanager.yml      # Alertmanager 설정
├── grafana/
└── docker-compose.yml
```

**수집 대상:**
- **Prometheus 자체**: `localhost:9090`
- **Backend**: Spring Boot Actuator (`10.0.2.2:8080/api/actuator/prometheus`)
- **System**: Node Exporter (`10.0.2.2:9100`)
- **AI Server**: FastAPI (`10.0.2.2:8000/metrics`)
- **Nginx**: Nginx Exporter (`10.0.2.2:9113`)

**현재 상태:**
- Prometheus 메트릭 수집 중
- Alertmanager 설정 완료
- Discord Webhook 연결 완료
- ⚠️ Alert Rules 최소 구성 (백엔드 critical 구현 완료)
- 추가 Alert Rules 작성 필요

**현재 활성화된 Alert:**
```yaml
- prometheusDown (Prometheus 자체 다운)
- backendDown (Backend 서비스 다운)
- BackendCriticalErrorRate (5xx 에러율 30% 이상)
```

---

### 3.2.2 Alert Rules 추가 작성

> 현재 최소한의 Alert만 설정된 상태. Part 3.1에서 정의한 장애를 감지하기 위해 추가 Alert Rules 작성 필요

#### Alert Rules 구조

**파일**: `~/monitoring/prometheus/alert.rules.yml`
```yaml
groups:
  - name:    # 그룹명 (예: backend_alerts, system_alerts)
    interval:        # 평가 주기 (예: 30s)
    rules:
      - alert:      # Alert 이름
        expr:          # 장애 조건 (Prometheus Query Language)
        for:         # 조건 지속 시간 (예: 1m, 5m)
        labels:
          severity:     # critical, high, medium, low
          service:       # backend, frontend, ai, infrastructure
          team:          # backend, frontend, devops
        annotations:
          summary:       # 알림 제목
          description:   # 알림 본문
```

---

#### Backend Critical Alert 예시 

**현재 설정:**
```yaml
- name: backend_alerts
  interval: 30s
  rules:
    # Critical: 서비스 완전 다운
    - alert: backendDown
      expr: up{job="spring-boot-backend"} == 0
      for: 1m
      labels:
        severity: critical
        service: backend
        team: backend
      annotations:
        summary: "Backend Service Down"
        description: "Backend 서버가 1분간 응답하지 않습니다. 즉시 확인 필요."

    # Critical: 5xx 에러율 30% 이상
    - alert: BackendCriticalErrorRate
      expr: |
        (
          sum(rate(http_server_requests_seconds_count{status=~"5..",job="spring-boot-backend"}[1m]))
          /
          sum(rate(http_server_requests_seconds_count{job="spring-boot-backend"}[1m]))
        ) > 0.30
      for: 1m
      labels:
        severity: critical
        service: backend
        team: backend
      annotations:
        summary: "Backend 5xx error"
        description: "1분간 5xx 에러율이 30% 이상입니다. 대부분의 요청 실패 중."
```

---

#### Alert Rules 작성 원칙

**1. 그룹화**
- 서비스별로 그룹 분리 (`backend_alerts`, `system_alerts`, `ai_alerts`)
- 현재 `backend_alerts` 존재
- 필요 시 `system_alerts`, `ai_alerts` 등 추가

**2. 평가 주기 (`interval`)**
- 기본값: `30s` (현재 설정과 동일)
- 메트릭 수집 주기(`scrape_interval: 15s`)의 2배

**3. 지속 시간 (`for`)**
- **Critical**: 1~2분 (즉각 대응)
- **High**: 2~5분 (일시적 spike 필터링)
- **Medium**: 5~10분 (추세 확인)

**4. 에러율 계산 시 주의**
- 트래픽이 적을 때 오탐 방지:
```promql
AND
sum(rate(http_server_requests_seconds_count{job="spring-boot-backend"}[5m])) > 1
```
- 최소 1 RPS 조건 추가

---

#### ⚠️ Alert Rules 작성 시 주의사항

**1. Alert 피로도 (Alert Fatigue) 방지**
- 너무 많은 알림 → 중요한 알림 놓침
- **원칙**: Critical/High만 즉각 알림, Medium/Low는 억제적 설정

**2. `for` 지속 시간**
- `for: 0` 절대 금지 (일시적 spike 반응)
- 최소 1분 이상 권장

**3. 초기 임계치 전략**
- **초기 2주**: 임계치 높게, `for` 시간 길게 (오탐 방지)
- **안정화 후**: Grafana 데이터 분석 후 점진적 조정

---

#### Alert Rules 배포 절차

**Step 1: 설정 파일 수정**
```bash
# 모니터링 서버 접속
ssh -i <keyfile> ubuntu@<모니터링_서버_ip>

# Alert Rules 편집
cd ~/monitoring/prometheus
nano alert.rules.yml
```

**Step 2: 설정 검증**
```bash
# Prometheus 설정 검증
docker exec prometheus promtool check config /etc/prometheus/prometheus.yml

# Alert Rules 검증
docker exec prometheus promtool check rules /etc/prometheus/alert.rules.yml
```

**성공 출력:**
```
Checking /etc/prometheus/prometheus.yml
  SUCCESS: ... is valid prometheus config file syntax

Checking /etc/prometheus/alert.rules.yml
  SUCCESS: X rules found
```

**Step 3: Prometheus 재시작**
```bash
cd ~/monitoring
docker-compose restart prometheus
```

**Step 4: 동작 확인**

**Prometheus UI** (`http://<모니터링서버IP>:9090`):
1. `Status` → `Rules`: Alert 규칙 로드 확인
2. `Alerts`: Alert 상태 확인 (Inactive/Pending/Firing)

**Alertmanager UI** (`http://<모니터링서버IP>:9093`):
- Alert 그룹화 상태 확인

**Discord 알림 테스트:**
- 의도적으로 서비스 중지하여 Alert 발생 확인
- Discord 채널에 알림 도착 확인

---

### 3.2.3 모니터링 서버 장애 시 대응

> Prometheus, Grafana 등 모니터링 인프라 자체에 문제가 발생한 경우

#### 예상 증상
- Discord 알림이 예상 시간에 오지 않음
- Grafana, Prometheus UI 접속 불가

#### 원인 진단 절차

**Step 1: 모니터링 서버 네트워크 확인**
```bash
# 로컬/운영 서버에서 모니터링 서버 ping 테스트
ping -c 3 

# 각 서비스 포트 확인
nc -zv  3000  # Grafana
nc -zv  9090  # Prometheus
nc -zv  9093  # Alertmanager
```

**판단:**
- ping 실패 → 모니터링 서버 다운 또는 네트워크 문제
- ping 성공, 포트 실패 → Docker 컨테이너 문제

**Step 2: 모니터링 서버 접속 및 상태 확인**
```bash
# 1. 모니터링 서버 접속
ssh -i <keyfile> ubuntu@<모니터링_서버_ip>

# 2. 시스템 리소스 확인
top
free -h
df -h

# 3. Docker daemon 확인
sudo systemctl status docker

# 4. 컨테이너 상태 확인
docker ps -a
```

**확인 사항:**
- 디스크 공간 부족 → 로그 파일 정리 필요
- 메모리 부족 → 컨테이너 재시작 또는 서버 재부팅 필요
- 컨테이너 status: `exited`, `restarting` → 컨테이너 문제

**Step 3: 로그 확인 (선택)**
```bash
# Prometheus 로그
docker logs prometheus --tail 100

# Alertmanager 로그
docker logs alertmanager --tail 100

# Discord Webhook 로그
docker logs discord-webhook --tail 100

# Grafana 로그
docker logs grafana --tail 100
```

---

#### 복구 절차

**Case 1: 컨테이너 정지 (가장 흔한 경우)**
```bash
cd ~/monitoring
docker compose down
docker compose up -d

# 또는 개별 재시작
docker restart prometheus
docker restart alertmanager
docker restart discord-webhook
docker restart grafana
```

**Case 2: 디스크 공간 부족**
```bash
# 1. 디스크 사용량 확인
df -h

# 2. Docker 시스템 정리 (미사용 이미지, 컨테이너, 볼륨 삭제)
docker system prune -a --volumes

# 3. Prometheus 데이터 보관 기간 축소
# prometheus.yml에 추가:
# global:
#   storage.tsdb.retention.time: 7d  # 기본 15일 → 7일

# 4. 컨테이너 재시작
cd ~/monitoring
docker compose restart
```

**Case 3: 메모리 부족**
```bash
# 1. 메모리 사용량 확인
free -h
docker stats --no-stream

# 2. 메모리 정리
sync; echo 3 > /proc/sys/vm/drop_caches

# 3. 컨테이너 재시작
cd ~/monitoring
docker compose restart
```

<br/>

## 3.3 심각도별 대응 절차
### 3.3.1 전체 프로세스 플로우
```
1. 장애 발생
2. Prometheus → Alert Rules 평가
3. Alert 조건 충족 + for 시간 경과
4. Alertmanager → Alert 수신 및 그룹화
5. Discord → 알림 발송
6. 담당자 → 알림 확인
7. 상황 파악 (Prometheus, Grafana, 로그)
8. 심각도 판단 및 대응 결정
9. 조치 실행 (롤백 / 재시작 / 모니터링)
10. Health Check 및 정상화 확인
11. 사후 조치 (로그 분석, Incident Report)
```

---

### 3.3.2 Critical 장애 대응

#### 주요 원칙

- **속도 우선**: 원인 분석보다 복구 우선
- **롤백 Default**: 의심스러우면 일단 롤백
- **5분 목표**: Alert 수신부터 복구까지 5분 이내

---

#### 대응 절차

**Step 1: Discord 알림 수신 (즉시 확인, 5분 이내)**

**Discord 알림 예시:**
```
🚨 [CRITICAL] Backend Service Down
Service: backend
Team: backend
Description: Backend 서버가 1분간 응답하지 않습니다. 즉시 확인 필요.
Time: 2026-01-28 15:30:00
```

---

**Step 2: 1차 상황 파악 (30초 이내)**

**Prometheus UI 확인** (`http://<모니터링서버IP>:9090/alerts`)
- Alert 이름 및 상태 확인 (Firing)
- 언제부터 발생했는지 확인

**Grafana 대시보드 확인** (선택)
- 메트릭 급변 확인 (서비스 다운 시 생략 가능)

---

**Step 3: 즉시 조치 결정 (1분 이내)**

**배포 직후 발생했는가?**
```bash
# 최근 배포 시간 확인
ls -lht ~/backend/release/ | head -3
```
- **YES** → 🔴 **즉시 롤백** (Part 1.2로 이동)
- **NO** → 다음 판단으로

**서비스가 완전히 다운되었는가?**
- **BackendDown, FrontendDown, AIDown Alert**
  - 원인 불명 → 🔴 **즉시 롤백**
  - 배포 이력 없음 → 다음 판단으로

**5xx 에러율 30% 이상인가?**
- **BackendCriticalErrorRate Alert**
  - → 🔴 **즉시 롤백** (Part 1.2로 이동)

**Health Check 실패인가?**
- **BackendHealthCheckFailed Alert**
  - 배포 직후 → 🔴 **즉시 롤백**
  - 그 외 → 로그 확인 후 판단

---

**Step 4: 조치 실행**

**롤백 실행 (Part 1.2 참조)**
```bash
# Backend 예시
sudo systemctl stop backend
ln -sf ~/backend/release/backend-YYYYMMDDHHMMSS.jar ~/backend/backend.jar
sudo systemctl start backend
```

**또는 서비스 재시작 (배포 이력 없고 다운된 경우)**
```bash
# Backend
sudo systemctl restart backend

# Frontend
pm2 restart frontend

# AI
sudo systemctl restart ai-service
```

---

**Step 5: Health Check (롤백/재시작 후 1분 이내)**
```bash
# Backend
curl -f http://localhost:8080/api/actuator/health

# Frontend
curl -f http://localhost:3000

# AI
curl -f http://localhost:8000/api/v1/health
```

**정상 응답 확인:**
- HTTP 200 OK
- `{"status":"UP"}` 또는 정상 HTML/JSON

**Prometheus에서 Alert Resolved 확인:**
- Prometheus UI → Alerts → 해당 Alert가 Inactive 상태로 변경

---

**Step 6: 팀 알림**

**Discord에 복구 완료 공지:**
```
✅ [RESOLVED] Backend Service Recovered
복구 시간: 2026-01-28 15:35:00
조치 내용: v0.0.2로 롤백 완료
담당자: @James, @Mika
```

---

**Step 7: 사후 조치**

- [ ] **로그 분석** (Part 4.1 참조)
- [ ] **문제 버전 격리** (`.failed` 확장자)
- [ ] **Incident Report 작성** (24시간 이내)

---

### 3.3.3 High 장애 대응

#### 주요 원칙

- **관측 후 판단**: 즉시 롤백보다는 상황 파악 우선
- **2차 상황 파악**: 로그, 메트릭 추이 확인
- **15분 목표**: Alert 수신부터 조치 결정까지 15분 이내

---

#### 대응 절차

**Step 1: Discord 알림 수신 (확인, 15분 이내)**

**Discord 알림 예시:**
```
⚠️ [HIGH] Backend 5xx 에러율 높음
Service: backend
Team: backend
Description: 5분간 5xx 에러율이 10% 이상입니다.
Time: 2026-01-28 15:30:00
```

---

**Step 2: 1차 상황 파악 (2분 이내)**

**Prometheus UI 확인:**
- Alert 상세 확인 (Firing 시간, 조건)

**Grafana 대시보드 확인:**
- 메트릭 추이 확인 (최근 5분/10분)
- 급격한 증가인지 점진적 증가인지 판단

---

**Step 3: 2차 상황 파악 (5분 이내)**

**서버 로그 확인:**
```bash
# Backend
sudo journalctl -u backend.service --since "10 minutes ago" -p err -n 50

# Frontend
pm2 logs frontend --lines 50 --err

# AI
sudo journalctl -u ai-service.service --since "10 minutes ago" -p err -n 50
```

**에러 패턴 분석:**
- 특정 API 엔드포인트 오류인가?
- DB 연결 오류인가?
- 외부 API (RunPod, Vector DB) 오류인가?
- NullPointerException, OutOfMemoryError 등 코드 오류인가?

**외부 서비스 상태 확인:**
```bash
# DB 연결 확인
# Backend의 경우 Health Check에 포함됨
curl http://localhost:8080/api/actuator/health | jq '.components.db'

# Redis 확인 (있는 경우)
redis-cli ping

# AI 의존성 확인
curl http://localhost:8000/api/v1/health
```

---

**Step 4: 조치 결정 (5분 이내)**

**배포 직후 + 에러 급증인가?**
- **YES** → 🔴 **롤백** (Part 1.2로 이동)

**메모리/CPU 고갈인가?**
- **YES** → 🟡 **재시작**
```bash
# 리소스 확인
top -bn1 | head -20
free -h

# 재시작
sudo systemctl restart backend  # 또는 pm2 restart frontend
```

**일시적 spike인가?**
- Grafana에서 5분 추이 확인
- 현재 에러율이 감소 추세 → 🟢 **모니터링 계속** (10분 관찰)

**외부 서비스 문제인가?**
- DB, Redis, RunPod 등 확인
- 해당 서비스 복구 또는 우회 로직 적용

**지속적인 문제인가?**
- 에러율이 계속 유지되거나 증가 → 🟡 **롤백 또는 재시작**

---

**Step 5: 조치 실행**

결정에 따라 실행:
- **롤백**: Part 1.2 참조
- **재시작**: 위 명령어 사용
- **모니터링**: Grafana에서 추이 관찰

**조치 중 상태 모니터링:**
- 에러율 변화 확인
- 응답 시간 변화 확인
- 메모리/CPU 사용량 변화 확인

---

**Step 6: Health Check 및 추이 확인 (10분)**

**Health Check 정상 확인:**
```bash
curl -f http://localhost:8080/api/actuator/health
```

**Grafana에서 메트릭 정상화 확인:**
- 에러율 감소 확인
- 응답 시간 정상화 확인
- 리소스 사용량 안정화 확인

**10분간 재발 모니터링:**
- Prometheus Alert가 다시 Firing되지 않는지 확인
- Grafana 메트릭이 안정적인지 확인

---

**Step 7: 팀 알림**

**Discord에 상황 공유:**
```
✅ [RESOLVED] Backend 5xx 에러율 정상화
복구 시간: 2026-01-28 15:45:00
조치 내용: DB Connection Pool 증가 (max=10 → max=20)
원인: DB 쿼리 지연으로 인한 Connection Pool 고갈
담당자: @James, @Mika
```

---

**Step 8: 사후 조치**

- [ ] **로그 분석** (Part 4.1)
- [ ] **근본 원인 파악**
- [ ] **필요 시 Incident Report 작성**
- [ ] **임계치 조정 필요 시 Alert Rules 수정**

---

### 3.3.4 Medium/Low 장애 대응

**Medium 장애:**
- 1시간 이내 확인
- 로그 분석 → 추세 확인 → 필요 시 조치
- 대부분 모니터링으로 대응

**Low 장애:**
- 24시간 이내 확인
- 장기 추세 분석
- 예방적 조치 (리소스 증설, 코드 최적화 등)

---

---
<br/>

# Part 4: 사후 조치

## 4.1 롤백 후 조치사항

### 4.1.1 즉시 조치 

#### 서비스 안정성 확인
```bash
# Health Check 3회 연속 확인
for i in {1..3}; do
  curl -f http://localhost:8080/api/actuator/health  # Backend
  sleep 5
done
```

**Grafana 대시보드 5분간 관찰:**
- 에러율 0% 유지
- 응답 시간 정상 범위
- 리소스 사용량 안정

---

#### 문제 버전 격리
```bash
# Backend
cd ~/backend/release
mv backend-YYYYMMDDHHMMSS.jar backend-YYYYMMDDHHMMSS.jar.failed

# Frontend
cd ~/frontend/release
mv frontend-YYYYMMDDHHMMSS.tar.gz frontend-YYYYMMDDHHMMSS.tar.gz.failed

# AI
cd ~/ai/release
mv YYYYMMDDHHMMSS YYYYMMDDHHMMSS.failed
mv ai-app-YYYYMMDDHHMMSS.zip ai-app-YYYYMMDDHHMMSS.zip.failed
```

---

#### Discord 복구 알림
```
✅ [RESOLVED] {Service} 복구 완료

복구 시간: {YYYY-MM-DD HH:MM:SS}
조치 내용: {롤백 버전 또는 재시작}
담당자: @{이름}

다음 조치:
- [ ] 로그 분석 진행 중
- [ ] Incident Report 작성 예정 (24시간 이내)
```

---

### 4.1.2 근본 원인 분석 (복구 후 1시간 이내)

#### 로그 수집
```bash
# Backend
sudo journalctl -u backend.service \
  --since "2026-01-28 15:25:00" \
  --until "2026-01-28 15:40:00" \
  > ~/logs/backend-incident-20260128.log

# Frontend
pm2 logs frontend --lines 1000 > ~/logs/frontend-incident-20260128.log

# AI
sudo journalctl -u ai-service.service \
  --since "2026-01-28 15:25:00" \
  --until "2026-01-28 15:40:00" \
  > ~/logs/ai-incident-20260128.log
```

---

#### 원인 분석 체크리스트

**1. 배포 변경사항**
```bash
# 문제 버전 vs 안정 버전 비교
git diff v0.0.2 v0.0.3
```
- [ ] DB 스키마 변경
- [ ] API 엔드포인트 변경
- [ ] 의존성 버전 변경

**2. 로그 패턴**
```bash
# 주요 에러 검색
grep -i "error\|exception" ~/logs/backend-incident-20260128.log | head -20
```

**일반적인 원인:**

| 로그 패턴 | 근본 원인 |
|---|---|
| `OutOfMemoryError` | 메모리 부족, 메모리 누수 |
| `BindException` | 포트 충돌 |
| `SQLSyntaxErrorException` | DB 스키마 변경 미반영 |
| `NullPointerException` | 환경 변수 누락 또는 코드 버그 |
| `Connection refused` | 외부 서비스 연결 실패 |

---

### 4.1.3 Incident Report (복구 후 24시간 이내)

**파일**: Cloud Github `/docs/incidents/incident-{YYYYMMDD}.md`
```markdown
# Incident Report: {제목}

## 기본 정보
- 발생 시간: {YYYY-MM-DD HH:MM:SS}
- 복구 시간: {YYYY-MM-DD HH:MM:SS}
- 다운타임: {X}분
- 담당자: @{이름}
- 심각도: Critical/High

## 타임라인
- {시간} - 배포 시작
- {시간} - Alert 발생
- {시간} - 롤백 완료

## 근본 원인
{기술적 원인 설명}

## 재발 방지 조치
1. {조치 1}
2. {조치 2}

## 액션 아이템
- [ ] {작업} (담당: @{이름}, 기한: {날짜})
```

**Discord 공유:**
```
📝 Incident Report 작성 완료
{GitHub Wiki 링크}
```

---

### 4.1.4 버전 정리 

#### 문제 버전 아카이빙
```bash
# 별도 디렉토리로 이동 (7일 보관)
mkdir -p ~/archive/failed-deployments
mv ~/backend/release/*.failed ~/archive/failed-deployments/
mv ~/frontend/release/*.failed ~/archive/failed-deployments/
mv ~/ai/release/*.failed ~/archive/failed-deployments/
```

---

### 체크리스트

**즉시 (10분)**
- [ ] Health Check 3회 연속 정상
- [ ] Grafana 메트릭 정상
- [ ] 문제 버전 격리 (`.failed`)
- [ ] Discord 복구 알림

**1시간 이내**
- [ ] 로그 수집
- [ ] 근본 원인 파악

**24시간 이내**
- [ ] Incident Report 작성
- [ ] 팀 공유
- [ ] 문제 버전 아카이빙

---