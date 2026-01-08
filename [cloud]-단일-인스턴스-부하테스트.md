초기 서비스 구축 단계에서는 불확실한 사용자 규모를 전제로 인프라를 과도하게 확장하기보다, 비용 효율적인 아키텍처 설계가 중요하다고 판단했습니다. 이에 따라 Google Cloud의 e2-medium (2 vCPU, 4GB RAM) 단일 인스턴스 환경에서 FE, BE, DB, AI 네 가지 서비스를 통합 배포한 뒤, 해당 구성으로 감당 가능한 최대 트래픽과 시스템 한계점을 검증하고자 했습니다.

부하테스트의 목적은 트래픽 증가 시 서비스가 언제, 그리고 어떤 자원(CPU, 메모리 등)의 부족으로 장애가 발생하는지를 파악하여, 이를 기반으로 스케일 업 또는 인프라 확장의 명확한 기준을 수립하는 데 있습니다. 정식 서비스 이전 단계에서는 실제 사용자 수를 정확히 예측하기 어렵기 때문에, 최소 사양의 인스턴스를 기준으로 최대 수용 가능 트래픽을 사전에 파악해 두면 장애 대응 시점과 인프라 확장 타이밍을 보다 합리적으로 결정할 수 있습니다.

### 테스트 환경

실제 운영 환경과 최대한 유사한 **자원 경합(Resource Contention)** 상황을 연출하기 위해 Local Docker 환경에 강력한 리소스 제한을 적용하였습니다.

- **Resource Allocation (e2-medium 스펙 동기화):**
    
<img width="800" height="482" alt="스크린샷 2026-01-08 오전 2 11 32" src="https://github.com/user-attachments/assets/beb0c1f5-6e1d-45ee-a44a-71ef55987b24" />

    - CPU: 2.0 vCPU (스레드 처리량 제한)
    - Memory: 4GB (Heap 및 Buffer Pool 제한)
    - Swap: 1GB (OOM 방지용 완충 메모리)
        
- **Target Components:**
    
    - `Spring Boot` (Backend)
        
    - `MySQL` (Database)
        
    - `Next.js` (Frontend)
        
    - `K6 Load Generator` (Container 내부 실행)
        - 실제 운영 시 추가될 `FastAPI`와 `FE`의 ISR 서빙, `Nginx` 등의 리소스 오버헤드를 시뮬레이션하기 위해 부하 발생기를 동일 리소스 풀에서 구동하여 보수적인 테스트 환경을 구축함.

### 제약 사항 및 보정

- **Application Code:** 개발 초기 단계이므로 실제 비즈니스 로직 대신, 유사한 복잡도(DB I/O + JSON Serialization)를 가진 커뮤니티 게시글 조회 API를 사용함.
- **Data Volume:** 실제 운영 데이터 대비 적은 양의 더미 데이터를 사용했으나, 이를 보완하기 위해 동시 접속자 수를 극한(3,000 VUs)으로 높여 DB Connection 부하를 최대화함.

## 테스트 시나리오

- **Target API:** `GET /api/posts` (읽기 요청 위주의 게시글 목록 조회)
- **Load Pattern:** Ramp-up (점진적 증가)
    - Warm up (0~10 users) → Normal (50 users) → Peak (300, 1000, 2000, 3000 users)

```
// Load Test Configuration

export const options = {
	stages: [
	    { duration: '30s', target: 50 }, // Warm up
	    { duration: '2m', target: 1000 }, // Normal Load
	    { duration: '4m', target: 3000 }, // Peak
	    { duration: '2m', target: 3000 }, // Endurance
	    { duration: '1m', target: 0 }, // Cool down
	],
	thresholds: {
	http_req_duration: ['p(95)<300'],
	http_req_failed: ['rate<0.01'],
	},
};
```

## 테스트 결과

#### 유휴 상태
<img width="1138" height="346" alt="스크린샷 2026-01-08 오전 2 15 10" src="https://github.com/user-attachments/assets/f08cb657-495f-42ba-a52f-947a0f623342" />

- CPU
  - BE: 0.22%
  - DB: 0.52%
  - FE: 0.00%
- Memory
  - BE: 398.3MB
  - DB: 428.4MB
  - FE: 26MB

#### 300VUs 
<img width="1000" height="573" alt="스크린샷 2026-01-08 오전 10 19 35" src="https://github.com/user-attachments/assets/0ea52d72-edf9-45d0-8559-08887b5957ab" />

- CPU
  - BE: 20.88%
  - DB: 8.22%
  - FE: 0.00%
  - K6: 4.77%
- Memory
  - BE: 448.5MB
  - DB: 446.3MB
  - FE: 28MB
  - K6: 132.6MB


#### 1000VUs
<img width="1000" height="575" alt="스크린샷 2026-01-08 오전 10 20 01" src="https://github.com/user-attachments/assets/08eb0719-6231-4eb0-a3eb-178a2ac2fa6b" />

- CPU
  - BE: 42.49%
  - DB: 19.51%
  - FE: 0.00%
  - K6: 20.47%
- Memory
  - BE: 493.3MB
  - DB: 447.2MB
  - FE: 28.16MB
  - K6: 300.8MB

#### 2000VUs
<img width="1000" height="575" alt="스크린샷 2026-01-08 오전 10 21 21" src="https://github.com/user-attachments/assets/b2485fae-29c1-43cf-a634-0fce1a0c001d" />

- CPU
  - BE: 70.99%
  - DB: 32.45%
  - FE: 0.00%
  - K6: 15.22%
- Memory
  - BE: 551MB
  - DB: 447.2MB
  - FE: 28.17MB
  - K6: 600.3MB

#### 3000VUs
<img width="1000" height="575" alt="스크린샷 2026-01-08 오전 10 17 40" src="https://github.com/user-attachments/assets/8f4b1652-d988-45a7-95a9-a3a6e4596d12" />

- CPU
  - BE: 90.18%
  - DB: 447.44%
  - FE: 0.00%
  - K6: 21.99%
- Memory
  - BE: 663.7MB
  - DB: 447.2MB
  - FE: 28.18MB
  - K6: 959MB

## 테스트 결과 분석

테스트 진행 중 `docker stats` 모니터링을 통해 다음과 같은 자원 사용 패턴을 확인하였다.

### 메모리 (Memory): 안정적

- **유휴(Idle) 상태:** Backend 약 400MB, DB 약 430MB 점유.
- **부하(Load) 상태:** 동시 접속자가 3,000명까지 증가했음에도 Backend 메모리는 약 650MB 수준으로 완만한 상승을 보임.
- **분석:** Spring Boot의 힙 메모리와 MySQL 버퍼 풀이 안정적으로 관리되고 있음. 4GB 메모리는 현재 아키텍처에서 병목 지점이 아님을 확인함.

### CPU: "주요 병목 지점"

- **현상:** 동시 접속자 2,000명을 넘어서면서 CPU 사용량이 급격히 증가함.
    - Backend Container: **58% ~ 79%** 점유
    - DB Container: **30% ~ 46%** 점유
    - **Total CPU:** 컨테이너 합산 CPU 사용량이 호스트의 물리적 한계(2.0 vCPU)에 근접하거나 일시적으로 포화 상태(Saturation)에 도달함.
- **분석:** 메모리 부족보다는 **CPU 연산 능력(Context Switching 및 I/O Wait)의 한계**가 먼저 찾아옴을 확인함.

## 테스트 결론

테스트 결과, `e2-medium` 단일 인스턴스는 **1,650 RPS**를 처리할 수 있음을 화인했지만, CPU 사용량이 한계를 넘어 지속되는 현상이 발생했습니다. 실제 서비스에서 Fast API와 Nginx가 추가되었을 때를 가정했을 때 이는 응답 속도 저하와 더 나아가 서비스 장애까지도 발생할 수 있음이 예상됩니다.

하지만 우리가 예상한 초기 사용자 수는 수용이 가능할 것으로 보여 인스턴스 선택이 합당하다고 결론지을 수 있습니다.

### 스케일 업(Scale-up) 기준 수립

본 테스트를 통해 확인된 시스템의 한계점은 **CPU**이다. 따라서 향후 모니터링 및 인프라 확장은 다음 기준을 따른다.

1. **모니터링 지표:** 메모리 사용량보다는 **CPU 사용량**과 **평균 부하**를 핵심 지표로 관제한다.
2. **임계점:** 피크 타임 기준 동시 접속자 수가 **2,000명**을 지속적으로 상회하거나, CPU 평균 사용률이 70%를 넘길 경우 즉시 대응한다.