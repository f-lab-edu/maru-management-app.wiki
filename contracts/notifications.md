# API: 알림 관리 (Notifications)

> **⚠️ 미구현**: 이 문서의 API는 아직 백엔드에 구현되지 않았습니다. MVP 2차에서 구현 예정입니다.

**Domain**: Push 알림 및 SMS 관리
**Base Path**: `/api/v1/notifications`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| POST | `/push/register` | Push Token 등록 | guardian (학부모) |
| POST | `/push/send` | Push 알림 발송 | 관장/사범 |
| GET | `/push/history` | Push 알림 이력 조회 | 관장/사범/guardian |
| GET | `/push/failed` | 실패한 알림 목록 조회 | 관장/사범 |
| POST | `/push/retry/:id` | 실패한 알림 재전송 | 관장/사범 |
| GET | `/push/stats` | 알림 통계 조회 | 관장/사범 |
| PATCH | `/push/preferences` | 알림 설정 변경 | guardian (학부모) |

---

## 1. Push Token 등록

**Endpoint**: `POST /api/v1/notifications/push/register`

**설명**: 학부모 앱의 Expo Push Token을 등록합니다.

**Request**:
```http
POST /api/v1/notifications/push/register HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "pushToken": "ExponentPushToken[xxxxxxxxxxxxxxxxxxxxxx]",
  "deviceType": "ios"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| pushToken | string | ✅ | Expo Push Token |
| deviceType | ENUM | ✅ | ios, android |

**Response** (200 OK):
```json
{
  "data": {
    "guardianId": "g-123",
    "pushToken": "ExponentPushToken[xxxxxxxxxxxxxxxxxxxxxx]",
    "deviceType": "ios",
    "isActive": true,
    "registeredAt": "2025-11-02T10:00:00Z"
  }
}
```

**Business Logic**:
1. JWT에서 guardian_id 추출
2. GUARDIAN 테이블의 push_token 업데이트
3. 기존 token은 비활성화 (새로운 token만 유효)
4. is_push_enabled=true로 자동 설정

---

## 2. Push 알림 발송

**Endpoint**: `POST /api/v1/notifications/push/send`

**설명**: 관장/사범이 수동으로 Push 알림을 발송합니다 (공지사항 등).

**Request**:
```http
POST /api/v1/notifications/push/send HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "recipientType": "ALL",
  "title": "도장 휴무 안내",
  "message": "11월 5일(일)은 도장 휴무입니다.",
  "priority": "NORMAL"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| recipientType | ENUM | ✅ | ALL (전체), STUDENT (특정 원생의 학부모), DIVISION (특정 반) |
| studentIds | array | ❌ | recipientType=STUDENT 시 필수 |
| classIds | array | ❌ | recipientType=CLASS 시 필수 |
| title | string | ✅ | 알림 제목 (1-100자) |
| message | string | ✅ | 알림 내용 (1-500자) |
| priority | ENUM | ❌ | HIGH, NORMAL (기본: NORMAL) |

**Response** (201 Created):
```json
{
  "data": {
    "notificationId": "noti-123",
    "recipientCount": 150,
    "queuedCount": 150,
    "priority": "NORMAL",
    "createdAt": "2025-11-02T10:00:00Z"
  }
}
```

**Business Logic**:
1. JWT에서 tenant_id 추출
2. recipientType에 따라 대상 학부모 목록 조회
3. 주 보호자(is_primary=true) 우선 발송
4. 주 보호자가 없으면 모든 학부모에게 발송
5. MESSAGE_QUEUE에 레코드 생성 (status=PENDING, priority)
6. 백그라운드 작업으로 발송 처리

---

## 3. Push 알림 이력 조회 (관장/사범)

**Endpoint**: `GET /api/v1/notifications/push/history`

**설명**: 도장에서 발송한 모든 Push 알림 이력을 조회합니다.

**Request**:
```http
GET /api/v1/notifications/push/history?page=1&limit=20&status=SENT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| page | integer | ❌ | 페이지 번호 (기본: 1) |
| limit | integer | ❌ | 페이지당 개수 (기본: 20) |
| status | ENUM | ❌ | PENDING, PROCESSING, SENT, FAILED |
| startDate | date | ❌ | 시작 날짜 (YYYY-MM-DD) |
| endDate | date | ❌ | 종료 날짜 (YYYY-MM-DD) |

**Response** (200 OK):
```json
{
  "data": [
    {
      "id": "noti-123",
      "type": "ANNOUNCEMENT",
      "title": "도장 휴무 안내",
      "message": "11월 5일(일)은 도장 휴무입니다.",
      "recipientCount": 150,
      "sentCount": 148,
      "failedCount": 2,
      "status": "SENT",
      "priority": "NORMAL",
      "createdAt": "2025-11-02T10:00:00Z",
      "sentAt": "2025-11-02T10:00:05Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 50,
    "totalPages": 3
  }
}
```

---

## 4. Push 알림 이력 조회 (학부모)

**Endpoint**: `GET /api/v1/notifications/push/history`

**설명**: 학부모 자신이 받은 Push 알림 이력을 조회합니다.

**Request**:
```http
GET /api/v1/notifications/push/history?page=1&limit=20 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "data": [
    {
      "id": "noti-123",
      "type": "ATTENDANCE",
      "title": "홍길동 출석 알림",
      "message": "홍길동 학생이 출석했습니다. (19:03)",
      "studentName": "홍길동",
      "status": "SENT",
      "isRead": true,
      "receivedAt": "2025-11-02T19:03:01Z",
      "readAt": "2025-11-02T19:05:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8
  }
}
```

**Business Logic**:
- JWT에서 guardian_id 추출
- 해당 학부모가 수신한 알림만 조회
- type: ATTENDANCE (출석/퇴관), PAYMENT (납부), ANNOUNCEMENT (공지)

---

## 5. 실패한 알림 목록 조회

**Endpoint**: `GET /api/v1/notifications/push/failed`

**설명**: 발송 실패한 Push 알림 목록을 조회합니다.

**Request**:
```http
GET /api/v1/notifications/push/failed HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "data": [
    {
      "id": "noti-456",
      "type": "ATTENDANCE",
      "title": "김철수 출석 알림",
      "message": "김철수 학생이 출석했습니다. (19:05)",
      "guardianName": "김어머니",
      "guardianPhone": "010-9999-8888",
      "status": "FAILED",
      "failureReason": "INVALID_TOKEN",
      "retryCount": 3,
      "createdAt": "2025-11-02T19:05:00Z",
      "lastAttemptAt": "2025-11-02T19:05:10Z"
    }
  ]
}
```

**Failure Reasons**:
- `INVALID_TOKEN`: Push Token이 유효하지 않음
- `DEVICE_NOT_REGISTERED`: 기기가 등록되지 않음
- `TIMEOUT`: 발송 시간 초과
- `RATE_LIMIT_EXCEEDED`: Expo API 제한 초과

**Business Logic**:
- status=FAILED인 알림만 조회
- failureReason별로 그룹화하여 표시 가능

---

## 6. 실패한 알림 재전송

**Endpoint**: `POST /api/v1/notifications/push/retry/:id`

**설명**: 실패한 Push 알림을 재전송합니다.

**Request**:
```http
POST /api/v1/notifications/push/retry/noti-456 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "data": {
    "id": "noti-456",
    "status": "PROCESSING",
    "retryCount": 4,
    "retriedAt": "2025-11-02T10:30:00Z"
  }
}
```

**Business Logic**:
1. MESSAGE_QUEUE의 status를 PROCESSING으로 변경
2. retry_count 증가
3. 백그라운드 작업으로 재발송 처리
4. failureReason=INVALID_TOKEN인 경우 재발송 제외

---

## 7. 알림 통계 조회

**Endpoint**: `GET /api/v1/notifications/push/stats`

**설명**: Push 알림 발송 통계를 조회합니다.

**Request**:
```http
GET /api/v1/notifications/push/stats?period=today HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| period | ENUM | ❌ | today, week, month (기본: today) |

**Response** (200 OK):
```json
{
  "data": {
    "period": "today",
    "totalSent": 450,
    "successCount": 445,
    "failedCount": 5,
    "successRate": 98.9,
    "pendingCount": 15,
    "byType": [
      {
        "type": "ATTENDANCE",
        "count": 300,
        "successCount": 298,
        "failedCount": 2
      },
      {
        "type": "PAYMENT",
        "count": 50,
        "successCount": 48,
        "failedCount": 2
      },
      {
        "type": "ANNOUNCEMENT",
        "count": 100,
        "successCount": 99,
        "failedCount": 1
      }
    ],
    "byFailureReason": [
      {
        "reason": "INVALID_TOKEN",
        "count": 3
      },
      {
        "reason": "TIMEOUT",
        "count": 2
      }
    ]
  }
}
```

**Business Logic**:
- `successRate`: (successCount / totalSent) × 100
- period=today: 당일 00:00 ~ 현재 시각
- period=week: 최근 7일
- period=month: 최근 30일

---

## 8. 알림 설정 변경 (학부모)

**Endpoint**: `PATCH /api/v1/notifications/push/preferences`

**설명**: 학부모가 받을 알림 유형을 설정합니다.

**Request**:
```http
PATCH /api/v1/notifications/push/preferences HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "isPushEnabled": true,
  "attendanceEnabled": true,
  "paymentEnabled": true,
  "announcementEnabled": false
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| isPushEnabled | boolean | ❌ | 전체 Push 알림 활성화 여부 |
| attendanceEnabled | boolean | ❌ | 출석/퇴관 알림 수신 여부 |
| paymentEnabled | boolean | ❌ | 납부 알림 수신 여부 |
| announcementEnabled | boolean | ❌ | 공지사항 알림 수신 여부 |

**Response** (200 OK):
```json
{
  "data": {
    "guardianId": "g-123",
    "isPushEnabled": true,
    "attendanceEnabled": true,
    "paymentEnabled": true,
    "announcementEnabled": false,
    "updatedAt": "2025-11-02T10:00:00Z"
  }
}
```

**Business Logic**:
1. JWT에서 guardian_id 추출
2. GUARDIAN 테이블의 설정 컬럼 업데이트
3. isPushEnabled=false 시 모든 알림 수신 중단
4. 개별 알림 유형별로 on/off 가능

---

## 자동 알림 발송 규칙

### 1. 출석 체크 알림 (Priority: HIGH)
- **발송 시점**: 출석 체크 후 1초 이내
- **대상**: 주 보호자 우선, 없으면 모든 학부모
- **재시도**: 3회 (1초, 2초, 4초 간격)
- **내용**: "{학생명} 학생이 출석했습니다. ({시각})"

### 2. 퇴관 알림 (Priority: HIGH)
- **발송 시점**: 체크아웃 처리 후 1초 이내
- **대상**: 주 보호자 우선, 없으면 모든 학부모
- **재시도**: 3회 (1초, 2초, 4초 간격)
- **내용**: "{학생명} 학생이 퇴관했습니다. ({시각})"

### 3. 납부 완료 알림 (Priority: NORMAL)
- **발송 시점**: 수납 기록 직후
- **대상**: 주 보호자 우선, 없으면 모든 학부모
- **재시도**: 1회 (1분 후)
- **내용**: "{학생명} 학생의 {월}월 수련비가 납부되었습니다"

### 4. 납부 기한 알림 (Priority: NORMAL)
- **발송 시점**: 매일 오전 9시 배치 작업
- **대상**: D-7, D-3, D-1 (도장 설정에 따름)
- **재시도**: 1회 (1시간 후)
- **내용**: "{학생명} 학생의 수련비 납부 기한이 {D-Day}일 남았습니다"

### 5. 자동 결석 알림 (Priority: NORMAL)
- **발송 시점**: 자정(00:00) 자동 결석 처리 후
- **대상**: 주 보호자 우선, 없으면 모든 학부모
- **재시도**: 1회 (1분 후)
- **내용**: "{학생명} 학생이 오늘 결석 처리되었습니다"

---

## 중복 발송 방지 규칙

- 동일 학부모, 동일 type, 동일 title, 동일 message
- 5분 이내 중복 발송 차단
- 중복 체크: MESSAGE_QUEUE 테이블에서 guardian_id + type + title + message + created_at

---

## 야간 알림 제한

- **제한 시간**: 22:00 ~ 07:00
- **예외**: Priority=HIGH인 출석/퇴관 알림은 제한 없음
- **적용**: ANNOUNCEMENT, PAYMENT 알림만 제한
- **지연 발송**: 야간 시간에 생성된 NORMAL 알림은 익일 오전 9시에 발송

---

**Last Updated**: 2026-01-08
