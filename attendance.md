# API: 출결 관리 (Attendance)

**Domain**: 출결 관리 및 통계 <br>
**Base Path**: `/api/v1/attendance`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| GET | `/range` | 기간별 출석 현황 조회 (7일/1개월 뷰) | attendance.view |
| GET | `/history` | 원생별 출석 이력 조회 | attendance.view |
| POST | `/check` | 출석 체크 (과거 날짜, 상태 지원) | attendance.check |
| POST | `/bulk-check` | 일괄 출석 체크 | attendance.check |
| PATCH | `/:id/checkout` | 퇴관 처리 | attendance.check |
| PATCH | `/:id/cancel-checkout` | 퇴관 취소 | attendance.check |
| POST | `/bulk-checkout` | 일괄 퇴관 처리 | attendance.check |
| PATCH | `/:id/status` | 출석 상태 수정 | attendance.check |
| POST | `/bulk-status` | 일괄 출석 상태 변경 | attendance.check |
| PATCH | `/:id/time` | 출석/퇴관 시간 변경 | attendance.check |

### 삭제된 엔드포인트 (미사용)
| 메서드 | 경로 | 설명 | 대체 방안 |
|--------|------|------|----------|
| ~~GET~~ | ~~`/today`~~ | ~~오늘 출석 현황 조회~~ | `/range` API로 대체 (오늘 날짜 지정) |
| ~~GET~~ | ~~`/stats/monthly`~~ | ~~월간 출석 통계~~ | 프론트엔드에서 `/range` 데이터로 직접 계산 |

---

## 1. 기간별 출석 현황 조회

**Endpoint**: `GET /api/v1/attendance/range`

**설명**: 지정된 기간의 전체 원생 출석 현황을 조회합니다. 7일/1개월 뷰 테이블 렌더링용.

**Request**:
```http
GET /api/v1/attendance/range?dojangId=0J5FX8XNCSRPT&startDate=2025-12-01&endDate=2025-12-07 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| startDate | string | ✅ | 시작 날짜 (YYYY-MM-DD) |
| endDate | string | ✅ | 종료 날짜 (YYYY-MM-DD) |
| sectionId | string | ❌ | 수련부 ID (필터링) |
| divisionId | string | ❌ | 수련반 ID (필터링) |

**Response** (200 OK):
```json
{
  "startDate": "2025-12-01",
  "endDate": "2025-12-07",
  "totalStudents": 50,
  "students": [
    {
      "id": "0J5FX8XNCSRPQ",
      "name": "홍길동",
      "photoUrl": "https://cdn.example.com/photos/s-123.jpg",
      "className": "유소년부 A반",
      "attendances": {
        "2025-12-01": { "id": "0J5FX8XNCSRPA", "status": "PRESENT", "checkinAt": "2025-12-01T19:03:00", "checkoutAt": "2025-12-01T20:30:00" },
        "2025-12-02": { "id": "0J5FX8XNCSRPB", "status": "ABSENT", "checkinAt": null, "checkoutAt": null },
        "2025-12-03": { "id": "0J5FX8XNCSRPC", "status": "PRESENT", "checkinAt": "2025-12-03T19:10:00", "checkoutAt": null },
        "2025-12-04": { "id": "0J5FX8XNCSRPD", "status": "SICK", "checkinAt": null, "checkoutAt": null },
        "2025-12-05": { "id": "0J5FX8XNCSRPE", "status": "PRESENT", "checkinAt": "2025-12-05T19:05:00", "checkoutAt": "2025-12-05T20:20:00" }
      }
    },
    {
      "id": "0J5FX8XNCSRPR",
      "name": "김철수",
      "photoUrl": "https://cdn.example.com/photos/s-456.jpg",
      "className": "청소년부 B반",
      "attendances": {
        "2025-12-01": { "id": "0J5FX8XNCSRPF", "status": "PRESENT", "checkinAt": "2025-12-01T20:00:00", "checkoutAt": "2025-12-01T21:00:00" },
        "2025-12-02": { "id": "0J5FX8XNCSRPG", "status": "PRESENT", "checkinAt": "2025-12-02T20:05:00", "checkoutAt": null },
        "2025-12-03": { "id": "0J5FX8XNCSRPH", "status": "EXCUSED", "checkinAt": null, "checkoutAt": null },
        "2025-12-04": { "id": "0J5FX8XNCSRPI", "status": "PRESENT", "checkinAt": "2025-12-04T20:00:00", "checkoutAt": "2025-12-04T21:15:00" },
        "2025-12-05": { "id": "0J5FX8XNCSRPJ", "status": "PRESENT", "checkinAt": "2025-12-05T20:10:00", "checkoutAt": null }
      }
    }
  ]
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| startDate | string | 조회 시작일 |
| endDate | string | 조회 종료일 |
| totalStudents | number | 전체 원생 수 |
| students | array | 원생별 출석 정보 (출석 기록이 있는 날짜만 포함) |
| students[].id | string | 원생 ID (13자리 TSID) |
| students[].name | string | 원생 이름 |
| students[].photoUrl | string | 프로필 사진 URL |
| students[].className | string | 수련반 이름 |
| students[].attendances | object | 날짜별 출석 정보 (Sparse Map 방식, 아래 설명 참고) |
| students[].attendances[date].id | string | 출석 기록 ID (13자리 TSID) |
| students[].attendances[date].status | enum | 출석 상태 (PRESENT, ABSENT, SICK, EXCUSED) |
| students[].attendances[date].checkinAt | datetime | 체크인 시각 |
| students[].attendances[date].checkoutAt | datetime | 체크아웃 시각 (null 가능) |

### Sparse Map 구조 설명

`attendances`는 `Map<LocalDate, AttendanceInfo>` (Java) 형태로, **출석 기록이 존재하는 날짜만** 키로 포함합니다. 조회 기간(startDate~endDate) 내 출석 기록이 없는 날짜는 키 자체가 존재하지 않습니다.

**예시**: 7일 조회 시 (2025-12-01 ~ 2025-12-07), 5일만 기록이 있는 경우:

```json
{
  "attendances": {
    "2025-12-01": { "id": "...", "status": "PRESENT", "checkinAt": "2025-12-01T19:03:00", "checkoutAt": "2025-12-01T20:30:00" },
    "2025-12-02": { "id": "...", "status": "ABSENT", "checkinAt": null, "checkoutAt": null },
    "2025-12-03": { "id": "...", "status": "PRESENT", "checkinAt": "2025-12-03T19:10:00", "checkoutAt": null },
    "2025-12-04": { "id": "...", "status": "SICK", "checkinAt": null, "checkoutAt": null },
    "2025-12-05": { "id": "...", "status": "PRESENT", "checkinAt": "2025-12-05T19:05:00", "checkoutAt": "2025-12-05T20:20:00" }
  }
}
```

위 예시에서 `2025-12-06`, `2025-12-07`은 출석 기록이 없으므로 `attendances` 객체에 키가 존재하지 않습니다. 프론트엔드에서 `startDate`~`endDate` 범위의 날짜를 순회하며 `attendances[date]`가 `undefined`이면 "기록 없음"으로 처리합니다.

> **Note**: `dates` 배열과 `summary.byDate` 통계는 프론트엔드에서 계산합니다.
> - 날짜 배열: `startDate`~`endDate` 범위로 생성
> - 통계: `students` 데이터를 기반으로 계산

**Business Logic**:
1. startDate와 endDate 차이는 최대 31일로 제한
2. attendances는 출석 기록이 있는 날짜만 포함 (Sparse Map 방식 - `attendanceId != null`인 데이터만 필터링)
3. 출석 기록이 없는 날짜는 attendances에 키 자체가 포함되지 않음
4. sectionId, divisionId 지정 시 해당 수련부/수련반 원생만 필터링

---

## 2. 출석 체크

**Endpoint**: `POST /api/v1/attendance/check`

**설명**: 원생의 출석을 체크합니다.

**Request**:
```http
POST /api/v1/attendance/check?dojangId=0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "studentId": "0J5FX8XNCSRPQ",
  "date": "2025-12-10",
  "checkinAt": "2025-12-10T19:03:00",
  "status": "PRESENT",
  "method": "MANUAL",
  "note": "정상 출석"
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| studentId | string | ✅ | 원생 ID |
| date | string | ❌ | 출석 날짜 (YYYY-MM-DD, 기본값: 오늘). 과거 30일 이내 |
| checkinAt | string | ❌ | 체크인 시각 (ISO 8601, 기본값: 현재 시각). 과거 날짜 소급 입력 시 사용 |
| status | ENUM | ✅ | PRESENT, SICK, EXCUSED |
| method | ENUM | ✅ | MANUAL, KIOSK, ADMIN_APP, AUTO |
| note | string | ❌ | 메모 |

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPS",
  "studentId": "0J5FX8XNCSRPQ",
  "studentName": "홍길동",
  "status": "PRESENT",
  "method": "MANUAL",
  "attendanceDate": "2025-10-28",
  "checkinAt": "2025-10-28T19:03:00",
  "checkoutAt": null,
  "note": "정상 출석",
  "createdAt": "2025-10-28T19:03:00"
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | 출석 기록 ID (13자리 TSID) |
| studentId | string | 원생 ID |
| studentName | string | 원생 이름 |
| status | enum | PRESENT, ABSENT, SICK, EXCUSED |
| method | enum | MANUAL, KIOSK, ADMIN_APP, AUTO |
| attendanceDate | date | 출석 날짜 |
| checkinAt | datetime | 체크인 시각 |
| checkoutAt | datetime | 체크아웃 시각 (null 가능) |
| note | string | 메모 |
| createdAt | datetime | 생성 일시 |

**Business Logic**:
1. JWT에서 tenant_id, user_id 추출
2. date 미지정 시 오늘 날짜 사용. 과거 날짜는 30일 이내만 허용
3. checkinAt 미지정 시 현재 시각 자동 기록. 지정 시 해당 시각 사용
4. 중복 체크: (tenant_id, student_id, date) UNIQUE 제약
5. 학부모에게 Push 알림 발송 (과거 날짜 소급 입력 시 알림 생략)

---

## 3. 일괄 출석 체크

**Endpoint**: `POST /api/v1/attendance/bulk-check`

**설명**: 여러 원생의 출석을 한 번에 체크합니다. 부분 성공을 지원합니다.

**Request**:
```http
POST /api/v1/attendance/bulk-check?dojangId=0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "studentIds": ["0J5FX8XNCSRPQ", "0J5FX8XNCSRPR", "0J5FX8XNCSRPS"],
  "method": "MANUAL"
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| studentIds | array | ✅ | 원생 ID 목록 |
| method | ENUM | ✅ | MANUAL, KIOSK, ADMIN_APP, AUTO |

**Response** (200 OK):
```json
{
  "successCount": 2,
  "failureCount": 1,
  "successList": [
    {
      "id": "0J5FX8XNCSRPT",
      "studentId": "0J5FX8XNCSRPQ",
      "studentName": "홍길동",
      "status": "PRESENT",
      "method": "MANUAL",
      "attendanceDate": "2025-12-12",
      "checkinAt": "2025-12-12T19:03:00",
      "checkoutAt": null,
      "note": null,
      "createdAt": "2025-12-12T19:03:00"
    }
  ],
  "failureList": [
    {
      "studentId": "0J5FX8XNCSRPS",
      "errorMessage": "이미 출석 체크되었습니다"
    }
  ]
}
```

**Business Logic**:
1. JWT에서 tenant_id 추출, 도장 접근 권한 검증
2. 각 원생에 대해 개별 검증:
   - 원생 존재 여부
   - 해당 도장 소속 여부
   - 당일 중복 출석 체크 여부
3. 유효한 원생만 일괄 저장 (saveAll)
4. 실패한 원생은 failureList에 사유와 함께 반환
5. **부분 성공**: 일부 원생 실패해도 나머지는 정상 처리

**Error Messages**:

| 조건 | errorMessage |
|------|--------------|
| 중복 출석 | "이미 출석 체크되었습니다" |
| 원생 미존재 | "원생을 찾을 수 없습니다" |
| 도장 불일치 | "접근 권한이 없습니다" |

---

## 4. 퇴관 처리

**Endpoint**: `PATCH /api/v1/attendance/:id/checkout`

**설명**: 출석 체크된 원생의 퇴관 시각을 기록합니다.

**Request**:
```http
PATCH /api/v1/attendance/0J5FX8XNCSRPT/checkout?dojangId=0J5FX8XNCSRPV HTTP/1.1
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
  "id": "0J5FX8XNCSRPT",
  "studentId": "0J5FX8XNCSRPQ",
  "studentName": "홍길동",
  "status": "PRESENT",
  "method": "MANUAL",
  "attendanceDate": "2025-12-17",
  "checkinAt": "2025-12-17T19:03:00",
  "checkoutAt": "2025-12-17T20:15:00",
  "note": null,
  "createdAt": "2025-12-17T19:03:00"
}
```

**Business Logic**:
1. ATTENDANCE 레코드 조회 (checkout_at IS NULL)
2. checkout_at=현재 시각 업데이트
3. 학부모에게 퇴관 Push 알림 발송 (알림 시스템 구현 시)

---

## 5. 퇴관 취소

**Endpoint**: `PATCH /api/v1/attendance/:id/cancel-checkout`

**설명**: 퇴관 처리된 출석 기록의 퇴관을 취소하여 입관 상태로 복원합니다.

**Request**:
```http
PATCH /api/v1/attendance/0J5FX8XNCSRPT/cancel-checkout?dojangId=0J5FX8XNCSRPV HTTP/1.1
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
  "id": "0J5FX8XNCSRPT",
  "studentId": "0J5FX8XNCSRPQ",
  "studentName": "홍길동",
  "status": "PRESENT",
  "method": "MANUAL",
  "attendanceDate": "2025-12-17",
  "checkinAt": "2025-12-17T19:03:00",
  "checkoutAt": null,
  "note": null,
  "createdAt": "2025-12-17T19:03:00"
}
```

**Business Logic**:
1. ATTENDANCE 레코드 조회 (checkout_at IS NOT NULL)
2. checkout_at=NULL로 업데이트
3. 이미 퇴관되지 않은 경우 에러 반환

**Error Response** (400 Bad Request):
```json
{
  "code": "ATTENDANCE_303",
  "message": "퇴관 기록이 없습니다",
  "timestamp": "2025-12-17T20:15:00Z"
}
```

---

## 6. 일괄 퇴관 처리

**Endpoint**: `POST /api/v1/attendance/bulk-checkout`

**설명**: 여러 원생의 퇴관을 한 번에 처리합니다. 부분 성공을 지원합니다.

**Request**:
```http
POST /api/v1/attendance/bulk-checkout?dojangId=0J5FX8XNCSRPV HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "attendanceIds": ["0J5FX8XNCSRPT", "0J5FX8XNCSRPU", "0J5FX8XNCSRPW"]
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| attendanceIds | array | ✅ | 출석 기록 ID 목록 |

**Response** (200 OK):
```json
{
  "successCount": 2,
  "failureCount": 1,
  "successList": [
    {
      "id": "0J5FX8XNCSRPT",
      "studentId": "0J5FX8XNCSRPQ",
      "studentName": "홍길동",
      "status": "PRESENT",
      "method": "MANUAL",
      "attendanceDate": "2025-12-12",
      "checkinAt": "2025-12-12T19:03:00",
      "checkoutAt": "2025-12-12T20:30:00",
      "note": null,
      "createdAt": "2025-12-12T19:03:00"
    }
  ],
  "failureList": [
    {
      "studentId": "0J5FX8XNCSRPW",
      "errorMessage": "출석 기록을 찾을 수 없습니다"
    }
  ]
}
```

**Business Logic**:
1. JWT에서 tenant_id 추출, 도장 접근 권한 검증
2. 해당 도장의 미퇴관 출석 기록만 조회 (checkout_at IS NULL)
3. 조회되지 않는 ID는 failureList에 추가
4. 조회된 출석 기록에 checkout_at 일괄 업데이트
5. **부분 성공**: 일부 실패해도 나머지는 정상 처리

**Error Messages**:

| 조건 | errorMessage |
|------|--------------|
| 출석 기록 미존재/이미 퇴관 | "출석 기록을 찾을 수 없습니다" |

---

## 7. 원생별 출석 이력 조회

**Endpoint**: `GET /api/v1/attendance/history`

**설명**: 특정 원생의 출석 이력을 조회합니다.

**Request**:
```http
GET /api/v1/attendance/history?dojangId=0J5FX8XNCSRPV&studentId=0J5FX8XNCSRPQ&startDate=2025-12-01&endDate=2025-12-17 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| studentId | string | ✅ | 원생 ID |
| startDate | string | ✅ | 시작 날짜 (YYYY-MM-DD) |
| endDate | string | ✅ | 종료 날짜 (YYYY-MM-DD) |

**Response** (200 OK):
```json
[
  {
    "id": "0J5FX8XNCSRPT",
    "studentId": "0J5FX8XNCSRPQ",
    "studentName": "홍길동",
    "status": "PRESENT",
    "method": "MANUAL",
    "attendanceDate": "2025-12-17",
    "checkinAt": "2025-12-17T19:03:00",
    "checkoutAt": "2025-12-17T20:15:00",
    "note": null,
    "createdAt": "2025-12-17T19:03:00"
  },
  {
    "id": "0J5FX8XNCSRPU",
    "studentId": "0J5FX8XNCSRPQ",
    "studentName": "홍길동",
    "status": "ABSENT",
    "method": "MANUAL",
    "attendanceDate": "2025-12-16",
    "checkinAt": null,
    "checkoutAt": null,
    "note": "자동 결석 처리",
    "createdAt": "2025-12-16T23:59:00"
  }
]
```

**Business Logic**:
1. 해당 기간 내 원생의 모든 출석 기록 반환
2. 통계(출석률, 출석일수 등)는 프론트엔드에서 계산

> **Note**: 기존 `/students/:id` 경로에서 `/history` 쿼리 파라미터 방식으로 변경됨

---

## 8. 출석 상태 수정

**Endpoint**: `PATCH /api/v1/attendance/:id/status`

**설명**: 출석 상태를 변경합니다. (PRESENT, ABSENT, SICK, EXCUSED)

**Request**:
```http
PATCH /api/v1/attendance/0J5FX8XNCSRPT/status?dojangId=0J5FX8XNCSRPV HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "status": "SICK",
  "note": "병결로 변경"
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| status | ENUM | ✅ | PRESENT, ABSENT, SICK, EXCUSED |
| note | string | ❌ | 비고 (최대 500자) |

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPT",
  "studentId": "0J5FX8XNCSRPQ",
  "studentName": "홍길동",
  "status": "SICK",
  "method": "MANUAL",
  "attendanceDate": "2025-12-17",
  "checkinAt": null,
  "checkoutAt": null,
  "note": "병결로 변경",
  "createdAt": "2025-12-17T19:03:00"
}
```

**Business Logic**:
1. ATTENDANCE 레코드 조회
2. status, note 업데이트
3. 접근 권한 검증 (해당 도장 소속 여부)

---

## 9. 일괄 출석 상태 변경

**Endpoint**: `POST /api/v1/attendance/bulk-status`

**설명**: 여러 출석 기록의 상태를 한 번에 변경합니다. 부분 성공을 지원합니다.

**Request**:
```http
POST /api/v1/attendance/bulk-status?dojangId=0J5FX8XNCSRPV HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "attendanceIds": ["0J5FX8XNCSRPT", "0J5FX8XNCSRPU", "0J5FX8XNCSRPW"],
  "status": "EXCUSED",
  "note": "단체 공결 처리"
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| attendanceIds | array | ✅ | 출석 기록 ID 목록 |
| status | ENUM | ✅ | PRESENT, ABSENT, SICK, EXCUSED |
| note | string | ❌ | 비고 (최대 500자) |

**Response** (200 OK):
```json
{
  "successCount": 2,
  "failureCount": 1,
  "successList": [
    {
      "id": "0J5FX8XNCSRPT",
      "studentId": "0J5FX8XNCSRPQ",
      "studentName": "홍길동",
      "status": "EXCUSED",
      "method": "MANUAL",
      "attendanceDate": "2025-12-17",
      "checkinAt": null,
      "checkoutAt": null,
      "note": "단체 공결 처리",
      "createdAt": "2025-12-17T19:03:00"
    }
  ],
  "failureList": [
    {
      "studentId": "0J5FX8XNCSRPW",
      "errorMessage": "출석 기록을 찾을 수 없습니다"
    }
  ]
}
```

**Business Logic**:
1. JWT에서 tenant_id 추출, 도장 접근 권한 검증
2. 해당 도장의 출석 기록만 조회
3. 조회되지 않는 ID는 failureList에 추가
4. 조회된 출석 기록에 status, note 일괄 업데이트
5. **부분 성공**: 일부 실패해도 나머지는 정상 처리

---

## 10. 출석/퇴관 시간 변경

**Endpoint**: `PATCH /api/v1/attendance/:id/time`

**설명**: 출석 또는 퇴관 시간을 수정합니다.

**Request**:
```http
PATCH /api/v1/attendance/0J5FX8XNCSRPT/time?dojangId=0J5FX8XNCSRPV HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "checkinAt": "2025-12-17T18:30:00",
  "checkoutAt": "2025-12-17T20:00:00"
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| checkinAt | datetime | ❌ | 출석 시간 (ISO 8601) |
| checkoutAt | datetime | ❌ | 퇴관 시간 (ISO 8601) |

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPT",
  "studentId": "0J5FX8XNCSRPQ",
  "studentName": "홍길동",
  "status": "PRESENT",
  "method": "MANUAL",
  "attendanceDate": "2025-12-17",
  "checkinAt": "2025-12-17T18:30:00",
  "checkoutAt": "2025-12-17T20:00:00",
  "note": null,
  "createdAt": "2025-12-17T19:03:00"
}
```

**Business Logic**:
1. ATTENDANCE 레코드 조회
2. checkinAt, checkoutAt 업데이트
3. **검증**: checkoutAt은 checkinAt보다 이후여야 함

**Error Response** (400 Bad Request):
```json
{
  "code": "ATTENDANCE_304",
  "message": "퇴관 시간은 출석 시간보다 이후여야 합니다",
  "timestamp": "2025-12-17T20:15:00Z"
}
```

---

**Last Updated**: 2026-02-19
