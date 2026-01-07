# AI API 설계 문서

> 사용자 설문조사 확정 후 입력 스키마 작성 완료할 예정
> [Google Sheet](https://docs.google.com/spreadsheets/d/1r4NZmMe8KqGv96QwOdPSX44H5qY-w8YJR4NU99IVZCA/edit?gid=0#gid=0)

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2024-01-04 | 초기 API 설계 |
| 1.0.1 | 2024-01-05 | 수정할 부분 "✍️" 처리 |
| 1.0.2 | 2024-01-06 | 데이터 스키마 수정: hold/rep 반영 |
| 1.0.3 | 2024-01-07 | 데이터 스키마 수정:<br>점수 계산 로직 분리 - 키포인트 반환 |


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



---



### 루틴 생성 요청 API
사용자의 건강 설문조사 응답을 분석하여 맞춤형 운동 루틴 생성 작업을 큐에 등록하고, 작업 식별자를 반환한다.

**Endpoint**  
`POST /api/routines`

#### Request
```json
{
  "survey": "*survey",      // 설문조사 응답
  "routine_count": "number" // 생성할 루틴 개수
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
{
  "survey": ✍️,    // 설문조사 응답
  "routine_count": 1  // 생성할 루틴 개수
}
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

<details>
<summary><strong>운동 플랜 반환 스키마</strong></summary>

**전체 Body**:
```json
{
  "task_id": "string",            // 루틴 생성 작업의 고유 식별자 (UUID)
  "status": "string",             // 작업 상태 (예: pending, processing, completed, failed)
  "progress": "number",           // 작업 진행도 (%)
  "current_step": "string",       // 현재 진행 중인 단계명

  "summary": {
    "total_routines": "number",   // 생성된 전체 루틴 수
    "total_exercises": "number"   // 생성된 전체 운동 수
  },

  "error_message": "string",      // 작업 실패 시 에러 메시지 (정상 시 빈 문자열 또는 null)
  "completed_at": "string",       // 플랜 생성 완료 시간 (ISO 8601 문자열)

  "routines": [
    {
      "routine_id": "number",     // 루틴 고유 식별자
      "total_duration": "number", // 루틴 전체 소요 시간 (초)

      "reason": "string",         // 해당 루틴이 이렇게 구성된 이유에 대한 설명
      "category_distribution": {  // 사용자 설문 기반 카테고리 가중치
        "neck": "number",
        "shoulder": "number"
      },

      "exercises": []             // 루틴에 포함된 운동 목록 (exercise 객체 배열)
    }
  ]
}
```

***exercise**:
```json
{
  "exercise_id": "string",        // 운동 고유 식별자
  "name": "string",               // 운동 이름
  "description": "string",        // 운동 설명
  "category": "string",           // 운동 카테고리 (예: neck, shoulder)
  "type": "string",               // 운동 타입 ("hold" | "rep")
  "duration": "number",           // 운동 지속 시간 또는 1회 수행 시간 (초)
  "target_reps": "number | null", // 목표 반복 횟수 (hold 타입의 경우 null)
  "reference_pose": {}            // 기준 자세 또는 기준 동작 정보
}

```

**reference_pose - hold 타입**
```json
{
  "target_keypoints": "array",    // 기준이 되는 주요 관절 목록
  "keyframes": [
    {
      "phase": "string",          // 단계 이름 (예: start, hold)
      "description": "string",    // 해당 단계에 대한 설명
      "keypoints": "array"        // 단계별 관절 좌표 정보
    }
  ]
}
```
| Key | Type | Description |
|---|---|---|
| exercise_id | string | 운동 고유 식별자 |
| name | string | 운동 이름 |
| description | string | 운동 설명 |
| category | string | 운동 카테고리 (예: neck, shoulder) |
| type | string | 운동 타입 (고정: "hold") |
| duration | number | 유지 시간 (초 단위) |
| target_reps | number \| null | 반복 목표 횟수 (hold의 경우 null 허용) |
| reference_pose | object | 기준 자세 정보 |
| reference_pose.target_keypoints | array | 주요 기준 관절 목록 |
| reference_pose.keyframes | array | 자세 단계 정보 |
| reference_pose.keyframes[].phase | string | 단계 이름 (예: start, hold) |
| reference_pose.keyframes[].description | string | 해당 단계 설명 |
| reference_pose.keyframes[].keypoints | array | 단계별 관절 좌표 정보 |


***reference_pose - rep 타입**:
```json
{
  "keyframes": [
    {
      "phase": "string",          // 동작 단계 (예: down, up)
      "timestamp_ratio": "number",// 전체 동작 대비 시간 비율 (0 ~ 1)
      "keypoints": "array"        // 해당 프레임의 관절 좌표
    }
  ],
  "total_duration": "number",     // 전체 기준 동작 시간 (초)
  "fps_hint": "number"            // 기준 FPS (보간·DTW 계산 참고용)
}
```
| Key | Type | Description |
|---|---|---|
| exercise_id | string | 운동 고유 식별자 |
| name | string | 운동 이름 |
| description | string | 운동 설명 |
| category | string | 운동 카테고리 |
| type | string | 운동 타입 (고정: "rep") |
| duration | number | 1회 수행 예상 시간 (초) |
| target_reps | number | 목표 반복 횟수 |
| reference_sequence | object | 기준 동작 시퀀스 |
| reference_sequence.keyframes | array | 동작 프레임 시퀀스 |
| reference_sequence.keyframes[].phase | string | 동작 단계 (예: down, up) |
| reference_sequence.keyframes[].timestamp_ratio | number | 전체 동작 대비 시간 비율 (0~1) |
| reference_sequence.keyframes[].keypoints | array | 해당 프레임의 관절 좌표 |
| reference_sequence.total_duration | number | 전체 기준 동작 시간 (초) |
| reference_sequence.fps_hint | number | 기준 FPS (보간·DTW 참고용) |

</details>


| Status | Description |
|--------|-------------|
| `200 OK` | 작업 상태 및 진행 정보 조회 성공 |
| `401 Unauthorized` | 인증 토큰이 유효하지 않거나 만료됨 |
| `404 Not Found` | 존재하지 않거나 만료된 작업 (TTL 1시간) |


#### Progress Event Sequence (AI Worker가 발행하는 순서)
| status | progress (%) | current_step |
|--------|--------------|--------------|
| `IN_PROGRESS` | 10 | `건강 점수 계산 중` |
| `IN_PROGRESS` | 25 | `카테고리 우선순위 분석 중` |
| `IN_PROGRESS` | 40 | `맞춤 운동 검색 중` |
| `IN_PROGRESS` | 60 | `AI가 최적의 루틴 구성 중` |
| `IN_PROGRESS` | 75 | `최종 추천 결과 검증 중` |
| `COMPLETED` | 100 | `운동 플랜 추천 완료!` (최종 루틴 데이터 전송) |


#### Example

<details>
<summary><code>GET /api/routines/{task_id}</code></summary>

**200 (진행중)**
```json
{
  "task_id": "9f3a2c1b-7c1e-4a6b-9d3a-2c1b7c1e4a6b",
  "status": "IN_PROGRESS",
  "progress": 40,
  "current_step": "맞춤 운동 검색 중",
  "summary": null,
  "error_message": null,
  "completed_at": null,
  "routines": null
}
```
**200(완료)**
```json
{
  "task_id": "9f3a2c1b-7c1e-4a6b-9d3a-2c1b7c1e4a6b",

  "status": "COMPLETED",
  "progress": 100,
  "current_step": "운동 플랜 추천 완료!",

  "summary": {
    "total_routines": 1,
    "total_exercises": 2
  },
  "error_message": null,
  "completed_at": "2026-01-06T15:42:10Z",

  "routines": [
    {
      "routine_id": 1,
      "total_duration": 175,

      "reason": "아침 워밍업 루틴으로 목 건강을 최우선으로 고려하여 허리와 어깨를 보조적으로 구성", // 왜 이 루틴이 이렇게 구성되었는지 (LLM 설명 / 설문 기반)

      // 사용자 설문 기반 카테고리 가중치
      "category_distribution": {
        "neck": 0.5,
        "shoulder": 0.5
      },

      "exercises": [
        {
          "exercise_id": "ex_neck_001",
          "name": "목 좌우 스트레칭",
          "description": "고개를 천천히 좌우로 기울여 목 옆 근육을 이완시킨다",
          "category": "neck",

          "type": "hold",
          "duration": 30,
          "target_reps": null,   // reps일 경우만 사용
          
          "reference_pose": {
            "target_keypoints": [0, 7, 8, 11, 12],
            "keyframes": [
              {
                "phase": "start",
                "description": "준비 자세",
                "keypoints": [
                  [0.500, 0.300, -0.100],
                  [0.450, 0.280, -0.080],
                  [0.550, 0.280, -0.080],
                  [0.400, 0.450, -0.050],
                  [0.600, 0.450, -0.050]
                ]
              },
              {
                "phase": "hold",
                "description": "목 기울인 자세 (유지)",
                "keypoints": [
                  [0.500, 0.300, -0.100],
                  [0.420, 0.250, -0.080],
                  [0.550, 0.280, -0.080],
                  [0.400, 0.450, -0.050],
                  [0.600, 0.450, -0.050]
                ]
              }
            ]
          }
        },
        {
          "exercise_id": "ex_shoulder_002",
          "name": "어깨 으쓱 운동",
          "description": "어깨를 귀 쪽으로 끌어올렸다 내린다",
          "category": "shoulder",

          "type": "reps",
          "duration": null, // hold 일 경우에만 사용
          "target_reps": 10,
          
          "reference_sequence": {
            "keyframes": [
              {
                "phase": "start",
                "timestamp_ratio": 0.0,
                "keypoints": [[0.400, 0.450, -0.050], [0.600, 0.450, -0.050], ...]
              },
              {
                "phase": "quarter",
                "timestamp_ratio": 0.25,
                "keypoints": [[0.400, 0.400, -0.050], [0.600, 0.400, -0.050], ...]
              },
              {
                "phase": "peak",
                "timestamp_ratio": 0.5,
                "keypoints": [[0.400, 0.350, -0.050], [0.600, 0.350, -0.050], ...]
              },
              {
                "phase": "three_quarter",
                "timestamp_ratio": 0.75,
                "keypoints": [[0.400, 0.400, -0.050], [0.600, 0.400, -0.050], ...]
              },
              {
                "phase": "end",
                "timestamp_ratio": 1.0,
                "keypoints": [[0.400, 0.450, -0.050], [0.600, 0.450, -0.050], ...]
              }
            ],
            "total_duration": 2.0, // 시간 정규화(Time Normalization)용
            "fps_hint": 30         // 프론트엔드 성능 최적화 힌트 & 카운팅 안정성 판단
          }
        }
      ]
    }
  ]
}
```

**200 (실패)**
```json
{
  "task_id": "9f3a2c1b-7c1e-4a6b-9d3a-2c1b7c1e4a6b",
  "status": "FAILED",
  "progress": 100,
  "current_step": "FAILED",
  "summary": null,
  "error_message": "설문 데이터를 분석하는 과정에서 오류가 발생했습니다.",
  "completed_at": "2026-01-06T15:40:02Z",
  "routines": null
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
  "services": {                     // 의존 서비스별 상태 정보
    "vector_db": "string",          // vectorDB 연결 여부
    "llm_service": "string"         // LLM 추론 서비스 상태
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




## 공통 사항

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