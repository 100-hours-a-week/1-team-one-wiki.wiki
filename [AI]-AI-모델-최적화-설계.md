# AI 모델 추론 성능 최적화 계획

> 우선순위 구분: 🔴 필수 | 🟠 중요 | 🟡 선택


## 1. 프로젝트 내 AI 기능 개요

본 프로젝트는 두 가지 핵심 AI 기능으로 구성됩니다:

| AI 기능 | 기술 스택 | 실행 위치 | 실시간성 | 최적화 중요도 |
|---------|----------|----------|---------|--------------|
| **기능 1: 운동 루틴 추천** | 추천시스템 (VectorDB) + LLM | 서버 (GPU) | 낮음 | 🔴 |
| **기능 2: 실시간 자세 분석** | CV (포즈 추정) | 클라이언트/서버 결정 필요 | 높음 | 🔴 |

<br><br>
<img alt="Image" src="https://github.com/user-attachments/assets/1366c865-cba1-4dac-90a1-caee1a99a180" />
<br><br>















---
















## 2. 기능 1: 추천시스템+LLM 서비스 분석


<details>
<summary>[참고] 추천시스템+LLM 서비스 기능 흐름도</summary>

[아키텍처 설계서 wiki 바로가기](https://github.com/100-hours-a-week/1-team-one-wiki/wiki/%5BAI%5D-AI-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)

```
[사용자 정보 입력]
    ↓
[CoreBE] → POST /api/routines <------- AI 호출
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

<br>




















### 2-1. 의사결정 항목
<br>

<details>
<summary><b>의사결정 #1: 사용자 임베딩 전략</b></summary>

| 전략 | 설명 | 장점 | 단점 |
|------|------|------|------|
| **실시간 임베딩** | 매 요청마다 임베딩 생성 | 최신 상태 반영 | 추가 지연 발생 |
| **사전 임베딩 (VectorDB)** | 사용자 프로필 등록 시 임베딩 | 빠른 응답 | 프로필 변경 시 재생성 필요 |
| **하이브리드** | 정적 정보는 사전, 동적 정보는 실시간 | 균형 | 구현 복잡도 높음 |

##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|-------------|-------|
| **플래닝 정책** | 사용자 정보 업데이트/운동 루틴 추천 정책 | 정성 평가 | 🔴 |
| **구현 복잡도** | 시스템 복잡도 | 정성 평가 | 🔴 |
| **임베딩 지연** | 임베딩 생성 소요 시간 | $\text{end time} - \text{start time}$ | 🟡 |

##### 의사결정 계획
- **결정 기준**: 플래닝 정책 > 구현 복잡도 > 응답 시간 목표 달성 여부 (실시간성 X)
- **추후 기획 변경 등의 이유로 실시간성 필요하게 될 시**: 3가지 전략별 E2E 응답 시간 비교 측정

</details>











<details>
<summary><b>의사결정 #2: 임베딩 모델 · 구조 선택</b></summary>

| 후보 | 구성 | 설명 |
|-----|-----|-----|
| **단일 bi-encoder** | all-MiniLM-L6-v2 | 경량, 속도 중심 |
| **단일 bi-encoder** | multilingual-e5-small | semantic 표현력 중심 |
| **Two-Tower** | User low-semantic / Item semantic | 역할 분리 구조 |
| **Hybrid** | Item: E5 / User: lightweight embedding | semantic + 안정성 절충 |

---

### 핵심 성능지표 및 검증 방법

| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|-------------|--------|
| **검색 품질** | 추천 정확도 | Precision@K / Hit@K | 🔴 |
| **추천 안정성** | 결과 일관성 | Top-K overlap (Jaccard) | 🔴 |
| **Latency** | 추론·검색 지연 | E2E 측정 | 🟡 |
| **메모리 사용량** | 모델 로드 메모리 | 메모리 프로파일링 | 🟡 |
| **LLM 입력 특성** | 입력 길이/중복률 | 토큰 수, 중복률 | 🟡 |

---

### 실험 방법 / 과정
1. 동일한 사용자 조건 세트 정의 (설문 기반 상태)
2. 각 후보별 Top-K 운동 추천 수행
3. 검색 품질·추천 안정성·Latency·메모리·LLM 입력 특성 동시 측정
4. 모델 성능과 구조적 효과를 분리하여 해석

---

### 주요 시각화
- Precision@K 비교 Bar Chart
- Top-K 결과 안정성 Scatter Plot

---

### 결정 기준 (키워드)
- **품질–안정성 균형**
- **User–Item 역할 분리 효과**
- **LLM 입력 안정성**

---

### 평가 방법 차이 정리

- **모델 성능 비교 (MiniLM vs E5)**  
  - 동일한 입력·구조에서 encoder 자체의 semantic 표현력과 효율 비교  
  - 주 평가 포인트: 검색 품질, Latency, 메모리

- **구조 비교 (Two-Tower vs Hybrid)**  
  - embedding 분리 방식에 따른 추천 안정성·LLM 연계 효과 평가  
  - 주 평가 포인트: Top-K 안정성, User embedding drift, LLM 입력 특성

</details>












<details>
<summary><b>의사결정 #3: VectorDB 선택</b></summary>

| 후보 | 특징 | 고려사항 |
|------|------|----------|
| **ChromaDB** | 경량, Python 친화적 | 초기 MVP 적합 |
| **Pinecone** | 클라우드 관리형 | 비용, Vendor lock-in |
| **Weaviate** | 오픈소스, 확장성 | 인프라 복잡도 |

##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 달성 목표 | 우선순위 |
|-----|-----|-------------|--------|--------|
| **검색 속도** | Top-K 검색 소요 시간 | 쿼리 응답 시간 측정<br>$\text{end time} - \text{start time}$ | E2E 목표 내 | 🔴 |
| **메모리 사용량** | DB 로드 시 메모리 | 메모리 프로파일링 | 서버 용량 내 | 🟠 |

##### 의사결정 계획
- **결정 기준**: 구현 난이도 > 개별 인스턴스 필요 여부 > 검색 속도
- **후보 DB 테스트**: ChromeDB 검색 속도 측정

</details>












<details>
<summary><b>의사결정 #4: 외부 API vs 자체 모델 서빙</b></summary>

| 후보 | 특징 |
|-----|------|
| **외부 API** | GPT-4o-mini, Claude 3.5 Sonnet 등 |
| **자체 서버** | Llama-3.1-8B, Qwen2.5-7B 등 |

##### 핵심 성능지표 및 검증 방법

1. 확장성: 요청 증가 핸들링 여부
2. 커스터마이징 가능성: 파인튜닝 가능성
3. 응답 품질: 블라인드 평가 또는 LLM 기반 자동 평가
4. **비용 (크레딧 제약 조건 고려)**:
<details>
<summary>모델 서빙 방식 비교 수식</summary>

<br>

================================================================

**비용 계산 가정**:
- 월 사용자: $U$
- 사용자당 월 추천 요청: $R$
- 총 요청: $N = U \times R$
- 평균 토큰: 입력 $T_{in}$ + 출력 $T_{out}$

**1. 외부 API 비용 (선형 증가)**:
$$C_{API} = N \times [T_{in} \times P_{in} + T_{out} \times P_{out}]$$

**2. 자체 서버 LLM 비용**:

**2-1. 서버리스 방식 (사용량 기반 과금)**:
$$C_{serverless} = \frac{N}{\text{RPH} \times \alpha} \times P_{GPU/hour}$$

여기서:
- $\frac{N}{\text{RPH} \times \alpha}$ = 실제 GPU 사용 시간 (hours)
- $P_{GPU/hour}$: GPU 시간당 비용
- 예시: Runpod Serverless, AWS Lambda

**2-2. 온디맨드 방식 (인스턴스 구동 시간 기반)**:
$$C_{ondemand} = T_{운영} \times P_{GPU/hour}$$

여기서:
- $T_{운영}$: 월 총 인스턴스 구동 시간 (hours)
- 요청이 없어도 켜져있으면 과금
- 예시: AWS EC2 On-Demand, GCP Compute Engine

**2-3. 전용 서버 방식 (월 고정 요금)**:
$$C_{dedicated} = P_{monthly}$$

여기서:
- $P_{monthly}$: 월 고정 요금 (트래픽 무관)
- 예시: Runpod Pods (월 약정)

**공통 파라미터**:
- $N$: 월 총 요청 수
- $T_{in}, T_{out}$: 입력/출력 토큰 수
- $P_{in}, P_{out}$: 토큰당 단가
- $\text{RPH}$: 시간당 처리 요청 수
- $\alpha \in [0.6, 0.85]$: 실제 처리량 보정계수

**사용 가능 크레딧 한도**:
- 외부 API: ₩0 (사용 불가)
- GCP: $100
- AWS: ₩1,000,000
- Runpod: ₩300,000

================================================================
<br>
</details>

##### 의사결정 계획
- **플랫폼X서버별 비용 산정**: 각 플랫폼(GCP, AWS, Runpod) × 서빙 방식(서버리스, 온디맨드, 전용)별 비용 시뮬레이션
- **크레딧 한도 기반 가능 트래픽 비교**: 각 조합에 대해 크레딧 한도 내에서 지원 가능한 최대 사용자 수 및 요청 수 계산
- **트래픽 기반 비용 추정**: 트래픽 시나리오별(저/중/고) 각 방식의 비용 효율성 비교
- **시각화**:
  - 트래픽 vs 비용 그래프 (방식별 비용 곡선 비교)
  - 크레딧 한도선 표시 및 각 방식의 최대 처리 가능 요청 수 표기

</details>

<details>
<summary><b>의사결정 #5: sLLM 모델 비교</b></summary>

| 후보 | 파라미터 | 컨텍스트 | VRAM (FP16) | 특징 |
|-----|---------|---------|------------|------|
| **Llama-3.1-8B** | 8B | 8k | ~16GB | 범용, 안정적 |
| **Qwen2.5-7B** | 7B | 32k | ~14GB | 한국어 우수 |
| **Mistral-7B** | 7B | 32k | ~14GB | 긴 컨텍스트 |

##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|------------|--------|
| **E2E Latency** | 전체 응답 시간 | 요청 후 출력까지의 소요 시간<br>$\text{end time} - \text{start time}$ | 🔴 (사용자 경험) |
| **Throughput** | 초당 처리 요청 수 | 부하 테스트 측정 | 🔴 (크레딧 효율) |
| **VRAM Usage** | GPU 메모리 사용량 | 메모리 프로파일링 | 🔴 (인프라 제약) |
| **비용/요청** | 요청당 평균 비용 | $\frac{\text{GPU time} \times \text{GPU cost}}{\text{requests}}$ | 🔴 (크레딧 효율) |
| **응답 품질** | 추천 적절성 | 수동 또는 LLM 평가 | 🔴 (서비스 품질) |
| **TPOT** | 토큰당 생성 시간 | $\frac{\text{generation time}}{\text{output tokens}}$ | 🟠 (비용 분석용) |
| **TPS** | 초당 토큰 생성 수 | $\frac{\text{output tokens}}{\text{generation time}}$ | 🟡 (TPOT의 역수) |
| **TTFT** | 첫 토큰 생성 시간 | 첫 토큰 생성까지의 소요 시간 | 🟡 (Non-streaming) |

<details>
<summary>약어 정리</summary>

- E2E: End-to-End (전체 응답 시간)
- TPOT: Time Per Output Token (토큰당 생성 시간, TPOT = 1/TPS)
- TPS: Tokens Per Second (초당 토큰 생성 수, TPS = 1/TPOT)
- TTFT: Time To First Token (스트리밍 방식에서만 의미 있음)

**참고**: TPOT와 TPS는 같은 지표의 다른 표현 (역수 관계)
</details>

##### 의사결정 계획
- **모델별 지표 실험**: 후보 모델별 Latency/VRAM/품질/비용 동시 측정 및 종합 평가
- **시각화**: Radar chart (품질, Latency, VRAM, 비용)

</details>

<br>

#### 의사결정 작업 계획 (총 5일)
| 순서 | 의사결정 항목 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|------------|---------|---------|-------------|
| 1 | 플랫폼×서빙 방식 (의사결정 #4) | 각 조합별 비용 시뮬레이션 및 크레딧 한도 내 최대 처리량 계산 | 1일 | 트래픽-비용 그래프 + 크레딧 한도선 시각화 |
| 2 | sLLM 모델 비교 (의사결정 #5) | 3개 모델 Latency/VRAM/품질/비용 측정 | 2일 | Radar chart + 최종 모델 선정 근거 문서화 |
| 3 | 임베딩 모델 선택 (의사결정 #2) | 2개 모델 속도/품질/메모리 측정 | 0.5일 | 속도-품질 scatter plot 완성 |
| 4 | VectorDB 선택 (의사결정 #3) | ChromaDB 검색 속도 측정 | 0.5일 | 100회 쿼리 평균 latency 측정 완료 |
| 5 | 임베딩 전략 (의사결정 #1) | 3가지 전략별 E2E 응답 시간 비교 | 1일 | 전략별 응답 시간 비교 테이블 작성 |





<br>
<br>




### 2-2. 최적화: LLM 추론 소요 시간

#### 최적화 대상 기능

| 처리 단계 | 주요 연산 | 현재 병목 |
|---------|---------|---------|
| 모델 로드 | 가중치 GPU 메모리 적재 | VRAM 부족 → 배치 크기 제한 |
| Forward Pass | Self-Attention (n²), FFN (n·d²) | 긴 시퀀스 처리 시 지연 급증 |
| 토큰 생성 | Autoregressive 디코딩 | 매 토큰마다 전체 레이어 재계산 |
| 요청 처리 | 순차적 단일 요청 처리 | GPU 유휴, 동시 요청 대기 |

<br>

#### 핵심 병목 원인 및 최적화 방법
> **우선순위 설정 기준**: 긴 입력/출력 시퀀스 + Non-streaming + 크레딧 제약 환경

| 병목 요소 | 최적화 방법 | 영향 지표 | 우선순위 |
|---------|---------|----------|--------|
| **LLM 모델 크기** (FP16/FP32 가중치) | **Quantization (INT8/INT4)**: 가중치를 8bit/4bit 정수로 변환 | VRAM 사용량<br>최대 배치 크기 | 🔴 |
| **Attention Score 행렬** (n×n) | **FlashAttention2**: 타일 기반 메모리 재사용으로 HBM 접근 최소화 | E2E Latency (ms)<br>메모리 대역폭 (Attention 연산 시 메모리 처리량) | 🔴 |
| **전체 Transformer 레이어 재계산** | **KV-Cache**: Key/Value 텐서 캐싱 | TPOT (ms/token)<br>Attention Score 행렬 연산량 (FLOPs/token) | 🔴 |
| **배치 미활용** (순차 처리) | **vLLM Dynamic Batching**: 길이가 다른 요청 동적 묶음 | Throughput (req/s)<br>Queuing Time (ms)<br>GPU Utilization (%) | 🟠 |



<br>

#### 최적화 적용 계획

<details>
<summary><b>1. LLM 모델 크기 최적화 (Quantization)</b></summary>

**측정 지표**

1. **VRAM 사용량**
   - 모델 로드 직후 GPU 메모리 사용량 확인
   - 계산식: `torch.cuda.memory_allocated() / 1024**3` (GB 단위)
   - 측정: FP16 vs INT8 모델 각각 `nvidia-smi` 출력으로 비교
   - **비용 영향**: VRAM 절감 → 더 큰 배치 처리 가능 → 크레딧당 처리 요청 수 ↑

2. **품질 저하 허용 범위**
   - 측정: Perplexity 또는 육안 평가
   - 계산: `(score_quantized / score_baseline) × 100`

**실험 설계**
1. FP16, INT8 모델 각각 로드하여 `nvidia-smi` 메모리 확인
2. 샘플 질문으로 응답 생성 및 품질 메트릭 측정
3. Trade-off 분석: `메모리_절감률 vs. 품질_저하율`

</details>


<details>
<summary><b>2. Attention 연산 최적화 (FlashAttention2)</b></summary>

**측정 지표**

1. **E2E Latency**
   - 요청 시작부터 출력 완료까지의 전체 소요 시간
   - 계산식: `(t_end - t_start) × 1000` (ms 단위)
   - 측정: 시퀀스 길이 [512, 2048] 각각 3회 추론
   - 계산: `평균_latency = Σ(t_end_i - t_start_i) / 3`
   - **비용 영향**: E2E Latency ↓ → GPU 사용 시간 ↓ (서버리스 방식에서 비용 직결, 긴 입력 처리 시간 단축)

2. **입력 길이별 Latency 증가율**
   - 계산: `증가율 = (latency_2048 - latency_512) / latency_512 × 100`

**실험 설계**
1. Standard Attention vs. FlashAttention2 구현 준비
2. 입력 길이 512/2048로 각 3회씩 측정
3. 결과 기록: Latency, VRAM 로깅

</details>


<details>
<summary><b>3. 토큰 생성 최적화 (KV-Cache)</b></summary>

**측정 지표**

1. **Attention Score 행렬 연산량**
   - 토큰 생성 시 필요한 FLOPs 계산
   - 계산식: `2 × n_params × (len_input + len_output)`
   - KV-Cache 적용 시: `len_input` 항 제거 (캐시된 부분 재계산 불필요)

2. **TPOT (Time Per Output Token)**
   - 출력 토큰 하나당 생성 시간
   - 계산식: `(t_total - t_first_token) / (n_tokens - 1) × 1000` (ms/token)
   - 측정: 출력 길이 [100, 500] 토큰별 3회 측정
   - **비용 영향**: 긴 출력 시퀀스에서 총 GPU 시간 = TPOT × 출력 토큰 수
   - KV-Cache 활성화/비활성화 상태에서 각각 측정하여 비용 절감 효과 확인

3. **출력 길이에 따른 선형성 검증**
   - Cache 미적용: `t_total ≈ a × (len_output)²` (O(n²) 특성)
   - Cache 적용: `t_total ≈ t_first + b × len_output` (O(n) 특성)

**실험 설계**
1. KV-Cache 비활성화/활성화 모드로 각각 추론
2. 동일 프롬프트에서 출력 길이만 변경 (max_tokens 조절)
3. 각 토큰 생성 시점별 타임스탬프 기록
4. TPOT 분포 시각화: 박스 플롯으로 분산 감소 확인

</details>


<details>
<summary><b>4. 처리량 최적화 (vLLM Dynamic Batching)</b></summary>

**측정 지표**

1. **Throughput**
   - 단위 시간당 처리 가능한 요청 수
   - 계산식: `n_success / (t_end - t_start)` (req/s)
   - 측정: 동시 요청 [1, 5, 10]개 시나리오별 측정
   - **비용 영향**: Throughput ↑ → 동일 시간 내 더 많은 요청 처리 → 크레딧 효율 ↑

2. **Queuing Time**
   - 요청 도착부터 처리 시작까지의 대기 시간
   - 계산식: `(t_process_start - t_request_arrival) × 1000` (ms)
   - **비용 영향**: Queuing Time ↓ → GPU 유휴 시간 감소 → 온디맨드/전용 서버에서 비용 효율 ↑

3. **GPU 사용률**
   - GPU 연산 유닛 활용도 확인
   - 계산: `평균_util = Σ(gpu_util_t) / n_samples`
   - 측정: `nvidia-smi dmon` 사용
   - **비용 영향**: GPU Utilization ↑ → GPU 활용 극대화 → 온디맨드/전용 서버의 고정 비용을 더 많은 요청으로 분산

**실험 설계**
1. 순차 처리 vs. vLLM 서버 비교
2. Python 스크립트로 동시 요청 전송 (threading 사용)
3. 전체 소요 시간, Throughput, GPU 메트릭 수집

</details>


<br>

#### 최적화 작업 계획 (총 4일)
| 순서 | 병목 요소 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|---------|---------|---------|-------------|
| 1 | 모델 크기 | INT8 Quantization 적용 | 1일 | VRAM 사용량 측정, 품질 평가, Trade-off 그래프 작성 |
| 2 | 레이어 재계산 | KV-Cache 활성화 | 0.5일 | TPOT 측정, 선형성 검증, 박스 플롯 작성 |
| 3 | Attention 연산 | FlashAttention2 설치 | 1일 | E2E Latency 측정, 입력 길이별 증가율 계산 |
| 4 | 배치 미활용 | vLLM 서버 구축 | 1.5일 | Throughput, Queuing Time, GPU 사용률 측정 |







<br>

---

<br>






## 3. 기능 2: CV 포즈 추정 서비스 분석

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
[포즈 추정 모델] <------- AI 호출
    ↓ 17 or 33 keypoints
[자세 평가 로직]
    ↓
[점수 계산 & 피드백]
    ↓
[실시간 시각화]
```
</details>

<br>




### 2-1. 의사결정: 핵심 아키텍처 선택


<details>
<summary><b>의사결정 #1: 추론 처리 위치 (Client vs Server)</b></summary>

- **비교 대상**: Client(FE)에서 추론 처리 | Server(BE)에서 추론 처리

##### 핵심 성능지표 및 검증 방법
| 구분 | 지표 | 정의 | 측정 방법 | 우선순위 |
|-----|-----|-----|---------|--------|
| **성능** | **FPS** | 초당 처리 프레임 수 | `frames / elapsed_time` | 🔴 |
| **성능** | **추론 지연** | 단일 프레임 처리 시간 | `(t_end - t_start) × 1000 (ms)` | 🔴 |
| **네트워크 효율** | **네트워크 비용 / 트래픽** | 월 데이터 전송 비용 | `frames × image_size × cost_per_GB` | 🟠 |
| **프라이버시** | **데이터 외부 전송 여부** | 사용자 데이터 전송 여부 | 정성 평가 | 🟠 |
| **확장성** | **동시 사용자 처리 능력** | 시스템 확장 가능성 | 정성 평가 | 🟡 |

*FPS: Frames Per Second (초당 프레임 수)


##### 의사결정 계획
- Client/Server 각각 FPS 및 지연 시간 측정
- **시각화**:
  - 디바이스별 FPS 비교 (bar chart)
  - 트래픽 vs 비용 (line chart)

</details>

<details>
<summary><b>의사결정 #2: 포즈 추정 모델 선택</b></summary>

- **비교 대상**: MediaPipe Pose | YOLOv11n-pose

##### 핵심 성능지표 및 검증 방법

| 구분 | 지표 | 정의 | 측정 방법 | 우선순위 |
|-----|-----|-----|---------|--------|
| **성능** | **FPS** | 초당 처리 프레임 수 | `frames / elapsed_time` | 🔴 |
| **정확도** | **PCK@0.5** | Keypoint 정확도 | `GT 대비 임계값 내 비율`<br>`임계값 = torso diameter × 0.5 (COCO)` | 🔴 |
| **네트워크 효율** | **모델 크기** | 모델 다운로드 크기 | `모델 파일 크기 (MB)` | 🟠 |
| **웹 지원 환경** | **브라우저 호환성** | 주요 브라우저 지원 여부 | 정성 평가 | 🟠 |
| **모델 튜닝** | **파인튜닝 가능성** | 모델 가중치 수정 가능 여부 | 정성 평가 | 🟠 |
| **구현 난이도** | **개발 복잡도 / 가능성** | 개발 및 통합 복잡도 | 정성 평가 (라이브러리 지원, 문서화 수준) | 🟡 |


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

</details>

<details>
<summary><b>의사결정 #3: YOLO Export 방법 (YOLO 선택 시)</b></summary>

**비교 대상**: ONNX Runtime | TensorFlow.js | WebGL (Custom) | WASM (ONNXRuntime-web)

##### 핵심 성능지표 및 검증 방법

| 구분 | 지표 | 정의 | 측정 방법 | 우선순위 |
|-----|-----|-----|---------|--------|
| **지연 체감** | **평균 추론 시간** | 프레임당 평균 처리 시간 | `Σ(t_end - t_start) / N (ms)` | 🔴 |
| **초기 진입 비용** | **로딩 시간** | 모델 다운로드 및 초기화 시간 | `(t_loaded - t_start) × 1000 (ms)` | 🟠 |
| **배포 효율** | **모델 파일 크기** | 브라우저 다운로드 크기 | `파일 크기 (MB)` | 🟠 |
| **환경 적합성** | **브라우저 호환성** | 주요 브라우저 실행 가능 여부 | 정성 평가 | 🟠 |
| **구현 현실성** | **구현 난이도** | export·연동·디버깅 난이도 | 정성 평가 (라이브러리 지원, 문서화 수준) | 🟡 |

<details>
<summary>약어 정리</summary>

- **ONNX**: Open Neural Network Exchange
- **WASM**: WebAssembly
- **WebGL**: Web Graphics Library (웹 그래픽 라이브러리)
</details>

##### 의사결정 계획
- Export 방법별 평균 추론 시간, 로딩 시간, 메모리 사용량 측정
- **시각화**: Export 방법별 속도/크기 비교 bar chart

</details>

<br>

#### 의사결정 작업 계획 (총 3.5일)

| 순서 | 의사결정 항목 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|------------|---------|---------|-------------|
| 1 | 추론 처리 위치 (의사결정 #1) | Client/Server 각각 FPS, 추론 지연 측정<br>네트워크 트래픽 및 비용 산정 (Server 시나리오) | 0.5일 | Client vs Server FPS 비교 bar chart<br>트래픽-비용 line chart 완성 |
| 2 | 포즈 추정 모델 선택 (의사결정 #2) | MediaPipe vs YOLOv11n-pose<br>FPS, PCK@0.5, 모델 크기, 브라우저 호환성 측정 | 2일 | Radar chart (정확도/FPS/크기)<br>FPS 비교 grouped bar chart<br>PCK 비교 bar chart 완성 |
| 3 | YOLO Export 방법 (의사결정 #3) | 4가지 방법 (ONNX/TF.js/WebGL/WASM)<br>평균 추론 시간, 로딩 시간, 파일 크기 측정 | 1일 | Export 방법별 속도/크기 비교 bar chart<br>브라우저 호환성 매트릭스 작성 |





<br>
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


<br>


#### 핵심 병목 원인 및 최적화 방법
| 병목 요소 | 최적화 방법 | 영향 지표 | 우선순위 |
|---------|---------|----------|--------|
| **추론 복잡도** | **해상도 조정**: 입력 이미지 해상도 축소 | FPS<br>정확도 (PCK) | 🔴 |
| **모델 크기** | **Quantization (INT8)**: 가중치 양자화 | 모델 크기<br>로딩 시간 | 🟠 |
| **프레임 처리 빈도** | **프레임 스킵**: 매 N 프레임마다 추론 | FPS (체감)<br>사용자 경험 | 🟡 |
| **메모리 관리** | **프레임 버퍼 해제**: 사용 완료된 프레임 메모리 즉시 해제 | 메모리 사용량<br>장시간 실행 안정성 | 🟡 |


<br>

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






<details>
<summary><b>4. 메모리 관리 최적화 (프레임 버퍼 해제)</b></summary>

**측정 지표**

1. **메모리 사용량**
   - 계산식: `usedJSHeapSize / (1024 × 1024)` (MB)
   - 측정: 매 프레임 처리 후 메모리 사용량 기록

2. **메모리 증가율**
   - 계산: `(메모리_30분 - 메모리_초기) / 메모리_초기 × 100` (%)
   - 목표: 30분 실행 시 메모리 증가율 < 10%

**실험 설계**
1. 30분간 연속 실행하며 1분마다 메모리 사용량 측정
2. 메모리 사용량 time-series 그래프 작성
3. 메모리 누수 여부 확인 (지속적 증가 vs 일정 유지)

</details>







#### 최적화 작업 계획 (총 2.5일)

| 순서 | 병목 요소 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|---------|---------|---------|-------------|
| 1 | 추론 복잡도 | 3가지 해상도 조정 실험<br>(640×480, 480×360, 320×240) | 1일 | 해상도별 FPS/PCK 측정 완료<br>FPS vs 정확도 scatter plot 작성 |
| 2 | 모델 크기 | INT8 Quantization 적용<br>(YOLO 선택 시만 해당) | 0.5일 | FP32 vs INT8 크기/로딩 시간/정확도 측정<br>Trade-off 그래프 작성 |
| 3 | 프레임 처리 빈도 | 프레임 스킵 간격 실험<br>(스킵 없음 - 1프레임, 2프레임, 3프레임마다 추론) | 0.5일 | 간격별 체감 FPS 측정<br>사용자 경험 평가 완료 |
| 4 | 메모리 관리 | 30분 연속 실행 메모리 모니터링 | 0.5일 | 메모리 사용량 time-series 그래프<br>메모리 증가율 < 10% 확인 |
