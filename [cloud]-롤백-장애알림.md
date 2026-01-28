# 📄 수동 롤백 & 장애 대응 통합 가이드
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
## 2.2 Frontend 롤백
## 2.3 AI 롤백
## 2.4 GitHub Actions 재실행 롤백

---
<br/>

# Part 3: 장애 알림 시스템

## 3.1 장애 분류 체계
## 3.2 감지 시스템 구축
## 3.3 심각도별 대응 절차

---
<br/>

# Part 4: 사후 조치

## 4.1 롤백 후 조치사항