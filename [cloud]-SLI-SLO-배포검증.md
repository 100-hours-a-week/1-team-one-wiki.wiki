# 알림 서비스 SLI/SLO 정의

## 목차
1. [개요](#1-개요)
2. [CUJ 정의](#2-cuj-정의)
3. [핵심 API 선정](#3-핵심-api-선정)
4. [SLI 정의](#4-sli-정의)
5. [SLO 목표값](#5-slo-목표값)
6. [Error Budget](#6-error-budget)
7. [측정 방법](#7-측정-방법)
8. [CD 파이프라인 검증 절차](#8-cd-파이프라인-검증-절차)
9. [알림 체계](#9-알림-체계)
10. [대시보드 구성](#10-대시보드-구성)
11. [스케줄러 별도 모니터링](#11-스케줄러-별도-모니터링)
12. [운영 및 유지보수](#12-운영-및-유지보수)
13. [향후 발전 방향 (V2)](#13-향후-발전-방향-v2)

## 1. 개요

### 1.1 목적

알림 서비스의 신뢰성 목표를 정량적으로 정의하고, 배포 전/후 서비스 품질을 비교할 수 있는 기준을 수립한다.

### 1.2 서비스 현황

- **서비스 특성**: 사용자 설정 주기에 따라 스트레칭 알림을 전송하는 푸시 알림 서비스
- **트래픽 특성**: MVP 단계로 현재 낮은 트래픽, 일 1회 배포
- **아키텍처**:
    - GCP 단일 인스턴스 (빅뱅 배포)
    - Nginx (LB 역할)
    - 별도 모니터링 인스턴스 (Prometheus + Grafana + Loki + Alertmanager)
- **외부 의존성**: FCM (푸시 알림 전송)

### 1.3 측정 범위

알림 서비스는 **알림 클릭 이후 서버 API 호출 시점부터** 측정한다.

**측정 포함**:

- 유효 세션 조회 API
- 세션 상세 조회 API

**측정 제외**:

- FCM 푸시 전송 성공률 (별도 모니터링)
- 운동 수행 및 완료 API (알림과 무관한 별도 도메인)
- 스케줄러 실행 성공률

---

## 2. CUJ 정의

### CUJ: 스트레칭 알림 수신 → 운동 세션 진입

**사용자 여정**:

1. 사용자가 푸시 알림을 수신 (백엔드 스케줄러가 매 1분마다 실행)
2. 알림 클릭
3. 앱/웹 진입 및 유효 세션 조회
4. 운동 화면 로드 (세션 상세 조회)
5. **운동 시작 가능 상태 확인 완료** ← 알림 서비스 측정 범위

**측정 구간**: 3단계 (API 호출) 이후부터 5단계까지

**선정 근거**: 알림의 목적은 사용자를 운동 화면으로 유도하는 것이므로, 화면 진입까지를 알림 서비스의 책임 범위로 정의

---

## 3. 핵심 API 선정

### 3.1 선정 기준

- 알림 클릭 후 사용자가 운동 화면에 진입하는 플로우에서 필수적인 API
- 실패 시 사용자가 운동을 시작할 수 없음

### 3.2 핵심 API 목록

Tier | API | Method | Endpoint | 선정 근거
-- | -- | -- | -- | --
1 | 유효 세션 조회 | GET | /me/exercise-sessions/valid | 알림 클릭 후 운동 가능 여부 확인 필수
1 | 세션 상세 조회 | GET | /me/exercise-sessions/{sessionId} | 운동 화면 진입 필수

Tier 1 정의: 실패 시 사용자가 알림을 통해 운동 화면에 진입할 수 없는 Critical API

---

## 4. SLI 정의

### 4.1 SLI 선정 근거

알림 서비스는 **시간 민감형 실시간 서비스**로, 다음과 같은 특성을 가진다:

- **알림 기반 서비스**: 사용자가 푸시 알림을 받고 즉시 반응하므로, API 응답이 지연되면 사용자 경험이 크게 저하됨
- **짧은 진입 시간**: 사용자가 알림을 받고 운동 화면에 진입하기까지 수 초 내외의 짧은 시간
- **즉각적 피드백 필요**: 알림 클릭 후 화면이 빠르게 로드되어야 사용자가 이탈하지 않음

따라서 다음 3가지 SLI를 선정한다:

### 1) 가용성 (Availability)

**선정 이유**:

- 알림을 받고 앱을 열었는데 서비스가 응답하지 않으면 사용자는 즉시 이탈
- 단일 인스턴스 환경에서 가용성은 서비스 신뢰성의 가장 기본적인 지표
- 실패 시 사용자가 운동 화면에 진입조차 할 수 없음

### 2) 지연 시간 (Latency)

**선정 이유**:

- 알림 클릭 후 화면이 늦게 로드되면 사용자는 서비스를 느리다고 인식하고 이탈
- 알림 기반 서비스 특성상 즉각적인 응답이 핵심 UX
- **P95 선택 근거**: P99는 이상치에 과도하게 민감하여 일시적 스파이크에 영향을 받고, P90은 상위 10%의 나쁜 경험을 놓칠 수 있어, P95가 본 서비스에서 실용적인 균형점이라고 판단

### 3) 오류율 (Error Rate)

**선정 이유**:

- 가용성과 함께 시스템 오류를 정량적으로 측정
- 비즈니스 로직 오류와 시스템 오류를 구분하여 추적 가능
- Error Budget 계산의 기반 지표

### 4.2 가용성 (Availability)

`가용성 = (성공한 요청 수) / (전체 요청 수) × 100%`

**성공/실패 기준**:

구분 | HTTP 상태 | 처리 | 근거
-- | -- | -- | --
성공 | 2xx, 3xx | 성공 | 정상 응답
성공 | 401 (토큰 오류) | 성공 | 토큰 만료는 정상 (재로그인 유도)
성공 | 409 (CHARACTER_NOT_SET) | 성공 | 캐릭터 미설정은 정상 (온보딩 미완료)
실패 | 5xx | 실패 | 서버 오류
실패 | 타임아웃 | 실패 | 응답 없음
제외 | 429 | 제외 | Rate Limit (의도된 제한)
실패 | 400, 403, 422 | 실패 | 요청 검증 실패 또는 권한 오류

API별 404 처리:

API | 404 처리 | 근거
-- | -- | --
유효 세션 조회 (/valid) | 성공 | 유효한 세션이 없는 것은 정상 응답 (이미 완료/만료된 세션)
세션 상세 조회 (/{sessionId}) | 실패 | 알림 클릭으로 넘어온 sessionId가 없으면 시스템 오류 (스케줄러가 사전 생성했어야 함)

**측정 위치**: Prometheus (Spring Boot Actuator 메트릭)

### 4.3 지연 시간 (Latency)

`API 요청부터 응답까지 소요 시간 (End-to-End)`

**측정 백분위수**: P50, P90, P95

- P50: 중앙값, 일반적인 사용자 경험
- P90: 상위 10%, 대부분의 사용자 경험
- P95: 상위 5%, 느린 경우의 사용자 경험 (품질 개선 우선순위 판단 기준)

**측정 지점**: Nginx → Spring Boot → DB → 응답

### 4.4 오류율 (Error Rate)

`오류율 = 1 - 가용성`

가용성 계산 시 성공/실패 요청을 모두 조회하므로, 별도 계산 없이 도출 가능.

---

## 5. SLO 목표값

### 5.1 목표값 설정 근거

**현실적 목표 설정**:

- **단일 인스턴스 환경**: 다중 인스턴스(99.9%) 대비 낮은 목표 설정
    - 단일 장애점(SPOF) 존재로 인한 가용성 한계 고려
- **MVP 단계**: 초기에는 보수적 목표, 운영 데이터 수집 후 점진적 조정
- **외부 의존성**: FCM 장애 가능성 고려
- **알림 특성**: 실시간 응답이 중요하므로 지연 시간 목표를 엄격하게 설정

**월간 99.5% 가용성의 의미**:

- 월간 약 3시간 36분 다운타임 허용
- 주간은 약 50분 다운타임 허용
- 단일 인스턴스에서 달성 가능한 현실적 목표

### 5.2 평가 기간

- **주간**: 월요일 00:00 ~ 일요일 23:59 (UTC)
- **월간**: 매월 1일 00:00 ~ 마지막 일 23:59 (UTC)

### 5.3 Tier 1 API 목표값

API | 가용성 (주) | 가용성 (월) | P95 지연 | 오류율 (주) | 오류율 (월)
-- | -- | -- | -- | -- | --
유효 세션 조회 | 99.7% | 99.5% | 500ms | 0.3% | 0.5%
세션 상세 조회 | 99.7% | 99.5% | 600ms | 0.3% | 0.5%

**지연 시간 목표 설정 근거**:

- 유효 세션 조회(500ms): 단순 DB 조회 (WHERE userId, isCompleted), MVP 초기 목표로 보수적 설정
- 세션 상세 조회(600ms): DB 조회 + RoutineStep 조인 (1:N 관계), 복잡한 쿼리 고려
- **운영 후 조정**: 실제 측정 데이터 기반으로 300-400ms 수준으로 강화 검토

**주간 목표가 월간보다 높은 이유**:

- 주간 목표(99.7%)를 더 높게 설정하여 단기 품질 저하를 즉시 감지
- 월간 목표(99.5%)는 일시적 장애에도 달성 가능하도록 완충 역할
- 단기 목표로 빠른 문제 감지, 장기 목표로 트렌드 파악

---

## 6. Error Budget

### 6.1 정의

`Error Budget = 100% - SLO 목표`

**예시**: SLO 목표 99.5% → Error Budget 0.5%

- 주간: 약 50분 다운타임 허용
- 월간: 약 3.6시간 다운타임 허용

### 6.2 소진률 계산

`소진률 = (실제 오류율) / (Error Budget) × 100%`

**계산 예시**:

- 목표 가용성: 99.5% (Error Budget 0.5%)
- 실제 가용성: 99.3% (실제 오류율 0.7%)
- 소진률: 0.7% / 0.5% × 100% = 140% (위반!)

### 6.3 관리 정책

소진률 | 상태 | 조치 | 배포
-- | -- | -- | --
< 50% | 정상 | 정상 운영, 신기능 개발 | 허용
50% ≤ x < 75% | 주의 | 안정화 작업 우선 | 경고 후 허용
75% ≤ x < 100% | 경고 | 신기능 개발 중단 | 배포 중단
≥ 100% | 위반 | 긴급 장애 대응 | 배포 중단

---

## 7. 측정 방법

### 7.1 모니터링 시스템

- **시스템**: Prometheus + Grafana
- **로그 수집**: Loki
- **측정 지점**: Spring Boot Actuator
- **알림**: Alertmanager → Discord

### 7.2 메트릭 수집 설정

**Prometheus 메트릭 구조**:

```yaml
# HTTP 요청 메트릭 (Spring Boot Actuator)
http_server_requests_seconds_count{uri, status, method}
http_server_requests_seconds_sum{uri, status, method}
http_server_requests_seconds_bucket{uri, status, method, le}
```

**수집 주기**:

- Prometheus scrape interval: 15초
- Grafana 집계: 1분 단위
- 보관 기간: 30일

**메트릭 라벨링**:

```yaml
uri: /me/exercise-sessions/valid, /me/exercise-sessions/{sessionId}
status: 2xx, 4xx, 5xx
method: GET
```

### 7.3 핵심 PromQL 쿼리

**가용성 계산**:

```yaml
# 유효 세션 조회 API 가용성 (최근 1시간)
(
  sum(rate(http_server_requests_seconds_count{
    uri="/me/exercise-sessions/valid", 
    status=~"2xx|3xx"
  }[1h]))
  /
  sum(rate(http_server_requests_seconds_count{
    uri="/me/exercise-sessions/valid"
  }[1h]))
) * 100
```

**P95 지연 시간**:

```yaml
# 유효 세션 조회 API P95 지연 시간 (최근 1시간)
histogram_quantile(0.95,
  rate(http_server_requests_seconds_bucket{
    uri="/me/exercise-sessions/valid"
  }[1h])
)
```

**오류율**:
```yaml
# 오류율 = 1 - 가용성
100 - (가용성 쿼리 결과)
```

---

## 8. CD 파이프라인 검증 절차

### 8.1 검증 흐름
```yaml
PR 병합
① 배포 전 검증 (pre-deployment-validation job)
  - Prometheus API로 최근 24시간 가용성 조회
  - Error Budget 소진률 계산
  - 75% 이상이면 배포 중단 (exit 1)
  - 50~75%이면 경고 출력 후 진행
② 배포 실행 (deploy job)
  - JAR 빌드 및 서버 전송
  - 서비스 재시작
  - Health Check
③ 배포 후 검증 (post-deployment validation step)
  - 60초 대기 (메트릭 수집 시간)
  - Prometheus API로 최근 5분 가용성 조회
  - 가용성 < 목표 × 0.8: 워크플로우 실패 (exit 1)
  - 가용성 < 목표 × 0.9: 경고 출력
④ 디스코드 알림
  - 성공/실패 상태 전송
```

### 8.2 배포 전 검증

**검증 항목**:

1. **Error Budget 소진률** (최근 24시간)
    - ≥ 75%: 배포 중단
    - 50% ≤ x < 75%: 경고 후 진행
    - < 50%: 정상 진행
2. **최근 SLO 달성 여부** (최근 24시간)
    - SLO 미달 시 경고 출력 (배포는 진행)

**24시간 선택 근거**:

- 일일 트래픽 패턴 완전 반영 (오전/오후/저녁 트래픽 차이)
- 단일 인스턴스 환경에서 24시간은 적절한 평가 단위
- 너무 짧으면(1-6시간) 일시적 스파이크에 민감, 너무 길면(48시간+) 최근 상태 반영 부족

**구현 위치**: GitHub Actions의 별도 job (`pre-deployment-validation`)

- `deploy` job은 `needs: pre-deployment-validation`으로 의존성 설정
- 검증 실패 시 `exit 1`로 워크플로우 중단

**구현 예시**:
```yaml
jobs:
  pre-deployment-validation:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - name: Check Error Budget
        run: |
          # Prometheus API로 가용성 조회 및 소진률 계산
          AVAILABILITY=$(curl -s "${{ secrets.PROMETHEUS_URL }}/api/v1/query" \
            --data-urlencode 'query=...' | jq -r '.data.result[0].value[1]')
          
          ERROR_RATE=$(echo "100 - $AVAILABILITY" | bc)
          BURN_RATE=$(echo "$ERROR_RATE / 0.5 * 100" | bc)
          
          if (( $(echo "$BURN_RATE >= 75" | bc -l) )); then
            echo "Error Budget 소진률 높음 ($BURN_RATE%). 배포 중단."
            exit 1
          fi

  deploy:
    needs: pre-deployment-validation
    # ... (기존 배포 로직)
```

### 8.3 배포 후 검증

**검증 절차**:

1. 배포 성공 후 60초 대기 (메트릭 수집 시간)
2. 최근 5분간 가용성 조회
3. 임계값 비교

**5분 선택 근거**:

- Prometheus scrape interval(15초) × 20회 = 충분한 데이터 포인트
- 배포 직후 즉각적인 문제 감지
- 너무 짧으면 샘플 부족, 너무 길면 문제 감지 지연

**임계값 설정**:

- 가용성 < 목표(99.5%) × 0.8 = 79.6%: 워크플로우 실패
    - 20% 이상 저하는 심각한 배포 문제
- 가용성 < 목표(99.5%) × 0.9 = 89.55%: 경고 출력
    - 10% 이상 저하는 주의 필요

**구현 위치**: `deploy` job 내부의 step

- Health Check 이후 실행
- 실패 시 `exit 1`로 워크플로우 실패 처리

**구현 예시**:
```yaml
- name: Post-Deployment SLI Validation
  if: success()
  run: |
    echo "60초 대기 (메트릭 수집)"
    sleep 60
    
    AVAILABILITY=$(curl -s "${{ secrets.PROMETHEUS_URL }}/api/v1/query" \
      --data-urlencode 'query=...' | jq -r '.data.result[0].value[1]')
    
    # 심각한 위반 체크 (목표의 80% 미만)
    if (( $(echo "$AVAILABILITY < 79.6" | bc -l) )); then
      echo "심각한 SLO 위반! 가용성: $AVAILABILITY%"
      exit 1
    fi
    
    # 경고 체크 (목표의 90% 미만)
    if (( $(echo "$AVAILABILITY < 89.55" | bc -l) )); then
      echo "가용성 저하 감지: $AVAILABILITY%"
    fi
```

---

## 9. 알림 체계

### 9.1 알림 구성
```bash
1. Prometheus (메트릭 수집)
2. Alertmanager (규칙 평가)
3. Discord Webhook
4. 백엔드 채널 알림
```

### 9.2 알림 규칙

**Critical 알림** (즉시 대응 필요):

- 가용성 < 99.0% (1분 이상)
- P95 지연 > 1초 (5분 이상, 목표의 2배)
- Error Budget 소진률 > 75% (10분 이상)

**Warning 알림** (모니터링 필요):

- 가용성 < 99.5% (5분 이상)

**알림 라우팅**:

- Critical → `discord-oncall` (온콜 담당자 멘션)
- Warning → `discord-backend` (백엔드 팀 멘션)

### 9.3 알림 규칙 예시

**가용성 Critical**:
```yaml
- alert: NotificationAPIAvailabilityCritical
  expr: |
    (sum(rate(http_server_requests_seconds_count{uri=~"/me/exercise-sessions.*", status=~"2xx|3xx"}[5m]))
    / sum(rate(http_server_requests_seconds_count{uri=~"/me/exercise-sessions.*"}[5m]))) * 100 < 99.0
  for: 1m
  labels:
    severity: critical
  annotations:
    summary: "알림 API 가용성 심각 저하"
```
**Error Budget 소진률**:

```yaml
- alert: ErrorBudgetBurnRateHigh
  expr: |
    ((100 - (sum(rate(http_server_requests_seconds_count{uri=~"/me/exercise-sessions.*", status=~"2xx|3xx"}[1h]))
    / sum(rate(http_server_requests_seconds_count{uri=~"/me/exercise-sessions.*"}[1h])) * 100)) / 0.5) > 75
  for: 10m
  labels:
    severity: critical
  annotations:
    summary: "Error Budget 소진률 높음"
```

**Discord 라우팅 설정**:

```yaml
route:
  receiver: 'discord-default'
  group_by: ['alertname', 'severity']
  routes:
    - match:
        severity: critical
      receiver: 'discord-oncall'  # 온콜 담당자 멘션
    - match:
        severity: warning
      receiver: 'discord-backend'  # 백엔드 팀 멘션
```

---

## 10. 대시보드 구성
### 10.1 Grafana 대시보드 패널

**1. 전체 개요 (Top Row)**

- Tier 1 API 통합 가용성 (게이지)
- Error Budget 소진률 (게이지, 색상: 녹색/노랑/빨강)
- 최근 24시간 SLO 위반 이벤트 수

**2. API별 상세 (Middle Rows)**

- 각 API별 가용성 (시계열 그래프)
- 각 API별 P95 지연 시간 (시계열 그래프)
- 각 API별 요청량 (RPS)
- 각 API별 오류율 (시계열 그래프)

**3. Error Budget (Bottom Row)**

- API별 소진률 (막대 그래프)
- 주간/월간 Error Budget 트렌드
- 배포 가능 여부 표시 (소진률 < 50%)

### 10.2 주요 패널 쿼리

**통합 가용성** 및 **Error Budget 소진률**은 7.3의 PromQL 쿼리를 활용하여 구성.

---

## 11. 스케줄러 별도 모니터링

### 11.1 모니터링 대상

알림 스케줄러와 FCM 푸시는 **사용자 API와 별도**로 모니터링한다.

**모니터링 지표**:

- 스케줄러 실행 성공률
- 세션 생성 성공률
- FCM 푸시 전송 성공률
- 알림 대상 필터링 단계별 제외 건수

**별도 관리 이유**:

- 스케줄러 실패는 사용자 API 호출과 무관하여 SLI에 혼합 시 측정 부정확
- 사용자 경험에 간접적 영향 (푸시를 못 받으면 알림 클릭 불가)
- 원인 분석을 위해 별도 추적 필요

### 11.2 로그 기반 알림 (Loki)

Prometheus 메트릭이 없는 경우, Loki 로그 쿼리로 알림 설정:

**활성 루틴 없음 알림**:

```yaml
- alert: ActiveRoutineNotFoundHigh
  expr: sum(rate({job="backend"} |= "WARN" |= "활성 루틴 없음"[5m])) > 10
  for: 10m
  labels:
    severity: warning
  annotations:
    summary: "활성 루틴 없음 로그 다수 발생 (5분간 10건 이상)"
```

**FCM 푸시 실패 알림**:

```yaml
- alert: FCMPushFailureHigh
  expr: sum(rate({job="backend"} |= "ERROR" |= "푸시 실패"[5m])) > 5
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "FCM 푸시 실패 로그 다수 발생 (5분간 5건 이상)"
```

---

## 12. 운영 및 유지보수

### 12.1 정기 검토

- **주간**: Error Budget 소진률 확인, 이상 징후 모니터링
- **월간**: SLO 달성률 검토, 목표값 조정 필요 여부 판단
- **분기**: 전체 SLI/SLO 정책 재검토, 아키텍처 변화 반영

### 12.2 SLO 목표값 조정 시점

- 3개월 이상 연속 SLO 달성률 > 99.9% (목표가 너무 낮음)
- 3개월 이상 연속 SLO 달성률 < 95% (목표가 너무 높음)
- 아키텍처 변경 (다중 인스턴스 전환 등)
- 트래픽 패턴 변화 (사용자 급증 등)

### 12.3 문서 업데이트 트리거

- 새로운 알림 API 추가
- 외부 의존성 변경 (FCM → 다른 서비스)
- 모니터링 시스템 변경
- SLO 목표값 조정

---

## 13. 향후 발전 방향 (V2)

### 13.1 다중 인스턴스 전환 시 업데이트

**현재 (MVP, 단일 인스턴스)**:

- 가용성 목표: 99.5% (월간)
- 배포 방식: 빅뱅 배포 (다운타임 발생)
- SPOF로 인한 가용성 한계

**V2 (다중 인스턴스 전환 후)**:

1. **가용성 목표 상향**
    - 월간 99.5% → **99.9%** (약 43분 다운타임)
    - 주간 99.7% → **99.95%** (약 5분 다운타임)
    - 근거: 무중단 배포 및 로드 밸런싱으로 SPOF 제거
2. **지연 시간 목표 강화**
    - 유효 세션 조회: 500ms → **300ms**
    - 세션 상세 조회: 600ms → **400ms**
    - 근거: 부하 분산 및 캐싱 전략으로 응답 시간 개선
3. **배포 방식 개선**
    - 빅뱅 배포 → **Rolling / Blue-Green 배포**
    - 배포 중 다운타임 제거
    - 배포 후 검증 강화 (Canary 분석)
4. **Error Budget 정책 조정**
    - 배포 전 검증 기준: 75% → **85%** (더 엄격하게)
    - 배포 후 임계값: 목표의 0.8 → **0.9** (더 빠른 감지)

### 13.2 트래픽 증가 시 고려사항

**피크 트래픽 대응**:

- Auto Scaling 정책 수립
- 트래픽 패턴별 SLO 차등 적용 (평시 vs 피크)
- Rate Limiting 정책 강화

**모니터링 고도화**:

- 인스턴스별 메트릭 수집
- 분산 추적 (Distributed Tracing) 도입
- 사용자 세그먼트별 SLO 분석

