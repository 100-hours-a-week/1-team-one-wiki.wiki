# 사용자-운동 Retrieval 추천시스템
**멀티스텝 파이프라인 및 의사결정 & 최적화 전략 설계**



## Table of Contents

- [1. 멀티스텝 파이프라인 & 도구·서비스 통합 구조](#1-멀티스텝-파이프라인--도구서비스-통합-구조)
    - [전체 파이프라인 개요](#전체-파이프라인-개요)
    - [AI 파이프라인 단계별 구조](#ai-파이프라인-단계별-구조)
    - [사용한 모델·도구](#사용한-모델도구)
    - [멀티스텝 구조 도입으로 기대되는 이점과 서비스 요구와의 관련성](#멀티스텝-구조-도입으로-기대되는-이점과-서비스-요구와의-관련성)

- [2. 최적화 설계](#2-최적화-설계)
    - [2-1. 의사결정 항목](#2-1-의사결정-항목)
        - 의사결정 #1: 사용자 임베딩 전략
        - 의사결정 #2: 임베딩 모델 · 구조 선택
        - 의사결정 #3: VectorDB 선택
        - 의사결정 #4: 외부 API vs 자체 모델 서빙
        - 의사결정 #5: sLLM 모델 비교
        - [의사결정 작업 계획](#의사결정-작업-계획-총-55일)

    - [2-2. 최적화: LLM 추론 소요 시간](#2-2-최적화-llm-추론-소요-시간)
        - [최적화 대상 기능](#최적화-대상-기능)
        - [핵심 병목 원인 및 최적화 방법](#핵심-병목-원인-및-최적화-방법)
        - [최적화 적용 계획](#최적화-적용-계획)
            - LLM 모델 크기 최적화
            - 출력 토큰 수 최적화
            - Attention 반복 연산 최적화
            - Top-K 값 최적화
            - 처리량 최적화
            - Attention 연산 최적화
            - [최적화 작업 계획](#최적화-작업-계획-총-4일)







<br>





## 1. 멀티스텝 파이프라인 & 도구·서비스 통합 구조

> 사용자의 단기 의도와 장기 성향을 분리 처리하고, 검색·정렬·설명 책임을 명확히 구분하는 파이프라인 구조를 정의한다.
>
> 각 단계를 독립적으로 설계하여 품질·비용·확장성의 균형을 달성하고, 향후 단계별 개선을 가능하게 한다.

### 전체 파이프라인 개요

> **User Request → Response 까지의 Online Inference Pipeline**
>
> 실시간 추천 응답 생성을 위한 Online Inference 경로만을 기술하며,
> 아이템 임베딩 생성 및 사용자 컨텍스트 벡터 갱신은
> Offline Preprocessing Pipeline으로 분리하여 다루지 않는다.

<img alt="Image" src="https://github.com/user-attachments/assets/d2c56eaf-0ed5-489a-9769-71e6517de9b6" />






<br>




### AI 파이프라인 단계별 구조

| 단계 | 역할 | 입력 | 출력 |
|------|------|------|------|
| Input | 사용자 상태 수집 | 설문 응답, 세션 메타데이터 | 구조화된 사용자 상태 |
| [0] User Embedding | 현재 사용자 의도 벡터화 | 구조화된 사용자 상태 (현재 세션) | Short-term User Vector |
| [1] Context Load | 장기 사용자 성향 로드 | User ID | Long-term User Vector |
| [2] Vector Merge | 단기/장기 사용자 표현 통합 | Short-term User Vector + Long-term User Vector | Unified User Vector |
| [3] Retrieval | 사용자 벡터 기반 후보 검색 | Unified User Vector | Top-K Candidate Items |
| [4] Reranking | 정책·제약 조건 기반 후보 정렬, 필터링 | Candidate Items + Business Rules | Ranked Candidate List |
| [5] Response Generation | 추천 결과 해석 및 설명 생성 | Ranked Candidates + User Context | Natural Language Response |

- LLM은 `[5] Response Generation` 단계에만 사용하여, 의미 해석과 설명 책임을 집중시키고 전체 시스템 비용과 지연 시간을 통제한다.
- Reranking 단계는 MVP 단계에서는 Rule 기반 로직으로 단순화하며, 실험 결과 및 서비스 요구 증가 시 ML 또는 LLM 기반 방식으로 점진적 고도화를 고려한다.



<br>



### 사용한 모델·도구

| 파이프라인 스텝 | 기술 | 모델·도구·프레임워크 | 선택 이유 |
|----------------|------|---------------------|-----------|
| Input | Client Input Module | 설문 입력 폼, 세션 메타데이터 수집 로직 | |
| [0] User Embedding | Two-Tower Encoder | all-MiniLM-L6-v2 | 단기 사용자 의도 임베딩에 적합 |
| [1] Context Load | User Vector Store | brute-force similarity search | 초기 구조 단순화 |
| [2] Vector Merge | Vector Merge Logic | 단순 가중합 (a * v1 + b * v2) | 실험 기반 가중치 조정 용이 |
| [3] Retrieval | Item Vector Store | Embedded ChromaDB | 임베디드 환경에서 경량 운용 |
| [4] Reranking | Rule-based Logic | 조건 필터링 및 우선순위 규칙 | MVP 단계 단순화 |
| [5] Response Generation | LLM / sLLM | 상용 LLM 또는 내부 서빙 모델 | 설명 품질 확보 |




<br>




### 멀티스텝 구조 도입으로 기대되는 이점과 서비스 요구와의 관련성

#### 1. 우리 서비스 특성
- 사용자의 **현재 상태(세션 기반 의도)** 와 **장기 성향(누적 행동/선호)** 이 동시에 추천 품질에 영향을 미친다.
- 추천 결과는 단순 노출이 아니라, **사용자가 이해 가능한 설명**을 동반해야 한다.
- 초기에는 빠른 MVP 검증이 중요하지만, 이후 **실험 결과에 따라 검색·정렬·설명 로직을 점진적으로 고도화**할 계획이다.
- 서비스 정책, 비즈니스 규칙, 제약 조건이 추천 결과에 명시적으로 반영되어야 한다.


#### 2. 단일 스텝 vs. 멀티스텝 비교
| 우리 서비스 특성 | 단일 스텝으로 설계할 경우 | 멀티스텝으로 설계할 경우 |
|---|---|---|
| 단기 의도 + 장기 성향을 동시에 고려해야 함 | 두 정보가 하나의 블랙박스로 섞여 기여도 분리 어려움 | 단기/장기 사용자 표현을 분리·결합하여 명시적 제어 가능 (가중치 최적화) |
| 추천 결과에 대한 설명 필요 | 설명 로직이 추론 과정과 결합되어 비용·복잡도 증가 | 설명 단계만 분리하여 LLM 사용 범위 최소화 |
| MVP 이후 실험·확장 예정 | 구조 변경 시 전체 파이프라인 재설계 필요 | 특정 단계만 교체·고도화 가능 |
| 정책·제약 조건 반영 필요 | 모델 내부 로직에 의존 → 제어 어려움 | Reranking 단계에서 명시적 제약 적용 가능 |


#### 3. 멀티스텝 도입으로 인한 문제점 고려

| 부작용·단점 | 영향 완화 요인 및 대응 방안 |
|---|---|
| 초기 설계 및 구현 복잡도 증가 | **완화**: MVP 단계에서는 Rule 기반 Reranking과 단순 벡터 결합을 사용하여 단계별 로직을 최소화함 |
| 단계 간 데이터 전달 및 인터페이스 관리 부담 | **완화**: 단계 간 경계를 명확히 정의하고, 입·출력 스키마를 계약 기반으로 관리함으로써 인터페이스 변경 전파 범위를 최소화함 |
| 전체 파이프라인 지연 시간 증가 가능성 | **영향 제한**: 실시간 상호작용이 엄격하게 요구되는 서비스가 아니며, 지연 허용 범위 내에서 동작함<br>**완화**: LLM을 설명 단계에만 제한하고, 검색·정렬은 경량 로직으로 구성하여 지연을 통제함 |
| 과도한 설계로 보일 수 있음 | **영향 제한**: 사용자 상태 복합성·설명 요구·확장 계획을 고려할 때 최소 요구 구조에 해당함 |




<br>

---

<br>



## 2. 최적화 설계

> **우선순위 구분: 🔴 필수 | 🟠 중요 | 🟡 선택**
>
> **우선순위 설정 기준**:
> - 긴 입력/출력 시퀀스
> - Non-streaming
> - 실시간성 X
> - 크레딧 제약 환경 (서버 사용시간 최소화 필요)



### 2-1. 의사결정 항목
<br>

<details>
<summary><b>의사결정 #1: 사용자 임베딩 전략</b></summary>

<br>

| 후보 | 설명 | 장점 | 단점 | DB 필요 여부 |
|-----|-----|-----|----|-----|
| **실시간 임베딩** | 매 요청마다 임베딩 생성 | 최신 상태 반영 | 추가 지연 발생 | ❌ |
| **사전 임베딩** | 사용자 프로필 등록 시 임베딩 | 빠른 응답 | 프로필 변경 시 재생성 필요 | ✅ |
| **하이브리드** | 정적 정보는 사전, 동적 정보는 실시간 | 균형 | 구현 복잡도 높음 | ✅ |

##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|-------------|-------|
| **플래닝 정책** | 사용자 정보 업데이트/운동 루틴 추천 정책 | 리서치 기반 | 🔴 |
| **임베딩 지연** | 임베딩 생성 소요 시간 | $\text{end time} - \text{start time}$ | 🟡 |

##### 의사결정 계획

- **결정 기준 / 우선순위**: 플래닝 정책
- **지표 제외 이유**:
   - 임베딩 지연 - 실시간성 X
   - **추후 기획 변경 등의 이유로 실시간성 필요하게 될 시** 임베딩 지연 고려 - 3가지 전략별 E2E 응답 시간 비교 측정
- **실험 방법**: 후보별 장단점, 특징 비교 분석 후 우리 프로젝트의 플래닝 정책 기반 적절성 판단
- **시각화**: 후보별 장단점, 특징, 우리 프로젝트의 플래닝 정책 기반 적절성 비교 테이블

---
</details>











<details>
<summary><b>의사결정 #2: 임베딩 모델 · 구조 선택</b></summary>

<br>

| 후보 | User Encoder | Item Encoder | 설명 |
|-----|-------------|-------------|-----|
| **단일 bi-encoder** | all-MiniLM-L6-v2 | all-MiniLM-L6-v2 | 경량, 속도 중심 (동일 모델) |
| **단일 bi-encoder** | multilingual-e5-small | multilingual-e5-small | semantic 표현력 중심 (동일 모델) |
| **Two-Tower** | all-MiniLM-L6-v2<br>(Low-semantic) | multilingual-e5-small<br>(High-semantic) | 역할 분리 구조 (각 타워 별개 모델) |


##### 핵심 성능지표 및 검증 방법

| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|-------------|--------|
| **검색 품질** | 추천 정확도 | Precision@K = \|Rel ∩ Rec_K\| / K<br>Hit@K = 𝟙(\|Rel ∩ Rec_K\| > 0) | 🔴 |
| **추천 안정성** | 결과 일관성 | Top-K overlap (Jaccard) = \|A ∩ B\| / \|A ∪ B\| | 🔴 |
| **Latency** | 추론·검색 지연 | E2E = 요청 후 출력까지의 소요 시간<br>$\text{end time} - \text{start time}$ | 🟡 |
| **메모리 사용량** | 모델 로드 메모리 | 메모리 프로파일링 | 🟡 |
| **LLM 입력 특성** | 입력 길이/중복률 | 토큰 수, 중복률 | 🟡 |


##### 의사결정 계획

- **결정 기준 / 우선순위**: 검색 품질 > 추천 안정성
- **지표 제외 이유**:
   - Latency - 실시간성 요구 없음
   - 메모리 사용량 - 현재 후보 모델군은 모두 단일 GPU/CPU 환경에서 수용 가능한 범위 & 운영 단계에서 변경 가능
   - LLM 입력 특성 - 후속 단계(LLM 프롬프트 최적화)에서 독립적으로 개선 가능

- **실험 방법**:
   1. 동일한 사용자 조건 세트 정의 (설문 기반 상태)
   2. 각 후보별 Top-K 운동 추천 수행
   3. 검색 품질·추천 안정성·Latency·메모리·LLM 입력 특성 동시 측정
   4. **모델 효과와 구조 효과를 분리하여 분석**
      - 동일 구조 내 모델 비교 → encoder semantic 표현력·효율 평가
      - 동일 모델 조합 내 구조 비교 → embedding 분리 방식에 따른 안정성·확장성 평가


- **시각화**:
   - Precision@K 비교 Bar Chart (모델 성능 중심)
   - Top-K 결과 안정성 Scatter Plot (구조 영향 중심)
   - 모델/구조별 성능 비교 테이블 (종합 의사결정용)

---
</details>












<details>
<summary><b>의사결정 #3: VectorDB 선택</b></summary>

<br>

| 후보 | 특징 | 고려사항 |
|------|------|----------|
| **ChromaDB** | 경량, Python 친화적 | 초기 MVP 적합 |
| **Pinecone** | 클라우드 관리형 | 비용, Vendor lock-in |
| **Weaviate** | 오픈소스, 확장성 | 인프라 복잡도 |


##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|-------------|-------|
| **개별 인스턴스 필요 여부** | VectorDB를 별도 프로세스로 실행해야 하는지 여부 | 각 후보 DB의 배포 모드 조사<br>(embedded vs client-server) | 🔴 |
| **검색 속도** | Top-K 검색 소요 시간 | 쿼리 응답 시간 측정<br>$\text{end time} - \text{start time}$ | 🔴 |
| **메모리 사용량** | DB 로드 시 메모리 | 메모리 프로파일링 | 🟠 |


##### 의사결정 계획

- **결정 기준 / 우선순위**: 개별 인스턴스 필요 여부 > 검색 속도
   - 단기 프로젝트 특성상 인프라 부담을 최소화하고 애플리케이션 내부에서 신속한 반복 실험이 가능한 구성이 중요함

- **지표 제외 이유**:
   - 메모리 사용량 - 현재 데이터 규모 및 임베딩 차원 기준으로 모든 후보가 단일 인스턴스 메모리 한계 내에서 수용 가능

- **실험 방법**:
   1. **배포 모드 조사**: ChromaDB(embedded), Pinecone(cloud), Weaviate(client-server) 각 배포 요구사항 파악
   2. **성능 측정**: 1번에서 결정된 후보 기준으로 검색 속도 측정

- **시각화**: 개별 인스턴스 필요 여부 테이블

---
</details>








<details>
<summary><b>의사결정 #4: 외부 API vs 자체 모델 서빙</b></summary>

<br>

| 후보 | 특징 | 크레딧 한도 |
|-----|------|----------|
| **외부 API** | GPT-4o-mini, Claude 3.5 Sonnet | ₩0 (사용 불가) |
| **자체 서버 (서버리스)** | Runpod Serverless, AWS Lambda | GCP: $100, AWS: ₩1,000,000, Runpod: ₩300,000 |
| **자체 서버 (온디맨드)** | AWS EC2, GCP Compute Engine | 동일 |
| **자체 서버 (전용)** | Runpod Pods (월 약정) | 동일 |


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

- **결정 기준 / 우선순위**: 비용 > 응답 품질 > 커스터마이징 가능성
- **지표 제외 이유**:
   - 확장성 - 두 선택지 모두 수평 확장 가능 & 비실시간 처리 특성상 주요 결정 변수에서 제외됨

- **실험 방법**:
   - **플랫폼X서버별 비용 산정**: 각 플랫폼(GCP, AWS, Runpod) × 서빙 방식(서버리스, 온디맨드, 전용)별 비용 시뮬레이션
   - **크레딧 한도 기반 가능 트래픽 비교**: 각 조합에 대해 크레딧 한도 내에서 지원 가능한 최대 사용자 수 및 요청 수 계산
   - 파인튜닝/커스터마이징 가능 여부 리서치

- **시각화**:
  - 플랫폼 x 서빙방식별 비용 테이블
  - 트래픽 vs 비용 그래프 (방식별 비용 곡선 비교)
   - 크레딧 한도선 표시
   - 각 방식의 최대 처리 가능 요청 수 표기

---
</details>










<details>
<summary><b>의사결정 #5: sLLM 모델 비교</b></summary>

<br>

| 후보 | 파라미터 | 컨텍스트 | VRAM (FP16) | 특징 |
|-----|---------|---------|------------|------|
| **Llama-3.1-8B** | 8B | 8k | ~16GB | 범용, 안정적 |
| **Qwen2.5-7B** | 7B | 32k | ~14GB | 한국어 우수 |
| **Mistral-7B** | 7B | 32k | ~14GB | 긴 컨텍스트 |


##### 핵심 성능지표 및 검증 방법
| 지표 | 정의 | 계산/측정 방법 | 우선순위 |
|-----|-----|------------|--------|
| **E2E Latency** | 전체 응답 시간 | 요청 후 출력까지의 소요 시간<br>$\text{end time} - \text{start time}$ | 🔴 (사용자 경험) |
| **VRAM Usage** | GPU 메모리 사용량 | 메모리 프로파일링 | 🔴 (인프라 제약) |
| **응답 품질** | 추천 적절성 | 샘플 프롬프트 기반 정성 비교 | 🔴 (서비스 품질) |
| **비용/요청** | 요청당 평균 비용 | $\frac{\text{GPU time} \times \text{GPU cost}}{\text{requests}}$<br>`= f(VRAM, Throughput, TPOT, GPU 단가)` | 🔴 (크레딧 효율) |
| **Throughput** | 초당 처리 요청 수 | 부하 테스트 측정 | 🟡 (실시간성 X) |
| **TPOT** | 토큰당 생성 시간 | $\frac{\text{generation time}}{\text{output tokens}}$ | 🟡 (Latency랑 겹침 - 비용 분석용) |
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

- **결정 기준 / 우선순위**: 비용/요청 > E2E Latency > VRAM Usage > 응답 품질
- **지표 제외 이유**:
   - Throughput - 비실시간 처리이며 단일 요청 품질 중심 구조로, 사용자 체감 및 비용 결정력 낮음
   - TPOT - E2E Latency에 직접 반영되는 하위 지표로, 독립 판단 변수로는 중복
   - TPS - TPOT의 역수로 동일 정보 제공, 추가 의사결정 가치 없음
   - TTFT - 스트리밍 미사용(Non-streaming) 구조로 실제 UX 및 비용 영향 미미

- **실험 방법**: 후보 모델별 Latency/VRAM/품질/비용 동시 측정 및 종합 평가
- **시각화**: Radar chart (품질, Latency, VRAM, 비용)

---
</details>








<br>






#### 의사결정 작업 계획 (총 5.5일)
| 순서 | 의사결정 항목 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|--------------|-----------|-----------|----------------|
| 1 | 임베딩 전략 (의사결정 #1) | 3가지 전략별 E2E 응답 시간 비교 | 1일 | 전략별 응답 시간 비교 테이블 작성 |
| 2 | 임베딩 모델·구조 선택 (의사결정 #2) | 4개 후보(단일 MiniLM, 단일 E5, Two-Tower, Hybrid)<br>검색 품질/안정성/Latency/메모리 측정 | 1일 | Precision@K 비교 Bar Chart<br>Top-K 안정성 Scatter Plot<br>성능 비교 테이블 완성 |
| 3 | VectorDB 선택 (의사결정 #3) | ChromaDB 검색 속도 측정 | 0.5일 | 100회 쿼리 평균 latency 측정 완료 |
| 4 | sLLM 모델 비교 (의사결정 #5) | 3개 모델 Latency/VRAM/품질/비용 측정 | 2일 | Radar chart + 최종 모델 선정 근거 문서화 |
| 5 | 플랫폼×서빙 방식 (의사결정 #4) | 각 조합별 비용 시뮬레이션 및 크레딧 한도 내 최대 처리량 계산 | 1일 | 트래픽-비용 그래프 + 크레딧 한도선 시각화 |












<br>
<br>









### 2-2. 최적화: LLM 추론 소요 시간

> 위에서 설계한 파이프라인은 기능적으로 완전하지만, 실제 프로덕션 환경에서는 크레딧 제약 하에서 성능과 비용 효율을 확보해야 한다.
>
> 본 섹션에서는 파이프라인의 주요 병목 지점을 식별하고, 각 단계별 최적화 전략 및 실험 계획을 수립한다.

#### 최적화 대상 기능

| 처리 단계 | 주요 연산 | 현재 병목 |
|---------|---------|---------|
| 모델 로드 | 가중치 GPU 메모리 적재 | VRAM 부족 → 배치 크기 제한 |
| Forward Pass | Self-Attention (n²), FFN (n·d²) | 긴 시퀀스 처리 시 지연 급증 |
| 토큰 생성 | Autoregressive 디코딩 | 매 토큰마다 전체 레이어 재계산 |
| 요청 처리 | 순차적 단일 요청 처리 | GPU 유휴, 동시 요청 대기 |
| 컨텍스트 구성 (Top-K 결과 입력) | 검색 결과 텍스트 결합 및 프롬프트 구성 | Top-K 과다 시 입력 시퀀스 길이 증가 → Attention 비용 증가 |

<br>

#### 핵심 병목 원인 및 최적화 방법

| 병목 요소 | 최적화 방법 | 영향 지표 | 우선순위 |
|---------|---------|----------|--------|
| **LLM 모델 크기** (FP16/FP32 가중치) | **Quantization (INT8/INT4)**: 가중치를 8bit/4bit 정수로 변환 | VRAM 사용량<br>최대 배치 크기 | 🔴 |
| **출력 토큰 수 과다** | Prompt 압축<br>max_tokens 제한<br>요약 단계 분리 | 총 GPU 시간 (ms)<br>총 토큰 수 | 🔴 |
| **Autoregressive Attention 재계산 (Key/Value 반복 연산)** | **KV-Cache**: Key/Value 텐서 캐싱 | TPOT (ms/token)<br>Attention 연산량 | 🔴 |
| **Top-K 과다로 인한 입력 시퀀스 증가** | **Top-K 값 최적화**: Latency 제약 하에서 최소 충분 K 선택 | 입력 토큰 수<br>Self-Attention 연산량 (n²)<br>E2E Latency (ms) | 🔴 |
| **배치 미활용** (순차 처리) | **vLLM Dynamic Batching**: 길이가 다른 요청 동적 묶음 | Throughput (req/s)<br>Queuing Time (ms)<br>GPU Utilization (%) | 🟠 (서버 사용 시간 최적화 - 크레딧 효율 기여) |
| **요청 단위 추론** | **비동기 큐 + 마이크로배치** | GPU Util (%)<br>Req당 GPU 시간 | 🟠 |
| **Attention Score 행렬** (n×n) | **FlashAttention2**: 타일 기반 메모리 재사용 | E2E Latency (ms)<br>메모리 대역폭 | 🟡 (Latency 개선은 있으나 비용 전환 효율 낮음) |




<br>




#### 최적화 적용 계획



<details>
<summary><b>1. LLM 모델 크기 최적화 (Quantization)</b></summary>

<br>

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
3. Trade-off 분석: `메모리 절감률 vs. 품질 저하율`
4. 모델 크기 결정

---
</details>








<details>
<summary><b>2. 출력 토큰 수 최적화</b></summary>

<br>

**측정 지표**

1. **총 출력 토큰 수**
   - 단일 요청에서 생성된 전체 토큰 개수
   - 측정: tokenizer 기반 카운트
   - **비용 영향**: 출력 토큰 수 감소 → GPU 사용 시간 선형 감소

2. **E2E Latency**
   - 요청 시작부터 출력 완료까지의 전체 소요 시간
   - 계산식: `(t_end - t_start) × 1000` (ms)
   - 출력 토큰 수 변화에 따른 Latency 감소 폭 확인

**실험 설계**
1. 동일 입력 프롬프트에서 출력 제어 전략 비교
   - A안: 기본 프롬프트
   - B안: 출력 길이 제한(prompt constraint / max_tokens)
2. 각 전략별 출력 토큰 수, E2E Latency, 응답 정보 유지 점수 측정
   - 응답 정보 유지 점수: LLM-as-a-Judge
      - Information Retention Score (0~5)
      - A: 토큰 제한 없이 생성한 응답 (A안)
      - B: 토큰 제한 / 요약 프롬프트 적용 응답 (B안)
      - `응답 정보 손실률 = 1 - (B_score / A_score)`
3. Trade-off 분석: `출력 토큰 감소율 vs. 응답 정보 손실률`

---
</details>






<details>
<summary><b>3. Attention 반복 연산 최적화 (KV-Cache)</b></summary>

<br>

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

---
</details>







<details>
<summary><b>4. Top-K 값 최적화</b></summary>

<br>

**측정 지표**

1. **LLM 입력 품질**
   - 측정: LLM에 전달되는 '사용자 프로필별 Top-K 결과' 중 실제 관련 있는 운동의 비율 (Top-K 검색 결과의 유효성)
   - 계산식: `Precision@K = (관련 운동 수) / K`
   - **의미**: LLM이 의미 있는 추천 루틴을 생성할 수 있는 최소 컨텍스트 품질 보장

2. **검색 Latency**
   - 측정: Top-K 벡터 검색 쿼리 요청 시점부터 검색 결과 반환까지의 시간
   - 계산식: `(t_end - t_start)` (ms)
   - **제약 조건**: Latency < 100ms

3. **추천 다양성**
   - 측정: Top-K 결과 내 운동 카테고리 분포 기반 엔트로피
   - 계산식: `H = -∑ p_i log₂(p_i)`
   - **의미**: 추천 편향 방지 및 루틴 구성 가능성 평가


**실험 설계**

1. `k ∈ {10, 30, 50, 100}`에 대해 동일한 사용자 조건으로 반복 쿼리 수행
2. 각 k값별로 `Precision@K`, 검색 Latency, 추천 다양성 측정
3. Latency 제약(<100ms)을 만족하면서, Precision@K 개선 폭이 수렴하는 지점의 k값 선택
4. Trade-off 분석: `입력 품질(Precision@K) vs. 검색 Latency`

---
</details>








<details>
<summary><b>5. 처리량 최적화 (vLLM Dynamic Batching)</b></summary>

<br>

**측정 지표**

1. **Throughput**
   - 단위 시간당 처리 가능한 요청 수
   - 계산식: `n_success / (t_end - t_start)` (req/s)
   - **비용 영향**: Throughput ↑ → 동일 GPU 사용 시간 대비 처리 요청 수 ↑ → 크레딧 효율 ↑

2. **Queuing Time**
   - 요청 도착부터 실제 추론 시작까지의 대기 시간
   - 계산식: `(t_process_start - t_request_arrival) × 1000` (ms)
   - 배치 미활용 vs 동적 배치 적용 시 비교

3. **GPU Utilization**
   - GPU 연산 자원 활용도
   - 측정: `nvidia-smi dmon` 평균 사용률
   - 유휴 시간 감소 여부 확인

**실험 설계**
0. vLLM Dynamic Batching 비활성화 / 활성화 설정 분리
1. Python 부하 테스트 스크립트로 동시 요청 전송 (1, 5, 10 req)
2. 각 시나리오별 Throughput, Queuing Time, GPU Utilization 수집
3. 시각화: 동시 요청 수 vs Throughput / 응답 시간 그래프

---
</details>









<details>
<summary><b>6. Attention 연산 최적화 (FlashAttention2)</b></summary>

<br>

**측정 지표**

1. **E2E Latency**
   - 요청 시작부터 출력 완료까지의 전체 소요 시간
   - 계산식: `(t_end - t_start) × 1000` (ms 단위)
   - 측정: 시퀀스 길이 [512, 2048] 각각 3회 추론
   - 계산: `평균_latency = Σ(t_end_i - t_start_i) / 3`
   - **비용 영향**: E2E Latency ↓ → GPU 사용 시간 ↓ (서버리스 방식에서 비용 직결)

2. **입력 길이별 Latency 증가율**
   - 계산: `증가율 = (latency_2048 - latency_512) / latency_512 × 100`

**실험 설계**
1. Standard Attention vs FlashAttention2 구현 준비
2. 입력 길이 512 / 2048로 각 3회씩 측정
3. 결과 기록: Latency, VRAM 사용량 비교

---
</details>




<br>




#### 최적화 작업 계획 (총 4일)
| 순서 | 병목 요소 | 작업 내용 | 소요 시간 | 검증 완료 조건 |
|------|-----------|-----------|-----------|----------------|
| 1 | 검색 컨텍스트 과다 | Top-K 값 최적화 | 0.5일 | Precision@K, 검색 Latency(<100ms), 추천 다양성(엔트로피) 측정 후 최적 K값 확정 |
| 2 | 출력 길이 과다 | 출력 토큰 수 최적화 (max_tokens / prompt constraint) | 0.5일 | 총 출력 토큰 수 감소율, E2E Latency 변화, 응답 정보 손실 평가 |
| 3 | Attention 반복 계산 | KV-Cache 활성화 | 0.5일 | TPOT 측정, 출력 길이 대비 Latency 선형성 검증 |
| 4 | Attention 연산 | FlashAttention2 적용 | 0.5일 | 입력 길이별 E2E Latency 증가율, Attention 단계 프로파일링 |
| 5 | 배치 미활용 | vLLM Dynamic Batching 적용 | 1.5일 | Throughput(req/s), Queuing Time, GPU Utilization |
| 6 | 모델 크기 | INT8 Quantization 적용 | 1일 | VRAM 사용량 감소율, E2E Latency, 품질 저하 여부, Trade-off 그래프 |

