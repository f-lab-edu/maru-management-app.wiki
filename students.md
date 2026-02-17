# API: 원생 관리 (Students)

**Domain**: 원생 및 학부모 관리 <br>
**Base Path**: `/api/v1/students`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| GET | `/` | 원생 목록 조회 | student.view |
| GET | `/:id` | 원생 상세 조회 | student.view |
| POST | `/` | 원생 등록 | student.create |
| PATCH | `/:id` | 원생 정보 수정 | student.update |
| DELETE | `/:id` | 원생 삭제 (소프트) | student.delete |
| DELETE | `/bulk` | 원생 일괄 삭제 | student.delete |
| PATCH | `/:id/restore` | 퇴원 원생 복구 | student.update |
| ~~POST~~ | ~~`/bulk`~~ | ~~일괄 등록 (Excel)~~ | ~~student.create~~ | ⚠️ 미구현 |
| POST | `/:id/guardians` | 학부모 추가 | student.update |
| PATCH | `/:id/guardians/:guardianId` | 학부모 정보 수정 | student.update |
| DELETE | `/:id/guardians/:guardianId` | 학부모 연결 해제 | student.update |
| PATCH | `/:id/guardians/:guardianId/primary` | 주 보호자 설정 | student.update |
| POST | `/:id/guardians/:guardianId/invite-sms` | 초대 SMS 발송 | student.update |

---

## 1. 원생 목록 조회

**Endpoint**: `GET /api/v1/students`

**설명**: 도장의 원생 목록을 필터링으로 조회합니다.

**Request**:
```http
GET /api/v1/students?dojangId=xxx&sectionId=yyy&divisionId=zzz HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| sectionId | string | ❌ | 수련부 ID (필터링) |
| divisionId | string | ❌ | 수련반 ID (필터링) |
| includeWithdrawn | boolean | ❌ | 퇴원 원생 포함 여부 (기본: false) |

**Response** (200 OK):
```json
{
  "students": [
    {
      "id": "0J5FX8XNCSRPQ",
      "name": "홍길동",
      "birth": "2015-03-15",
      "photoUrl": "https://cdn.example.com/photos/s-123.jpg",
      "enrolledAt": "2025-01-15",
      "status": "ACTIVE",
      "hasEnrollment": true
    }
  ],
  "totalCount": 150,
  "returnedCount": 150,
  "hasMore": false
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| students | array | 원생 요약 정보 목록 |
| hasEnrollment | boolean | 수련반 등록 여부 |
| totalCount | long | 전체 원생 수 |
| returnedCount | integer | 반환된 원생 수 |
| hasMore | boolean | 추가 데이터 존재 여부 |

> **Note**: 목록에서는 보호자(guardians) 정보가 제외됩니다. 상세 조회 시 포함됩니다.

---

## 2. 원생 상세 조회

**Endpoint**: `GET /api/v1/students/:id`

**설명**: 특정 원생의 상세 정보를 조회합니다.

**Request**:
```http
GET /api/v1/students/0J5FX8XNCSRPQ?dojangId=xxx HTTP/1.1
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
  "id": "0J5FX8XNCSRPQ",
  "name": "홍길동",
  "birth": "2015-03-15",
  "photoUrl": "https://cdn.example.com/photos/s-123.jpg",
  "phone": "010-1234-5678",
  "enrolledAt": "2025-01-15",
  "status": "ACTIVE",
  "guardians": [
    {
      "id": "0J5FX8XNCSRPR",
      "name": "홍어머니",
      "phone": "010-9999-8888",
      "relation": "MOTHER",
      "isPrimary": true,
      "isVerified": true
    }
  ]
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| birth | date | 생년월일 |
| phone | string | 원생 연락처 |
| enrolledAt | date | 입관일 |
| guardians | array | 보호자 목록 |
| guardians[].relation | enum | 관계 (FATHER, MOTHER, GRANDPARENT, OTHER) |

> **Note**: 원생이 등록된 수련반 목록은 별도 API(`GET /enrollments`)로 조회합니다.

---

## 3. 원생 등록

**Endpoint**: `POST /api/v1/students`

**설명**: 새로운 원생을 등록합니다.

**Request**:
```http
POST /api/v1/students?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "name": "홍길동",
  "photoUrl": "https://cdn.example.com/photos/s-123.jpg",
  "birth": "2015-03-15",
  "phone": "010-1234-5678",
  "guardians": [
    {
      "name": "홍어머니",
      "phone": "010-9999-8888",
      "relation": "MOTHER",
      "isPrimary": true
    }
  ]
}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| name | string | ✅ | 원생 이름 (1-100자) |
| photoUrl | string | ❌ | 사진 URL |
| birth | date | ✅ | 생년월일 (YYYY-MM-DD) |
| phone | string | ❌ | 연락처 |
| guardians | array | ❌ | 보호자 목록 (원생 등록 시 함께 추가) |
| guardians[].name | string | ✅ | 보호자 이름 |
| guardians[].phone | string | ✅ | 보호자 연락처 |
| guardians[].relation | enum | ✅ | 관계 (FATHER, MOTHER, GRANDPARENT, OTHER) |
| guardians[].isPrimary | boolean | ❌ | 주 보호자 여부 (기본: false) |

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPQ",
  "name": "홍길동",
  "birth": "2015-03-15",
  "photoUrl": "https://cdn.example.com/photos/s-123.jpg",
  "phone": "010-1234-5678",
  "enrolledAt": "2025-10-28",
  "status": "ACTIVE",
  "guardians": []
}
```

**Business Logic**:
1. JWT에서 tenant_id 추출
2. STUDENT 레코드 생성 (status=ACTIVE, enrolledAt=오늘)
3. 권한 검증: student.create

---

## 4. 원생 정보 수정

**Endpoint**: `PATCH /api/v1/students/:id`

**설명**: 원생 정보를 부분 수정합니다.

**Request**:
```http
PATCH /api/v1/students/0J5FX8XNCSRPQ?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "status": "PAUSED"
}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPQ",
  "name": "홍길동",
  "birth": "2015-03-15",
  "photoUrl": "https://cdn.example.com/photos/s-123.jpg",
  "phone": "010-1234-5678",
  "enrolledAt": "2025-01-15",
  "status": "PAUSED",
  "guardians": []
}
```

---

## 5. 학부모 추가

**Endpoint**: `POST /api/v1/students/:studentId/guardians`

**설명**: 원생에 학부모를 연결합니다.

**Request**:
```http
POST /api/v1/students/0J5FX8XNCSRPQ/guardians?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "name": "홍어머니",
  "phone": "010-9999-8888",
  "relation": "MOTHER",
  "isPrimary": true
}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| name | string | ✅ | 보호자 이름 |
| phone | string | ✅ | 보호자 연락처 |
| relation | enum | ✅ | 관계 (FATHER, MOTHER, GRANDPARENT, OTHER) |
| isPrimary | boolean | ❌ | 주 보호자 여부 (기본: false) |

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPR",
  "name": "홍어머니",
  "phone": "010-9999-8888",
  "relation": "MOTHER",
  "isPrimary": true,
  "isVerified": false
}
```

**Business Logic**:
1. GUARDIAN 테이블에서 phone으로 기존 학부모 검색
2. 없으면 GUARDIAN 생성 (is_verified=false)
3. GUARDIANSHIP 레코드 생성
4. isPrimary=true 시 기존 주 보호자를 false로 변경

---

## 6. 초대 SMS 발송

**Endpoint**: `POST /api/v1/students/:studentId/guardians/:guardianId/invite-sms`

**설명**: 학부모에게 앱 다운로드 링크가 포함된 초대 SMS를 발송합니다.

> ⚠️ **MVP 2차 구현 예정**: 현재 미구현 상태 (501 Not Implemented 반환)

**Request**:
```http
POST /api/v1/students/0J5FX8XNCSRPQ/guardians/0J5FX8XNCSRPR/invite-sms?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (204 No Content) - *구현 완료 시*

**SMS 내용 예시**:
```
[MARU] 홍길동 학생의 학부모님께 초대합니다. 앱 다운로드: https://app.maru.com/download
```

---

## 7. 원생 삭제

**Endpoint**: `DELETE /api/v1/students/:id`

**설명**: 원생을 소프트 삭제합니다 (WITHDRAWN 상태로 변경).

**Request**:
```http
DELETE /api/v1/students/0J5FX8XNCSRPQ?dojangId=xxx&reason=개인사유 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| reason | string | ❌ | 삭제 사유 |

**Response** (204 No Content)

---

## 8. 퇴원 원생 복구

**Endpoint**: `PATCH /api/v1/students/:id/restore`

**설명**: 퇴원(WITHDRAWN) 상태의 원생을 복구합니다.

**Request**:
```http
PATCH /api/v1/students/0J5FX8XNCSRPQ/restore?dojangId=xxx HTTP/1.1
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
  "id": "0J5FX8XNCSRPQ",
  "name": "홍길동",
  "birth": "2015-03-15",
  "photoUrl": "https://cdn.example.com/photos/s-123.jpg",
  "phone": "010-1234-5678",
  "enrolledAt": "2025-01-15",
  "status": "ACTIVE",
  "guardians": []
}
```

---

## 9. 원생 일괄 삭제

**Endpoint**: `DELETE /api/v1/students/bulk`

**설명**: 여러 원생을 일괄 삭제(소프트)합니다.

**Request**:
```http
DELETE /api/v1/students/bulk?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "studentIds": ["0J5FX8XNCSRPQ", "0J5FX8XNCSRPR", "0J5FX8XNCSRPS"]
}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| studentIds | array | ✅ | 삭제할 원생 ID 목록 |

**Response** (204 No Content)

---

## 10. 주 보호자 설정

**Endpoint**: `PATCH /api/v1/students/:studentId/guardians/:guardianId/primary`

**설명**: 특정 보호자를 주 보호자로 설정합니다. 기존 주 보호자는 자동으로 해제됩니다.

**Request**:
```http
PATCH /api/v1/students/0J5FX8XNCSRPQ/guardians/0J5FX8XNCSRPR/primary?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (204 No Content)

---

**Last Updated**: 2026-02-16
