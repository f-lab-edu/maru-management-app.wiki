# API: 메시지 관리 (Messages)

**Domain**: SMS/문자 기반 메시지 관리 (자동 알림 + 단체 문자) <br>
**Base Path**: `/api/v1`

---

## 엔드포인트 목록

### 자동 알림 (Notifications)
| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| GET | `/notifications/timeline` | 자동 발송 타임라인 조회 | 관장/사범 |
| GET | `/notifications/monthly-usage` | 월별 메시지 사용량 조회 | 관장/사범 |

### 단체 문자 (Broadcasts)
| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| POST | `/broadcasts` | 단체 문자 발송 생성 | 관장/사범 |
| GET | `/broadcasts` | 단체 발송 목록 조회 | 관장/사범 |
| GET | `/broadcasts/:broadcastId` | 단체 발송 상세 조회 | 관장/사범 |
| GET | `/broadcasts/:broadcastId/recipients` | 수신자 상태 목록 조회 | 관장/사범 |
| POST | `/broadcasts/preview-recipients` | 수신 대상 미리보기 | 관장/사범 |
| POST | `/broadcasts/:broadcastId/resend-failed` | 실패 메시지 재발송 | 관장/사범 |

### 개별 메시지 (Messages)
| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| GET | `/messages` | 내 메시지 목록 조회 | guardian (학부모) |
| GET | `/messages/:messageId` | 메시지 상세 조회 | guardian (학부모) |
| GET | `/messages/:messageId/attempts` | 발송 시도 이력 조회 | guardian (학부모) |

---

## 1. 자동 발송 타임라인 조회

**Endpoint**: `GET /api/v1/notifications/timeline`

**설명**: 날짜 네비게이션 + 유형 필터를 지원하는 자동 발송 타임라인을 조회합니다.

**Request**:
```http
GET /api/v1/notifications/timeline?dojangId=0J5FX8XNCSRPQ&date=2026-02-15&messageType=ATTENDANCE_CHECKIN&page=0&size=30 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| date | date | ❌ | 조회 날짜 (yyyy-MM-dd, 기본: 오늘) |
| messageType | string | ❌ | 메시지 유형 필터. null 또는 빈 문자열이면 전체 조회. 지원 값: `ATTENDANCE_CHECKIN`, `ATTENDANCE_CHECKOUT`, `PAYMENT`, `ANNOUNCEMENT` |
| page | integer | ❌ | 페이지 번호 (기본: 0) |
| size | integer | ❌ | 페이지당 개수 (기본: 30) |
| sort | string | ❌ | 정렬 (기본: createdAt,DESC) |

**Response** (200 OK):
```json
{
  "content": [
    {
      "id": "0J5FX8XNCSRPQ",
      "guardianName": "김어머니",
      "studentName": "홍길동",
      "title": "홍길동 출석 알림",
      "messageType": "ATTENDANCE_CHECKIN",
      "messageTypeLabel": "출석 알림",
      "status": "ACCEPTED",
      "createdAt": "2026-02-15T19:03:01",
      "sentAt": "2026-02-15T19:03:05"
    }
  ],
  "pageable": { ... },
  "totalElements": 85,
  "totalPages": 3
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | 메시지 ID (TSID) |
| guardianName | string | 수신자(보호자) 이름 |
| studentName | string | 관련 원생 이름 |
| title | string | 메시지 제목 |
| messageType | string | 메시지 유형 |
| messageTypeLabel | string | 메시지 유형 한글 라벨 |
| status | string | 발송 상태 (PENDING, PROCESSING, ACCEPTED, DEAD) |
| createdAt | datetime | 생성 일시 |
| sentAt | datetime | 발송 완료 일시 (null 가능) |

---

## 2. 월별 메시지 사용량 조회

**Endpoint**: `GET /api/v1/notifications/monthly-usage`

**설명**: 월별 메시지 사용량 통계를 조회합니다 (자동 알림 + 단체 문자 합산).

**Request**:
```http
GET /api/v1/notifications/monthly-usage?dojangId=0J5FX8XNCSRPQ&yearMonth=2026-02 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| yearMonth | string | ❌ | 조회 월 (yyyy-MM, 기본: 현재 월) |

**Response** (200 OK):
```json
{
  "totalCount": 1250,
  "autoCount": 1100,
  "broadcastCount": 150
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| totalCount | long | 총 메시지 발송 건수 |
| autoCount | long | 자동 알림 발송 건수 |
| broadcastCount | long | 단체 문자 발송 건수 |

---

## 3. 단체 문자 발송 생성

**Endpoint**: `POST /api/v1/broadcasts`

**설명**: 단체 문자를 발송합니다.

**Request**:
```http
POST /api/v1/broadcasts?dojangId=0J5FX8XNCSRPQ HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "title": "도장 휴무 안내",
  "body": "11월 5일(일)은 도장 휴무입니다.",
  "channel": "SMS",
  "recipientType": "ALL",
  "sectionIds": null,
  "divisionIds": null,
  "studentIds": null
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| title | string | ✅ | 메시지 제목 |
| body | string | ✅ | 메시지 본문 (최대 2000자) |
| channel | MessageChannel | ❌ | 발송 채널 (SMS, KAKAO, EXPO_PUSH / 기본: SMS) |
| recipientType | RecipientType | ✅ | 수신 대상 유형 (ALL, SECTION, DIVISION, INDIVIDUAL) |
| sectionIds | array | ❌ | recipientType=SECTION 시 수련부 ID 목록 |
| divisionIds | array | ❌ | recipientType=DIVISION 시 수련반 ID 목록 |
| studentIds | array | ❌ | recipientType=INDIVIDUAL 시 원생 ID 목록 |

**Response** (201 Created):
```json
{
  "broadcastId": "0J5FX8XNCSRPQ",
  "totalCount": 150,
  "skippedCount": 3,
  "status": "CREATED"
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| broadcastId | string | 생성된 발송 ID (TSID) |
| totalCount | integer | 총 발송 대상 건수 |
| skippedCount | integer | 건너뛴 건수 (보호자/연락처 없음) |
| status | string | 발송 상태 (CREATED) |

**Business Logic**:
1. recipientType에 따라 대상 학부모 목록 조회
2. 보호자 미등록, 연락처 없는 원생은 skipped 처리
3. MessageBroadcast + MessageDispatch 레코드 생성
4. 백그라운드 스케줄러(MessageDispatchWorker)가 발송 처리

---

## 4. 단체 발송 목록 조회

**Endpoint**: `GET /api/v1/broadcasts`

**설명**: 도장의 단체 발송 목록을 조회합니다.

**Request**:
```http
GET /api/v1/broadcasts?dojangId=0J5FX8XNCSRPQ&page=0&size=20 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| page | integer | ❌ | 페이지 번호 (기본: 0) |
| size | integer | ❌ | 페이지당 개수 (기본: 20) |
| sort | string | ❌ | 정렬 (기본: createdAt,DESC) |

**Response** (200 OK):
```json
{
  "content": [
    {
      "id": "0J5FX8XNCSRPQ",
      "title": "도장 휴무 안내",
      "channel": "SMS",
      "recipientType": "ALL",
      "totalCount": 150,
      "skippedCount": 3,
      "acceptedCount": 145,
      "failedCount": 2,
      "pendingCount": 0,
      "status": "COMPLETED",
      "createdAt": "2026-02-10T10:00:00"
    }
  ],
  "pageable": { ... },
  "totalElements": 25,
  "totalPages": 2
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | 발송 ID (TSID) |
| title | string | 메시지 제목 |
| channel | MessageChannel | 발송 채널 (SMS, KAKAO, EXPO_PUSH) |
| recipientType | RecipientType | 수신 대상 유형 (ALL, SECTION, DIVISION, INDIVIDUAL) |
| totalCount | integer | 총 발송 대상 건수 |
| skippedCount | integer | 건너뛴 건수 |
| acceptedCount | long | 발송 성공 건수 |
| failedCount | long | 발송 실패 건수 |
| pendingCount | long | 대기 중 건수 |
| status | string | 발송 상태 (CREATED, DISPATCHING, COMPLETED, PARTIAL_FAILED) |
| createdAt | datetime | 생성 일시 |

---

## 5. 단체 발송 상세 조회

**Endpoint**: `GET /api/v1/broadcasts/:broadcastId`

**설명**: 특정 단체 발송의 상세 정보를 조회합니다.

**Request**:
```http
GET /api/v1/broadcasts/0J5FX8XNCSRPQ?dojangId=0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPQ",
  "title": "도장 휴무 안내",
  "body": "11월 5일(일)은 도장 휴무입니다.",
  "channel": "SMS",
  "recipientType": "ALL",
  "totalCount": 150,
  "skippedCount": 3,
  "acceptedCount": 145,
  "failedCount": 2,
  "pendingCount": 0,
  "status": "COMPLETED",
  "sentByUserName": "김관장",
  "createdAt": "2026-02-10T10:00:00"
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | 발송 ID (TSID) |
| title | string | 메시지 제목 |
| body | string | 메시지 본문 |
| channel | MessageChannel | 발송 채널 |
| recipientType | RecipientType | 수신 대상 유형 |
| totalCount | integer | 총 발송 대상 건수 |
| skippedCount | integer | 건너뛴 건수 |
| acceptedCount | long | 발송 성공 건수 |
| failedCount | long | 발송 실패 건수 |
| pendingCount | long | 대기 중 건수 |
| status | string | 발송 상태 |
| sentByUserName | string | 발송 요청자 이름 |
| createdAt | datetime | 생성 일시 |

---

## 6. 수신자 상태 목록 조회

**Endpoint**: `GET /api/v1/broadcasts/:broadcastId/recipients`

**설명**: 특정 단체 발송의 수신자별 발송 상태를 조회합니다.

**Request**:
```http
GET /api/v1/broadcasts/0J5FX8XNCSRPQ/recipients?dojangId=0J5FX8XNCSRPT&status=ACCEPTED&page=0&size=20 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| status | MessageStatus | ❌ | 상태 필터 (PENDING, PROCESSING, ACCEPTED, DEAD / null이면 전체) |
| page | integer | ❌ | 페이지 번호 (기본: 0) |
| size | integer | ❌ | 페이지당 개수 (기본: 20) |
| sort | string | ❌ | 정렬 (기본: createdAt,DESC) |

**Response** (200 OK):
```json
{
  "content": [
    {
      "guardianId": "0J5FX8XNCSRPY",
      "guardianName": "김어머니",
      "phone": "010-1234-5678",
      "studentName": "홍길동",
      "messageStatus": "ACCEPTED",
      "sentAt": "2026-02-10T10:00:05"
    }
  ],
  "pageable": { ... },
  "totalElements": 150,
  "totalPages": 8
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| guardianId | string | 보호자 ID (TSID) |
| guardianName | string | 보호자 이름 |
| phone | string | 수신 전화번호 |
| studentName | string | 관련 원생 이름 |
| messageStatus | string | 발송 상태 (PENDING, PROCESSING, ACCEPTED, DEAD) |
| sentAt | datetime | 발송 완료 일시 (null 가능) |

---

## 7. 수신 대상 미리보기

**Endpoint**: `POST /api/v1/broadcasts/preview-recipients`

**설명**: 단체 문자 발송 전 예상 수신자 수와 제외 정보를 미리보기합니다.

**Request**:
```http
POST /api/v1/broadcasts/preview-recipients?dojangId=0J5FX8XNCSRPQ HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "recipientType": "ALL",
  "sectionIds": null,
  "divisionIds": null,
  "studentIds": null
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| recipientType | RecipientType | ✅ | 수신 대상 유형 (ALL, SECTION, DIVISION, INDIVIDUAL) |
| sectionIds | array | ❌ | 수련부 ID 목록 |
| divisionIds | array | ❌ | 수련반 ID 목록 |
| studentIds | array | ❌ | 원생 ID 목록 |

**Response** (200 OK):
```json
{
  "totalStudents": 200,
  "totalGuardians": 180,
  "skippedNoGuardian": 15,
  "skippedNoPhone": 5,
  "estimatedMessageCount": 180
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| totalStudents | integer | 대상 원생 수 |
| totalGuardians | integer | 대상 보호자 수 (문자 수신 가능) |
| skippedNoGuardian | integer | 보호자 미등록으로 제외된 원생 수 |
| skippedNoPhone | integer | 연락처 없어 제외된 보호자 수 |
| estimatedMessageCount | integer | 예상 발송 건수 |

---

## 8. 실패 메시지 재발송

**Endpoint**: `POST /api/v1/broadcasts/:broadcastId/resend-failed`

**설명**: 특정 단체 발송에서 실패한 메시지를 재발송합니다.

**Request**:
```http
POST /api/v1/broadcasts/0J5FX8XNCSRPQ/resend-failed?dojangId=0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (200 OK):
```json
{
  "resendCount": 5
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| resendCount | integer | 재발송 대상 건수 |

**Business Logic**:
1. 해당 발송의 DEAD 상태 메시지를 PENDING으로 변경
2. 재시도 카운터 초기화
3. MessageDispatchWorker가 백그라운드에서 재발송 처리

---

## 9. 내 메시지 목록 조회

**Endpoint**: `GET /api/v1/messages`

**설명**: 보호자 본인이 수신한 메시지 목록을 조회합니다.

**Request**:
```http
GET /api/v1/messages?status=ACCEPTED&page=0&size=20 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| status | MessageStatus | ❌ | 상태 필터 (PENDING, PROCESSING, ACCEPTED, DEAD / null이면 전체) |
| page | integer | ❌ | 페이지 번호 (기본: 0) |
| size | integer | ❌ | 페이지당 개수 (기본: 20) |

**Response** (200 OK):
```json
{
  "content": [
    {
      "id": "0J5FX8XNCSRPQ",
      "messageType": "ATTENDANCE_CHECKIN",
      "channel": "SMS",
      "status": "ACCEPTED",
      "title": "홍길동 출석 알림",
      "createdAt": "2026-02-15T19:03:01"
    }
  ],
  "pageable": { ... },
  "totalElements": 150,
  "totalPages": 8
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | 메시지 ID (TSID) |
| messageType | MessageType | 메시지 유형 (ATTENDANCE_CHECKIN, ATTENDANCE_CHECKOUT, PAYMENT, ANNOUNCEMENT) |
| channel | MessageChannel | 발송 채널 (SMS, KAKAO, EXPO_PUSH) |
| status | MessageStatus | 발송 상태 (PENDING, PROCESSING, ACCEPTED, DEAD) |
| title | string | 메시지 제목 |
| createdAt | datetime | 생성 일시 |

---

## 10. 메시지 상세 조회

**Endpoint**: `GET /api/v1/messages/:messageId`

**설명**: 특정 메시지의 상세 정보를 조회합니다.

**Request**:
```http
GET /api/v1/messages/0J5FX8XNCSRPQ HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPQ",
  "messageType": "ATTENDANCE_CHECKIN",
  "channel": "SMS",
  "status": "ACCEPTED",
  "title": "홍길동 출석 알림",
  "body": "홍길동 학생이 출석했습니다. (19:03)",
  "failedCount": 0,
  "errorMessage": null,
  "vendorMessageId": "vendor-msg-123",
  "createdAt": "2026-02-15T19:03:01",
  "acceptedAt": "2026-02-15T19:03:05"
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | 메시지 ID (TSID) |
| messageType | MessageType | 메시지 유형 |
| channel | MessageChannel | 발송 채널 |
| status | MessageStatus | 발송 상태 |
| title | string | 메시지 제목 |
| body | string | 메시지 본문 |
| failedCount | integer | 실패 횟수 |
| errorMessage | string | 오류 메시지 (null 가능) |
| vendorMessageId | string | 외부 벤더 메시지 ID (null 가능) |
| createdAt | datetime | 생성 일시 |
| acceptedAt | datetime | 발송 완료 일시 (null 가능) |

---

## 11. 발송 시도 이력 조회

**Endpoint**: `GET /api/v1/messages/:messageId/attempts`

**설명**: 특정 메시지의 발송 시도 이력을 조회합니다.

**Request**:
```http
GET /api/v1/messages/0J5FX8XNCSRPQ/attempts HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
[
  {
    "id": 1,
    "attemptNumber": 1,
    "channel": "SMS",
    "status": "FAILED",
    "vendorMessageId": null,
    "errorCode": "TIMEOUT",
    "errorMessage": "발송 시간 초과",
    "startedAt": "2026-02-15T19:03:01",
    "completedAt": "2026-02-15T19:03:31"
  },
  {
    "id": 2,
    "attemptNumber": 2,
    "channel": "SMS",
    "status": "SUCCESS",
    "vendorMessageId": "vendor-msg-123",
    "errorCode": null,
    "errorMessage": null,
    "startedAt": "2026-02-15T19:05:01",
    "completedAt": "2026-02-15T19:05:03"
  }
]
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | long | 시도 ID |
| attemptNumber | integer | 시도 순번 |
| channel | MessageChannel | 발송 채널 |
| status | AttemptStatus | 시도 상태 (IN_PROGRESS, SUCCESS, FAILED) |
| vendorMessageId | string | 외부 벤더 메시지 ID (null 가능) |
| errorCode | string | 오류 코드 (null 가능) |
| errorMessage | string | 오류 메시지 (null 가능) |
| startedAt | datetime | 시도 시작 일시 |
| completedAt | datetime | 시도 완료 일시 (null 가능) |

---

## Enum 정의

### MessageType (메시지 유형)
| 값 | 설명 | 우선순위 |
|----|------|----------|
| ATTENDANCE_CHECKIN | 출석 알림 | 10 (높음) |
| ATTENDANCE_CHECKOUT | 퇴관 알림 | 10 (높음) |
| PAYMENT | 납부 알림 | 20 |
| ANNOUNCEMENT | 공지사항 | 30 (낮음) |

### MessageChannel (발송 채널)
| 값 | 설명 |
|----|------|
| SMS | 문자 메시지 |
| KAKAO | 카카오 알림톡 |
| EXPO_PUSH | Expo Push 알림 |

### MessageStatus (메시지 상태)
| 값 | 설명 |
|----|------|
| PENDING | 발송 대기 |
| PROCESSING | 발송 중 |
| ACCEPTED | 발송 완료 |
| DEAD | 최종 실패 (재시도 소진) |

### MessageBroadcastStatus (단체 발송 상태)
| 값 | 설명 |
|----|------|
| CREATED | 생성됨 |
| DISPATCHING | 발송 중 |
| COMPLETED | 발송 완료 |
| PARTIAL_FAILED | 부분 실패 |

### RecipientType (수신 대상 유형)
| 값 | 설명 |
|----|------|
| ALL | 전체 |
| SECTION | 수련부 |
| DIVISION | 수련반 |
| INDIVIDUAL | 개별 원생 |

### AttemptStatus (발송 시도 상태)
| 값 | 설명 |
|----|------|
| IN_PROGRESS | 진행 중 |
| SUCCESS | 성공 |
| FAILED | 실패 |

---

**Last Updated**: 2026-02-19
