# API: 수강 등록 (Enrollment)

**Domain**: 수련반 수강 등록 관리 <br>
**Base Path**: `/api/v1/enrollments`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | `/enrollments` | 원생을 수련반에 등록 | ✅ |
| DELETE | `/enrollments/{studentId}` | 원생의 수련반 등록 해제 | ✅ |
| POST | `/enrollments/bulk` | 여러 원생을 수련반에 일괄 등록 | ✅ |
| GET | `/enrollments` | 수련반에 등록된 원생 목록 조회 | ✅ |

---

## 1. 원생 수련반 등록

**Endpoint**: `POST /api/v1/enrollments`

**설명**: 원생을 특정 수련반에 등록합니다.

**Request**:
```http
POST /api/v1/enrollments?dojangId=0J5FX8XNCSRPS&divisionId=0J5GX1ABC1234 HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "studentId": "0J5HX2DEF5678"
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| divisionId | string | ✅ | 수련반 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| studentId | string | ✅ | 등록할 원생 ID |

**Response** (201 Created): 본문 없음

---

## 2. 원생 수련반 등록 해제

**Endpoint**: `DELETE /api/v1/enrollments/{studentId}`

**설명**: 원생의 수련반 등록을 해제합니다.

**Request**:
```http
DELETE /api/v1/enrollments/0J5HX2DEF5678?dojangId=0J5FX8XNCSRPS&divisionId=0J5GX1ABC1234 HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| studentId | string | ✅ | 원생 ID |

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| divisionId | string | ✅ | 수련반 ID |

**Response** (204 No Content): 본문 없음

---

## 3. 원생 일괄 등록

**Endpoint**: `POST /api/v1/enrollments/bulk`

**설명**: 여러 원생을 특정 수련반에 일괄 등록합니다.

**Request**:
```http
POST /api/v1/enrollments/bulk?dojangId=0J5FX8XNCSRPS&divisionId=0J5GX1ABC1234 HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "studentIds": ["0J5HX2DEF5678", "0J5HX3GHI9012"]
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| divisionId | string | ✅ | 수련반 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| studentIds | string[] | ✅ | 등록할 원생 ID 목록 |

**Response** (200 OK):
```json
{
  "enrolledCount": 2,
  "skippedCount": 0,
  "skippedStudentIds": []
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| enrolledCount | integer | 등록 성공 건수 |
| skippedCount | integer | 건너뛴 건수 (이미 등록된 원생) |
| skippedStudentIds | string[] | 건너뛴 원생 ID 목록 |

---

## 4. 등록된 원생 목록 조회

**Endpoint**: `GET /api/v1/enrollments`

**설명**: 특정 수련반에 등록된 원생 목록을 조회합니다.

**Request**:
```http
GET /api/v1/enrollments?dojangId=0J5FX8XNCSRPS&divisionId=0J5GX1ABC1234 HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| divisionId | string | ✅ | 수련반 ID |

**Response** (200 OK):
```json
{
  "students": [
    {
      "studentId": "0J5HX2DEF5678",
      "studentName": "김태권",
      "enrolledAt": "2026-01-15T10:00:00"
    }
  ]
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| students | array | 등록된 원생 목록 |
| students[].studentId | string | 원생 ID (TSID) |
| students[].studentName | string | 원생 이름 |
| students[].enrolledAt | datetime | 수련반 등록 일시 (Enrollment 레코드의 `createdAt`, DB INSERT 시점) |

> **Note**: 이 API는 페이징을 지원하지 않습니다. 전체 목록을 한 번에 반환합니다.
