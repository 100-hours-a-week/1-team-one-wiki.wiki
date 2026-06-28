# AI API 명세서

> AI 운동 추천 서비스 API

## 업데이트 기록

| Version | Date | Changes |
|----------|----------|----------|
| 1.0.0 | 2026-01-04 | 초기 API 설계 |
| 1.0.2 | 2026-01-06 | DURATION / REPS 운동 타입 반영 |
| 1.0.3 | 2026-01-07 | 운동 점수 계산 로직 분리, Keypoint 기반 구조 반영 |
| 1.0.4 | 2026-01-07 | ERD 기준 데이터 스키마 정리 |
| 1.0.5 | 2026-01-08 | 설문조사 기반 루틴 생성 요청 구조 반영 |
| 1.0.6 | 2026-01-08 | 데이터 타입 RDB 기준으로 통일 |
| 1.0.7 | 2026-01-08 | 설문 기반 루틴 생성 API 작성 완료 |
| 1.0.8 | 2026-01-12 | 사용자 데이터 구조 추가 |
| 2.0.0 | 2026-03-02 | API Versioning(v2/v3) 적용 |
| 2.1.0 | 2026-03-02 | 사용자 벡터 업데이트 API 추가 |
| 2.1.1 | 2026-03-02 | 운동 벡터 업데이트 API 추가 |
| 2.1.2 | 2026-03-02 | Qdrant 진단 API 추가 |
| 3.0.0 | 2026-03-02 | 만족도 기반 추천 기능 추가 |

## Table of Contents

- [공통 데이터 모델](#공통-데이터-모델)
- [V2 API](#v2-api)
  - [루틴 생성 요청](#1-루틴-생성-요청)
  - [작업 상태 조회](#2-작업-상태-조회)
  - [사용자 벡터 업데이트](#3-사용자-벡터-업데이트)
  - [운동 벡터 업데이트](#4-운동-벡터-업데이트)
  - [헬스 체크](#5-헬스-체크)
  - [Qdrant 상태 진단](#6-qdrant-상태-진단)
  - [Qdrant Collection 상태 진단](#7-qdrant-collection-상태-진단)
- [V3 API](#v3-api)
  - [루틴 생성 요청](#8-루틴-생성-요청-v3)
  - [작업 상태 조회](#9-작업-상태-조회-v3)
  - [만족도 업데이트](#10-만족도-업데이트)
- [공통 에러 응답](#공통-에러-응답)

# 공통 데이터 모델

## Task Status

루틴 생성 작업 상태 조회 및 콜백 응답에서 공통으로 사용되는 데이터 모델

```json
{
  "taskId": "9f3a2c1b-7c1e-4a6b-9d3a-2c1b7c1e4a6b",
  "userId": 1,
  "status": "COMPLETED",
  "progress": 100,
  "currentStep": "운동 플랜 추천 완료!",
  "summary": {
    "totalRoutines": 1,
    "totalExercises": 2
  },
  "errorMessage": null,
  "completedAt": "2026-01-06T15:42:10Z",
  "routines": [
    {
      "routineOrder": 1,
      "reason": "아침 워밍업 루틴으로 목 건강을 최우선으로 고려하여 허리와 어깨를 보조적으로 구성",
      "steps": [
        {
          "exerciseId": 60,
          "type": "DURATION",
          "stepOrder": 1,
          "limitTime": 30,
          "durationTime": 10,
          "targetReps": null
        },
        {
          "exerciseId": 51,
          "type": "REPS",
          "stepOrder": 2,
          "limitTime": 30,
          "durationTime": null,
          "targetReps": 10
        }
      ]
    }
  ]
}
```

### Fields

| Field | Type | Description |
|---------|---------|---------|
| taskId | String | 작업 ID |
| userId | Number | 사용자 ID |
| status | String | IN_PROGRESS / COMPLETED / FAILED |
| progress | Number | 진행률 (0~100) |
| currentStep | String | 현재 작업 단계 |
| summary.totalRoutines | Number | 생성된 루틴 수 |
| summary.totalExercises | Number | 생성된 운동 수 |
| errorMessage | String \| null | 실패 사유 |
| completedAt | String \| null | 완료 시각 |
| routines | Array \| null | 추천 결과 |

### Status

| Status | Description |
|----------|----------|
| IN_PROGRESS | 작업 진행 중 |
| COMPLETED | 작업 완료 |
| FAILED | 작업 실패 |

# V2 API

## 1. 루틴 생성 요청

사용자 설문 데이터를 기반으로 루틴 생성 작업을 비동기 등록한다.

### Endpoint

```http
POST /api/v2/routines
```

### Request

```json

{
    "taskId": "task-002",
    "userId": 1,
    "surveyData": {
        "routineCount": 3,
        "survey": [
            {
                "questionContent": "최근 1주일 동안, 목 부위의 불편함이나 통증은 어느 정도였나요?",
                "selectedOptionSortOrder": 4
            },
            {
                "questionContent": "최근 1주일 동안, 어깨 부위에 뻐근함이나 통증을 느낀 정도는 어느 정도였나요?",
                "selectedOptionSortOrder": 3
            },
            {
                "questionContent": "최근 1주일 동안, 허리(요추) 부위의 불편함이나 통증은 어느 정도였나요?",
                "selectedOptionSortOrder": 2
            },
            {
                "questionContent": "최근 1주일 동안, 손목 사용 시 불편함이나 부담을 느낀 정도는 어느 정도였나요?",
                "selectedOptionSortOrder": 3
            },
            {
                "questionContent": "최근 1주일 동안, 하루 평균 장시간 앉아서 보내는 시간은 어느 정도였나요?",
                "selectedOptionSortOrder": 5
            },
            {
                "questionContent": "최근 1주일 동안, 전반적인 신체 피로감은 어느 정도였나요?",
                "selectedOptionSortOrder": 4
            },
            {
                "questionContent": "최근 1주일 동안, 화면을 오래 본 후 눈의 피로감이나 시각적 불편함을 느낀 정도는 어느 정도였나요?",
                "selectedOptionSortOrder": 5
            }
        ]
    }
}
```

### Response

#### 202 Accepted

```json
{
  "taskId": "task-001",
  "userId": 1,
  "status": "IN_PROGRESS",
  "progress": 0,
  "currentStep": "추천 요청 접수됨"
}
```

#### 409 Conflict

```json
{
  "code": "TASK_CONFLICT",
  "errors": [
    {
      "reason": "Task already exists: task-001"
    }
  ]
}
```

#### 422 Validation Error

```json
{
  "code": "TASKID_MISSING",
  "errors": [
    {
      "field": "taskId",
      "reason": "missing request field values"
    }
  ]
}
```

#### 500 Internal Error

```json
{
  "code": "INTERNAL_ERROR",
  "errors": [
    {
      "reason": "unexpected error"
    }
  ]
}
```

## 2. 작업 상태 조회

콜백과 동일한 응답 구조를 반환한다.

### Endpoint

```http
GET /api/v2/routines/{taskId}
```

### Response

#### 200 IN_PROGRESS

```json
{
  "taskId": "task-001",
  "userId": 1,
  "status": "IN_PROGRESS",
  "progress": 60,
  "currentStep": "AI가 최적의 루틴 구성 중",
}
```

#### 200 COMPLETED

Task Status 모델 참조

#### 200 FAILED

```json
{
  "taskId": "task-001",
  "userId": 1,
  "status": "FAILED",
  "progress": 100,
  "currentStep": "FAILED",
  "errorMessage": "설문 데이터를 분석하는 과정에서 오류가 발생했습니다.",
  "completedAt": "2026-01-06T15:40:02Z",
}
```

#### 404 Not Found

```json
{
  "detail": "Task not found: task-001"
}
```

## 3. 사용자 벡터 업데이트

사용자 프로필 벡터를 생성 또는 갱신한다.

### Endpoint

```http
POST /api/v2/update/users
```

### Request

```json
{
  "profiles": [
    {
      "userId": 1,
      "bodyPartRatios": {
        "neck": 0.4,
        "shoulder": 0.3,
        "lowerBack": 0.2,
        "wrist": 0.0,
        "eyes": 0.1
      },
      "exerciseTypeRatios": {
        "DURATION": 0.6,
        "REPS": 0.25,
        "EYES": 0.15
      },
      "difficultyRatios": {
        "1": 0.2,
        "2": 0.65,
        "3": 0.15
      },
      "weeklyFrequency": 4
    }
  ]
}
```

### Response

#### 200 OK

```json
{
  "status": "ok",
  "upserted": 2,
  "error": null
}
```

#### 200 ERROR

```json
{
  "status": "error",
  "upserted": 0,
  "error": {
    "type": "CONNECTION_ERROR",
    "message": "Qdrant timed out"
  }
}
```

## 4. 운동 벡터 업데이트

운동 데이터를 임베딩하여 벡터 DB에 저장한다.

### Endpoint

```http
POST /api/v2/update/exercises
```

### Request

Request Body 없음 (AI서버에서 운동데이터 업데이트 엔드포인트 호출)

### Response

```json
{
  "status": "ok",
  "exercises": 11,
  "upserted": 11,
  "error": null
}
```

## 5. 헬스 체크

### Endpoint

```http
GET /api/v2/health
```

### Response

```json
{
  "status": "healthy",
  "version": "v2.0.0",
  "timestamp": "2026-03-02T12:01:13.242Z",
  "services": {
    "api": "healthy",
    "exercises": "healthy",
    "qdrant": "healthy"
  }
}
```

## 6. Qdrant 상태 진단

### Endpoint

```http
GET /api/v2/diagnostics/qdrant
```

### Response

```json
{
  "status": "ok",
  "url": "(서버 내 설정된 url)",
  "error": null,
  "error_type": null,
  "collections": [
    {
      "name": "exercises",
      "status": "ok",
      "points_count": 123
    }
  ]
}
```

## 7. Qdrant Collection 상태 진단

### Endpoint

```http
GET /api/v2/diagnostics/qdrant/{collection_name}
```

### Response

```json
{
  "collection_name": "users",
  "exists": true,
  "points_count": 307,
  "updated_at": "2026-03-02T12:43:31.515Z"
}
```

### updated_at 주의사항

- Qdrant는 Collection 단위 마지막 수정 시각을 제공하지 않음
- FastAPI 프로세스 메모리 기준으로 관리
- 서버 재기동 시 초기화
- null이면 재기동 이후 upsert 이력이 없음

# V3 API

V3는 사용자 만족도 기반 추천 로직을 추가한 버전이다.

## 8. 루틴 생성 요청 (V3)

### Endpoint

```http
POST /api/v3/routines
```

요청 및 응답 형식은 V2와 동일하다.

## 9. 작업 상태 조회 (V3)

### Endpoint

```http
GET /api/v3/routines/{taskId}
```

응답 형식은 V2와 동일하다.

## 10. 만족도 업데이트

사용자 운동 만족도 데이터를 반영하여 추천 품질을 개선한다.

### Endpoint

```http
POST /api/v3/update/satisfaction
```

### Request

```json
{
  "records": [
    {
      "userId": 1,
      "exerciseId": 51,
      "satisfaction": 1
    },
    {
      "userId": 1,
      "exerciseId": 52,
      "satisfaction": -1
    }
  ]
}
```

### Response

#### 200 OK

```json
{
  "status": "ok",
  "upserted": 2,
  "error": null
}
```

#### 503 Error

```json
{
  "status": "error",
  "upserted": 0,
  "error": {
    "type": "CONNECTION_ERROR",
    "message": "Qdrant timed out"
  }
}
```

# 공통 에러 응답

## Validation Error (422)

```json
{
  "code": "{FIELD1}_{FIELD2}_MISSING",
  "errors": [
    {
      "field": "{field}",
      "reason": "missing request field values"
    }
  ]
}
```

## Conflict Error (409)

```json
{
  "code": "TASK_CONFLICT",
  "errors": [
    {
      "reason": "Task already exists: {taskId}"
    }
  ]
}
```

## Internal Error (500)

```json
{
  "code": "INTERNAL_ERROR",
  "errors": [
    {
      "reason": "unexpected error"
    }
  ]
}
```