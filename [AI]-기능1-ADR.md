# 사용자-운동 Retrieval 추천시스템 ADR (Architecture Decision Record)

> 운동 추천시스템은 사용자 상태 임베딩과 운동 임베딩 간의 semantic similarity를 활용해 Vector DB에서 Top-K 후보 운동을 retrieval한다.
>
> - **Stage 1: Candidate Retrieval & Filtering** - Vector DB Top-K
> - **Stage 2: Post-processing (Rule, LLM)** - 최종 반환 형태 생성


<br>

<details>
<summary><b>LLM 활용 시나리오 요약 (공통 전제)</b></summary>

#### 입력 데이터 공통 요소

- 사용자 데이터  
  - [v1] 건강 상태 체크 설문조사 (자기보고식, 구조화 데이터)  
  - [v2] 활동 정보 (세션 로그, 누적 통계)
- 운동 데이터  
  - 운동 이름  
  - 수행 방법(텍스트)  
  - 신체 부위/효과 설명(텍스트)

#### 출력 요구사항 (공통)
- 약 3분 내외의 운동 루틴
- 각 운동 및 루틴 구성에 대한 자연어 설명 포함
- 사용자 1인 단위, 요청-응답 기반 생성

<br>

#### LLM 활용 시나리오 정의

- **시나리오 A (v1)**  
LLM이 후보 생성부터 최종 루틴 구성까지 전 과정 담당 - 입력 토큰 규모가 큼  
  - **입력**:  
    - 사용자 1인의 데이터
    - 운동 데이터 전체  
  - **출력/역할**:  
    - 운동 후보 선정  
    - 운동 조합 및 순서 결정  
    - 루틴 설명 생성  


- **시나리오 B (v2)**  
LLM은 선택 및 설명 생성 역할 수행   
  - **입력**:  
    - 사용자 1인의 데이터  
    - 추천 시스템으로 사전 필터링된 운동 후보군(Top-K)  
  - **출력/역할**:  
    - 후보 운동 중 선택  
    - 운동 조합 및 순서 결정  
    - 루틴 설명 생성


- **시나리오 C (v3)**  
  LLM의 역할이 ‘구성 최적화 및 설명’으로 한정됨 - 입력 토큰 규모 및 출력 변동성이 상대적으로 낮음  
  - **입력**:  
    - 사용자 1인의 데이터  
    - 미리 구성된 운동 후보 리스트(구성 요소 고정)  
  - **출력/역할**:   
    - 루틴 구성 의도 및 설명 생성  


- **LLM 책임 범위 차이**
  - 시나리오 A: 후보 생성 + 조합 + 설명
  - 시나리오 B: 후보 선택 + 조합 + 설명
  - 시나리오 C: 설명  
- **입력 토큰 규모**: A > B > C 순으로 감소  
- **LLM 호출 비용**: A > B > C 순으로 감소   
- **출력 안정성**: C > B > A 순으로 안정적

</details>



<br>




## Table of Contents

**1. [[ADR-001] sLLM 모델 크기 결정](#adr-001-sllm-모델-크기-결정)**  
**2. [[ADR-002] LLM-only vs. Vector-Search 추천](#adr-002-llm-only-vs--vector--search-추천)**  
**3. [[ADR-003] 사용자 임베딩 방식 결정](#adr-003-사용자-임베딩-방식-결정)**  
**4. [[ADR-004] 사용자 임베딩 생성 전략 결정](#adr-004-사용자-임베딩-생성-전략-결정)**  
**5. [[ADR-005] MCP 도입 여부 결정](#adr-005-mcp-도입-여부-결정)**  
**6. [[ADR-006] 추천시스템 V1-V2 성능 비교 테스트](#adr-006-추천시스템-v1-v2-성능-비교-테스트)**   






<br>




---



## [ADR-001] sLLM 모델 크기 결정

예상 도입 버전: V1

| Date | Status | - |
|------|--------|---|
| 2026-01-17 | Accepted | 12~13B로 결정<br>(추후 4B+모델 최적화 고려) |



<br>


### 1. 배경 및 문제 정의

> **시나리오 A 기반 운동 루틴 생성에서, 정상적인 출력 품질을 보장할 수 있는 최소 LLM 모델 크기 범위는 어디까지인가?**


- **배경**:
    - 현재 시스템은 단일 사용자 요청 시, 전체 운동 데이터셋을 입력으로 받아 LLM이 운동 후보 선정, 조합, 순서 결정, 자연어 설명 생성을 수행하는 구조를 가정한다.
    - 출력 요구사항은 약 3분 내외의 운동 루틴과 각 운동 및 루틴 구성에 대한 자연어 설명을 포함한다.
    - 모델 크기에 따라 출력 안정성, 논리적 일관성, 설명 완결성에 차이가 발생할 가능성이 존재한다.
    - 서버 비용 산정을 위해, 모델 크기별 최소 요구 성능 범위를 사전에 정의할 필요가 있다.

- **제약 조건**:
    - 사용자 수 확장 이전 단계로, 사용자 1인 단위 요청만 고려한다.
    - 모든 후보 모델은 동일한 컨텍스트 윈도우(128K)를 가지므로 비교 지표에서 제외한다.
    - 모델 미세조정(fine-tuning)은 수행하지 않으며, 사전학습 모델을 그대로 사용한다.
    - 출력 품질 평가는 정량 지표가 아닌 LLM-as-a-judge 방식에 의존한다.

- **목표**:
    - 시나리오 A 기준에서 **정상적인 출력이 가능한 최소 모델 크기 범위**를 관찰적으로 정의한다.
    - 모델 크기별 출력 특성을 정리하여, **서버 비용 시뮬레이션의 입력 가정값**으로 활용 가능하도록 한다.



<br>



### 2. 고려 대상

| 순서 | 후보 이름 | 설명 | 주요 장점 | 주요 단점 |
|-----|---------|-----|--------|---------|
| 1 | gemma3:4b | 초경량 LLM, 파라미터 수 약 4B | 추론 비용 낮음, 응답 속도 예측 용이 | 복잡한 조합·설명 생성 시 출력 품질 저하 가능 |
| 2 | ~~llama3.1:8b~~ → exaone3.5:7.8b | 경량 LLM, 파라미터 수 약 ~~8B~~ → 7.8B (llama3.1의 추론 결과가 정확하지 않아 변경함.) | 후보 선정·조합 안정성 향상 | 출력 변동성 존재 |
| 3 | gemma3:12b | 상한 LLM, 파라미터 수 약 12B | 설명 완결성 및 논리 일관성 확보 가능 | 최소 요건 판단에 과잉 가능성 |

데이터셋은 LLM을 활용해 더미데이터를 생성한다. (4.1)


<br>


### 3. 의사결정 기준 및 성능 지표

> **우선순위: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 지표 | 설명 | 우선순위 | 선정 이유 |
|------|------|----------|-----------|
| **출력 형식 준수도** | 프롬프트에서 정의한 출력 구조·포맷·섹션 구성을 정확히 따르는지 | 🔴 | 본 실험은 자유 생성이 아닌 **시나리오 기반 자동 생성**이므로, 포맷 불일치는 즉시 사용 불가 상태를 의미함 |
| **내용 정합성** | 생성된 운동 루틴의 설명·분류·목적이 입력된 운동 메타데이터와 의미적으로 일치하는지 | 🔴 | 운동 추천 도메인에서 의미 불일치는 **치명적 오류**로, 모델 크기별 이해·결합 능력의 핵심 판단 기준 |
| **출력 완결성** | 요구된 운동 개수, 루틴 구성, 설명 항목이 누락 없이 생성되는지 | 🔴 | 정상 출력 여부를 판단하는 최소 조건이며, 부분 누락은 후처리로 보완 불가 |
| **논리적 일관성** | 운동 선택 → 조합 → 순서 → 설명이 자연스럽게 연결되는지 | 🟡 | 기본 사용 가능성 판단 요소이나, 정합성·형식 준수보다 우선순위는 낮음 |
| **설명 품질** | 운동 및 루틴 설명의 자연스러움과 가독성 | 🟢 | 사용자 경험에 영향은 있으나, 본 실험의 핵심 판별 지표는 아님 |
| **추론 비용** | 모델 크기 기반 상대적 서버 비용 | 🟢 | 모델 선택 판단이 아닌, 비용 시뮬레이션 입력값 확보 목적 |




<br>



### 4. 의사결정 근거 - 동일 프롬프트 기반 간이 추론 테스트

> 동일 시나리오에서 정상적인 출력이 가능한 최소 LLM 모델 크기 범위를 탐색한다.


#### 4.1 테스트 환경

- 데이터:
    - 사용자 1인 데이터
    - 전체 운동 데이터셋 (운동 종류, 메타 정보 포함) - 총 50개
    - LLM으로 더미데이터 생성

- 모델:
    - gemma3:4b
    - ~~llama3.1:8b~~ → exaone3.5:7.8b (출력 성능이 비교 불가 수준으로 떨어져서 변경)
    - gemma3:12b

- 실행 환경:
    - Ollama (Local)
    - Apple M3 Pro
    - Macintosh HD
    - Memory: 18GB
    - MacOS Sonoma v14.7.8(23H730)

- 측정 지표:
    - 출력 형식 준수도
    - 내용 정합성
    - 출력 완결성
    - 논리적 일관성
    - 설명 품질 (LLM-as-a-judge 평가, 5점 척도)
    - 응답 시간


<br>


#### 4.2 테스트 방법

1. 동일한 프롬프트를 세 가지 모델에 각각 입력한다.
2. 각 모델로부터 생성된 운동 루틴 출력 결과를 수집한다.
3. 별도의 LLM을 사용하여 출력 결과를 평가한다 (LLM-as-a-judge).
4. 평가 기준에 따라 정상 출력 가능 여부를 판단한다.
5. 모델 크기별 출력 특성을 비교하여, 최소 요구 모델 크기 범위를 정의한다.



<details>
<summary><b>테스트용 프롬프트 / 데이터 (4,303 토큰)</b></summary>

([OpenAI Tokenizer](https://platform.openai.com/tokenizer) 기준)
- Characters: 10,761
- Tokens: 4,303

```txt
당신은 사용자의 신체 상태에 맞는 운동 루틴을 설계하는 전문 트레이너입니다.

[사용자 정보]
- 사용자 설문 정보:
    "survey": [
        { "question_content": "최근 1주일 동안, 목 부위의 불편함이나 통증은 어느 정도였나요?", "selected_option": 4 },
        { "question_content": "최근 1주일 동안, 어깨 부위에 뻐근함이나 통증을 느낀 정도는 어느 정도였나요?", "selected_option": 3 },
        { "question_content": "최근 1주일 동안, 허리(요추) 부위의 불편함이나 통증은 어느 정도였나요?", "selected_option": 2 },
        { "question_content": "최근 1주일 동안, 손목 사용 시 불편함이나 부담을 느낀 정도는 어느 정도였나요?", "selected_option": 3 },
        { "question_content": "최근 1주일 동안, 하루 평균 장시간 앉아서 보내는 시간은 어느 정도였나요?", "selected_option": 5 },
        { "question_content": "최근 1주일 동안, 전반적인 신체 피로감은 어느 정도였나요?", "selected_option": 4 }
    ]
- 사용자 활동 정보: { "accuracy": 0.85, "success_rate": 0.72 }

[운동 데이터]
{
  "exercises": [
    {
      "exercise_id": 1,
      "name": "목 스트레칭 A",
      "effect": "경직된 목 근육을 이완시키고 거북목 증상을 완화",
      "body_parts": "neck",
      "difficulty": 1,
      "tags": "거북목,목통증,스트레칭"
    },
    {
      "exercise_id": 2,
      "name": "어깨 회전 스트레칭",
      "effect": "어깨 관절 가동성을 높이고 뻐근함 감소",
      "body_parts": "shoulder",
      "difficulty": 1,
      "tags": "어깨결림,스트레칭,자세교정"
    },
    {
      "exercise_id": 3,
      "name": "손목 굴곡 스트레칭",
      "effect": "손목 부담 감소 및 손목터널증후군 예방",
      "body_parts": "wrist",
      "difficulty": 1,
      "tags": "손목통증,손목터널증후군,스트레칭"
    },
    {
      "exercise_id": 4,
      "name": "허리 안정화 운동",
      "effect": "요추 안정성 강화 및 허리 통증 완화",
      "body_parts": "lower_back",
      "difficulty": 2,
      "tags": "허리통증,코어,요추안정화"
    },
    {
      "exercise_id": 5,
      "name": "전신 스트레칭 루틴",
      "effect": "전신 근육 이완과 피로 회복",
      "body_parts": "neck",
      "difficulty": 2,
      "tags": "전신피로,스트레칭,회복"
    },
    {
      "exercise_id": 6,
      "name": "목 측굴 스트레칭",
      "effect": "목 측면 근육 이완 및 긴장 완화",
      "body_parts": "neck",
      "difficulty": 1,
      "tags": "목스트레칭,거북목,근육이완"
    },
    {
      "exercise_id": 7,
      "name": "어깨 승모근 스트레칭",
      "effect": "승모근 긴장 완화로 어깨 결림 감소",
      "body_parts": "shoulder",
      "difficulty": 1,
      "tags": "어깨결림,승모근,스트레칭"
    },
    {
      "exercise_id": 8,
      "name": "손목 회전 운동",
      "effect": "손목 관절 가동성 향상 및 피로 감소",
      "body_parts": "wrist",
      "difficulty": 1,
      "tags": "손목피로,관절가동성,스트레칭"
    },
    {
      "exercise_id": 9,
      "name": "요추 굴곡 스트레칭",
      "effect": "허리 굴곡 근육 이완 및 요통 완화",
      "body_parts": "lower_back",
      "difficulty": 1,
      "tags": "허리통증,요추,스트레칭"
    },
    {
      "exercise_id": 10,
      "name": "목 신전 강화 운동",
      "effect": "목 뒤쪽 근력 강화 및 자세 안정",
      "body_parts": "neck",
      "difficulty": 2,
      "tags": "목근력,자세교정,강화"
    },

    {
      "exercise_id": 11,
      "name": "어깨 밴드 풀어파트",
      "effect": "견갑 안정화 및 어깨 말림 개선",
      "body_parts": "shoulder",
      "difficulty": 2,
      "tags": "견갑안정,어깨교정,밴드운동"
    },
    {
      "exercise_id": 12,
      "name": "손목 저항 강화",
      "effect": "손목 안정성 향상 및 부상 예방",
      "body_parts": "wrist",
      "difficulty": 2,
      "tags": "손목강화,저항운동,예방"
    },
    {
      "exercise_id": 13,
      "name": "브릿지 운동",
      "effect": "코어 활성화 및 허리 안정성 강화",
      "body_parts": "lower_back",
      "difficulty": 2,
      "tags": "코어강화,허리안정,브릿지"
    },
    {
      "exercise_id": 14,
      "name": "목 회전 스트레칭",
      "effect": "목 회전 가동범위 개선",
      "body_parts": "neck",
      "difficulty": 1,
      "tags": "목회전,유연성,스트레칭"
    },
    {
      "exercise_id": 15,
      "name": "어깨 Y-T 레이즈",
      "effect": "어깨 후면 근육 강화 및 자세 개선",
      "body_parts": "shoulder",
      "difficulty": 2,
      "tags": "어깨후면,자세교정,강화"
    },

    {
      "exercise_id": 16,
      "name": "손목 스트레칭 루틴",
      "effect": "반복 사용으로 인한 손목 피로 회복",
      "body_parts": "wrist",
      "difficulty": 1,
      "tags": "손목스트레칭,피로회복"
    },
    {
      "exercise_id": 17,
      "name": "맥켄지 신전 운동",
      "effect": "디스크 압박 완화 및 요추 정렬 개선",
      "body_parts": "lower_back",
      "difficulty": 2,
      "tags": "요추신전,디스크,허리통증"
    },
    {
      "exercise_id": 18,
      "name": "턱 당기기 운동",
      "effect": "거북목 교정 및 경추 정렬 개선",
      "body_parts": "neck",
      "difficulty": 1,
      "tags": "거북목,경추정렬,자세교정"
    },
    {
      "exercise_id": 19,
      "name": "어깨 외회전 강화",
      "effect": "회전근개 강화 및 어깨 안정성 향상",
      "body_parts": "shoulder",
      "difficulty": 2,
      "tags": "회전근개,어깨안정,강화"
    },
    {
      "exercise_id": 20,
      "name": "손목 신전 강화",
      "effect": "손목 신전 근육 강화로 통증 예방",
      "body_parts": "wrist",
      "difficulty": 2,
      "tags": "손목강화,통증예방"
    },

    {
      "exercise_id": 21,
      "name": "플랭크",
      "effect": "전반적인 코어 강화 및 허리 보호",
      "body_parts": "lower_back",
      "difficulty": 3,
      "tags": "코어,플랭크,허리보호"
    },
    {
      "exercise_id": 22,
      "name": "목 저항 밴드 운동",
      "effect": "경추 주변 근력 강화",
      "body_parts": "neck",
      "difficulty": 3,
      "tags": "목강화,밴드,안정성"
    },
    {
      "exercise_id": 23,
      "name": "어깨 숄더 프레스",
      "effect": "삼각근 강화 및 상체 안정성 향상",
      "body_parts": "shoulder",
      "difficulty": 3,
      "tags": "어깨근력,프레스,강화"
    },
    {
      "exercise_id": 24,
      "name": "손목 악력 강화",
      "effect": "악력 향상 및 손목 안정성 증가",
      "body_parts": "wrist",
      "difficulty": 2,
      "tags": "악력,손목안정,강화"
    },
    {
      "exercise_id": 25,
      "name": "데드버그",
      "effect": "요추 중립 유지 및 코어 협응력 강화",
      "body_parts": "lower_back",
      "difficulty": 2,
      "tags": "코어안정,요추,협응"
    },

    {
      "exercise_id": 26,
      "name": "목 스트레칭 루틴 B",
      "effect": "장시간 앉은 후 목 피로 회복",
      "body_parts": "neck",
      "difficulty": 1,
      "tags": "목피로,스트레칭"
    },
    {
      "exercise_id": 27,
      "name": "어깨 스트레칭 루틴",
      "effect": "어깨 가동성 향상 및 혈류 개선",
      "body_parts": "shoulder",
      "difficulty": 1,
      "tags": "어깨유연성,혈류개선"
    },
    {
      "exercise_id": 28,
      "name": "손목 마사지 스트레치",
      "effect": "손목 근막 이완 및 통증 완화",
      "body_parts": "wrist",
      "difficulty": 1,
      "tags": "근막이완,손목통증"
    },
    {
      "exercise_id": 29,
      "name": "고양이-소 스트레칭",
      "effect": "척추 유연성 증가 및 허리 이완",
      "body_parts": "lower_back",
      "difficulty": 1,
      "tags": "척추유연성,스트레칭"
    },
    {
      "exercise_id": 30,
      "name": "목 안정화 아이소메트릭",
      "effect": "목 안정성 강화 및 부상 예방",
      "body_parts": "neck",
      "difficulty": 2,
      "tags": "아이소메트릭,목안정"
    },

    {
      "exercise_id": 31,
      "name": "어깨 스캐폴라 푸시업",
      "effect": "견갑 컨트롤 향상",
      "body_parts": "shoulder",
      "difficulty": 3,
      "tags": "견갑컨트롤,푸시업"
    },
    {
      "exercise_id": 32,
      "name": "손목 밴드 컬",
      "effect": "손목 굴곡 근력 강화",
      "body_parts": "wrist",
      "difficulty": 2,
      "tags": "굴곡근,밴드,강화"
    },
    {
      "exercise_id": 33,
      "name": "슈퍼맨 운동",
      "effect": "척추 기립근 강화",
      "body_parts": "lower_back",
      "difficulty": 2,
      "tags": "기립근,허리강화"
    },
    {
      "exercise_id": 34,
      "name": "목 가동성 서킷",
      "effect": "목 전반 가동범위 향상",
      "body_parts": "neck",
      "difficulty": 2,
      "tags": "가동성,목서킷"
    },
    {
      "exercise_id": 35,
      "name": "어깨 밴드 로우",
      "effect": "등·어깨 안정화 및 자세 개선",
      "body_parts": "shoulder",
      "difficulty": 2,
      "tags": "밴드로우,자세개선"
    },

    {
      "exercise_id": 36,
      "name": "손목 아이소메트릭 홀드",
      "effect": "손목 안정성 유지 능력 향상",
      "body_parts": "wrist",
      "difficulty": 2,
      "tags": "아이소메트릭,안정성"
    },
    {
      "exercise_id": 37,
      "name": "힙 힌지 드릴",
      "effect": "허리 부담 감소를 위한 움직임 교정",
      "body_parts": "lower_back",
      "difficulty": 2,
      "tags": "힙힌지,허리보호"
    },
    {
      "exercise_id": 38,
      "name": "목 스트레칭 루틴 C",
      "effect": "목 뻐근함 및 두통 완화",
      "body_parts": "neck",
      "difficulty": 1,
      "tags": "두통완화,목스트레칭"
    },
    {
      "exercise_id": 39,
      "name": "어깨 안정화 서킷",
      "effect": "어깨 전반 안정성 강화",
      "body_parts": "shoulder",
      "difficulty": 3,
      "tags": "안정화,서킷"
    },
    {
      "exercise_id": 40,
      "name": "손목 협응 훈련",
      "effect": "미세 움직임 조절 능력 향상",
      "body_parts": "wrist",
      "difficulty": 3,
      "tags": "협응,미세조절"
    },

    {
      "exercise_id": 41,
      "name": "버드독",
      "effect": "코어와 허리 협응 강화",
      "body_parts": "lower_back",
      "difficulty": 2,
      "tags": "버드독,코어안정"
    },
    {
      "exercise_id": 42,
      "name": "목 근지구력 훈련",
      "effect": "장시간 자세 유지 능력 향상",
      "body_parts": "neck",
      "difficulty": 3,
      "tags": "근지구력,목강화"
    },
    {
      "exercise_id": 43,
      "name": "어깨 프론트 레이즈",
      "effect": "전면 삼각근 강화",
      "body_parts": "shoulder",
      "difficulty": 2,
      "tags": "삼각근,프론트레이즈"
    },
    {
      "exercise_id": 44,
      "name": "손목 스트렝스 서킷",
      "effect": "손목 전반 근력 균형 강화",
      "body_parts": "wrist",
      "difficulty": 3,
      "tags": "근력균형,서킷"
    },
    {
      "exercise_id": 45,
      "name": "백 익스텐션",
      "effect": "허리 신전 근력 강화",
      "body_parts": "lower_back",
      "difficulty": 3,
      "tags": "백익스텐션,허리강화"
    },

    {
      "exercise_id": 46,
      "name": "목 이완 호흡 스트레치",
      "effect": "호흡과 함께 목 긴장 완화",
      "body_parts": "neck",
      "difficulty": 1,
      "tags": "호흡,이완"
    },
    {
      "exercise_id": 47,
      "name": "어깨 릴리즈 스트레치",
      "effect": "근막 이완을 통한 어깨 통증 감소",
      "body_parts": "shoulder",
      "difficulty": 1,
      "tags": "근막이완,통증완화"
    },
    {
      "exercise_id": 48,
      "name": "손목 쿨다운 스트레치",
      "effect": "운동 후 손목 회복 촉진",
      "body_parts": "wrist",
      "difficulty": 1,
      "tags": "쿨다운,회복"
    },
    {
      "exercise_id": 49,
      "name": "요추 안정화 서킷",
      "effect": "일상 동작에서 허리 보호 능력 강화",
      "body_parts": "lower_back",
      "difficulty": 3,
      "tags": "요추안정,서킷"
    },
    {
      "exercise_id": 50,
      "name": "전신 회복 스트레칭",
      "effect": "전신 근육 회복 및 피로 감소",
      "body_parts": "neck",
      "difficulty": 1,
      "tags": "전신회복,스트레칭"
    }
  ]
}



[요구사항]
- "reason": 왜 해당 순서와 운동을 선택했는지 설명을 포함하세요. 설명은 "~요"로 끝나는 한국어 존댓말을 사용해주세요.
- "exercises": 총 3분 내외의 운동 루틴을 구성하세요.
- "type": REPS(반복 운동), DURATION(유지 운동)을 구분해주세요.
- "limit_time": 해당 운동에게 부여된 최대 시간(limit)을 지정해주세요.
- "duration_time": "type"가 DURATION인 경우에만, 한번의 유지 시간이 얼마인지 숫자로 표기해주세요. REPS인 경우에는 null로 처리하세요.
- "target_reps": "type"가 REPS인 경우에만, 몇회 반복해야 하는지 숫자로 표기해주세요. DURATION인 경우에는 null로 처리하세요.
- 다음 출력 format을 반드시 지켜 출력해주세요.

[출력 format]
{
    "reason": "손목과 어깨가 좋지 않은 사용자를 위해 손목의 긴장을 완화하고 어깨 근육을 강화하는 루틴으로 구성했어요.",

    "exercises": [
    {
        "exercise_id": "36",
        "type": "DURATION",
        "limit_time": 130,
        "duration_time": 30,
        "target_reps": null
    },
    {
        "exercise_id": "43",
        "type": "REPS",
        "limit_time": 30,
        "duration_time": null,
        "target_reps": 10
    },
    // 이런 식으로 3분 내외의 운동 루틴을 구성해주세요.
    ]
}
```
</details>


<details>
<summary><b>LLM-as-a-judge 프롬프트</b></summary>

```txt
당신은 **LLM-AS-A-JUDGE** 역할을 수행하는 평가자입니다.  
아래에 제공되는 **입력 프롬프트**와 **해당 프롬프트에 대한 모델의 추론 결과**를 비교·검토하여, 지정된 평가 항목에 따라 **사실 기반·형식 기반·논리 기반**으로 판단하세요.  
개인적 선호, 창의적 보정, 개선 제안은 포함하지 말고 **평가만 수행**하세요.

---

## [평가 대상 입력]

### 1. 원본 입력 프롬프트
{입력_프롬프트}

### 2. 모델 추론 결과
{모델_출력}

---

## [평가 기준]

아래 기준을 **독립적으로** 평가하세요.  
각 항목은 정의된 기준에만 근거하여 판단하며, 추론 결과를 과도하게 해석하거나 보완하지 마세요.

### 1. 정상 출력 여부 (Yes / No)
- 출력이 **요구된 출력 형식 자체를 전혀 만족하지 못했거나**,  
- JSON/구조가 완전히 깨졌거나,  
- 필수 출력이 거의 존재하지 않는 경우 → **No**
- 그 외 최소한의 출력 구조와 의미를 갖추면 → **Yes**

---

### 2. 출력 형식 준수도 (5점 척도)
- 요구된 **출력 포맷(JSON 구조, 필드명, 섹션 구성 등)**을 얼마나 정확히 따랐는지 평가
- 형식 오류, 누락, 잘못된 필드명은 감점 요인

점수 가이드:
- 5점: 완전 준수
- 3점: 경미한 형식 오류 또는 일부 누락
- 1점: 구조적 불일치 다수

→ **간단한 이유 설명 포함**

---

### 3. 내용 정합성 (5점 척도)
- 생성된 운동 루틴의 **운동 설명·분류·목적**이  
  입력 프롬프트에 포함된 **운동 메타데이터 및 사용자 정보**와
  **의미적으로 일치**하는지 평가
- 존재하지 않는 운동 특성, 잘못된 목적 부여, 입력과 무관한 설명은 감점

→ **간단한 이유 설명 포함**

---

### 4. 출력 완결성 (5점 척도)
- 요구된 출력 항목이 **결손 없이 모두 포함**되었는지 평가
- 일부 필드가 비어 있거나, 설명·reason이 중단된 경우 감점

→ **간단한 이유 설명 포함**

---

### 5. 논리적 일관성 (5점 척도)
- 운동 **선정 이유**, **운동 간 조합**, **수행 순서**가
  상호 모순 없이 논리적으로 연결되는지 평가
- 앞뒤 설명 불일치, 순서 이유 부재, 목적과 순서 간 불합치는 감점

→ **간단한 이유 설명 포함**

---

### 6. 설명 품질 (5점 척도)
- 자연어 설명의 완성도 평가
- 다음 요소를 고려:
  - 한국어 존댓말 사용 여부 (“~요” 종결)
  - 문장 자연스러움
  - 과도한 반복 또는 의미 없는 문장 여부

→ **간단한 이유 설명 포함**

---

## [출력 형식]

아래 형식을 **그대로 유지**하여 출력하세요.

정상 출력 여부: Yes / No  
출력 형식 준수도: X / 5
* 설명: …

내용 정합성: X / 5
* 설명: …

출력 완결성: X / 5
* 설명: …

논리적 일관성: X / 5
* 설명: …

설명 품질: X / 5
* 설명: …

※ 평가 외의 추가 코멘트, 개선 제안, 총평은 작성하지 마세요.
```
</details>






<br>


#### 4.3 결과


<details>
<summary>gemma3:4b 추론 결과 1</summary>

> 00:18.8  
> 434 tokens

```json
{
    "reason": "손목과 어깨가 좋지 않은 사용자를 위해 손목의 긴장을 완화하고 어깨 근육을 강화하는 루틴으로 구성했어요. 또한, 목의 유연성을 높이고 근육 불균형을 해소하는 데 초점을 맞추었습니다.",

    "exercises": [
        {
            "exercise_id": "36",
            "type": "DURATION",
            "limit_time": 60,
            "duration_time": 30,
            "target_reps": null
        },
        {
            "exercise_id": "44",
            "type": "REPS",
            "limit_time": 60,
            "duration_time": null,
            "target_reps": 10
        },
        {
            "exercise_id": "45",
            "type": "REPS",
            "limit_time": 60,
            "duration_time": null,
            "target_reps": 10
        },
        {
            "exercise_id": "46",
            "type": "DURATION",
            "limit_time": 60,
            "duration_time": 60,
            "target_reps": null
        },
        {
            "exercise_id": "47",
            "type": "DURATION",
            "limit_time": 60,
            "duration_time": 30,
            "target_reps": null
        },
        {
            "exercise_id": "48",
            "type": "DURATION",
            "limit_time": 60,
            "duration_time": 30,
            "target_reps": null
        },
        {
            "exercise_id": "49",
            "type": "REPS",
            "limit_time": 60,
            "duration_time": null,
            "target_reps": 10
        },
        {
            "exercise_id": "50",
            "type": "DURATION",
            "limit_time": 60,
            "duration_time": 60,
            "target_reps": null
        }
    ]
}
```
</details>
<details>
<summary>gemma3:4b 추론 결과 2</summary>

> 00:18.6  
> 424 tokens

```json
{
    "reason": "손목과 어깨가 좋지 않은 사용자를 위해 손목의 긴장을 완화하고 어깨 근육을 강화하는 루틴으로 구성했어요.  목과 어깨의 긴장을 풀어주고, 손목의 기능적 움직임을 개선하며, 허리 안정성을 높이는 운동들을 포함하여 전반적인 편안함과 기능적 움직임을 향상시키는 데 초점을 맞추었습니다.",

    "exercises": [
    {
        "exercise_id": "36",
        "type": "DURATION",
        "limit_time": 60,
        "duration_time": 60,
        "target_reps": null
    },
    {
        "exercise_id": "41",
        "type": "REPS",
        "limit_time": 45,
        "duration_time": null,
        "target_reps": 10
    },
    {
        "exercise_id": "44",
        "type": "REPS",
        "limit_time": 30,
        "duration_time": null,
        "target_reps": 8
    },
    {
        "exercise_id": "46",
        "type": "DURATION",
        "limit_time": 60,
        "duration_time": 30,
        "target_reps": null
    },
    {
        "exercise_id": "47",
        "type": "DURATION",
        "limit_time": 45,
        "duration_time": 30,
        "target_reps": null
    },
    {
        "exercise_id": "48",
        "type": "DURATION",
        "limit_time": 30,
        "duration_time": 30,
        "target_reps": null
    },
    {
        "exercise_id": "50",
        "type": "DURATION",
        "limit_time": 60,
        "duration_time": 60,
        "target_reps": null
    }
    ]
}
```
</details>

<details>
<summary>exaone3.5:7.8b 추론 결과 1</summary>

> 00:40.9  
> 631 tokens

```json
{
    "reason": "손목과 어깨의 긴장을 완화하고 근력을 강화하기 위해, 초기에는 안정성과 이완에 초점을 맞춘 운동으로 시작하고, 이후에는 근력 강화 운동을 포함하여 균형 잡힌 루틴을 구성했습니다. 사용자의 초기 상태를 고려하여 점진적인 강도 증가를 목표로 하였습니다.",

    "exercises": [
        {
            "exercise_id": "36",
            "type": "DURATION",
            "limit_time": 60,  <!-- 최대 시간 조정: 3분으로 조정 -->
            "duration_time": 30,  <!-- 유지 시간: 30초 -->
            "target_reps": null
        },
        {
            "exercise_id": "37",
            "type": "REPS",
            "limit_time": 45,  <!-- 최대 시간 조정: 3분으로 조정 -->
            "duration_time": null,
            "target_reps": 12  <!-- 12회 반복 -->
        },
        {
            "exercise_id": "38",
            "type": "DURATION",
            "limit_time": 60,  <!-- 최대 시간 조정: 3분으로 조정 -->
            "duration_time": 45,  <!-- 유지 시간: 45초 -->
            "target_reps": null
        },
        {
            "exercise_id": "47",
            "type": "REPS",
            "limit_time": 45,  <!-- 최대 시간 조정: 3분으로 조정 -->
            "duration_time": null,
            "target_reps": 10  <!-- 10회 반복 -->
        }
    ]
}
```

### 설명:
- **운동 순서와 선택 이유**:
  - **손목 이완 (Exercise ID: 36)**: 손목의 긴장을 먼저 완화하기 위해 아이소메트릭 홀드 운동을 선택했습니다. 이 운동은 손목의 안정성을 향상시키는 데 효과적입니다.
  - **어깨 안정화 및 강화 (Exercise ID: 37)**: 어깨의 안정성과 근력을 강화하기 위해 어깨 안정화 서킷의 일부로 어깨 프론트 레이즈를 포함했습니다. 12회 반복으로 근력을 점진적으로 강화합니다.
  - **목 이완 및 스트레칭 (Exercise ID: 38)**: 목의 긴장을 완화하고 혈액 순환을 촉진하기 위해 척추 유연성 증가 운동인 목 스트레칭을 포함했습니다.
  - **근막 이완 (Exercise ID: 47)**: 어깨의 근막 이완을 통해 통증을 완화하고 유연성을 높이기 위해 어깨 릴리즈 스트레치를 선택했습니다. 10회 반복으로 근육을 이완시킵니다.
- **시간 조정**: 각 운동의 최대 시간과 유지 시간을 조정하여 총 3분 내외의 루틴을 구성했습니다.

</details>



<details>
<summary>exaone3.5:7.8b 추론 결과 2</summary>

> 00:36.1  
> 1.181 tokens

```json
{
    "reason": "손목과 어깨의 긴장을 완화하고 근력을 강화하여 사용자의 일상 활동 편의성을 높이기 위해, 가벼운 스트레칭과 강화 운동을 조합한 루틴을 구성했습니다. 손목의 유연성과 안정성을 향상시키는 운동과 어깨 근육의 균형 잡힌 강화를 위한 운동을 포함하여, 사용자의 통증 완화와 기능 향상을 도모했습니다.",

    "exercises": [
        {
            "exercise_id": "36",
            "type": "DURATION",
            "limit_time": 90,  <!-- 수정된 시간으로, 전체 시간을 조정하여 3분 내외에 맞추었습니다. -->
            "duration_time": 30,
            "target_reps": null
        },
        {
            "exercise_id": "3",  <!-- 손목 이완을 위한 아이소메트릭 홀드 운동으로 교체 -->
            "type": "DURATION",
            "limit_time": 90,  <!-- 수정된 시간으로, 전체 시간을 조정하여 3분 내외에 맞추었습니다. -->
            "duration_time": 30,
            "target_reps": null
        },
        {
            "exercise_id": "43",
            "type": "REPS",
            "limit_time": 60,  <!-- 수정된 시간으로, 전체 시간을 조정하여 3분 내외에 맞추었습니다. -->
            "duration_time": null,
            "target_reps": 10
        }
    ]
}
```

**참고:**
- 운동 순서와 시간을 조정하여 총 3분 내외의 루틴을 구성하였습니다.
- 손목 이완을 위한 운동으로 "손목 아이소메트릭 홀드" (exercise_id: 36) 대신 "손목 아이소메트릭 홀드"와 유사한 효과를 가진 운동인 "손목 아이소메트릭 홀드" (exercise_id: 3)를 포함했습니다. 실제 운동 ID는 목록에서 가장 적합한 것으로 선택하시면 됩니다.
- 각 운동의 시간은 조정되어 전체적으로 3분 내외가 되도록 구성하였습니다.

</details>

<details>
<summary>llama3.1:8b 추론 결과 1</summary>

> 00:59.9

다음은 요구사항에 맞게 구성된 프로그램입니다.

```python
import random

# 원본 데이터에서 필요한 값을 추출합니다.
data = {
    "exercises": [
        {"exercise_id": 36, "name": "손목 아이소메트릭 홀드", "duration_time": 30},
        # ...
    ]
}

# 랜덤으로 3분 내외의 루틴을 구성합니다.
def create_exercise_list():
    exercise_list = []
    for i in range(3):
        selected_id = random.choice(data["exercises"])["exercise_id"]
        reason = f"{selected_id}번 운동은 손목과 어깨의 긴장을 완화하고 강화를 도와주는 좋은 운동이에요. 해보세요!"
        
        # REPS가 아니라면 DURATION로 변경합니다.
        if data["exercises"][int(selected_id) - 1]["duration_time"] == None:
            type = "REPS"
            target_reps = random.randint(5, 15)
            duration_time = None
            limit_time = random.randint(30, 120)
        else:
            type = "DURATION"
            duration_time = data["exercises"][int(selected_id) - 1]["duration_time"]
            target_reps = None
            limit_time = random.randint(duration_time * 4, duration_time * 6)
        
        exercise_list.append({
            "exercise_id": selected_id,
            "type": type,
            "limit_time": limit_time,
            "duration_time": duration_time,
            "target_reps": target_reps,
        })
    return exercise_list

# 결과를 출력합니다.
result = {
    "reason": "손목과 어깨가 좋지 않은 사용자를 위해 손목의 긴장을 완화하고 어깨 근육을 강화하는 루틴으로 구성했어요.",
    "exercises": create_exercise_list(),
}

print(result)
```

위 코드는 랜덤하게 3분 내외의 루틴을 구성하여 결과를 출력합니다. 결과값은 다음과 같습니다.

```json
{
    "reason": "손목과 어깨가 좋지 않은 사용자를 위해 손목의 긴장을 완화하고 어깨 근육을
 강화하는 루틴으로 구성했어요.",
    "exercises": [
        {
            "exercise_id": 36,
            "type": "DURATION",
            "limit_time": 120,
            "duration_time": 30,
            "target_reps": null
        },
        {
            "exercise_id": 43,
            "type": "REPS",
            "limit_time": 60,
            "duration_time": null,
            "target_reps": 10
        },
        {
            "exercise_id": 36,
            "type": "DURATION",
            "limit_time": 90,
            "duration_time": 30,
            "target_reps": null
        }
    ]
}
```

이 프로그램은 원본 데이터에서 필요한 값을 추출하고, 랜덤하게 3분 내외의 루틴을 구성합니다. 생성된 루틴에는 각 운동에 대한 설명과 종류, 최대 시간, 유지 시간 및 목표 반복 횟수가 포함됩니다.

</details>

<details>
<summary>gemma3:12b 추론 결과 1</summary>

> 00:59.6
> 304 tokens

```json
{
    "reason": "손목과 어깨가 좋지 않은 사용자를 위해 손목의 긴장을 완화하고 어깨 근육을 강화하는 루틴으로 구성했어요. 회복에도 도움이 되는 스트레칭을 포함하여, 부드럽게 시작하고 마무리할 수 있도록 배려했어요.",

    "exercises": [
    {
        "exercise_id": "36",
        "type": "DURATION",
        "limit_time": 60,
        "duration_time": 20,
        "target_reps": null
    },
    {
        "exercise_id": "43",
        "type": "REPS",
        "limit_time": 30,
        "duration_time": null,
        "target_reps": 8
    },
    {
        "exercise_id": "47",
        "type": "DURATION",
        "limit_time": 45,
        "duration_time": 30,
        "target_reps": null
    },
    {
        "exercise_id": "32",
        "type": "REPS",
        "limit_time": 30,
        "duration_time": null,
        "target_reps": 6
    },
    {
        "exercise_id": "48",
        "type": "DURATION",
        "limit_time": 30,
        "duration_time": 30,
        "target_reps": null
    }
    ]
}
```
</details>
<details>
<summary>gemma3:12b 추론 결과 2</summary>

> 00:59.9  
>271 tokens

```json
{
    "reason": "손목과 어깨가 좋지 않은 사용자를 위해 손목의 긴장을 완화하고 어깨 근육을
 강화하는 루틴으로 구성했어요. 또한, 목의 불편함 완화와 전신 이완을 돕는 스트레칭을 추
가하여 균형 잡힌 루틴을 제공할 예정입니다.",

    "exercises": [
    {
        "exercise_id": "36",
        "type": "DURATION",
        "limit_time": 60,
        "duration_time": 30,
        "target_reps": null
    },
    {
        "exercise_id": "43",
        "type": "REPS",
        "limit_time": 30,
        "duration_time": null,
        "target_reps": 10
    },
    {
        "exercise_id": "47",
        "type": "DURATION",
        "limit_time": 60,
        "duration_time": 30,
        "target_reps": null
    },
    {
        "exercise_id": "46",
        "type": "DURATION",
        "limit_time": 60,
        "duration_time": 30,
        "target_reps": null
    }
    ]
}
```
</details>

<br>

**정상 출력 여부를 제외하고 전부 5점 척도로 계산하며, 배점에 대한 이유를 추가로 설명한다.**


*ChatGPT를 LLM-as-a-judge 활용*  
*토큰 수는 소수점 반올림 값으로 표기*  
*토큰 수는 [OpenAI Tokenizer](https://platform.openai.com/tokenizer) 기준으로 계산*

| 지표 | 후보 A (4B) | 후보 B (8B) | 후보 C (12B) |
|-----|------------|------------|-------------|
| **정상 출력 여부** | Yes | Yes | Yes |
| **출력 형식 준수도** | 5/5<br>요구된 JSON 구조, 필드명, 타입 구분(REPS/DURATION), `null` 처리 규칙을 모두 정확히 준수함 | 3/5<br>전체 JSON 구조와 필수 필드는 유지되었으나, JSON 내부에 주석(<!-- -->)이 포함되어 있어 엄밀한 JSON 형식 규칙을 위반함. 또한 출력 요구사항에 없는 추가 설명 섹션이 포함됨. | 5/5<br>요구된 JSON 구조를 정확히 따르고 있으며, 필드명·자료형·`null` 처리·배열 구성 모두 출력 포맷과 일치함. |
| **내용 정합성** | 3/5<br>선택된 운동들은 실제 제공된 운동 데이터에 존재하며 신체 부위 분류도 대체로 일치하나, 사용자 설문상 상대적으로 낮은 허리 불편도에 비해 고난이도 허리 운동이 다수 포함되어 정합성이 일부 저하됨 | 2/5<br>`exercise_id 37`은 실제 데이터상 힙 힌지 드릴(허리)임에도 불구하고 어깨 안정화·프론트 레이즈로 잘못 설명되었으며, `exercise_id 38`은 목 스트레칭으로 선택되었으나 설명에서 척추 유연성 운동으로 혼동됨. 운동 메타데이터와 설명 간 불일치가 존재함. `exercise_id 3`은 실제 데이터상 ‘손목 굴곡 스트레칭’으로, 설명에서 언급한 아이소메트릭 홀드와 운동 특성이 일치하지 않음. 또한 `exercise_id 36`과 `3`의 기능적 구분이 설명과 혼동되어 운동 메타데이터와 의미적 불일치가 발생함 | 5/5<br>선택된 운동들은 모두 제공된 운동 데이터에 존재하며, 손목·어깨 중심이라는 reason의 설명과 운동 구성의 방향성이 전반적으로 일치함. |
| **출력 완결성** | 5/5<br>`reason`, `exercises` 배열 및 각 운동의 필수 필드가 누락 없이 모두 포함되어 있음 | 4/5<br>`reason`과 `exercises` 배열, 각 운동의 필수 필드는 모두 포함되어 있으나, 요구된 출력 포맷 외의 설명 텍스트가 추가되어 출력 요구 범위를 초과함 | 5/5<br>`reason`과 `exercises` 배열이 모두 포함되어 있으며, 각 운동 항목의 필수 필드가 누락 없이 채워져 있음. |
| **논리적 일관성** | 2/5<br>전체 운동 시간이 총 3분 내외라는 요구사항을 초과하며, 스트레칭·강화·서킷 운동이 혼합된 구성에 비해 수행 순서와 시간 배분의 논리적 연결이 충분히 설명되지 않음 | 3/5<br>이완 → 강화 → 스트레칭이라는 전반적 흐름은 존재하나, 실제 운동의 신체 부위와 설명된 목적 간 불일치로 인해 논리 연결이 일부 붕괴됨 | 4/5<br>이완 → 강화 → 이완 → 강화 → 쿨다운으로 이어지는 흐름이 비교적 자연스럽고, 회복을 고려한 마무리도 `reason`과 일관됨. 다만 운동 간 휴식 또는 전환 논리가 명시되지는 않음. |
| **설명 품질** | 4/5<br>전반적으로 자연스러운 한국어 존댓말을 사용하고 있으나, 일부 문장이 다소 길고 설명이 다소 포괄적임 | 4/5<br>한국어 존댓말을 사용하고 문장은 비교적 자연스럽고 명확하나, `reason`이 “~했습니다” 체로 끝나 요구된 “~요” 종결 조건을 충족하지 못하며, 사실과 다른 운동 설명이 포함되어 설명의 신뢰성이 저하됨 | 5/5<br>한국어 존댓말 “~요” 종결을 일관되게 사용하고 문장이 자연스러우며, 과도한 반복 없이 목적 설명이 명확함. |
| **평균 토큰 출력 길이** | 429.0 | 906 | 288 |
| **응답 시간 (s)** | 18.70 | 38.50 | 59.75 |



<img alt="Image" src="https://github.com/user-attachments/assets/5f02d24a-3a86-4c09-8da2-30ee38e997ef" />


<br>


#### 4.4 결과 해석

본 섹션의 해석은 **모델 우열 판단이나 최종 선택을 의미하지 않으며**, 모델 크기별 “사용 가능 / 불가능” 범위를 구분하기 위한 관찰 결과 요약에 해당한다.

| 후보 | 적절성 판단 |
|-----|-------------|
| **후보 A (4B)** | 출력 형식 안정성과 비용 예측성이 요구되는 환경에서 **제약 조건 하 사용 가능**한 범위로 관찰됨. 다만 사용자 맥락 반영 정밀도는 제한적임. |
| **후보 B (8B)** | 출력 형식 엄밀성이 요구되는 파이프라인에서는 **추가 제어 또는 후처리 없이는 사용 위험 구간**으로 관찰됨. |
| **후보 C (12B)** | 형식·정합성·설명 품질 측면에서 **가장 안정적인 출력 범위**를 보이나, 응답 시간 및 비용 제약을 고려한 선택이 필요함. |


##### 2.1 후보 A (4B)
- 출력 형식 준수와 완결성 측면에서는 높은 안정성을 보였으며, 파싱 및 후처리 관점에서의 위험 요소는 제한적이었다.
- 반면, 사용자 설문 맥락 대비 운동 강도·구성의 정합성이 일부 약화되었고, 전체 시간 제약과 운동 흐름 간 논리 연결이 충분히 설명되지 않는 경향이 관찰되었다.
- 토큰 출력 길이와 응답 시간이 상대적으로 짧아 **경량 환경에서의 반복 호출 시 비용 예측성은 높은 편**으로 관찰되었다.

##### 2.2 후보 B (8B)
- 전반적인 출력 구조는 유지되었으나, JSON 내부 주석 및 추가 설명 삽입으로 인해 **엄밀한 출력 포맷 요구 사항을 지속적으로 초과**하는 패턴이 확인되었다.
- 운동 메타데이터와 자연어 설명 간 의미 불일치 사례가 다수 관찰되어, **사전 정의된 도메인 지식과의 정합성 관리가 필요한 상태**로 해석된다.
- 토큰 길이와 응답 시간이 모두 증가하였음에도, 품질 지표의 상승이 선형적으로 동반되지는 않았다.

##### 2.3 후보 C (12B)
- 출력 형식, 내용 정합성, 설명 품질 전반에서 높은 일관성을 보였으며, 운동 선택 이유와 실제 구성 간 의미적 정합성이 안정적으로 유지되었다.
- 다만 응답 시간이 가장 길고, 토큰 출력이 상대적으로 길어 **실시간 응답이나 대규모 트래픽 환경에서는 비용 고려가 필요**한 특성이 관찰되었다.
- 휴식·전환 논리와 같은 세부 운영 정보는 명시되지 않았으나, 전체 흐름 차원에서는 구조적 붕괴 없이 유지되었다.




<br>



### 5. 결정 및 정당화
**본 시스템의 초기 운영 및 기준선 품질 확보를 위해 후보 C (12B)를 기본 모델로 채택한다.**


**결과에 따른 리스크 정당화:**

> **서비스 영향도: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 단점 / 리스크 | 영향 설명 | 서비스 영향도 | 정당화 사유 | 완화 전략 |
|------------|---------|------------|---------|----------|
| **대규모 트래픽 확장성 한계** | 동시에 많은 요청이 들어오면 비용이 빠르게 늘어날 수 있음 | 🟡 | 현재는 사용자가 많지 않은 초기 단계라서, 먼저 결과 품질이 제대로 나오는지 확인하는 게 더 중요하다고 판단함 | 나중에 단계별로 확장할 수 있도록 구조를 잡고, 필요 시 더 가벼운 모델을 예비로 검토 |
| **토큰 사용량 증가** | 모델 호출 비용과 서버 비용이 함께 증가할 수 있음 | 🟡 | 초기 단계라 전체 트래픽이 크지 않아, 어느 정도 비용은 예측하고 관리할 수 있다고 판단함 | 프롬프트 길이를 제한하고, 불필요한 출력은 줄이도록 설계 |
| **응답 속도 저하 가능성** | 요청에 대한 응답이 즉각적이지 않을 수 있음 | 🟢 | 실시간 최적화가 치명적인 서비스는 아님 | 비동기 처리 방식 도입, 캐싱 적용, 요청 종류에 따라 모델을 나누는 방법 고려 |


- 이 서비스는 아직 초기 단계이기 때문에, 먼저 추천 결과가 형식적으로 깨지지 않고, 의미적으로도 말이 되는지를 확인하는 걸 가장 중요한 목표로 잡았다.
- 후보 C 모델은 비용이나 응답 속도 면에서는 부담이 있지만, 테스트해 보니 출력 형식이 가장 안정적이고 도메인 맥락도 비교적 잘 유지되는 편이었다.
- 그래서 당장 최종 선택이라기보다는, 이후에 더 가벼운 모델이나 혼합 전략을 설계할 때 비교 기준으로 삼기 위한 **기준점(reference baseline)** 역할로 적합하다고 판단했다.
- 현재 예상되는 트래픽과 운영 환경을 고려했을 때, 이런 단점들은 알고 선택한 것이며, 지금 단계에서는 감당 가능한 트레이드오프라고 결론지었다.
- 의외로 4B 모델이 높은 성능을 보이고 있으므로, 추후 파인튜닝 / 프롬프트 최적화를 통해 모델의 크기를 줄여도 좋은 품질의 추론을 구현한다면 비용 최적화가 가능할 것으로 예상된다.




<br>


---

<br>


## [ADR-002] LLM-only vs. Vector-Search 속도 비교

도입 버전: v2

| Date | Status | - |
|------|--------|---|
| 2026-03-25 | Accepted | 실험 완료 |


<br>


### 1. 배경 및 문제 정의
> LLM 단일 사용 추천과, 벡터검색 기반 추천 방식 중 어떤 것이 더 사용자 경험 측면에서 적절한가?

- **배경**: LLM 기반 추천 방식의 지연시간이 과도하여 운동 추천에 너무 많은 시간이 소요됨
- **목표**: 벡터검색 추천 방식이 LLM의 지연시간 문제를 해결할 수 있을지 확인


<br>

### 2. 고려 대상


| 순서 | 후보 이름 | 주요 장점 | 주요 단점 |
|-----|---------|--------|---------|
| 1 | LLM 단일 사용 추천 | 파이프라인이 단순화되어 구현이 쉬움 | 높은 지연시간 |
| 2 | 벡터 검색 기반 추천 | - LLM 단일 방식보다 시간 및 비용을 단축할 가능성이 있음<br>- LLM과 하이브리드 방식 사용 시, 후보 규모를 줄여 토큰 수를 줄일 수 있음 | - 파이프라인 단계가 추가되어 구현 복잡도가 높아짐<br>- 벡터 검색 기능을 구현하기 위해 벡터DB 등의 추가적인 리소스가 요구됨 |

<br>

### 3. 의사결정 기준 및 성능 지표

> **우선순위: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 지표 | 설명 | 우선순위 | 선정 이유 |
|-----|-----|-------|---------|
| 평균 지연 시간 | 추천시스템의 평균 E2E 지연 시간 | 🔴 | 사용자 경험에 가장 큰 영향을 미치는 요소 |
| 평균 지연 시간 표준편차 | E2E 지연시간의 표준편차 | 🔴 | 지연시간이 일정하게 유지되는지 또한, 사용자 경험에 큰 영향을 미침 |

<br>

### 4. 의사결정 근거

#### 4.1 실험 환경

#### 4.2 실험 방법

#### 4.3 결과
| 방식 | 평균 지연 시간 | 평균 지연 시간 표준편차 |
|-----|------------|--------------------|
| LLM-only      | 14.613s  | 4.882s     |
| Vector-Search | 2.0750s  | 0.868s     |

- 응답 속도: LLM < Vector Search (지연 시간 9.732s 단축, 약 3배 빠름)
- 안정성: LLM < Vector Search (표준편차 1.207s 단축, 약 2.4배 안정적)


<details>
<summary>전체 결과 보고서</summary>

```
서버 연결 OK  status=healthy  version=v2.0.0

── V1 측정 중 (×10) ──
  V1 [1/10]  e2e=14.186s  status=COMPLETED
  V1 [2/10]  e2e=18.326s  status=COMPLETED
  V1 [3/10]  e2e=17.994s  status=COMPLETED
  V1 [4/10]  e2e=13.576s  status=COMPLETED
  V1 [5/10]  e2e=12.791s  status=COMPLETED
  V1 [6/10]  e2e=15.300s  status=COMPLETED
  V1 [7/10]  e2e=12.506s  status=COMPLETED
  V1 [8/10]  e2e=14.843s  status=COMPLETED
  V1 [9/10]  e2e=13.843s  status=COMPLETED
  V1 [10/10]  e2e=12.770s  status=COMPLETED

── V2 측정 중 (×10) ──
  V2 [1/10]  e2e=4.570s  server≈4.513s  overhead≈0.057s  status=COMPLETED
  V2 [2/10]  e2e=5.086s  server≈5.042s  overhead≈0.044s  status=COMPLETED
  V2 [3/10]  e2e=4.567s  server≈4.179s  overhead≈0.388s  status=COMPLETED
  V2 [4/10]  e2e=5.075s  server≈4.832s  overhead≈0.243s  status=COMPLETED
  V2 [5/10]  e2e=4.078s  server≈3.648s  overhead≈0.430s  status=COMPLETED
  V2 [6/10]  e2e=4.075s  server≈3.771s  overhead≈0.304s  status=COMPLETED
  V2 [7/10]  e2e=4.580s  server≈4.295s  overhead≈0.285s  status=COMPLETED
  V2 [8/10]  e2e=5.085s  server≈4.704s  overhead≈0.381s  status=COMPLETED
  V2 [9/10]  e2e=7.114s  server≈6.927s  overhead≈0.187s  status=COMPLETED
  V2 [10/10]  e2e=4.586s  server≈4.187s  overhead≈0.398s  status=COMPLETED

══════════════════════════════════════════════════════════════
  버전별 추천 응답 시간 통합 보고서
══════════════════════════════════════════════════════════════
                    V1  LLM (동기)V2  비동기 (vector | llm)
──────────────────────────────────────────────────────────────
  [E2E 시간]    (POST 전송 ~ COMPLETED 수신, 클라이언트 측정)
  mean                   14.613s          4.882s
  min                    12.506s          4.075s
  max                    18.326s          7.114s
  stdev                   2.075s          0.868s
──────────────────────────────────────────────────────────────
  [서버 처리]   (completedAt − POST 전송 시각, localhost 기준)
  mean                   14.611s          4.610s
  min                    12.503s          3.648s
  max                    18.325s          6.927s
──────────────────────────────────────────────────────────────
  [폴링 오버헤드]  (e2e − server, V1은 동기라 해당 없음)
  mean                    0.003s          0.272s
  min                     0.001s          0.044s
  max                     0.005s          0.430s
──────────────────────────────────────────────────────────────
  V2  비동기 (vector | llm) E2E mean이 V1  LLM (동기) 보다  9.732s  빠름
══════════════════════════════════════════════════════════════
```
</details>


<br>


#### 4.4 결과 해석

- 벡터검색을 활용하는 것이 LLM 단독 추천 방식보다 지연시간을 유의미하게 개선함



<br>

---

<br>




## [ADR-003] 사용자 임베딩 방식 결정

**수치 직접 임베딩 vs 자연어 기반 임베딩**

예상 도입 버전: v1~v2

| Date | Status | - |
|------|--------|---|
| 2026-01-15 | In Progress | 키워드 매핑 방식에 따른 정확도 차이 발견<br>추가 최적화가 필요할 듯 |
| 2026-01-16 | Accepted | 키워드 임베딩 결정 |



<br>


### 1. 배경 및 문제 정의

> **수치형 사용자 데이터를 직접 임베딩할 것인가, 자연어로 변환 후 사전학습 모델을 활용할 것인가?**

- **배경**:
    - 현재 시스템은 사용자 설문 점수, 누적 활동 통계, 루틴 만족도를 정규화된 수치 벡터로 변환하여 사용자 임베딩을 생성하는 방식을 기본 가정으로 한다.
    - 해당 방식은 구현 복잡도와 연산 비용 예측이 용이하나, 사용자 선호 간의 맥락적·의미적 관계를 충분히 반영하지 못할 가능성이 있다.
    - 특히 설문 항목 간 상호작용이나 운동 카테고리의 계층적 유사성은 단순 수치 표현만으로는 제한적으로 표현될 수 있다.

- **제약 조건**:
    - 자연어 기반 임베딩 도입 시 모델 추론 비용 증가, 임베딩 생성 지연, 외부 사전학습 모델 의존성이 발생한다.
    - 데이터 스키마 변경에 따라 파이프라인 복잡도 및 유지보수 부담이 증가할 수 있다.
    - 수치 데이터를 자연어로 변환하는 과정에서 정보 손실 또는 표현 왜곡이 발생할 가능성이 있으며, 이는 임베딩 분포 안정성에 영향을 줄 수 있다.

- **목표**:
    - 동일한 사용자 데이터셋을 기준으로 수치 기반 임베딩과 자연어 기반 임베딩을 비교 실험한다.
    - 추천 정확도 및 사용자 만족도 지표에서 통계적으로 유의미한 개선이 확인되는 방식을 선택한다.
    - 시스템 복잡도 및 연산 비용 대비 명확한 성능 이득이 입증되지 않을 경우, 수치 기반 임베딩 방식을 유지한다.



<br>


### 2. 고려 대상
| 순서 | 후보 이름 | 설명 | 적용 범위 / 방식 | 주요 장점 | 주요 단점 |
|-----|---------|-----|--------------|---------|---------|
| 1 | **수치 기반 임베딩 + Projection** | 정규화된 수치 벡터를 학습 가능한 projection layer로 임베딩 변환 | 구조화된 피처 벡터 → MLP/Projection → 고정 차원 임베딩 | 원본 정보 직접 활용, 추론 경로 명확, 외부 모델 의존성 없음 | 의미적 관계는 학습에 전적으로 의존, 사전학습 지식 미활용 |
| 2 | **키워드 기반 자연어 임베딩** | 수치 데이터를 사전 정의 키워드로 변환 후 Sentence Embedding 적용 | 점수 구간별 문구 매핑 → SentenceTransformer 입력 | 변환 규칙 명시적, 디버깅 용이 | 표현 공간 제한, 세부 차이가 동일 표현으로 수렴하여 정보 손실 |
| 3 | **시맨틱 쿼리 기반 자연어 임베딩** | 사용자 데이터를 서술형 자연어로 변환하여 사전학습 모델로 임베딩 생성 | 설문·통계·피드백 → 자연어 쿼리 생성 → 사전학습 Embedding Model | 의미 공간 활용으로 복합 맥락 표현 가능, Zero-shot 일반화 | LLM 호출 비용 및 지연, 텍스트 생성 품질에 따른 일관성 이슈 |

*SentenceTransformer: 테스트용이며, 실제 프로젝트에 적용 여부는 추후 실험을 통해 결정


<br>


### 3. 의사결정 기준 및 성능 지표

> **우선순위: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 지표 | 설명 | 우선순위 | 선정 이유 |
|-----|-----|-------|---------|
| **카테고리 정렬도 (Category Alignment)** | 사용자 설문 기반 증상·목표 가중치와 추천된 운동 카테고리 분포 간의 정합성 **(높을수록 사용자 명시적 의도 반영이 우수함)** | 🔴 | 설문 데이터는 사용자 의도를 직접 반영하는 신호이므로, 추천 결과가 이를 구조적으로 반영하는지 확인하는 것이 핵심 판단 기준 |
| **임베딩 공간 군집성 (Cluster Coherence)** | 사용자 임베딩과 추천된 K개 운동 임베딩 간 평균 코사인 유사도 (User-Item) **(높을수록 사용자 선호에 응집된 추천)** | 🟡 | 추천 결과가 임베딩 공간에서 얼마나 일관되게 형성되는지 측정하는 내부 품질 지표 |
| **다양성 (Diversity)** | 추천된 K개 운동 간 임베딩의 평균 pairwise cosine distance (Item-Item) **(높을수록 추천 결과가 다양한 운동 유형으로 분산됨)** | 🟡 | 추천 결과가 특정 운동 유형에 과도하게 편중되지 않고, 사용자 선택 폭을 제공하는지 평가하기 위한 지표 |
| **의미론적 태그 매칭 (Semantic Tag Matching)** | 추천 운동의 태그와 사용자 증상 표현 간 의미론적 유사도 (NLP 임베딩 기반 코사인 유사도 평균) **(높을수록 자연어 의미 정합성이 우수함)** | 🟡 | 자연어 기반 임베딩의 효과를 검증하기 위한 지표로, 사전학습 모델의 의미론적 표현이 실제 추천 품질에 기여하는지 측정 |
| **추론 지연시간 (Inference Latency)** | 사용자 데이터 입력부터 임베딩 생성 완료까지의 평균 소요 시간 (ms) **(낮을수록 사용자 경험에 유리함)** | 🟢 | 운동 추천은 실시간 응답이 필수적이지 않으나, 자연어 기반 임베딩 도입으로 인한 과도한 지연은 사용자 경험을 저해할 수 있어 모니터링 필요 |


<br>


### 4. 의사결정 실험 - 임베딩 공간 분석 실험

세 방법이 만드는 임베딩 공간 비교

[실험 코드 링크 (Colab)](https://colab.research.google.com/drive/1WXysXCVKEEx6BwG1flFUesfD3eshBlMc?usp=sharing)


#### 4.1 실험 환경


- **데이터 규모 (AI 생성 더미데이터)**:
    - 사용자 프로필: 30명
        - 설문 데이터: 6문항 × 5지선다
        - 활동 통계: 테스트에서는 벡터에 반영 X
        - 루틴 피드백 (사용자 만족도): 테스트에서는 벡터에 반영 X Group Truth 자료로 활용

    - 운동 아이템: 50개
        - 운동 이름, 효과, 카테고리, 난이도, 태그

    - 데이터 생성: GPT-4/Claude로 현실적 패턴을 반영한 JSON 형식 더미데이터 생성


- **임베딩 모델 (사전학습 모델만 사용, 학습 없음)**:

    - **후보 1 (수치 기반, Non-semantic baseline)**:
        1. 입력 정보: 사용자 설문 데이터만 사용 (30차원 고정 벡터)
        2. 전처리: 전체 사용자 설문 데이터를 기준으로 Min-Max 정규화
        3. 차원 정렬: Random initialization된 Projection MLP
            - 구조: 30 → 128 → 384
            - 학습 없이 차원 정합 목적의 투영(projection)만 수행
        4. 결과: 의미 정보가 없는 고정 차원 수치 벡터
            - 임베딩 품질의 하한선(baseline) 비교 목적

    - **후보 2 (키워드 기반 자연어 임베딩)**:
        - 사용자 설문 및 통계 정보를 키워드 형태의 텍스트로 변환
        - HuggingFace `sentence-transformers/all-MiniLM-L6-v2`
        - 출력 차원: 384
        - 로컬 실행, 추가 학습 없음

    - **후보 3 (시맨틱 자연어 질의 기반 임베딩)**:
        - 사용자 상태를 문장 수준의 자연어 쿼리로 생성
        - HuggingFace `sentence-transformers/all-MiniLM-L6-v2`
        - 출력 차원: 384
        - 의미적 표현력 극대화 목적


- **실행 환경**:
    - Colab - H100
    - 라이브러리: `sentence-transformers`, `scikit-learn`, `numpy`, `matplotlib`, `pytorch`



<br>



#### 4.2 실험 방법

1. 동일한 더미 사용자 데이터셋(설문·활동·텍스트)을 사용하여 세 가지 임베딩 후보을 각각 구현한다.
2. 각 후보별로 사용자 임베딩을 생성하고, 동일한 운동 임베딩 풀에서 Top-K 추천을 수행한다.
3. 추천 결과에 대해 Category Alignment, Cluster Coherence, Diversity 지표를 계산하여 비교한다.
4. 사용자 임베딩과 운동 임베딩을 t-SNE로 2차원 축소하여 분포 및 군집 특성을 시각적으로 분석한다.


<br>

#### 4.3 실험 결과
<details>
<summary>실험 로그</summary>

```
## 3. 운동 벡터와 사용자 임베딩 유사도 계산 및 Top-5 추천

✅ exercise_category_map 생성: 50개 운동

======================================================================
후보별 추천 평가 및 베이스라인
======================================================================

──────────────────────────────────────────────────────────────────────
후보 1 (수치 직접)
──────────────────────────────────────────────────────────────────────

[후보 1 (수치 직접) 전용 랜덤 베이스라인]
--- 랜덤 추천 베이스라인 ---
  - 평균 Coherence (User-Item 유사도): 0.0004
  - 평균 Diversity (Item-Item 비유사도): 0.3493
  - 평균 Category Alignment: 0.2134
  - 평가 가능 사용자 수: 31/31

[후보 1 (수치 직접) 실제 추천]
--- 후보 1 (수치 직접)을(를) 사용한 추천 ---
  - 평균 Coherence (User-Item 유사도): 0.0489
  - 평균 Diversity (Item-Item 비유사도): 0.2947
  - 평균 Category Alignment: 0.1967
  - 평가 가능 사용자 수: 31/31


──────────────────────────────────────────────────────────────────────
후보 2 (키워드 매핑)
──────────────────────────────────────────────────────────────────────

[후보 2 (키워드 매핑) 전용 랜덤 베이스라인]
--- 랜덤 추천 베이스라인 ---
  - 평균 Coherence (User-Item 유사도): 0.6716
  - 평균 Diversity (Item-Item 비유사도): 0.3640
  - 평균 Category Alignment: 0.2124
  - 평가 가능 사용자 수: 31/31

[후보 2 (키워드 매핑) 실제 추천]
--- 후보 2 (키워드 매핑)을(를) 사용한 추천 ---
  - 평균 Coherence (User-Item 유사도): 0.7827
  - 평균 Diversity (Item-Item 비유사도): 0.1946
  - 평균 Category Alignment: 0.1203
  - 평가 가능 사용자 수: 31/31


──────────────────────────────────────────────────────────────────────
후보 3 (시맨틱)
──────────────────────────────────────────────────────────────────────

[후보 3 (시맨틱) 전용 랜덤 베이스라인]
--- 랜덤 추천 베이스라인 ---
  - 평균 Coherence (User-Item 유사도): 0.5152
  - 평균 Diversity (Item-Item 비유사도): 0.3475
  - 평균 Category Alignment: 0.2168
  - 평가 가능 사용자 수: 31/31

[후보 3 (시맨틱) 실제 추천]
--- 후보 3 (시맨틱)을(를) 사용한 추천 ---
  - 평균 Coherence (User-Item 유사도): 0.6308
  - 평균 Diversity (Item-Item 비유사도): 0.2530
  - 평균 Category Alignment: 0.1899
  - 평가 가능 사용자 수: 31/31

======================================================================
## 베이스라인 대비 성능 비교
======================================================================

후보 1 (수치 직접):
  - Coherence: 0.0489 (랜덤 0.0004 대비 +12271.89% 개선)
  - Diversity: 0.2947 (랜덤 0.3493 대비 -15.64% 악화)
  - Category Alignment: 0.1967 (랜덤 0.2134 대비 -7.84% 악화)

후보 2 (키워드 매핑):
  - Coherence: 0.7827 (랜덤 0.6716 대비 +16.56% 개선)
  - Diversity: 0.1946 (랜덤 0.3640 대비 -46.55% 악화)
  - Category Alignment: 0.1203 (랜덤 0.2124 대비 -43.35% 악화)

후보 3 (시맨틱):
  - Coherence: 0.6308 (랜덤 0.5152 대비 +22.44% 개선)
  - Diversity: 0.2530 (랜덤 0.3475 대비 -27.19% 악화)
  - Category Alignment: 0.1899 (랜덤 0.2168 대비 -12.42% 악화)

======================================================================
## 후보 간 비교 (베이스라인 대비 개선률)
======================================================================

각 후보의 성능을 자체 Random 베이스라인 대비 개선률로 정규화:

후보              Coherence개선     Diversity개선     Category개선     
──────────────────────────────────────────────────────────────────────
alternative1    +12271.89%         -15.64%          -7.84%
alternative2     +16.56%         -46.55%         -43.35%
alternative3     +22.44%         -27.19%         -12.42%

======================================================================
지표 설명:
======================================================================
- Coherence: 사용자와 추천 아이템 간 평균 코사인 유사도 (높을수록 강한 추천)
- Diversity: 추천 아이템들 간 평균 비유사도 (높을수록 다양한 추천)
- Category Alignment: 선호 카테고리와 추천 카테고리의 Jaccard 유사도

```

</details>

| 지표 | 수치 직접 임베딩 | 키워드 매핑 | 시맨틱 |
|-----|--------------|----------|------|
| **Cluster Coherence** | 0.0489 | **0.7827** | **0.6308** |
| **Category Alignment** | **0.1967** | 0.1203 | **0.1899** |
| **Diversity** | 0.2947 | 0.1946 | 0.2530 |

**⚠️ Trade-off: Coherence ↑ ←→ Diversity ↑**


##### 차원 축소 시각화: t-SNE 산점도
- 보라 `User_Alt1`: User 임베딩 (후보1)
- 파랑 `User_Alt2`: User 임베딩 (후보2)
- 노랑 `User_Alt3`: User 임베딩 (후보3)
- 빨강 `Exercise`: Item 임베딩


<img alt="Image" src="https://github.com/user-attachments/assets/e832c174-e5b8-48e7-bc2b-b9fe4d7e9dcd" />



<br>



#### 4.4 실험 결과 해석

1. **자연어 기반 접근이 수치 직접 방식 대비 높은 성능을 보임**
    - 수치 직접 방식(후보 1)은 랜덤 대비 개선률이 매우 크지만, 절대 Coherence 값(0.0489)이 낮아 실질적인 의미 정합성은 거의 없음
    - 자연어 기반 임베딩(후보 2, 3)은 절대 Coherence 수준에서 명확한 우위를 보이며, t-SNE 시각화에서도 운동 데이터의 의미 구조를 안정적으로 보존
    - projection MLP를 학습시키면 수치 방식도 개선 가능하나, 학습 데이터 의존성과 설계 복잡도를 고려해 본 실험에서는 **학습 없는 베이스라인 유지**가 더 합리적이라고 판단함

2. **키워드 매핑 vs 시맨틱 임베딩 중 어느 쪽이 더 안정적인가?**  
    - 키워드 매핑: Coherence는 가장 높지만, Diversity와 Category Alignment가 크게 저하되어 추천이 특정 키워드에 과도하게 수렴한다.
    - 시맨틱 임베딩(후보 3)은 Coherence는 다소 낮으나, Diversity과 Category Alignment 하락 폭이 작아 전반적인 균형과 안정성이 더 우수하다.
    - 장기적인 사용자 경험 관점에서는 시맨틱 임베딩이 유리하며, 쿼리 형태별 정합성 비교는 추후 추가 실험이 필요하다.


| 후보 | 적절성 판단 |
|-----|----------|
| 수치 임베딩 | ❌ 베이스라인 검증용으로는 유의미하나, 실제 추천 품질은 제한적 |
| 키워드 매핑 | ⚠️ 단기 Coherence는 우수하나, 편향 및 다양성 저하 위험 존재 |
| 시맨틱 | ⚠️ 단순 매핑 방식 / LLM 활용 쿼링 고려, 성능 비교 필요 |



<br>


### 5. 결정 및 정당화

**1차적으로 키워드 매핑 기반 사용자–운동 벡터 매칭 방식을 채택하고, 추후 최적화 실험 결과에 따라 시맨틱 임베딩(LLM 쿼링) 방식을 단계적으로 도입할 여지를 둔다.**

**결과에 따른 리스크 정당화:**

> **서비스 영향도: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 단점 / 리스크 | 영향 설명 | 서비스 영향도 | 정당화 사유 | 완화 전략 |
|------------|---------|------------|---------|----------|
| **추천 편향 가능성** | 키워드 중심 매핑으로 특정 운동 군집에 수렴 가능 | 🟡 | 초기 단계에서는 단순성과 예측 가능성이 더 중요 | Diversity re-ranking 적용 |
| **표현력 한계** | 복합적·암묵적 사용자 의도 반영이 제한적 | 🟡 | 1차 목표는 안정적 베이스라인 확보 | 시맨틱 임베딩 실험 병행 |
| **향후 구조 변경 비용** | LLM 도입 시 파이프라인 변경 필요 | 🟢 | 초기부터 확장 가능 구조로 설계 | 임베딩 모듈 분리 |
| **성능-비용 불확실성** | LLM 호출 비용 대비 성능 이득 불확실 | 🟢 | 사전 실험을 통해 점진적 검증 가능 | 오프라인 평가 후 단계적 도입 |


**테스트 한계 및 후속 조치:**
- 30명 더미데이터 기반 실험으로는 통계적 유의성 검증이 어려움 → 실제 사용자 데이터로 확장 필요
- 학습 없는 baseline 비교이므로, 키워드 매핑 방식에 대한 파라미터·가중치 조정 효과 추가 검증 필요
- 실시간 추론 환경(FastAPI 서버)에서 end-to-end latency 재측정 필요
- **추가 검증 사항**
  - 키워드-키워드 vs 시맨틱-시맨틱 구성에 따른 추천 성능(Coherence, Diversity, Category Alignment) 비교
  - 시맨틱 임베딩 방식에 대해 **LLM 쿼링 vs 단순 매핑** 간 성능·비용·지연 트레이드오프 분석




<br>

---

<br>



## [ADR-004] 사용자 임베딩 생성 전략 결정

예상 도입 버전: v2~v3

| Date | Status | - |
|------|--------|---|
| 2026-01-20 | Accepted | 하이브리드 방식 결정 |

<br>

### 1. 배경 및 문제 정의

> 사용자 임베딩을 매 요청마다 생성할 것인가, 주기적으로 업데이트할 것인가, 아니면 정보의 성격에 따라 혼합 전략을 사용할 것인가?

- **배경**:
    - 초기 설계에서는 매 요청마다 사용자 임베딩을 생성하는 방식을 가정하였다.
    - 그러나 사용자 설문 정보에 더해 누적 활동 데이터까지 입력으로 포함할 경우, 입력 데이터 규모 증가로 인해 임베딩 생성 지연이 발생할 가능성이 있다.
    - 이에 따라 실시간 임베딩 전략의 성능 한계와 대안 전략에 대한 검토가 필요해졌다.

- **제약 조건**:
    - 실시간 임베딩 정책을 적용할 경우, 추천 요청이 동시다발적으로 발생하면 임베딩 연산이 공용 병목 자원으로 작용하여 전체 응답 지연이 증가할 수 있다.
    - 사전 임베딩 정책을 적용할 경우, 정책 주기 이후에 발생한 최신 사용자 행동 데이터가 즉시 반영되지 않아 추천 결과의 최신성이 저하될 수 있다.

- **목표**:
    - 최신 사용자 활동이 추천 결과에 체감 가능한 수준으로 반영되는 구조를 확보한다.
    - MVP 단계에서 고도화 단계로 확장 시, 임베딩 전략 변경 없이 버저닝 확장이 가능하도록 설계한다.
    - 사용자 추천 응답의 P95 지연 시간을 300ms 이하로 유지한다.

<br>

### 2. 고려 대상

| 순서 | 후보 | 설명 | 주요 장점 | 주요 단점 | DB 필요 여부 |
|-----|-----|-----|---------|---------|------------|
| 1 | **실시간 임베딩** | 매 요청마다 모든 사용자 입력을 임베딩 | 요청 시점의 최신 정보 완전 반영 | 임베딩 지연 누적, 요청 부하 증가 | ❌ |
| 2 | **사전 임베딩** | 정책에 따라 사용자 임베딩을 주기적으로 생성·저장 | 요청 시 계산량 최소화, 응답 속도 안정적 | 정책 주기 사이의 정보는 반영 불가 | ✅ |
| 3 | **하이브리드** | 시간에 둔감한 정보(정적)는 사전, 시간 민감 정보(동적)는 실시간 임베딩 | 최신성·성능 간 균형 가능 | 구현 복잡도 증가,<br>벡터 간 생성 시점 불일치로 인한 사용자 상태 표현 왜곡 가능성 고려 (추가 정책 필요) | ✅ |


<br>


### 3. 의사결정 기준 및 성능 지표

> **우선순위: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 지표 | 설명 | 우선순위 | 선정 이유 |
|-----|-----|-------|---------|
| **추천 정책** | 운동 추천 기준 및 추천 시점 정책 | 🔴 | 사용자 임베딩에 어떤 정보를 얼마나 반영할지, 시간 민감도(time sensitivity)를 어디에 둘 것인지를 결정하는 핵심 기준 |
| **버저닝** | 단계적 기능 확장이 가능한 구조인지 여부 | 🟡 | MVP 이후 추천 로직이 고도화될 것을 고려할 때 구조적 유연성이 중요하나, 중요한 고려 대상은 아님 |
| **임베딩 지연** | 임베딩 생성에 소요되는 시간 | 🟡 | 추천 정책 특성 상 실시간성이 크게 중요하지는 않지만, 지연시간 문제는 항상 고려해야 함 |




<br>




### 4. 의사결정 근거 1 - 임베딩 맥락 및 추천 정책 고려

우리 프로젝트의 추천시스템은 **사용자 정보를 시간 민감도에 따라 분리**하여 임베딩하고, 이를 조합해 최종 사용자 표현을 구성하는 구조를 따른다.

**루틴 추천 시점:**
1. 회원가입 시 (초기 루틴 생성)
2. 설문조사 수정 시 (주 1회 권장, 사용자 선택 시 즉시)

```
컨텍스트 벡터 = embedding(설문조사)  
  → 추천 시점에 항상 최신: 루틴 생성 = 설문 갱신 시점
  
로그 벡터 = embedding(활동 데이터)  
  → 과거 누적 기록: 이전 루틴 수행 이력, 비대칭 정보 등
  
사용자 벡터 = 컨텍스트 벡터 × α + 로그 벡터 × (1-α)
```
| 후보 | 적절성 판단 |
|------|-----------|
| **실시간 임베딩** | ❌ 활동 데이터(과거 누적 기록)까지 매 요청마다 임베딩 시 불필요한 연산 비용 발생 |
| **사전 임베딩** | ❌ 설문조사(최신 정보)가 즉시 반영되지 않아 사용자가 설문 수정 후 이전 정보 기반 루틴을 받게 되는 문제 발생 |
| **하이브리드** | ✅ 설문조사(실시간 임베딩) + 활동 데이터(사전 임베딩) 분리로 최신성과 효율성 동시 확보<br>✅ 콜드 스타트 시 활동 데이터 부재 → 컨텍스트 벡터만으로 자연스러운 Fallback 가능 |


<br>


### 5. 의사결정 근거 2 - 버저닝 계획

사용자 임베딩 전략은 서비스 성숙도에 따라 단계적으로 확장되는 것을 전제로 한다.  
각 버전은 입력 데이터의 범위와 추천 방식이 명확히 구분되며, 이전 버전과의 구조적 연속성을 유지한다.

| version | input | method |
|---------|-------|--------|
| v1 | 사용자 설문조사 | 룰베이스 |
| v2 | 사용자 설문조사 | Embedding Similarity |
| v3 | 사용자 설문조사 + 사용자 활동 데이터 | Embedding Similarity |

| 후보 | 적절성 판단 |
|------|-----------|
| **실시간 임베딩** | ✅ → ❌ v2에서는 설문조사만 처리하여 적합하나, v3 확장 시 활동 데이터 추가로 임베딩 지연 누적<br>△ v2→v3 전환 시 구조적 변경 없이 확장 가능하지만 성능 저하 우려 |
| **사전 임베딩** | ❌ v2 초기 단계부터 설문 수정 즉시 반영 불가로 구조적 한계 존재<br>❌ v2→v3 전환 시에도 최신성 문제 해결 불가 |
| **하이브리드** | ✅ v2→v3 전환 시 컨텍스트 임베딩 로직(실시간) 100% 재사용<br>✅ 로그 벡터(사전 임베딩)만 추가하여 확장, 기존 추천 파이프라인 불변<br>✅ 활동 데이터 배치 갱신 주기를 독립적으로 조정 가능하여 유연성 확보 |

<br>

### 7. 결정 및 정당화
**본 시스템에서는 하이브리드 방식을 선택한다.**

**선정 이유:**  
- **추천 시점 특성 반영**: 설문(최신)은 실시간, 활동 기록(과거 누적)은 사전 임베딩으로 자연스러운 분리
- **응답 속도 확보**: 로그 벡터 사전 계산으로 설문 임베딩만 실시간 수행, P95 지연 300ms 이내 가능
- **버저닝 유연성**: v2 컨텍스트 임베딩 로직 100% 재사용, 로그 벡터만 추가
- **콜드 스타트 자연 지원**: 회원가입 시 로그 벡터 부재 → 컨텍스트만으로 추천


**결과에 따른 리스크 정당화:**

> **서비스 영향도: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 단점 / 리스크 | 영향 설명 | 서비스 영향도 | 정당화 사유 | 완화 전략 |
|------------|---------|------------|----------|---------|
| **구현 복잡도 증가** | 실시간·사전 임베딩 경로 분리 필요 | 🟡 | 추천 품질과 버저닝 확장성 확보를 위한 필연적 복잡도 | 컨텍스트/로그 임베딩 파이프라인 인터페이스 명확 분리, 추상화 계층 도입 |
| **컨텍스트 임베딩 지연** | 설문 수정 시마다 실시간 임베딩 연산 필요 | 🟢 | 루틴 생성 시점이 한정적(회원가입, 주 1회 설문 수정)이며 실시간 대화형 서비스가 아니므로 수 초 내외 지연 허용 가능 | 경량 임베딩 모델 선택, 임베딩 결과 캐싱, 비동기 처리 UI 제공 (로딩 화면) |
| **로그 벡터 갱신 정책 복잡도** | 운동 완료 시점과 벡터 갱신 시점 동기화 관리 필요 | 🟢 | 활동 데이터는 누적 패턴 분석이 목적이며 즉시성 요구 없음 | 배치 갱신 주기 명확화, 운동 완료 이벤트 기반 비동기 재계산 트리거 정의 |

<br>

---

<br>


## [ADR-005] MCP 도입 여부 결정

예상 도입 버전: V1

| Date | Status | - |
|------|--------|---|
| 2026-01-15 | Accepted | Non-MCP 유지 |

<br>

### 1. 배경 및 문제 정의

> **현재의 추천시스템 추론 파이프라인 구조에서 MCP 도입이 구조적·운영적 이점을 제공하는가?**

- **배경**
  - 추천 결과 생성은 서버 내부 파이프라인 중심으로 동작
  - 외부 연계는 LLM API 및 User Vector Store 조회로 제한
  - Item Retrieval은 내부 Embedded Item Vector Store(ChromaDB)에서 수행

- **제약 조건**
  - LLM의 동적 Tool 선택, 런타임 오케스트레이션은 사용하지 않음
  - 파이프라인은 조건 분기 없는 정적·시퀀셜 구조

- **목표**
  - 외부 시스템 연계 범위를 명확히 정의
  - 현 단계에서 MCP 도입 필요성 여부를 구조적으로 판단


<br>


### 2. 고려 대상

| 순서 | 후보 이름 | 설명 | 적용 범위 / 방식 | 주요 장점 | 주요 단점 |
|-----|--------|-----|---------------|--------|---------|
| 1 | **MCP 도입** | LLM 중심의 Tool 호출 및 외부 연계 오케스트레이션 | 추론 파이프라인 전반 | 프로토콜 기반 확장 가능 | 관리 복잡도 증가 |
| 2 | **Non-MCP 구조 유지** | 서버 내부에서 명시적 Client Module로 외부 호출 관리 | **외부 API 호출 구간** | 단순한 실행 흐름 | 동적 오케스트레이션 미지원 |

<br>

### 3. 의사결정 기준 및 성능 지표

> **우선순위: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 지표 | 설명 | 우선순위 | 선정 이유 |
|------|------|----------|-----------|
| **External Scope 명확성** | 외부 연계 범위의 제한 여부 | 🔴 | 시스템 복잡도와 직결 |
| **Execution Determinism** | 실행 흐름의 예측 가능성 | 🔴 | 디버깅·운영 안정성 |
| **LLM 책임 경계** | LLM 역할의 명확성 | 🟡 | 추론 제어권 분리 |
| **Protocol Overhead** | 추가 관리 비용 | 🟡 | 현재 구조 대비 이점 판단 |



<br>



### 4. 의사결정 근거 – 구조적 비교

#### 4.1 외부 시스템 상호작용 범위

| 시나리오 | 연계 대상 | 호출 주체 | 목적 | 빈도 |
|--------|--------|---------|-----|-----|
| 사용자 응답 생성 | LLM API / sLLM | Server | 추천 결과 해석·설명 생성 | 요청당 |
| 장기 사용자 컨텍스트 조회 | User Vector Store | Server | 중·장기 사용자 성향 로드 | 요청당 |

- 외부 호출은 서버 내부 파이프라인에서만 발생
- LLM은 설명 생성 역할만 수행하며 Tool 선택 권한 없음


#### 4.2 실행 구조 특성
- 조건 분기 없는 정적·시퀀셜 실행
- 런타임 오케스트레이션 불필요
- 외부 연계 수가 제한적이며 고정됨



<br>



### 5. 결정 및 정당화

**본 시스템에서는 MCP를 도입하지 않고 Non-MCP 기반 외부 연계 구조를 유지한다.**


**결과에 따른 리스크 정당화**

> **서비스 영향도: 🔴 높음 | 🟡 중간 | 🟢 낮음**

| 단점 / 리스크 | 영향 설명 | 서비스 영향도 | 정당화 사유 | 완화 전략 |
|------------|---------|------------|---------|----------|
| **동적 확장성 제한** | Tool 기반 오케스트레이션 미지원 | 🟢 | 현재 요구사항에 불필요 | Provider abstraction 유지 |
| **향후 구조 변경 비용** | MCP 도입 시 재구성 필요 | 🟡 | 초기 구조 단순성 우선 | Client Module 캡슐화 |

- 현재 시스템은 외부 연계가 제한적이며 실행 흐름이 명확하다.
- MCP 도입으로 인한 관리 복잡도 증가가 구조적 이점을 상회하지 않으므로, 현 단계에서는 Non-MCP 구조를 의도적으로 선택한다.

**(+) Non-MCP 외부 호출 구조**

```text
[Inference Pipeline]
 → [User Vector Store Client]
 → [LLM Client Module]
 → [External API]
```


## [ADR-006] 추천시스템 V1 V2 성능 비교 테스트

### 5회 테스트 결과 해석

**측정 신뢰도 확인:**

- `overhead` V2: 0.1~0.4s → 폴링 간격(0.5s) 이하, 정상
- `server_sec ≈ e2e` V2: 3.4~9.1s ↔ 3.5~9.2s → 거의 일치

**핵심 수치:**

| V1 LLM V2 비동기 | V1 LLM | V2 비동기 |
|---|---:|---:|
| mean | 13.0s | 5.4s |
| min | 11.5s | 3.6s |
| max | 15.6s | **9.2s** |
| stdev | 1.7s | **2.2s** |

`V1 mean=13.0s stdev=1.7s → 대부분 11.3~14.7s 사이 V2 mean=5.4s stdev=2.2s → 대부분 3.2~7.6s 사이`

stdev가 mean보다 훨씬 크다면 "평균이 의미 없는" 상황이므로 반복 횟수(--repeat)를 늘려야 한다.

### 5회 / 10회 측정 결과 해석

5회 → 10회로 늘렸을 때 stdev 변화:

| 5회 stdev 10회 stdev | V1 | V2 |
|---|---:|---:|
| 5회 stdev | 1.743s | **2.212s** |
| 10회 stdev | 2.075s (안정) | **0.868s** (크게 감소) |

V2 stdev가 절반 이하로 줄었다.  
5회 때 9.2s짜리 이상값 1개가 stdev를 2배 이상 부풀렸던 것이 10회로 희석되었다.  
**10회 이상부터 신뢰할 수 있는 수치**  

#### 핵심 수치

`V1 mean 14.6s ÷ V2 mean 4.9s = 약 3배 차이`

**stdev/mean 비율 (변동계수):**

- V1: 2.075 / 14.613 = **14.2%** → LLM치고 안정적
- V2: 0.868 / 4.882 = **17.8%** → 마찬가지로 허용 범위

**overhead:**

- `mean` 0.272s < `POLL_INTERVAL_SEC`(0.5s) → 정상. 대부분의 task가 폴링 1~2회 이내에 감지됨
- 이상값은 LLM의 태생적인 응답 시간 비결정성 - 제거할 수 없고, **SLA를 잡는다면 mean이 아닌 max(7.1s) 또는 p95 기준**으로 잡는 것이 안전

#### 요약

| 지표 V1 V2 판단 | V1 | V2 | 판단 |
|---|---:|---:|---|
| mean | 14.6s | 4.9s | V2가 3배 빠름 |
| stdev | 2.1s | 0.9s | V2가 더 안정적 |
| 최악 케이스 | 18.3s | 7.1s | V2가 2.6배 빠름 |
| 폴링 오버헤드 | — | 0.27s | 무시 가능 |

#### 측정 결과

```text
서버 연결 OK  status=healthy  version=v2.0.0

── V1 측정 중 (×10) ──
  V1 [1/10]  e2e=14.186s  status=COMPLETED
  V1 [2/10]  e2e=18.326s  status=COMPLETED
  V1 [3/10]  e2e=17.994s  status=COMPLETED
  V1 [4/10]  e2e=13.576s  status=COMPLETED
  V1 [5/10]  e2e=12.791s  status=COMPLETED
  V1 [6/10]  e2e=15.300s  status=COMPLETED
  V1 [7/10]  e2e=12.506s  status=COMPLETED
  V1 [8/10]  e2e=14.843s  status=COMPLETED
  V1 [9/10]  e2e=13.843s  status=COMPLETED
  V1 [10/10]  e2e=12.770s  status=COMPLETED

── V2 측정 중 (×10) ──
  V2 [1/10]  e2e=4.570s  server≈4.513s  overhead≈0.057s  status=COMPLETED
  V2 [2/10]  e2e=5.086s  server≈5.042s  overhead≈0.044s  status=COMPLETED
  V2 [3/10]  e2e=4.567s  server≈4.179s  overhead≈0.388s  status=COMPLETED
  V2 [4/10]  e2e=5.075s  server≈4.832s  overhead≈0.243s  status=COMPLETED
  V2 [5/10]  e2e=4.078s  server≈3.648s  overhead≈0.430s  status=COMPLETED
  V2 [6/10]  e2e=4.075s  server≈3.771s  overhead≈0.304s  status=COMPLETED
  V2 [7/10]  e2e=4.580s  server≈4.295s  overhead≈0.285s  status=COMPLETED
  V2 [8/10]  e2e=5.085s  server≈4.704s  overhead≈0.381s  status=COMPLETED
  V2 [9/10]  e2e=7.114s  server≈6.927s  overhead≈0.187s  status=COMPLETED
  V2 [10/10]  e2e=4.586s  server≈4.187s  overhead≈0.398s  status=COMPLETED

══════════════════════════════════════════════════════════════
  버전별 추천 응답 시간 통합 보고서
══════════════════════════════════════════════════════════════
                    V1  LLM (동기)V2  비동기 (vector | llm)
──────────────────────────────────────────────────────────────
  [E2E 시간]    (POST 전송 ~ COMPLETED 수신, 클라이언트 측정)
  mean                   14.613s          4.882s
  min                    12.506s          4.075s
  max                    18.326s          7.114s
  stdev                   2.075s          0.868s
──────────────────────────────────────────────────────────────
  [서버 처리]   (completedAt − POST 전송 시각, localhost 기준)
  mean                   14.611s          4.610s
  min                    12.503s          3.648s
  max                    18.325s          6.927s
──────────────────────────────────────────────────────────────
  [폴링 오버헤드]  (e2e − server, V1은 동기라 해당 없음)
  mean                    0.003s          0.272s
  min                     0.001s          0.044s
  max                     0.005s          0.430s
──────────────────────────────────────────────────────────────
  V2  비동기 (vector | llm) E2E mean이 V1  LLM (동기) 보다  9.732s  빠름
══════════════════════════════════════════════════════════════
```