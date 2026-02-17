# API: 사범 고용 (Employment)

**Domain**: 사범 고용 및 승인 프로세스 관리 <br>
**Base Path**: `/api/v1/employments`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | `/employments/request` | 승인 요청 (사범 → 도장) | ✅ |
| GET | `/employments/my-requests` | 내 승인 요청 목록 조회 | ✅ |
| GET | `/employments/pending` | 대기 중인 승인 요청 목록 조회 | ✅ |
| PATCH | `/employments/{id}/approve` | 승인 처리 | ✅ |
| PATCH | `/employments/{id}/reject` | 거절 처리 | ✅ |
| DELETE | `/employments/{id}/cancel` | 요청 취소 | ✅ |
| GET | `/employments/instructors` | 사범 목록 조회 | ✅ |
| GET | `/employments/instructors/{id}` | 사범 상세 조회 | ✅ |
| PATCH | `/employments/instructors/{id}/permissions` | 사범 권한 수정 | ✅ |
| POST | `/employments/instructors/{id}/permissions/reset` | 사범 권한 초기화 | ✅ |
| PATCH | `/employments/instructors/{id}/status` | 사범 상태 변경 | ✅ |

---

## 1. 승인 요청

**Endpoint**: `POST /api/v1/employments/request`

**설명**: 사범이 도장에 소속 승인을 요청합니다.

**Request**:
```http
POST /api/v1/employments/request?dojangId=0J5FX8XNCSRPS HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 승인 요청할 도장 ID |

**Response** (200 OK):
```json
{
  "id": "0J5GX1ABC1234",
  "userId": "0J5FX2DEF5678",
  "dojangId": "0J5FX8XNCSRPS",
  "dojangName": "태권 도장",
  "status": "PENDING",
  "requestedAt": "2026-02-17T09:00:00",
  "approvedAt": null,
  "rejectedAt": null
}
```

**Response Fields (EmploymentRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | Employment ID |
| userId | string | 사범 사용자 ID |
| dojangId | string | 도장 ID |
| dojangName | string | 도장 이름 |
| status | EmploymentStatus | 상태 |
| requestedAt | LocalDateTime | 요청 일시 |
| approvedAt | LocalDateTime | 승인 일시 (nullable) |
| rejectedAt | LocalDateTime | 거절 일시 (nullable) |

---

## 2. 내 승인 요청 목록 조회

**Endpoint**: `GET /api/v1/employments/my-requests`

**설명**: 사범 본인이 보낸 승인 요청 목록을 조회합니다.

**Request**:
```http
GET /api/v1/employments/my-requests HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK):
```json
[
  {
    "id": "0J5GX1ABC1234",
    "userId": "0J5FX2DEF5678",
    "dojangId": "0J5FX8XNCSRPS",
    "dojangName": "태권 도장",
    "status": "PENDING",
    "requestedAt": "2026-02-17T09:00:00",
    "approvedAt": null,
    "rejectedAt": null
  }
]
```

**Response Fields**: [EmploymentRes](#1-승인-요청) 배열

---

## 3. 대기 중인 승인 요청 목록 조회

**Endpoint**: `GET /api/v1/employments/pending`

**설명**: 관장이 자신의 도장에 들어온 대기 중인 승인 요청 목록을 조회합니다.

**Request**:
```http
GET /api/v1/employments/pending HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK):
```json
[
  {
    "id": "0J5GX1ABC1234",
    "userId": "0J5FX2DEF5678",
    "userName": "김사범",
    "userEmail": "kim@example.com",
    "userPhone": "01012345678",
    "requestedAt": "2026-02-17T09:00:00",
    "status": "PENDING"
  }
]
```

**Response Fields (PendingApprovalRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | Employment ID |
| userId | string | 사범 사용자 ID |
| userName | string | 사범 이름 |
| userEmail | string | 사범 이메일 |
| userPhone | string | 사범 전화번호 |
| requestedAt | LocalDateTime | 요청 일시 |
| status | EmploymentStatus | 상태 |

---

## 4. 승인 처리

**Endpoint**: `PATCH /api/v1/employments/{id}/approve`

**설명**: 관장이 사범의 소속 요청을 승인합니다.

**Request**:
```http
PATCH /api/v1/employments/0J5GX1ABC1234/approve HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| id | string | ✅ | Employment ID |

**Response** (200 OK): [EmploymentRes](#1-승인-요청) 참조 (`status`: `ACTIVE`)

---

## 5. 거절 처리

**Endpoint**: `PATCH /api/v1/employments/{id}/reject`

**설명**: 관장이 사범의 소속 요청을 거절합니다.

**Request**:
```http
PATCH /api/v1/employments/0J5GX1ABC1234/reject HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| id | string | ✅ | Employment ID |

**Response** (200 OK): [EmploymentRes](#1-승인-요청) 참조 (`status`: `REJECTED`)

---

## 6. 요청 취소

**Endpoint**: `DELETE /api/v1/employments/{id}/cancel`

**설명**: 사범 본인이 보낸 승인 요청을 취소합니다.

**Request**:
```http
DELETE /api/v1/employments/0J5GX1ABC1234/cancel HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| id | string | ✅ | Employment ID |

**Response** (204 No Content): 본문 없음

---

## 7. 사범 목록 조회

**Endpoint**: `GET /api/v1/employments/instructors`

**설명**: 관장이 자신의 도장에 소속된 사범 목록을 조회합니다.

**Request**:
```http
GET /api/v1/employments/instructors HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK):
```json
[
  {
    "id": "0J5GX1ABC1234",
    "userId": "0J5FX2DEF5678",
    "name": "김사범",
    "email": "kim@example.com",
    "phone": "01012345678",
    "status": "ACTIVE",
    "joinedAt": "2026-01-15T10:00:00",
    "suspendedAt": null
  }
]
```

**Response Fields (InstructorRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | Employment ID |
| userId | string | 사범 사용자 ID |
| name | string | 사범 이름 |
| email | string | 사범 이메일 |
| phone | string | 사범 전화번호 |
| status | string | 상태 (`ACTIVE`, `SUSPENDED`) |
| joinedAt | LocalDateTime | 가입 일시 |
| suspendedAt | LocalDateTime | 정지 일시 (nullable) |

---

## 8. 사범 상세 조회

**Endpoint**: `GET /api/v1/employments/instructors/{id}`

**설명**: 관장이 특정 사범의 상세 정보와 권한 목록을 조회합니다.

**Request**:
```http
GET /api/v1/employments/instructors/0J5GX1ABC1234 HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| id | string | ✅ | Employment ID |

**Response** (200 OK):
```json
{
  "id": "0J5GX1ABC1234",
  "userId": "0J5FX2DEF5678",
  "name": "김사범",
  "email": "kim@example.com",
  "phone": "01012345678",
  "status": "ACTIVE",
  "joinedAt": "2026-01-15T10:00:00",
  "suspendedAt": null,
  "permissions": ["ATTENDANCE", "STUDENT_VIEW"]
}
```

**Response Fields (InstructorDetailRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | Employment ID |
| userId | string | 사범 사용자 ID |
| name | string | 사범 이름 |
| email | string | 사범 이메일 |
| phone | string | 사범 전화번호 |
| status | string | 상태 (`ACTIVE`, `SUSPENDED`) |
| joinedAt | LocalDateTime | 가입 일시 |
| suspendedAt | LocalDateTime | 정지 일시 (nullable) |
| permissions | Set\<string\> | 부여된 권한 목록 |

---

## 9. 사범 권한 수정

**Endpoint**: `PATCH /api/v1/employments/instructors/{id}/permissions`

**설명**: 관장이 사범의 권한을 수정합니다.

**Request**:
```http
PATCH /api/v1/employments/instructors/0J5GX1ABC1234/permissions HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "permissions": ["ATTENDANCE", "STUDENT_VIEW", "STUDENT_EDIT"]
}
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| id | string | ✅ | Employment ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| permissions | Set\<string\> | ✅ | 부여할 권한 목록 |

**Response** (200 OK): [InstructorDetailRes](#8-사범-상세-조회) 참조

---

## 10. 사범 권한 초기화

**Endpoint**: `POST /api/v1/employments/instructors/{id}/permissions/reset`

**설명**: 관장이 사범의 권한을 기본값으로 초기화합니다.

**Request**:
```http
POST /api/v1/employments/instructors/0J5GX1ABC1234/permissions/reset HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| id | string | ✅ | Employment ID |

**Response** (200 OK): [InstructorDetailRes](#8-사범-상세-조회) 참조

---

## 11. 사범 상태 변경

**Endpoint**: `PATCH /api/v1/employments/instructors/{id}/status`

**설명**: 관장이 사범의 상태를 변경합니다 (활성/정지).

**Request**:
```http
PATCH /api/v1/employments/instructors/0J5GX1ABC1234/status HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "status": "SUSPENDED",
  "reason": "장기 휴직"
}
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| id | string | ✅ | Employment ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| status | string | ✅ | 변경할 상태 (`ACTIVE` 또는 `SUSPENDED`) |
| reason | string | ❌ | 상태 변경 사유 |

**Response** (200 OK): [InstructorDetailRes](#8-사범-상세-조회) 참조

---

## 참고: EmploymentStatus

| 값 | 설명 |
|----|------|
| `PENDING` | 승인 대기 |
| `ACTIVE` | 활성 (소속 중) |
| `SUSPENDED` | 정지 |
| `REJECTED` | 거절됨 |
| `LEFT` | 퇴직 |
