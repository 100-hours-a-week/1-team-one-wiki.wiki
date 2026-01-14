# AI API 명세서

> RestAPI: [Google Sheet](https://docs.google.com/spreadsheets/d/1r4NZmMe8KqGv96QwOdPSX44H5qY-w8YJR4NU99IVZCA/edit?gid=0#gid=0)  
> ❗️ 공용 에러 반환 반영 전


#### 업데이트 기록
| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-01-04 | 초기 API 설계 |
| 1.0.1 | 2026-01-05 | 수정할 부분 "✍️" 처리 |
| 1.0.2 | 2026-01-06 | DURATION/REPS 반영 |
| 1.0.3 | 2026-01-07 | 점수 계산 로직 분리 - 키포인트 반환 |
| 1.0.4 | 2026-01-07 | ERD 기준으로 key, 내용 정리 |
| 1.0.5 | 2026-01-08 | 생성 요청 시 설문조사 정보 반영 |
| 1.0.6 | 2026-01-08 | 데이터 스키마 전부 RDB 기준 타입으로 통일 |
| 1.0.7 | 2026-01-08 | 설문조사 기반 루틴 생성 요청 스키마 작성 완료 |
| 1.0.8 | 2026-01-12 | 사용자 데이터 추가 |



## Table of Contents

* [API 엔드포인트 목록](#api-엔드포인트-목록)
  * [1. 루틴 생성 요청 API](#1-루틴-생성-요청-api)
  * [2. 작업 상태 조회 API](#2-작업-상태-조회-api)
  * [3. 작업 취소 API](#3-작업-취소-api)
* [공통 사항](#a-공통-사항)
* [전달 사항](#b-전달-사항)






## API 엔드포인트 목록
| No.|            Path             |  Method  | Description |
|----|-----------------------------|----------|-------------|
| 1  | `/api/routines`             |  `POST`  | 루틴 생성 요청 |
| 2  | `/api/routines/{task_id}`   |  `GET`   | 작업 상태 조회 (폴백용) |
| 3  | `/api/routines/{task_id}`   | `DELETE` | 작업 취소 |
| 4  | `/api/health`               |  `GET`   | 헬스 체크 |









### 1. 루틴 생성 요청 API
사용자의 건강 설문조사 응답을 분석하여 맞춤형 운동 루틴 생성 작업을 큐에 등록하고, 작업 식별자를 반환한다.

**Endpoint**  
`POST /api/routines`




#### Request

| Location | Field | Type | Required | Description |
|----------|-------|------|----------|-------------|
| Header | `Content-Type` | `string` | ✅ | application/json |
| Header | `Authorization` | `✍️` | ✅ | 인증 토큰 |


```json
{
  "routine_count": "INT",                 // 생성할 루틴 개수
  "survey": [
    {
      "question_content": "VARCHAR(500)", // 설문 문항 본문
      "selected_option": "TINYINT"        // 선택지 값 (1 ~ 5)
    }
  ],
  "user_data": ...
}
```



#### Response

| Status | Description |
|--------|-------------|
| `200 OK` | 루틴 생성 작업이 큐에 등록되고 task_id 반환 |
| `400 Bad Request` | 필수 파라미터 누락 또는 요청 값 검증 실패 |
| `422 Unprocessable Entity` | 요청 데이터 타입 또는 값 범위 오류 |
| `429 Too Many Requests` | 요청 한도 초과 |
| `500 Internal Server Error` | 서버 내부 오류 또는 작업 큐 연결 실패 |

```json
{
  "task_id": "VARCHAR(36)" // 생성된 루틴 생성 작업의 고유 식별자
}
```





#### Example
<details>
<summary><code>POST /api/routines</code></summary>

**Request**
```json
{
  "routine_count": 1,  // 생성할 루틴 개수
  "survey": [
    {
      "question_content": "최근 1주일 동안, 목 부위의 불편함이나 통증은 어느 정도였나요?",
      "selected_option": 4
    },
    {
      "question_content": "최근 1주일 동안, 어깨 부위에 뻐근함이나 통증을 느낀 정도는 어느 정도였나요?",
      "selected_option": 3
    },
    {
      "question_content": "최근 1주일 동안, 허리(요추) 부위의 불편함이나 통증은 어느 정도였나요?",
      "selected_option": 2
    },
    {
      "question_content": "최근 1주일 동안, 손목 사용 시 불편함이나 부담을 느낀 정도는 어느 정도였나요?",
      "selected_option": 3
    },
    {
      "question_content": "최근 1주일 동안, 하루 평균 장시간 앉아서 보내는 시간은 어느 정도였나요?",
      "selected_option": 5
    },
    {
      "question_content": "최근 1주일 동안, 전반적인 신체 피로감은 어느 정도였나요?",
      "selected_option": 4
    }
  ],
  "user_data": ...
}
```

**Response:200**
```json
{
  "task_id": "550e8400-e29b-41d4-a716-446655440000"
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



### 2. 작업 상태 조회 API
> **기본적으로 작업 결과는 콜백API를 통해 AI 서버에서 직접 전달하나, 오류 등의 이유로 콜백이 불가능한 경우 해당 API를 BE에서 직접 호출하여 작업 상태를 확인하도록 한다.**

루틴 생성 작업의 현재 상태와 진행 정보를 HTTP GET 방식으로 조회할 수 있는 폴백용 API (2초 간격 Polling 권장)

**Endpoint**  
`GET /api/routines/{task_id}`

#### Request

| Location | Field | Type | Required | Description |
|----------|-------|------|----------|-------------|
| Path | `task_id` | `VARCHAR(36)` - UUID | ✅ | 조회할 루틴 생성 작업의 고유 식별자 |
| Header | `Authorization` | `✍️` | ✅ | 인증 토큰 |

```json
// Request Body 없음 (GET 요청)
```




#### Response (RDB type 반영)
| 필드 | 타입 (RDB) | 설명 |
|----------|----------|------|
| `task_id` | `VARCHAR(36)` | 비동기 작업 고유 ID (UUID, 하이픈 포함 고정 길이) |
| `status` | `VARCHAR(20)` | 작업 상태 (`IN_PROGRESS`, `COMPLETED`, `FAILED`) |
| `progress` | `TINYINT` | 작업 진행률 (0 ~ 100) |
| `current_step` | `VARCHAR(100)` | 현재 또는 마지막 수행 단계 설명 |
| `summary.total_routines` | `INT` | 생성된 루틴 개수 (완료 시에만 유효) |
| `summary.total_exercises` | `INT` | 전체 운동 개수 (완료 시에만 유효) |
| `error_message` | `VARCHAR(500)` | 오류 메시지 (FAILED 시에만 사용) |
| `completed_at` | `TIMESTAMP` | 작업 종료 시각 (UTC, ISO 8601 기반) |
| `routines.routine_id` | `INT` | 루틴 식별자 |
| `routines.reason` | `VARCHAR(300)` | 루틴 구성 이유 (자연어 설명) |
| `routines.exercises.exercise_id` | `VARCHAR(50)` | 운동 식별자 |
| `routines.exercises.type` | `VARCHAR(10)` | 운동 타입 (`DURATION`, `REPS`) |
| `routines.exercises.limit_time` | `SMALLINT` | 최대 허용 시간 (초) |
| `routines.exercises.duration_time` | `SMALLINT` | 유지 시간 (초, DURATION 타입) |
| `routines.exercises.target_reps` | `SMALLINT` | 목표 반복 횟수 (REPS 타입) |

```json
{
  "task_id": "VARCHAR(36)",
  "status": "VARCHAR(20)",
  "progress": "TINYINT",
  "current_step": "VARCHAR(100)",

  "summary": {
    "total_routines": "INT",
    "total_exercises": "INT"
  },

  "error_message": "VARCHAR(500)",
  "completed_at": "TIMESTAMP",

  "routines": [
    {
      "routine_id": "INT",
      "reason": "VARCHAR(300)",

      "exercises": [
        {
          "exercise_id": "VARCHAR(50)",
          "type": "VARCHAR(10)",
          "limit_time": "SMALLINT",
          "duration_time": "SMALLINT",
          "target_reps": "SMALLINT"
        }
      ]
    }
  ]
}
```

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
      "reason": "아침 워밍업 루틴으로 목 건강을 최우선으로 고려하여 허리와 어깨를 보조적으로 구성",

      "exercises": [
        {
          "exercise_id": "ex_neck_001",
          "type": "DURATION",
          "limit_time": 30,
          "duration_time": 10,
          "target_reps": null
        },
        {
          "exercise_id": "ex_shoulder_002",
          "type": "REPS",
          "limit_time": 30,
          "duration_time": null,
          "target_reps": 10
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



### 3. 작업 취소 API
진행 중인 루틴 생성 작업에 대해 취소를 요청하는 API. 단, 이미 실행 중인 AI 처리는 즉시 중단되지 않을 수 있다.

**Endpoint**  
`DELETE /api/routines/{task_id}`

#### Request

| Location | Field | Type | Required | Description |
| -------- | ----- | ---- | -------- | ----------- |
| Path     | `task_id` | `VARCHAR(36)` - UUID | ✅ | 취소할 루틴 생성 작업의 고유 식별자 |
| Header   | `Authorization` | `✍️` | ✅ | 인증 토큰 |


```json
// Request Body 없음 (DELETE 요청)
```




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
**Request Headers**: None (Public endpoint)
```json
// Request Body 없음 (Public endpoint)
```






#### Response
```json
{
  "status": "VARCHAR(20)",        // healthy | degraded | unhealthy
  "version": "VARCHAR(50)",       // API 서버 애플리케이션 버전
  "timestamp": "DATETIME",        // 헬스 체크 응답 생성 시각 (ISO 8601)
  "services": {                   // 외부 서비스 연결 여부
    "vector_db": "VARCHAR(20)",   // healthy | degraded | unhealthy | timeout
    "llm_service": "VARCHAR(20)"  // healthy | degraded | unhealthy | timeout
  }
}
```

| Status                    | Description             |
| ------------------------- | ----------------------- |
| `200 OK`                  | 전체 혹은 일부 서비스가 정상적으로 동작 중      |
| `503 Service Unavailable` | 핵심 서비스 장애 또는 전체 서비스 비정상 |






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
* Authentication/CORS Policy: 인증/인가 방식은 추후 적용, 개발/운영 환경 확정 후 구체화
* Rate Limiting: 과도한 요청 방지를 위해 Rate Limit 적용 고려 (초과 시 429 반환)
* Error Response 상세 메타데이터: timestamp, path, request_id는 초기 단계에서는 생략
* Error 재시도 시간 정책: Retry 가능 여부만 고려, 구체적인 시간은 운영 데이터 기반으로 결정




--- 




## BE 전달 사항
* 운동 데이터 동기화 API: 운동 데이터 긁어올 수 있는 api 필요 (벡터DB용)
* AI -> BE로 플랜 데이터 넣을 수 있는 api 필요 (콜백용)


**BE에 추가로 저장해야 하는 운동 데이터**
```
"exercise_id": "VARCHAR(50)", // 식별자
"name": "varchar[50]",
"content": "varchar[500]", // 내용
"effect":  "varchar[500]",  // 효과
"type":  "varchar[20]", // DURATION | REPS
"pose": "json",
"body_parts" : "varchar[50]", // neck | shoulder | wrist | lower_back
"difficulty": "tinyint", // 1 | 2 | 3
"tags": "varchar(500)", // "거북목,손목터널증후군,목통증" (comma-separated)
```

**BE에 저장해야 하는 운동 점수 계산용 데이터**

| Key | Example | Description | REPS | DURATION |
|-----|------|-------------|------|----------|
| exercise_id | ? | 운동 식별자 | :white_check_mark: | :white_check_mark: |
| target_keypoints | [0, 7, 8, 11, 12] | 기준이 되는 주요 관절 목록 | :white_check_mark: | :white_check_mark: |
| total_duration   | 2.0 | 전체 기준 동작 시간 (초) | :white_check_mark: | :x: |
| fps_hint         | 30 | 기준 FPS (보간·DTW 참고용) | :white_check_mark: | :x: |
| keyframes        | - | 점수 기준 정보 | :white_check_mark: 자세 단계 정보 | :white_check_mark: 동작 프레임 시퀀스 |
| keyframes[].phase | "peak" | 동작 단계 이름 | :white_check_mark: down \| up | :white_check_mark: start \| quarter \| peak \| three_quarter \| end |
| keyframes[].timestamp_ratio | 0.25 | 전체 동작 대비 시간 비율 (0~1) | :white_check_mark: | :x: |
| keyframes[].keypoints | [[0.400, 0.400, -0.050], [0.600, 0.400, -0.050], ...] | 해당 프레임의 관절 좌표 | :white_check_mark: | :white_check_mark: |