# API: 대시보드 (Dashboard)

**Domain**: 도장 현황 통계 및 알림 <br>
**Base Path**: `/api/v1/dashboard`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| GET | `/summary` | 대시보드 요약 통계 | stats.view_dashboard |
| GET | `/notifications` | 주요 알림 목록 | - |
| GET | `/recent-students` | 최근 입관 원생 목록 | - |

---

## 1. 대시보드 요약 통계

**Endpoint**: `GET /api/v1/dashboard/summary`

**설명**: 도장의 핵심 통계 지표를 조회합니다. 현재 출석 현황, 원생 수, 출석률, 월 매출 등을 포함.

**Request**:
```http
GET /api/v1/dashboard/summary?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (200 OK):
```json
{
  "currentlyAttendingCount": 45,
  "totalStudents": 150,
  "studentsDiff": 3,
  "attendanceRate": 85.5,
  "attendanceRateDiff": 2.3,
  "monthlyRevenue": 12500000,
  "revenueTarget": 15000000,
  "activeStudents": 142,
  "pausedStudents": 8
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| currentlyAttendingCount | integer | 현재 출석 중인 원생 수 |
| totalStudents | integer | 전체 원생 수 |
| studentsDiff | integer | 전월 대비 원생 수 변화 |
| attendanceRate | decimal | 출석률 (%) |
| attendanceRateDiff | decimal | 전월 대비 출석률 변화 |
| monthlyRevenue | decimal | 이번 달 매출 |
| revenueTarget | decimal | 목표 매출 |
| activeStudents | integer | 활성 원생 수 (ACTIVE 상태) |
| pausedStudents | integer | 휴관 원생 수 (PAUSED 상태) |

---

## 2. 주요 알림 목록

**Endpoint**: `GET /api/v1/dashboard/notifications`

**설명**: 최근 7일 이내 주요 이벤트 목록을 조회합니다. 수납 완료, 사범 승인, 신규 입관 등.

**Request**:
```http
GET /api/v1/dashboard/notifications?dojangId=xxx&limit=10&offset=0 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| limit | integer | ❌ | 조회할 개수 (기본: 10) |
| offset | integer | ❌ | 시작 위치 (기본: 0) |

**Response** (200 OK):
```json
{
  "items": [
    {
      "type": "PAYMENT_COMPLETED",
      "title": "수납 완료",
      "description": "홍길동 원생의 1월 수강료가 수납되었습니다.",
      "occurredAt": "2026-01-20T14:30:00"
    },
    {
      "type": "NEW_STUDENT",
      "title": "신규 입관",
      "description": "김철수 원생이 입관하였습니다.",
      "occurredAt": "2026-01-19T10:00:00"
    }
  ],
  "hasMore": true
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| items | array | 알림 목록 |
| items[].type | string | 알림 유형 (PAYMENT_COMPLETED, NEW_STUDENT, STAFF_APPROVED 등) |
| items[].title | string | 알림 제목 |
| items[].description | string | 알림 상세 내용 |
| items[].occurredAt | datetime | 발생 시각 |
| hasMore | boolean | 추가 데이터 존재 여부 |

---

## 3. 최근 입관 원생 목록

**Endpoint**: `GET /api/v1/dashboard/recent-students`

**설명**: 입관일(enrolledAt)이 오늘 기준 7일 이내인 원생 목록을 조회합니다.

**Request**:
```http
GET /api/v1/dashboard/recent-students?dojangId=xxx&limit=10&offset=0 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| limit | integer | ❌ | 조회할 개수 (기본: 10) |
| offset | integer | ❌ | 시작 위치 (기본: 0) |

**Response** (200 OK):
```json
{
  "students": [
    {
      "id": "0J5FX8XNCSRPQ",
      "name": "김철수",
      "enrolledAt": "2026-01-19",
      "status": "ACTIVE",
      "photoUrl": "https://cdn.example.com/photos/s-123.jpg",
      "age": 10
    },
    {
      "id": "0J5FX8XNCSRPR",
      "name": "이영희",
      "enrolledAt": "2026-01-18",
      "status": "ACTIVE",
      "photoUrl": null,
      "age": 8
    }
  ],
  "hasMore": false
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| students | array | 원생 목록 |
| students[].id | string | 원생 ID |
| students[].name | string | 원생 이름 |
| students[].enrolledAt | date | 입관일 |
| students[].status | string | 상태 (ACTIVE, PAUSED, WITHDRAWN) |
| students[].photoUrl | string | 프로필 사진 URL (nullable) |
| students[].age | integer | 나이 (nullable) |
| hasMore | boolean | 추가 데이터 존재 여부 |

---

**Last Updated**: 2026-01-20
