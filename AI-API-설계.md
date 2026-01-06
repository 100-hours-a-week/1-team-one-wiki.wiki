# AI API 설계 문서

> 설계 단계에서 작성된 명세서로, 추후 구현 단계에서 로직에 따라 데이터 스키마가 변경될 수 있음  
> [Google Sheet](https://docs.google.com/spreadsheets/d/1r4NZmMe8KqGv96QwOdPSX44H5qY-w8YJR4NU99IVZCA/edit?gid=0#gid=0)

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2024-01-04 | 초기 API 설계 |
| 1.0.1 | 2024-01-05 | 수정할 부분 "✍️" 처리 |
| 1.0.2 | 2024-01-06 | 데이터 스키마 수정: hold/rep 반영 |


---




* [API 엔드포인트 목록](#api-엔드포인트-목록)
  * [1. 루틴 생성 요청 API](#루틴-생성-요청-api)
  * [2. 작업 상태 조회 API](#작업-상태-조회-api)
  * [3. 작업 취소 API](#작업-취소-api)
  * [4. 실시간 상태 Push (SSE) API](#임시-실시간-상태-push-sse-api)
* [공통 사항](#공통-사항)



## API 엔드포인트 목록
| No.|            Path             |  Method  | Description |
|----|-----------------------------|----------|-------------|
| 1  | `/api/routines`             |  `POST`  | 루틴 생성 요청 |
| 2  | `/api/routines/{task_id}`   |  `GET`   | 작업 상태 조회 (폴백용) |
| 3  | `/api/routines/{task_id}`   | `DELETE` | 작업 취소 |
| 4  | `/api/health`               |  `GET`   | 헬스 체크 |
| *  | `/api/routines/{task_id}`   |  `SSE`   | 실시간 push 알림 (Event Stream) |



---



### 루틴 생성 요청 API
사용자의 건강 설문조사 응답을 분석하여 맞춤형 운동 루틴 생성 작업을 큐에 등록하고, 작업 식별자를 반환한다.

**Endpoint**  
`POST /api/routines`

#### Request
```json
{
  "survey": "*survey",    // 설문조사 응답
  "routine_count": "int"  // 생성할 루틴 개수
}
```

| Location | Field | Type | Required | Description |
|----------|-------|------|----------|-------------|
| Header | `Content-Type` | `string` | ✅ | application/json |
| Header | `Authorization` | `✍️` | ✅ | 인증 토큰 |

#### Response
```json
{
  "task_id": "string" // 생성된 루틴 생성 작업의 고유 식별자
}
```

| Status | Description |
|--------|-------------|
| `200 OK` | 루틴 생성 작업이 큐에 등록되고 task_id 반환 |
| `400 Bad Request` | 필수 파라미터 누락 또는 요청 값 검증 실패 |
| `422 Unprocessable Entity` | 요청 데이터 타입 또는 값 범위 오류 |
| `429 Too Many Requests` | 요청 한도 초과 |
| `500 Internal Server Error` | 서버 내부 오류 또는 작업 큐 연결 실패 |


#### Example
<details>
<summary><code>POST /api/routines/generate</code></summary>

**Request**
```json
{✍️}
```
**Response:200**
```json
{
  "task_id": "task_9f3a2c1b"
}
```

**Response:400**
```json
{
  "detail": "필수 파라미터가 누락되었거나 요청 값이 올바르지 않습니다.",
  "error_code": "BAD_REQUEST"
}
```

**Response:422**
```json
{
  "detail": "요청 데이터의 타입 또는 값 범위가 유효하지 않습니다.",
  "error_code": "UNPROCESSABLE_ENTITY"
}
```

**Response:429**
```json
{
  "detail": "요청 한도를 초과했습니다. 잠시 후 다시 시도해주세요.",
  "error_code": "TOO_MANY_REQUESTS"
}
```

**Response:429**
```json
{
  "detail": "서버 내부 오류로 루틴 생성 작업을 처리할 수 없습니다.",
  "error_code": "INTERNAL_SERVER_ERROR"
}
```
</details>


---


### 작업 상태 조회 API
루틴 생성 작업의 현재 상태와 진행 정보를 HTTP GET 방식으로 조회할 수 있는 폴백용 API (2초 간격 Polling 권장)

**Endpoint**  
`GET /api/routines/{task_id}`

#### Request
```json
// Request Body 없음 (GET 요청)
```
| Location | Field | Type | Required | Description |
|----------|-------|------|----------|-------------|
| Path | `task_id` | `string (UUID)` | ✅ | 조회할 루틴 생성 작업의 고유 식별자 |
| Header | `Authorization` | `✍️` | ✅ | 인증 토큰 |

#### Response
```json
// 그냥 예시 - 확정 아님, 수정될 수 있음
{
  "task_id": "string (UUID)", // 조회할 루틴 생성 작업의 고유 식별자
  "status": "string",         // 작업 상태
  "progress": "int",          // 작업 진행도 (%)
  "current_step": "string",   // 현재 진행 중인 단계
  "routines": "*routines",    // 작업 완료 시 루틴을 담을 부분
  "summary" : {
    "total_routines": "int",
    "total_exercises": "int"
  },
  "error_message": "string",  // 에러 메시지
  "completed_at": "string",     // 플랜 생성 시간
}
```
| Status | Description |
|--------|-------------|
| `200 OK` | 작업 상태 및 진행 정보 조회 성공 |
| `401 Unauthorized` | 인증 토큰이 유효하지 않거나 만료됨 |
| `404 Not Found` | 존재하지 않거나 만료된 작업 (TTL 1시간) |


#### Example

<details>
<summary><code>GET /api/routines/{task_id}</code></summary>

**200 (진행중)**
```json
{
  "task_id": "9f3a2c1b-7c1e-4a6b-9d3a-2c1b7c1e4a6b",
  "status": "IN_PROGRESS",
  "progress": 45,
  "current_step": "ANALYZING_SURVEY",
  "routines": null,
  "summary": null,
  "error_message": null,
  "completed_at": null
}
```
**200(완료)**
```json
{
  "task_id": "9f3a2c1b-7c1e-4a6b-9d3a-2c1b7c1e4a6b",
  "status": "COMPLETED",
  "progress": 100,
  "current_step": "DONE",
  "routines": [
    {
      "routine_id": "routine_001",
      "name": "Morning Stretch",
      "exercises": [
        { "exercise_id": "ex_01", "name": "Neck Stretch", "duration": 60 }
      ]
    }
  ],
  "summary": {
    "total_routines": 1,
    "total_exercises": 1
  },
  "error_message": null,
  "completed_at": "2026-01-06T15:42:10Z"
}
```

**200 (실패)**
```json
{
  "task_id": "9f3a2c1b-7c1e-4a6b-9d3a-2c1b7c1e4a6b",
  "status": "FAILED",
  "progress": 100,
  "current_step": "FAILED",
  "routines": null,
  "summary": null,
  "error_message": "설문 데이터를 분석하는 과정에서 오류가 발생했습니다.",
  "completed_at": "2026-01-06T15:40:02Z"
}
```

**401**
```json
{
  "detail": "인증 토큰이 유효하지 않거나 만료되었습니다.",
  "error_code": "UNAUTHORIZED"
}
```

**404**
```json
{
  "detail": "존재하지 않거나 만료된 작업입니다.",
  "error_code": "TASK_NOT_FOUND"
}
```
</details>



---



### 작업 취소 API
진행 중인 루틴 생성 작업에 대해 취소를 요청하는 API. 단, 이미 실행 중인 AI 처리는 즉시 중단되지 않을 수 있다.

**Endpoint**  
`DELETE /api/routines/{task_id}`

#### Request
```json
// Request Body 없음 (DELETE 요청)
```
| Location | Field | Type | Required | Description |
| -------- | ----- | ---- | -------- | ----------- |
| Path     | `task_id` | `string (UUID)` | ✅ | 취소할 루틴 생성 작업의 고유 식별자 |
| Header   | `Authorization` | `✍️` | ✅ | 인증 토큰 |


#### Response
```json
// 204 No Content 시 응답 본문 없음
```
| Status                      | Description                    |
| --------------------------- | ------------------------------ |
| `204 No Content`            | 작업 취소 요청이 정상적으로 접수됨 (응답 본문 없음) |
| `401 Unauthorized`          | 인증 토큰이 유효하지 않거나 만료됨            |
| `404 Not Found`             | 존재하지 않는 Task ID                |
| `409 Conflict`              | 이미 완료된 작업으로 취소 불가              |
| `500 Internal Server Error` | 서버 내부 오류 또는 작업 취소 처리 실패        |


#### Example

<details>
<summary><code>DELETE /api/routines/{task_id}</code></summary>

**200**  
None

**401**
```json
{
  "detail": "인증 토큰이 유효하지 않거나 만료되었습니다.",
  "error_code": "UNAUTHORIZED"
}
```

**404**
```json
{
  "detail": "존재하지 않는 작업입니다.",
  "error_code": "TASK_NOT_FOUND"
}
```

**409**
```json
{
  "detail": "이미 완료된 작업으로 취소할 수 없습니다.",
  "error_code": "TASK_ALREADY_COMPLETED"
}
```

**500**
```json
{
  "detail": "작업 취소 처리 중 서버 오류가 발생했습니다.",
  "error_code": "INTERNAL_SERVER_ERROR"
}
```
</details>



---


### 헬스 체크 API
API 서버, LLM 서비스 등 주요 의존 서비스의 상태를 확인하기 위한 공개 API

**Endpoint**  
`GET /api/health`

#### Request
```json
// Request Body 없음 (Public endpoint)
```
**Request Headers**: None (Public endpoint)
```json
{
  "status": "healthy | degraded | unhealthy", // 전체 시스템의 헬스 상태 요약
  "version": "string",              // 현재 실행 중인 API 서버 애플리케이션 버전
  "timestamp": "string (ISO 8601)", // 헬스 체크 응답 생성 시각 (ISO 8601 포맷) - 응답 시점 확인용
  "services": { // // 의존 서비스별 상태 정보
    "vector_db": "string",  // vectorDB 연결 여부
    "llm_service": "string" // LLM 추론 서비스 상태
  }
}
```
#### Response
| Status                    | Description             |
| ------------------------- | ----------------------- |
| `200 OK`                  | 모든 서비스가 정상적으로 동작 중      |
| `503 Service Unavailable` | 일부 서비스 장애 또는 전체 서비스 비정상 |



#### Example
<details>
<summary><code>GET /api/health</code></summary>

**200 (100%)**
```json
{
  "status": "healthy",
  "version": "1.3.2",
  "timestamp": "2026-01-06T16:12:45Z",
  "services": {
    "vector_db": "healthy",
    "llm_service": "healthy"
  }
}
```

**200(not 100%)**
```json
{
  "status": "degraded",
  "version": "1.3.2",
  "timestamp": "2026-01-06T16:13:02Z",
  "services": {
    "vector_db": "healthy",
    "llm_service": "timeout"
  }
}
```

**503**
```json
{
  "detail": "일부 핵심 의존 서비스가 정상적으로 동작하지 않습니다.",
  "error_code": "SERVICE_UNAVAILABLE"
}
```
</details>





---


### [임시] 실시간 상태 Push (SSE) API
> :bulb: AI서버->BE서버로 API 요청 방식 활용 시, 구현하지 않을 Endpoint

AI 서버가 루틴 생성 작업의 진행 상태와 최종 결과를 Server-Sent Events(SSE)를 통해 실시간으로 Push하는 API로, 클라이언트는 단방향 스트리밍 연결을 통해 Polling 없이 낮은 지연 시간으로 작업 상태를 수신할 수 있다.

**Endpoint**  
`GET /api/routines/{task_id}/events`

#### Request
```json
```
| Location | Field | Type | Required | Description |
|----------|-------|------|----------|-------------|
| Path | `task_id` | `string (UUID)` | ✅ | 추적할 루틴 생성 작업의 고유 식별자 |
| Query | `token` | `string` | ✅ | 인증 토큰 (SSE 연결 시 쿼리 파라미터 사용) |

#### Response
```json
```
| Status | Description |
|--------|-------------|
| `200 OK` | 루틴 생성 작업이 큐에 등록되고 task_id 반환 |
| `400 Bad Request` | 필수 파라미터 누락 또는 요청 값 검증 실패 |
| `401 Unauthorized` | 인증 토큰이 유효하지 않거나 만료됨 |
| `422 Unprocessable Entity` | 요청 데이터 타입 또는 값 범위 오류 |
| `429 Too Many Requests` | 요청 한도 초과 |
| `500 Internal Server Error` | 서버 내부 오류 또는 작업 큐 연결 실패 |


#### Progress Event Sequence (AI Worker가 발행하는 순서)
```
1. progress (5%)   → "건강 점수 계산 중..."
2. progress (15%)  → "카테고리 우선순위 분석 중..."
3. progress (40%)  → "AI가 최적의 루틴 전략을 수립 중..."
4. progress (60%)  → "맞춤 운동 검색 중..."
5. progress (80%)  → "루틴 구성 중..."
6. progress (95%)  → "AI가 루틴을 최적화 중..."
7. completed (100%) → 최종 루틴 데이터 전송
```

#### Example

<details>
<summary>Check</summary>
✍️
</details>



---



## 공통 사항
### 설문조사 구조 (미정) - *survey
```json
{}
```

### 플래닝 결과 (예시, 확정 아님) - *routines
```json
{
  "task_id": "string (UUID)",

  // 작업 상태
  "status": "completed | in_progress | failed",
  "progress": 100, // 0 ~ 100 (%)

  "routines": [
    {
      "routine_id": 1,

      // 왜 이 루틴이 이렇게 구성되었는지 (LLM 설명 / 설문 기반)
      "reason": "아침 워밍업 루틴으로 목 건강을 최우선으로 고려하여 허리와 어깨를 보조적으로 구성",

      // 사용자 설문 기반 카테고리 가중치
      "category_distribution": {
        "neck": 0.5,
        "waist": 0.3,
        "shoulder": 0.2
      },

      "exercises": [
        {
          "exercise_id": "ex_001",
          "name": "목 좌우 스트레칭",
          "description": "고개를 천천히 좌우로 기울여 목 옆 근육을 이완",
          "category": "neck",
          "difficulty": 1,

          // 운동 유형에 따라 포즈 정확도 계산 방식이 달라짐
          // hold: 유지형 (시간 기반)
          // reps: 반복형 (횟수 기반)
          "type": "hold",
          "duration": 30,        // seconds (hold일 경우)
          "target_reps": null,   // reps일 경우만 사용

          // 🔑 포즈 정확도 계산을 위한 최소 단위 정의
          // 실제 keypoint 좌표는 실시간 분석에서 사용 (여기선 기준만 전달)
          "pose_evaluation": {
            "method": "angle",          // angle | dtw
            "keypoints": ["nose", "left_ear", "right_ear", "neck"],
            "criteria": {
              "neck_tilt": {
                "min_angle": 20,
                "max_angle": 40,
                "tolerance": 5
              }
            }
          }
        },
        {
          "exercise_id": "ex_shoulder_002",
          "name": "어깨 으쓱 운동",
          "description": "어깨를 귀 쪽으로 끌어올렸다 내림",
          "category": "shoulder",
          "difficulty": 1,

          "type": "reps",
          "duration": null,
          "target_reps": 10,

          "pose_eval": {
            "method": "dtw",             // 반복 동작은 DTW로 시계열 비교
            "keypoints": ["left_shoulder", "right_shoulder", "left_elbow", "right_elbow"],
            "criteria": {
              "sequence_similarity": 0.8  // DTW 유사도 임계값
            }
          }
        }
      ],

      "total_duration": 175
    }
  ]
}
```

### Error Response Format
```json
{
  "detail": "Error message",
  "error_code": "ERROR_CODE"
}
```
| Code                  | HTTP Status | Description      |
| --------------------- | ----------- | ---------------- |
| `VALIDATION_ERROR`    | 422         | 요청 데이터 유효성 검증 실패 |
| `TASK_NOT_FOUND`      | 404         | Task ID 존재하지 않음  |
| `RATE_LIMIT_EXCEEDED` | 429         | 요청 한도 초과         |
| `INTERNAL_ERROR`      | 500         | 서버 내부 오류         |



### 추후 추가
* Authentication: 인증/인가 방식은 추후 적용
* Rate Limiting: 과도한 요청 방지를 위해 Rate Limit 적용 예정 (초과 시 429 반환)
* Error Response 상세 메타데이터: timestamp, path, request_id는 초기 단계에서는 생략
* Error 재시도 시간 정책: Retry 가능 여부만 고려, 구체적인 시간은 운영 데이터 기반으로 결정
* CORS Policy 상세 설정: 개발/운영 환경 확정 후 구체화