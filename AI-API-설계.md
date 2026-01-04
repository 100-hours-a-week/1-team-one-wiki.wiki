# AI API 설계 문서


| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2024-01-04 | 초기 API 설계 (수정 필요) |



## API 엔드포인트 목록
| No.|             Endpoint             |  Method  | Description |
|----|----------------------------------|----------|-------------|
| 1  | `/api/routines/generate`         |  `POST`  | 루틴 생성 요청 |
| 2  | `/api/routines/status/{task_id}` |  `GET`   | 작업 상태 조회 (폴백용) |
| 3  | `/api/routines/cancel/{task_id}` | `DELETE` | 작업 취소 |
| 4  | `/api/routines/{task_id}`        | `WebSocket` | 실시간 push 알림 (Event Stream) |
| 5  | `/api/health`                    |   `GET`  | 헬스 체크 |

---

## API 상세 명세

### 1. 루틴 생성 요청 API
* Endpoint: `/api/routines/generate`
* Method: `POST`
* Function: 사용자의 건강 설문조사 응답을 AI가 분석하여 맞춤형 운동 루틴을 생성. 요청 즉시 task_id를 반환하고, AI 서버가 작업 완료 시 WebSocket으로 자동 Push

#### Request
##### Parameters
| Field | Type | Required | Explanation |
|-------|------|----------|-------------|
| `user_id` | `string` | o | 사용자 고유 식별자 |
| `answers` | `array[SurveyAnswer]` | o | 설문조사 응답 배열 |
| `answers[].question_id` | `int` | o | 질문 id |
| `answers[].selected_option` | `int` | o | 사용자가 선택한 옵션 |
| `routine_count` | `int` | o | 생성할 루틴 개수 |

##### Headers
| Header | Value | Required |
|--------|-------|----------|
| `Content-Type` | `application/json` | O |
| `Authorization` | `?` | O |


#### Response
| Status Code | Message | Description |
|-------------|---------|-------------|
|     200     | `{"task_id":..., "status":..., "websocket_url":..., "polling_url":..., "estimated_completion_time":..., "message":...}` | 작업이 큐에 등록됨. WebSocket 연결 권장. |
| 400 Bad Request | `{"detail": "answers is required"}` | 필수 파라미터 누락/검증 실패 |
| 401 Unauthorized | `{"detail": "Invalid or expired token"}` | 인증 토큰 오류 |
| 422 Unprocessable Entity | `{"detail": [{"loc": ["body", "routine_count"], "msg": "routine_count is required"}]}` | 데이터 타입/범위 오류 |
| 429 Too Many Requests | `{"detail": "Rate limit exceeded. Retry after 60s", "retry_after": 60}` | 요청 한도 초과 (분당 10회) |
| 500 Internal Server Error | `{"detail": "Task queue connection failed"}` | 서버 내부 오류 |

##### Parameters
| Field | Type | Explanation |
|-------|------|-------------|
| `task_id` | `string (UUID)` | 작업 고유 식별자 |
| `status` | `string` | 초기 상태 (pending) |
| `websocket_url` | `string` | 실시간 Push 알림 WebSocket URL |
| `polling_url` | `string` | 폴백용 Polling URL (WebSocket 실패 시) |
| `estimated_completion_time` | `int` | 예상 완료 시간(초) |


#### Example
<details>
<summary><code>POST /api/routines/generate</code></summary>

**Request**
```json
{
  "user_id": "user_12345",
  "answers": [
    {"question_id": 1, "selected_option": 4},
    {"question_id": 2, "selected_option": 3},
    {"question_id": 3, "selected_option": 2},
    {"question_id": 4, "selected_option": 4},
    {"question_id": 5, "selected_option": 3},
    {"question_id": 6, "selected_option": 2}
  ],
  "routine_count": 2,
  "target_duration": 180
}
```
**Response**
```json
{
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "pending",
  "websocket_url": "wss://api.exercise-routine.com/ws/routines/550e8400-e29b-41d4-a716-446655440000",
  "polling_url": "/api/v1/routines/status/550e8400-e29b-41d4-a716-446655440000",
  "estimated_completion_time": 30,
  "message": "작업이 등록되었습니다. WebSocket으로 실시간 진행 상태를 받으세요."
}
```
</details>

---

### 2. 실시간 상태 Push (WebSocket) API

* **Endpoint**: `/api/routines/{task_id}`
* **Method**: `WebSocket`
* **Function**: AI 서버가 작업 진행 상태 및 완료를 실시간으로 Push. Polling 불필요. (Latency < 100ms)

#### Parameters

**Path Parameters**

| Field | Type | Required | Explanation |
|-------|------|----------|-------------|
| `task_id` | `string (UUID)` | ✅ | 추적할 작업의 고유 식별자 |

**Query Parameters**

| Field | Type | Required | Explanation |
|-------|------|----------|-------------|
| `token` | `string` | ✅ | 인증 토큰 (WebSocket은 헤더 제한으로 쿼리 사용) |

**Connection URL Format**
```
wss://api.exercise-routine.com/ws/routines/{task_id}?token={access_token}
```

#### Response
##### Event Types
| Type | Description | Trigger Timing |
|------|-------------|----------------|
| initial | 연결 직후 현재 상태 | 연결 성공 즉시 |
| progress | 작업 진행 상태 업데이트 | 각 처리 단계마다 (5%, 15%, 40%, 60%, 80%, 95%) |
| completed | 작업 완료 + 최종 결과 | AI 작업 완료 즉시 |
| error | 오류 발생 알림 | 오류 발생 즉시 |

##### Connection States
| State | Description | Client Action |
|-------|-------------|---------------|
| Connected | WebSocket 연결 성공 | 이벤트 수신 대기 |
| Closed (Normal) | 작업 완료/실패 후 정상 종료 | 연결 종료 |
| Error (Auth) | 인증 실패 | 토큰 갱신 후 재연결 |
| Error (Network) | 네트워크 오류 | 자동 재연결 (최대 3회) |

##### Message Structure
```json
{
  "type": "progress",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "data": {
    "status": "processing",
    "progress": 60,
    "current_step": "맞춤 운동 검색 중..."
  },
  "timestamp": "2024-01-04T12:00:15.123Z"
}
```

**Progress Event Sequence (AI Worker가 발행하는 순서)**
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
<summary>WebSocket check</summary>

**Complete**
```json
{
  "type": "completed",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "data": {
    "status": "completed",
    "progress": 100,
    "current_step": "완료",
    "routines": [
      {
        "routine_id": "routine_001",
        "routine_number": 1,
        "reason": "아침 워밍업 루틴. 가장 심각한 목 건강을 중심으로 허리와 어깨를 함께 풀어 전반적인 상체 긴장 완화",
        "category_weights": {
          "목": 0.5,
          "허리": 0.3,
          "어깨": 0.2
        },
        "exercises": [
          {
            "exercise_id": "ex_001",
            "name": "목 좌우 스트레칭",
            "category": "목",
            "duration": 30,
            "difficulty": 1,
            "calories": 2.5,
            "description": "고개를 천천히 좌우로 기울여 목 옆 근육을 이완시키는 스트레칭",
            "video_url": "https://cdn.example.com/videos/neck_side_stretch.mp4",
            "thumbnail_url": "https://cdn.example.com/thumbs/neck_side_stretch.jpg"
          }
        ],
        "total_duration": 175,
        "estimated_calories": 12.8,
        "created_at": "2024-01-04T12:00:25Z"
      }
    ]
  },
  "timestamp": "2024-01-04T12:00:25.456Z"
}
```

**Error**
```json
{
  "type": "error",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "data": {
    "error_code": "LLM_SERVICE_UNAVAILABLE",
    "error_message": "AI 서비스가 일시적으로 사용 불가합니다. 잠시 후 다시 시도해주세요.",
    "retry_possible": true
  },
  "timestamp": "2024-01-04T12:00:15.789Z"
}
```
</details>

---

### 3. 작업 상태 조회 (Polling - 폴백용)
* Endpoint: `/api/routines/status/{task_id}`
* Method: `GET`
* Function: WebSocket 연결 실패 시 폴백용. 작업 상태를 HTTP GET으로 조회. 2초 간격 Polling 권장하나 WebSocket 사용을 우선 권장.

#### Parameters

##### Path Parameters
| Field | Type | Required | Explanation |
|-------|------|----------|-------------|
| `task_id` | `string (UUID)` | o | 작업 고유 식별자 |

##### Request Headers
| Header | Value | Required |
|--------|-------|----------|
| `Authorization` | `?` | o |

#### Response
| Status Code | Message | Description |
|-------------|---------|-------------|
|     200     | `{"task_id": ..., "status": ..., "progress": ..., "current_step": ..., "routines": ..., "error_message": ..., "created_at": ..., "updated_at": ...}` | 작업 상태 조회 성공 |
| 404 Not Found | `{"detail": "Task not found or expired"}` | 존재하지 않거나 만료된 Task (TTL 1시간) |
| 401 Unauthorized | `{"detail": "Invalid or expired token"}` | 인증 오류 |

#### Example

<details>
<summary><code>GET /api/routines/status/{task_id}</code></summary>

**Response - 진행중**
```json
{
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "processing",
  "progress": 60,
  "current_step": "맞춤 운동 검색 중...",
  "routines": null,
  "error_message": null,
  "created_at": "2024-01-04T12:00:00Z",
  "updated_at": "2024-01-04T12:00:15Z"
}
```

**Response - 완료**
```json
{
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "completed",
  "progress": 100,
  "current_step": "완료",
  "routines": [
    {
      "routine_id": "routine_001",
      "routine_number": 1,
      "reason": "아침 워밍업 루틴...",
      "category_weights": {"목": 0.5, "허리": 0.3, "어깨": 0.2},
      "exercises": [...],
      "total_duration": 175,
      "estimated_calories": 12.8
    }
  ],
  "error_message": null,
  "created_at": "2024-01-04T12:00:00Z",
  "updated_at": "2024-01-04T12:00:25Z"
}
```
</details>

---

### 4. 작업 취소
* Endpoint: `/api/routines/cancel/{task_id}`
* Method: `DELETE`
* Function: 진행 중인 루틴 생성 작업을 취소 요청. 이미 진행 중인 AI 처리는 즉시 중단되지 않을 수 있음. WebSocket 연결된 클라이언트에게 취소 이벤트가 Push됨.

#### Parameters

##### Path Parameters
| Field | Type | Required | Explanation |
|-------|------|----------|-------------|
| `task_id` | `string (UUID)` | o | 취소할 작업의 고유 식별자 |

##### Request Headers
| Header | Value | Required |
|--------|-------|----------|
| `Authorization` | `?` | o |

#### Response
| Status Code | Message | Description |
|-------------|---------|-------------|
| 204 No Content | (empty body) | 작업 취소 요청 접수됨 (응답 본문 없음) |
| 404 Not Found | `{"detail": "Task not found"}` | 존재하지 않는 Task ID |
| 409 Conflict | `{"detail": "Task already completed. Cannot cancel."}` | 이미 완료된 작업 |
| 401 Unauthorized | `{"detail": "Invalid or expired token"}` | 인증 오류 |
| 500 Internal Server Error | `{"detail": "Failed to revoke task"}` | 서버 내부 오류 |

#### Example

<details>
<summary><code>DELETE /api/routines/cancel/{task_id}</code></summary>

**Request**
```bash
curl -X DELETE "https://api.exercise-routine.com/api/routines/cancel/550e8400-e29b-41d4-a716-446655440000" \
  -H "Authorization: ?"
```

**Response Code**: `204 No Content`

**Response**: (empty body)

---

**Error Case - 이미 완료된 작업**

**Response Code**: `409 Conflict`
```json
{
  "detail": "Task already completed. Cannot cancel."
}
```
</details>

**WebSocket Event (취소 시)**
```json
{
  "type": "cancelled",
  "task_id": "550e8400-e29b-41d4-a716-446655440000",
  "data": {
    "status": "cancelled",
    "message": "사용자 요청에 의해 작업이 취소되었습니다."
  },
  "timestamp": "2024-01-04T12:00:10Z"
}
```

---

### 5. 헬스 체크
* Endpoint: `/api/health`
* Method: `GET`
* Function: API 서버 및 의존 서비스 상태 확인. 로드 밸런서, 모니터링 시스템용.

#### Parameters
**Request Headers**: None (Public endpoint)

#### Response
| Status Code | Message | Description |
|-------------|---------|-------------|
| 200 OK | `{"status": "healthy", "version": ..., "timestamp": ..., "services": {...}, "uptime": ...}` | 모든 서비스 정상 작동 |
| 503 Service Unavailable | `{"status": "degraded", "version": ..., "services": {...}, "message": ...}` | 일부 서비스 장애 |

##### Response Fields
| Field | Type | Explanation |
|-------|------|-------------|
| `status` | `string` | 전체 상태 (`healthy`, `degraded`, `unhealthy`) |
| `version` | `string` | API 버전 |
| `timestamp` | `string (ISO 8601)` | 응답 생성 시각 |
| `services` | `object` | 개별 서비스 상태 |
| `services.redis_queue` | `string` | Redis Task Queue 상태 |
| `services.redis_pubsub` | `string` | Redis Pub/Sub 상태 |
| `services.celery_workers` | `object` | Celery Worker 상태 |
| `services.celery_workers.active` | `integer` | 활성 Worker 수 |
| `services.celery_workers.status` | `string` | Worker 전체 상태 |
| `services.llm_service` | `string` | LLM 서비스 상태 |
| `uptime` | `integer` | 서버 가동 시간(초) |
| `message` | `string` | 상태 메시지 (degraded/unhealthy 시) |

#### Example

<details>
<summary><code>GET /api/health</code></summary>

**Request**
```bash
curl -X GET "https://api.exercise-routine.com/api/health"
```

**Response - 정상**

**Response Code**: `200 OK`
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2024-01-04T12:00:00Z",
  "services": {
    "redis_queue": "connected",
    "redis_pubsub": "connected",
    "celery_workers": {
      "active": 4,
      "status": "running"
    },
    "llm_service": "available"
  },
  "uptime": 86400
}
```

**Response - 장애**

**Response Code**: `503 Service Unavailable`
```json
{
  "status": "degraded",
  "version": "1.0.0",
  "timestamp": "2024-01-04T12:00:00Z",
  "services": {
    "redis_queue": "connected",
    "redis_pubsub": "disconnected",
    "celery_workers": {
      "active": 2,
      "status": "degraded"
    },
    "llm_service": "available"
  },
  "message": "Redis Pub/Sub 연결 실패. Polling 방식만 사용 가능.",
  "uptime": 86400
}
```
</details>

---

## 공통 사항

### Authentication
**방식**: ? (인증 방식 미정)

**Header Format**
```
Authorization: ?
```

### Rate Limiting
| Endpoint | Limit | Window | 초과 시 |
|----------|-------|--------|---------|
| `POST /generate` | 10 requests | 1분 | 429 + Retry-After 헤더 |
| `GET /status/*` | 60 requests | 1분 | 429 + Retry-After 헤더 |
| `DELETE /cancel/*` | 5 requests | 1분 | 429 |
| WebSocket connections | 5 connections | 1분 | Connection refused |

**Rate Limit Response**
```json
{
  "detail": "Rate limit exceeded. Try again in 45 seconds",
  "retry_after": 45
}
```

**Response Headers**
```
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1704283245
Retry-After: 45
```

### Error Response Format
**Standard Error Structure**
```json
{
  "detail": "Detailed error message here",
  "error_code": "ERROR_CODE_CONSTANT",
  "timestamp": "2024-01-04T12:00:00Z",
  "path": "/api/routines/status/invalid-id",
  "request_id": "req_abc123"
}
```



**Error Codes**

| Code | HTTP Status | Description | Retry |
|------|-------------|-------------|-------|
| `VALIDATION_ERROR` | 422 | 요청 데이터 유효성 검증 실패 | ❌ |
| `TASK_NOT_FOUND` | 404 | Task ID 존재하지 않음 | ❌ |
| `TASK_EXPIRED` | 404 | Task가 만료됨 (TTL 1시간) | ❌ |
| `TASK_CANCELLED` | 409 | Task가 취소됨 | ❌ |
| `TASK_ALREADY_COMPLETED` | 409 | 이미 완료된 Task | ❌ |
| `UNAUTHORIZED` | 401 | 인증 실패 | ❌ |
| `FORBIDDEN` | 403 | 권한 없음 | ❌ |
| `RATE_LIMIT_EXCEEDED` | 429 | 요청 한도 초과 | ✅ (Retry-After) |
| `QUEUE_FULL` | 503 | Task Queue 포화 | ✅ (30초 후) |
| `LLM_SERVICE_UNAVAILABLE` | 503 | AI 서비스 일시 중단 | ✅ (60초 후) |
| `REDIS_CONNECTION_FAILED` | 503 | Redis 연결 실패 | ✅ (10초 후) |
| `INTERNAL_ERROR` | 500 | 서버 내부 오류 | ✅ (재시도 권장) |





### CORS Policy
**Allowed Origins**
```
https://exercise-routine.com
https://app.exercise-routine.com
http://localhost:3000 (개발 환경만)
```

**Allowed Methods**
```
GET, POST, DELETE, OPTIONS
```

**Allowed Headers**
```
Content-Type, Authorization, X-Request-ID
```

**Exposed Headers**
```
X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset
```