# AI 모델 추론 성능 최적화 계획



## 1. 프로젝트 내 AI 기능 개요

본 프로젝트는 두 가지 핵심 AI 기능으로 구성됩니다:

| AI 기능 | 기술 스택 | 실행 위치 | 실시간성 | 최적화 중요도 |
|---------|----------|----------|---------|--------------|
| **기능 1: 운동 루틴 추천** | 추천시스템 (VectorDB) + LLM | 서버 (GPU) | 낮음 | 🔴 매우 높음 |
| **기능 2: 실시간 자세 분석** | CV (포즈 추정) | 클라이언트/서버 결정 필요 | 높음 | 🔴 매우 높음 |

<br>
<img alt="Image" src="https://github.com/user-attachments/assets/1366c865-cba1-4dac-90a1-caee1a99a180" />
<br>


---


## 2. 기능 1: 추천시스템+LLM 서비스 분석


<details>
<summary>[참고] 추천시스템+LLM 서비스 기능 흐름도</summary>

[아키텍처 설계서 wiki 바로가기](https://github.com/100-hours-a-week/1-team-one-wiki/wiki/%5BAI%5D-AI-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)

```
[사용자 정보 입력]
    ↓
[CoreBE] → POST /api/recommend
    ↓
[AI Server (FastAPI, CPU)]
    ├─ 1. 사용자 데이터 임베딩 (Embedding Model)
    ├─ 2. 벡터 검색 (ChromaDB)
    └─ 3. 프롬프트 구성
    ↓
[LLM Server (GPU, Ephemeral)]
    └─ 4. LLM 추론 (운동 루틴 생성)
    ↓
[AI Server] → 후처리
    ↓
[CoreBE] ← Webhook (결과 반환)
    ↓
[사용자에게 추천 루틴 제공]
```
</details>






### 2-1. 의사결정 항목

#### 의사결정 #1: 사용자 임베딩 전략

| 전략 | 설명 | 장점 | 단점 |
|------|------|------|------|
| **실시간 임베딩** | 매 요청마다 임베딩 생성 | 최신 상태 반영 | 추가 지연 발생 |
| **사전 임베딩 (VectorDB)** | 사용자 프로필 등록 시 임베딩 | 빠른 응답 | 프로필 변경 시 재생성 필요 |
| **하이브리드** | 정적 정보는 사전, 동적 정보는 실시간 | 균형 | 구현 복잡도 높음 |

##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 달성 목표 | 우선순위 |
|-----|-----|-------------|--------|--------|
| **임베딩 지연** | 임베딩 생성 소요 시간 | 시작-종료 시간 차이 측정 | 목표 응답 시간 내 | 🔴 높음 |
| **구현 복잡도** | 시스템 복잡도 | 정성 평가 | 유지보수 가능 수준 | 🟡 낮음 |

##### 의사결정 계획
- 3가지 전략별 E2E 응답 시간 비교 측정
- 결정 기준: 응답 시간 목표 달성 여부 + 구현 복잡도






#### 의사결정 #2: 임베딩 모델 선택

| 후보 | 파라미터 | 차원 |
|-----|--------|-----|
| **all-MiniLM-L6-v2** | 22M | 384 |
| **multilingual-e5-small** | 118M | 384 |

##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 달성 목표 | 우선순위 |
|-----|-----|-------------|--------|--------|
| **임베딩 속도** | 배치 처리 속도 | $\text{time} / \text{batch size}$ | E2E 목표 내 | 🔴 높음 |
| **검색 품질** | 검색 관련성 정확도 | 수동 평가 또는 LLM 평가 | 사용자 만족 수준 | 🔴 높음 |
| **메모리 사용량** | 모델 로드 시 메모리 | 메모리 프로파일링 | 서버 용량 내 | 🟡 낮음 |

##### 의사결정 계획
- 후보 모델별 속도/품질/메모리 동시 측정 및 종합 비교
- **시각화**: 속도 vs 품질 scatter plot (메모리를 bubble 크기로 표현)






#### 의사결정 #3: VectorDB 선택

| 후보 | 특징 | 고려사항 |
|------|------|----------|
| **ChromaDB** | 경량, Python 친화적 | 초기 MVP 적합 |
| **Pinecone** | 클라우드 관리형 | 비용, Vendor lock-in |
| **Weaviate** | 오픈소스, 확장성 | 인프라 복잡도 |

##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 달성 목표 | 우선순위 |
|-----|-----|-------------|--------|--------|
| **검색 속도** | Top-K 검색 소요 시간 | 쿼리 응답 시간 측정 | E2E 목표 내 | 🔴 높음 |
| **메모리 사용량** | DB 로드 시 메모리 | 메모리 프로파일링 | 서버 용량 내 | 🟠 중간 |

##### 의사결정 계획
- ChromeDB 검색 속도 측정
- 결정 기준: 구현 난이도 > 개별 인스턴스 필요 여부 > 검색 속도




 

#### 의사결정 #4: 외부 API vs 자체 모델 서빙

| 후보 | 특징 |
|-----|------|
| **외부 API** | GPT-4o-mini, Claude 3.5 Sonnet 등 |
| **자체 서버** | Llama-3.1-8B, Qwen2.5-7B 등 |

##### 핵심 성능지표 및 검증 방법

1. 확장성: 요청 증가 핸들링 여부
2. 커스터마이징 가능성: 파인튜닝 가능성
3. 응답 품질: 블라인드 평가 또는 LLM 기반 자동 평가
4. **비용**:
<details> 
<summary>모델 서빙 방식 비교 수식</summary>

**비용 계산 가정**:
- 월 사용자: $U$
- 사용자당 월 추천 요청: $R$
- 총 요청: $N = U \times R$
- 평균 토큰: 입력 $T_{in}$ + 출력 $T_{out}$

**1. 외부 API 비용 (선형 증가)**:
$$C_{API} = N \times [T_{in} \times P_{in} + T_{out} \times P_{out}]$$

**2. 자체 서버 LLM 비용 (단계적 증가)**:
$$C_{server} = \frac{N}{\text{RPH} \times \alpha} \times P_{GPU}$$

여기서:
- $N$: 월 총 요청 수
- $T_{in}, T_{out}$: 입력/출력 토큰 수
- $P_{in}, P_{out}$: 토큰당 단가
- $\text{RPH}$: 시간당 처리 요청 수
- $\alpha \in [0.6, 0.85]$: 실제 처리량 보정계수
- $P_{GPU}$: GPU 시간당 비용
</details>

##### 의사결정 계획
- 다양한 트래픽 시나리오별 비용 시뮬레이션 및 손익분기점 계산
- **시각화**: 트래픽 vs 비용 그래프 (손익분기점 표시)




#### 의사결정 #5: sLLM 모델 비교

| 후보 | 파라미터 | 컨텍스트 | VRAM (FP16) | 특징 |
|-----|---------|---------|------------|------|
| **Llama-3.1-8B** | 8B | 8k | ~16GB | 범용, 안정적 |
| **Qwen2.5-7B** | 7B | 32k | ~14GB | 한국어 우수 |
| **Mistral-7B** | 7B | 32k | ~14GB | 긴 컨텍스트 |

##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 달성 목표 | 우선순위 |
|-----|-----|-------------|--------|--------|
| **E2E Latency** | 전체 응답 시간 | 요청 시작~종료 시간 | 사용자 허용 시간 | 🔴 필수 |
| **TTFT** | 첫 토큰 생성 시간 | Streaming 첫 토큰까지 | 체감 반응성 목표 | 🟠 권장 |
| **TPS** | 초당 생성 토큰 수 | $\frac{\text{output tokens}}{\text{generation time}}$ | 실시간성 목표 | 🟡 선택 |
| **Throughput** | 초당 처리 요청 수 | 부하 테스트 측정 | 동시 사용자 목표 | 🔴 필수 |
| **VRAM Usage** | GPU 메모리 사용량 | 메모리 프로파일링 | GPU 용량 내 | 🔴 필수 |
| **비용/요청** | 요청당 평균 비용 | $\frac{\text{GPU time} \times \text{GPU cost}}{\text{requests}}$ | 운영 예산 내 | 🔴 필수 |
| **응답 품질** | 추천 적절성 | 수동 또는 LLM 평가 | 사용자 만족 수준 | 🔴 필수 |

<details>
<summary>약어 정리</summary>

- TTFT: Time To First Token
- TPS: Tokens Per Second
- E2E: End-to-End
</details>

##### 의사결정 계획
- 후보 모델별 Latency/VRAM/품질/비용 동시 측정 및 종합 평가
- **시각화**: Radar chart (품질, Latency, VRAM, 비용)



#### 의사결정 작업 계획 (총 5일)
| 순서 | 의사결정 항목 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|------------|---------|---------|-------------|
| 1 | 임베딩 모델 선택 | 2개 모델 속도/품질/메모리 측정 | 0.5일 | 속도-품질 scatter plot 완성 |
| 2 | VectorDB 선택 | ChromaDB 설치 및 검색 속도 측정 | 0.5일 | 100회 쿼리 평균 latency <10ms |
| 3 | 임베딩 전략 | 3가지 전략 구현 및 E2E 비교 | 1일 | 전략별 응답 시간 테이블 작성 |
| 4 | API vs 자체 서버 | 비용 시뮬레이션 및 손익분기점 계산 | 1일 | 트래픽-비용 그래프 + 의사결정 |
| 5 | sLLM 모델 비교 | 3개 모델 전체 지표 측정 및 종합 평가 | 2일 | Radar chart + 최종 모델 선정 |







### 2-2. 최적화: LLM 추론 소요 시간

#### 최적화 대상 기능

| 처리 단계 | 주요 연산 | 현재 병목 |
|---------|---------|---------|
| 모델 로드 | 가중치 GPU 메모리 적재 | VRAM 부족 → 배치 크기 제한 |
| Forward Pass | Self-Attention (n²), FFN (n·d²) | 긴 시퀀스 처리 시 지연 급증 |
| 토큰 생성 | Autoregressive 디코딩 | 매 토큰마다 전체 레이어 재계산 |
| 요청 처리 | 순차적 단일 요청 처리 | GPU 유휴, 동시 요청 대기 |



#### 핵심 병목 원인 및 최적화 방법

| 병목 요소 | 우선순위 | 최적화 방법 | 영향 지표 | 검증 방법 |
|---------|--------|---------|----------|--------|
| **LLM 모델 크기** (FP16/FP32 가중치) | 🔴 최우선 | **Quantization (INT8/INT4)**: 가중치를 8bit/4bit 정수로 변환 | VRAM 사용량 (GB) | `torch.cuda.memory_allocated() / 1024**3` |
| | | | 최대 배치 크기 | `max_batch = (total_vram - model_vram) / per_sample_vram` |
| **Attention Score 행렬** (n×n) | 🔴 최우선 | **FlashAttention2**: 타일 기반 메모리 재사용으로 HBM 접근 최소화 | E2E Latency (ms) | `(t_end - t_start) × 1000` (입력 길이별 측정) |
| | | | 메모리 대역폭 (GB/s) | `(seq_len² × hidden_dim × 4) / (t_end - t_start)` |
| **전체 Transformer 레이어 재계산** | 🟠 높음 | **KV-Cache**: Key/Value 텐서 캐싱 | TPOT (ms/token) | `(t_total - t_first_token) / (n_tokens - 1) × 1000` |
| | | | 연산량 (FLOPs/token) | `2 × n_params × (len_input + len_output)` (캐시 적용 시 `len_input` 항 제거) |
| **배치 미활용** (순차 처리) | 🟠 높음 | **vLLM Dynamic Batching**: 길이가 다른 요청 동적 묶음 | Throughput (req/s) | `n_success / (t_end - t_start)` |
| | | | Queuing Time (ms) | `(t_process_start - t_request_arrival) × 1000` |
| | | | GPU Utilization (%) | `nvidia-smi dmon -s u -c 1` 출력의 `sm` 컬럼 |



<details>
<summary><b>최적화 적용 계획 1. 모델 크기 최적화 (Quantization)</b></summary>

**측정 지표**
- **VRAM 사용량 비교**: `FP16 vs. INT8`
  - 측정: 모델 로드 직후 `nvidia-smi` 출력 확인
  - 목표: 50% 이상 절감 확인

- **품질 저하 허용 범위**: Perplexity, BLEU, ROUGE 등
  - 계산: `(score_quantized / score_baseline) × 100 ≥ 95`
  - 목표: 5% 이내 성능 유지

- **Throughput 향상**
  - 측정: 동일 시간 내 처리 가능한 동시 요청 수
  - 계산: `(batch_optimized / batch_baseline - 1) × 100`

**최적화 비교 실험 설계**
1. FP16, INT8 모델 각각 로드하여 `nvidia-smi` 메모리 확인
2. 10개 샘플 질문으로 응답 생성
3. VRAM 피크 메모리, 최대 배치 크기, 품질 메트릭 측정
4. Trade-off 분석: `메모리_절감률 vs. 품질_저하율`

</details>


<details>
<summary><b>최적화 적용 계획 2. Attention 연산 최적화 (FlashAttention2)</b></summary>

**측정 지표**
- **입력 길이별 Latency 증가율**
  - 측정: 시퀀스 길이 [512, 2048] 각각 3회 추론
  - 계산: `증가율 = (latency_2048 - latency_512) / latency_512 × 100`
  - 계산: `평균_latency = Σ(t_end_i - t_start_i) / 3`
  - 목표: O(n²) → O(n log n) 수준으로 개선

**최적화 비교 실험 설계**
1. Standard Attention vs. FlashAttention2 구현 준비
2. 입력 길이 512/2048로 각 3회씩 측정
3. 결과 기록: 각 구간별 Latency, VRAM, GPU Utilization 로깅
4. 복잡도 그래프 플롯: `log(latency) vs. log(seq_len)` → 기울기 2 → 1로 감소 확인
5. `길이별 평균 시간 테이블` 작성

</details>


<details>
<summary><b>최적화 적용 계획 3. 토큰 생성 최적화 (KV-Cache)</b></summary>

**측정 지표**
- **TPOT 비교 (Cache 미적용 vs. 적용)**
  - 측정: 출력 길이 [50, 100, 200, 500] 토큰별 10회 반복
  - 계산: `TPOT = Σ((t_end_i - t_start_i) - t_first_token_i) / (n_tokens - 1) × 1000` (첫 토큰 제외)
  - 목표: 40% 이상 단축

- **출력 길이에 따른 선형성 검증**
  - Cache 미적용: `t_total ≈ a × (len_output)²` (O(n²) 특성)
  - Cache 적용: `t_total ≈ t_first + b × len_output` (O(n) 특성)
  - 회귀 분석으로 차수 변화 확인

**최적화 비교 실험 설계**
1. KV-Cache 비활성화/활성화 모드로 각각 추론
2. 동일 프롬프트에서 출력 길이만 변경 (max_tokens 조절)
3. 각 토큰 생성 시점별 타임스탬프 기록: `t_i = time.time()`
4. TPOT 분포 시각화: 박스 플롯으로 분산 감소 확인

</details>


<details>
<summary><b>최적화 적용 계획 4. 처리량 최적화 (vLLM Dynamic Batching)</b></summary>

**측정 지표**
- **Throughput 증가율**
  - 측정: 동시 요청 [1, 5, 10]개
  - 계산: `Throughput = n_success / (t_end - t_start)`
  - 목표: 2배 이상 향상

- **GPU 활용률 안정화**
  - 측정: `nvidia-smi dmon -s u -c N` (N초 간격 모니터링)
  - 계산: `평균_util = Σ(gpu_util_t) / n_samples`
  - 목표: 30% → 70% 이상 개선

**최적화 비교 실험 설계**
1. 순차 처리 서버 vs. vLLM 서버 각각 구동
2. Locust / Python 스크립트로 동시 요청 전송 (threading 사용 - 동시 사용자 10명, 30초간 지속 요청)
3. 각 케이스별 전체 소요 시간, Throughput, GPU 메트릭 수집
4. P50/P95/P99 Latency 비교 테이블 작성: `percentile([t_1, ..., t_n], [50, 95, 99])`

</details>



#### 최적화 작업 계획 (총 4일)
| 순서 | 병목 요소 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|---------|---------|---------|-------------|
| 1 | 모델 크기 | INT8 Quantization 적용 | 1일 | VRAM -50%, 품질 육안 확인 |
| 2 | 레이어 재계산 | KV-Cache 활성화 | 0.5일 | TPOT -40% 측정 |
| 3 | Attention O(n²) | FlashAttention2 설치 | 1일 | 긴 입력 -30% 단축 |
| 4 | 배치 미활용 | vLLM 서버 구축 | 1.5일 | Throughput +2배 |





---





## 2. 기능 2: CV 포즈 추정 서비스 분석

<details>
<summary>[참고] CV 포즈 추정 서비스 기능 흐름도</summary>

[아키텍처 설계서 wiki 바로가기](https://github.com/100-hours-a-week/1-team-one-wiki/wiki/%5BAI%5D-AI-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)

```
[사용자 웹캠]
    ↓ 30 FPS
[프레임 캡처]
    ↓
┌─────────────────────┐
│ 의사결정: 처리 위치  │
├─────────────────────┤
│ Option A: Client    │  [브라우저에서 직접 추론]
│ Option B: Server    │  [프레임 전송 → 서버 추론]
└─────────────────────┘
    ↓
[포즈 추정 모델]
    ↓ 17 keypoints
[자세 평가 로직]
    ↓
[점수 계산 & 피드백]
    ↓
[실시간 시각화]
```
</details>


## 2. 기능 2: CV 포즈 추정 서비스 분석

<details>
<summary>[참고] CV 포즈 추정 서비스 기능 흐름도</summary>

[아키텍처 설계서 wiki 바로가기](https://github.com/100-hours-a-week/1-team-one-wiki/wiki/%5BAI%5D-AI-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)

```
[사용자 웹캠]
    ↓ 30 FPS
[프레임 캡처]
    ↓
┌─────────────────────┐
│ 의사결정: 처리 위치  │
├─────────────────────┤
│ Option A: Client    │  [브라우저에서 직접 추론]
│ Option B: Server    │  [프레임 전송 → 서버 추론]
└─────────────────────┘
    ↓
[포즈 추정 모델]
    ↓ 17 keypoints
[자세 평가 로직]
    ↓
[점수 계산 & 피드백]
    ↓
[실시간 시각화]
```
</details>

<br>










### 2-1. 의사결정: 핵심 아키텍처 선택


#### 의사결정 #1: 추론 처리 위치 (Client vs Server)

- **비교 대상**: Client(FE)에서 추론 처리 | Server(BE)에서 추론 처리

##### 핵심 성능지표 및 검증 방법

| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|-------------|--------|
| **FPS** | 초당 처리 프레임 수 | `frames / elapsed_time` | 🔴 필수 |
| **추론 지연** | 단일 프레임 처리 시간 | `(t_end - t_start) × 1000` (ms 단위) | 🔴 필수 |
| **네트워크 비용/트래픽** | 월 데이터 전송 비용 | `frames × image_size × cost_per_GB` | 🟠 중요 (Server) |
| **프라이버시** | 데이터 외부 전송 여부 | 정성 평가 | 🟠 중요 |
| **확장성** | 동시 사용자 처리 능력 | 정성 평가 | 🟡 선택 |

*FPS: Frames Per Second (초당 프레임 수)


##### 의사결정 계획
- Client/Server 각각 FPS 및 지연 시간 측정
- **시각화**:
  - 디바이스별 FPS 비교 (bar chart)
  - 트래픽 vs 비용 (line chart)




#### 의사결정 #2: 포즈 추정 모델 선택

- **비교 대상**: MediaPipe Pose | YOLOv11n-pose

##### 핵심 성능지표 및 검증 방법

| 주요 성능 | 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|---------|-----|-----|-------------|--------|
| **추론 속도** | **FPS** | 초당 처리 프레임 수 | `frames / elapsed_time` | 🔴 필수 |
| **정확도** | **PCK@0.5** | Keypoint 정확도 | GT 대비 임계값 내 비율<br>임계값 = torso diameter × 0.5<br>COCO 벤치마크 데이터셋 사용 | 🔴 필수 |
| **네트워크 효율** | **모델 크기** | 다운로드 크기 (모델 로드 시간에 영향) | 모델 파일 크기 (MB) | 🟠 중요 |
| **웹 지원** | **브라우저 호환성** | 주요 브라우저 지원 여부 | 정성 평가 | 🟠 중요 |
| **모델 튜닝** | **파인튜닝 가능성** | 모델 가중치 수정 가능 여부 | 정성 평가 (Fine-tuning 가능 여부) | 🟠 중요 |
| **구현 난이도** | **개발 복잡도 / 가능성** | 통합 및 배포 난이도 | 정성 평가 (라이브러리 지원, 문서화 수준) | 🟡 선택 |

**최적화 여지 비교**:

| 최적화 기법 | 비교 기준 |
|-----------|---------|
| **Quantization** | 가능 여부 (INT8, INT4) |
| **Pruning** | 가능 여부 (채널 제거) |
| **Fine-tuning** | 가능 여부 (운동 특화) |
| **해상도 조정** | 가능 여부 |

<details>
<summary>약어 정리</summary>

- **FPS**: Frames Per Second (초당 프레임 수)
- **PCK**: Percentage of Correct Keypoints (정확한 키포인트 비율)
  - PCK@0.5: 임계값 = torso diameter × 0.5
- **GT**: Ground Truth (정답 데이터)
- **WASM**: WebAssembly (웹 어셈블리)
- **ONNX**: Open Neural Network Exchange (오픈 신경망 교환 포맷)
</details>

##### 의사결정 계획
- 후보 모델별 속도/정확도/크기 동시 측정 및 종합 평가
- **시각화**:
  - Radar chart (정확도, FPS, 크기)
  - FPS 비교 grouped bar chart
  - 모델별 PCK 비교 bar chart




#### 의사결정 #3: YOLO Export 방법 (YOLO 선택 시)

**비교 대상**: ONNX Runtime | TensorFlow.js | WebGL (Custom) | WASM (ONNXRuntime-web)

##### 핵심 성능지표 및 검증 방법

| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|-------------|--------|
| **평균 추론 시간** | 안정화된 추론 속도 | `Σ(t_end_i - t_start_i) / 100` (ms) | 🔴 필수 |
| **로딩 시간** | 모델 다운로드 + 파싱 | `(t_loaded - t_start) × 1000` (ms) | 🟠 중요 |
| **첫 추론 시간** | 워밍업 시간 | `(t_first_end - t_first_start) × 1000` (ms) | 🟡 선택 |
| **메모리 사용량** | 브라우저 메모리 | `usedJSHeapSize / (1024 × 1024)` (MB) | 🟡 선택 |
| **파일 크기** | Export 포맷별 모델 크기 | 파일 크기 (MB) | 🟠 중요 |
| **브라우저 호환성** | 주요 브라우저 지원 여부 | 정성 평가 (Chrome, Firefox, Safari, Edge) | 🟠 중요 |
| **구현 복잡도** | 통합 및 배포 난이도 | 정성 평가 (라이브러리 지원, 문서화 수준) | 🟡 선택 |

<details>
<summary>약어 정리</summary>

- **ONNX**: Open Neural Network Exchange
- **WASM**: WebAssembly
- **WebGL**: Web Graphics Library (웹 그래픽 라이브러리)
</details>

##### 의사결정 계획
- Export 방법별 로딩 시간, 첫 추론 시간, 평균 추론 시간, 메모리 사용량 측정
- **시각화**: Export 방법별 속도/크기 비교 bar chart




#### 의사결정 작업 계획 (총 3일)

| 순서 | 의사결정 항목 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|------------|---------|---------|-------------|
| 1 | 추론 처리 위치 | Client/Server FPS 및 지연 시간 측정 | 0.5일 | 디바이스별 FPS 비교 차트 + 비용 분석 |
| 2 | 포즈 추정 모델 | MediaPipe vs YOLO 성능 비교 | 2일 | Radar chart + 종합 평가 점수 산출 |
| 3 | YOLO Export 방법 | Export 방법별 성능 측정 | 0.5일 | 속도/크기 비교 bar chart |




<br>

---

<br>




### 2-2. 최적화: 추론 성능 향상

#### 최적화 대상 기능

| 처리 단계 | 주요 연산 | 현재 병목 |
|---------|---------|---------|
| 모델 로드 | 모델 파일 다운로드 + 메모리 적재 | 초기 로딩 느림 (> 5초) |
| 추론 (Inference) | CNN Forward Pass | 저사양 디바이스 FPS < 20 |
| 메모리 관리 | 프레임 버퍼 관리 | 장시간 사용 시 느려짐 |
| 브라우저 렌더링 | Canvas 그리기 | 일부 브라우저에서 느림 |

<details>
<summary>약어 정리</summary>

- **CNN**: Convolutional Neural Network (합성곱 신경망)
- **FPS**: Frames Per Second (초당 프레임 수)
</details>




#### 핵심 병목 원인 및 최적화 방법
> * 🔴 (최우선) | 🟠 (중요) | 🟡 (선택)

| 병목 요소 | 우선순위 | 최적화 방법 | 영향 지표 |
|---------|--------|---------|----------|
| **모델 크기** | 🟠 | **Quantization (INT8)**: 가중치 양자화 | 모델 크기<br>로딩 시간 |
| **추론 복잡도** | 🔴 | **해상도 조정**: 입력 이미지 해상도 축소 | FPS<br>정확도 (PCK) |
| **프레임 처리 빈도** | 🟡 | **프레임 스킵**: 매 N 프레임마다 추론 | FPS (체감)<br>사용자 경험 |




#### 최적화 적용 계획

<details>
<summary><b>1. 모델 크기 최적화 (Quantization - YOLO만 해당)</b></summary>

**적용 조건**: YOLO 선택 + 저사양 기기 FPS < 20

**측정 지표**

1. **모델 크기**
   - 계산식: 파일 크기 (MB)
   - 측정: FP32 vs INT8 모델 각각 파일 크기 비교

2. **로딩 시간**
   - 계산식: `performance.now()` (모델 로드 완료까지)
   - 측정: 네트워크 탭에서 다운로드 + 파싱 시간 확인

3. **정확도 (PCK)**
   - 측정: COCO 벤치마크 데이터셋으로 PCK@0.5 계산
   - 계산: `(score_quantized / score_baseline) × 100`

**실험 설계**
1. FP32, INT8 모델 각각 로드하여 파일 크기 및 로딩 시간 측정
2. COCO 벤치마크로 정확도 측정
3. Trade-off 분석: `모델_크기_절감률 vs. 정확도_저하율`

</details>


<details>
<summary><b>2. 추론 속도 최적화 (해상도 조정)</b></summary>

**측정 지표**

1. **FPS**
   - 계산식: `frames / elapsed_time`
   - 측정: 각 해상도별로 100 프레임 처리 시간 측정

2. **정확도 (PCK)**
   - 계산: 해상도별 PCK@0.5 측정

**해상도별 비교 대상**: 640x480 | 480x360 | 320x240

**비교 기준**: 추론 속도 | 정확도 | 사용 시나리오

**실험 설계**
1. 각 해상도별 FPS 및 PCK 측정
2. FPS vs 정확도 scatter plot 작성

</details>


<details>
<summary><b>3. 사용자 경험 최적화 (프레임 스킵)</b></summary>

**측정 지표**

1. **FPS (체감)**
   - 렌더링 FPS: 30 FPS (매 프레임 렌더링)
   - 추론 FPS: 15 FPS (2프레임마다 1회 추론)

2. **사용자 경험**
   - 측정: 주관적 평가 (운동 동작 피드백 지연 체감)

**실험 설계**
1. 프레임 스킵 없음 vs 2프레임마다 추론 비교
2. 사용자 체감 차이 평가

</details>




#### 최적화 작업 계획 (총 2일)

| 순서 | 병목 요소 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|---------|---------|---------|-------------|
| 1 | 모델 크기 | INT8 Quantization 적용 (YOLO) | 0.5일 | 모델 크기/로딩 시간/정확도 측정, Trade-off 그래프 |
| 2 | 추론 복잡도 | 해상도 조정 실험 | 1일 | FPS vs 정확도 scatter plot |
| 3 | 프레임 처리 | 프레임 스킵 적용 및 평가 | 0.5일 | FPS 측정 및 사용자 경험 평가 |
