# API: 사범 권한 관리 (Instructor Permissions)

**Domain**: 사범 권한 설정 및 관리
**Base Path**: `/api/v1/employments`
**권한**: 관장 전용

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| POST | `/request` | 사범 승인 요청 | 사범 |
| GET | `/my-requests` | 내 승인 요청 목록 조회 | 사범 |
| GET | `/pending` | 대기 중인 승인 요청 조회 | 관장 전용 |
| PATCH | `/{id}/approve` | 승인 처리 | 관장 전용 |
| PATCH | `/{id}/reject` | 거절 처리 | 관장 전용 |
| DELETE | `/{id}/cancel` | 요청 취소 | 사범 |
| GET | `/instructors` | 사범 목록 조회 | 관장 전용 |
| GET | `/instructors/{id}` | 사범 상세 + 권한 조회 | 관장 전용 |
| PATCH | `/instructors/{id}/permissions` | 사범 권한 수정 | 관장 전용 |
| POST | `/instructors/{id}/permissions/reset` | 권한 기본값 초기화 | 관장 전용 |
| PATCH | `/instructors/{id}/status` | 사범 상태 변경 | 관장 전용 |

---

## 사범 승인 프로세스

사범이 도장에 소속을 요청하고, 관장이 승인/거절하는 플로우입니다.

### 1. 승인 요청 (사범 → 도장)

**Endpoint**: `POST /api/v1/employments/request`

**설명**: 사범이 특정 도장에 소속 승인을 요청합니다.

**Request**:
```http
POST /api/v1/employments/request?dojangId=xxx HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 승인 요청할 도장 ID |

**Response** (200 OK) - `EmploymentRes`:
```json
{
  "id": "emp-123",
  "userId": "u-456",
  "dojangId": "doj-789",
  "dojangName": "마루 태권도장",
  "status": "PENDING",
  "requestedAt": "2026-01-15T10:00:00",
  "approvedAt": null,
  "rejectedAt": null
}
```

---

### 2. 내 승인 요청 목록 조회 (사범용)

**Endpoint**: `GET /api/v1/employments/my-requests`

**설명**: 사범 본인이 보낸 승인 요청 목록을 조회합니다.

**Request**:
```http
GET /api/v1/employments/my-requests HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK) - `List<EmploymentRes>`:
```json
[
  {
    "id": "emp-123",
    "userId": "u-456",
    "dojangId": "doj-789",
    "dojangName": "마루 태권도장",
    "status": "PENDING",
    "requestedAt": "2026-01-15T10:00:00",
    "approvedAt": null,
    "rejectedAt": null
  }
]
```

---

### 3. 대기 중인 승인 요청 조회 (관장용)

**Endpoint**: `GET /api/v1/employments/pending`

**설명**: 관장의 도장에 들어온 대기 중인 승인 요청 목록을 조회합니다.

**Request**:
```http
GET /api/v1/employments/pending HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK) - `List<PendingApprovalRes>`:
```json
[
  {
    "id": "emp-123",
    "userId": "u-456",
    "userName": "김사범",
    "userEmail": "instructor@example.com",
    "userPhone": "010-1234-5678",
    "requestedAt": "2026-01-15T10:00:00",
    "status": "PENDING"
  }
]
```

---

### 4. 승인 처리 (관장 전용)

**Endpoint**: `PATCH /api/v1/employments/{id}/approve`

**설명**: 대기 중인 사범의 승인 요청을 승인합니다.

**Request**:
```http
PATCH /api/v1/employments/emp-123/approve HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK) - `EmploymentRes`:
```json
{
  "id": "emp-123",
  "userId": "u-456",
  "dojangId": "doj-789",
  "dojangName": "마루 태권도장",
  "status": "ACTIVE",
  "requestedAt": "2026-01-15T10:00:00",
  "approvedAt": "2026-01-16T09:00:00",
  "rejectedAt": null
}
```

---

### 5. 거절 처리 (관장 전용)

**Endpoint**: `PATCH /api/v1/employments/{id}/reject`

**설명**: 대기 중인 사범의 승인 요청을 거절합니다.

**Request**:
```http
PATCH /api/v1/employments/emp-123/reject HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK) - `EmploymentRes`:
```json
{
  "id": "emp-123",
  "userId": "u-456",
  "dojangId": "doj-789",
  "dojangName": "마루 태권도장",
  "status": "REJECTED",
  "requestedAt": "2026-01-15T10:00:00",
  "approvedAt": null,
  "rejectedAt": "2026-01-16T09:00:00"
}
```

---

### 6. 요청 취소 (사범 본인 전용)

**Endpoint**: `DELETE /api/v1/employments/{id}/cancel`

**설명**: 사범이 본인의 승인 요청을 취소합니다.

**Request**:
```http
DELETE /api/v1/employments/emp-123/cancel HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (204 No Content)

---

## 사범 관리 (관장 전용)

### 7. 사범 목록 조회

**Endpoint**: `GET /api/v1/employments/instructors`

**설명**: 도장에 소속된 모든 사범 목록을 조회합니다. 관장 본인은 제외.

**Request**:
```http
GET /api/v1/employments/instructors HTTP/1.1
Host: api.example.com
Cookie: access_token={jwt}
```

**Response** (200 OK):
```json
[
  {
    "id": "emp-123",
    "userId": "u-456",
    "name": "김사범",
    "email": "instructor@example.com",
    "phone": "010-1234-5678",
    "status": "ACTIVE",
    "joinedAt": "2025-01-15T10:00:00Z",
    "suspendedAt": null
  },
  {
    "id": "emp-789",
    "userId": "u-012",
    "name": "박사범",
    "email": "instructor2@example.com",
    "phone": "010-5678-1234",
    "status": "SUSPENDED",
    "joinedAt": "2025-02-20T10:00:00Z",
    "suspendedAt": "2025-10-15T10:00:00Z"
  }
]
```

**Business Logic**:
- `dojangQueryService.getDojangIdByOwnerId(userId)`로 관장의 도장 ID 조회
- EMPLOYMENT 테이블에서 ACTIVE/SUSPENDED 상태 조회
- 관장 본인(dojang.ownerId == userId) 제외
- joinedAt DESC 정렬

---

### 8. 사범 상세 조회 (권한 포함)

**Endpoint**: `GET /api/v1/employments/instructors/{id}`

**설명**: 특정 사범의 상세 정보와 전체 권한 목록을 조회합니다.

**Request**:
```http
GET /api/v1/employments/instructors/emp-123 HTTP/1.1
Host: api.example.com
Cookie: access_token={jwt}
```

**Response** (200 OK):
```json
{
  "id": "emp-123",
  "userId": "u-456",
  "name": "김사범",
  "email": "instructor@example.com",
  "phone": "010-1234-5678",
  "status": "ACTIVE",
  "joinedAt": "2025-01-15T10:00:00Z",
  "suspendedAt": null,
  "permissions": [
    "STUDENT_VIEW",
    "STUDENT_CREATE",
    "STUDENT_UPDATE",
    "ATTENDANCE_VIEW",
    "ATTENDANCE_UPDATE",
    "PAYMENT_VIEW",
    "PAYMENT_UPDATE",
    "DOJANG_MANAGE_CLASS",
    "STATS_VIEW_DASHBOARD"
  ]
}
```

**Business Logic**:
- Employment.permissions JSON 컬럼에서 권한 목록 조회
- permissions는 `Set<String>` (PermissionType Enum 이름)

---

### 9. 사범 권한 수정

**Endpoint**: `PATCH /api/v1/employments/instructors/{id}/permissions`

**설명**: 특정 사범의 권한을 수정합니다. 전달된 권한 목록으로 전체 교체(replace).

**Request**:
```http
PATCH /api/v1/employments/instructors/emp-123/permissions HTTP/1.1
Host: api.example.com
Cookie: access_token={jwt}
Content-Type: application/json

{
  "permissions": [
    "STUDENT_VIEW",
    "STUDENT_CREATE",
    "ATTENDANCE_VIEW",
    "ATTENDANCE_UPDATE"
  ]
}
```

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| permissions | Set\<String\> | ✅ | PermissionType Enum 이름 목록 |

**유효한 Permission 값** (총 11개):
- 원생 관리: `STUDENT_VIEW`, `STUDENT_CREATE`, `STUDENT_UPDATE`, `STUDENT_DELETE`
- 출석 관리: `ATTENDANCE_VIEW`, `ATTENDANCE_UPDATE`
- 수납 관리: `PAYMENT_VIEW`, `PAYMENT_UPDATE`
- 도장 관리: `DOJANG_UPDATE_INFO`, `DOJANG_MANAGE_CLASS`, `STATS_VIEW_DASHBOARD`

**Response** (200 OK):
```json
{
  "id": "emp-123",
  "userId": "u-456",
  "name": "김사범",
  "email": "instructor@example.com",
  "phone": "010-1234-5678",
  "status": "ACTIVE",
  "joinedAt": "2025-01-15T10:00:00Z",
  "suspendedAt": null,
  "permissions": [
    "STUDENT_VIEW",
    "STUDENT_CREATE",
    "ATTENDANCE_VIEW",
    "ATTENDANCE_UPDATE"
  ]
}
```

**Business Logic**:
1. `validateOwnerPermission(employment, ownerId)` 호출 (관장 검증)
2. `employment.replacePermissions(permissions)` 호출
3. **캐시 무효화**: `dojangAccessValidator.evictEmploymentCache(userId, dojangId)`
4. 변경 즉시 적용 (사범 재로그인 불필요)

---

### 10. 권한 기본값 초기화

**Endpoint**: `POST /api/v1/employments/instructors/{id}/permissions/reset`

**설명**: 사범의 모든 권한을 기본값(defaultGranted=true)으로 초기화합니다.

**Request**:
```http
POST /api/v1/employments/instructors/emp-123/permissions/reset HTTP/1.1
Host: api.example.com
Cookie: access_token={jwt}
```

**Response** (200 OK):
```json
{
  "id": "emp-123",
  "userId": "u-456",
  "name": "김사범",
  "email": "instructor@example.com",
  "phone": "010-1234-5678",
  "status": "ACTIVE",
  "joinedAt": "2025-01-15T10:00:00Z",
  "suspendedAt": null,
  "permissions": [
    "STUDENT_VIEW",
    "STUDENT_CREATE",
    "STUDENT_UPDATE",
    "ATTENDANCE_VIEW",
    "ATTENDANCE_UPDATE",
    "PAYMENT_VIEW",
    "PAYMENT_UPDATE",
    "DOJANG_MANAGE_CLASS",
    "STATS_VIEW_DASHBOARD"
  ]
}
```

**Business Logic**:
1. `employment.resetToDefaultPermissions()` 호출
2. 기본 권한은 `PermissionType.getDefaultPermissions()` (defaultGranted=true인 권한들)
3. **캐시 무효화** 호출

**기본 미포함 권한** (defaultGranted=false):
- `STUDENT_DELETE` (원생 삭제)
- `DOJANG_UPDATE_INFO` (도장 정보 수정)

---

### 11. 사범 상태 변경

**Endpoint**: `PATCH /api/v1/employments/instructors/{id}/status`

**설명**: 사범의 상태를 변경합니다 (ACTIVE ↔ SUSPENDED).

**Request**:
```http
PATCH /api/v1/employments/instructors/emp-123/status HTTP/1.1
Host: api.example.com
Cookie: access_token={jwt}
Content-Type: application/json

{
  "status": "SUSPENDED",
  "reason": "장기 휴직"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| status | String | ✅ | `ACTIVE` 또는 `SUSPENDED` |
| reason | String | ❌ | 변경 사유 |

**Response** (200 OK):
```json
{
  "id": "emp-123",
  "userId": "u-456",
  "name": "김사범",
  "email": "instructor@example.com",
  "phone": "010-1234-5678",
  "status": "SUSPENDED",
  "joinedAt": "2025-01-15T10:00:00Z",
  "suspendedAt": "2025-11-02T10:00:00Z",
  "permissions": [
    "STUDENT_VIEW",
    "STUDENT_CREATE",
    "STUDENT_UPDATE",
    "ATTENDANCE_VIEW",
    "ATTENDANCE_UPDATE",
    "PAYMENT_VIEW",
    "PAYMENT_UPDATE",
    "DOJANG_MANAGE_CLASS",
    "STATS_VIEW_DASHBOARD"
  ]
}
```

**Business Logic**:
1. `validateOwnerPermission(employment, ownerId)` 호출
2. `employment.suspend()` 또는 `employment.reactivate()` 호출
3. reason 로깅
4. SUSPENDED 상태에서는 모든 API 접근 차단 (403 Forbidden)

---

## 권한 시스템 구조

### PermissionType Enum

권한은 `PermissionType` Enum으로 정의되며, DB에는 Enum 이름의 JSON 배열로 저장됩니다.

```
Employment.permissions: Set<PermissionType>
DB 저장: ["STUDENT_VIEW", "ATTENDANCE_VIEW", ...]
```

### 권한 목록 (총 11개)

| PermissionType | Resource | Action | 설명 | 기본값 |
|----------------|----------|--------|------|--------|
| STUDENT_VIEW | student | view | 원생 정보 조회 | ✅ true |
| STUDENT_CREATE | student | create | 원생 등록 | ✅ true |
| STUDENT_UPDATE | student | update | 원생 정보 수정 | ✅ true |
| STUDENT_DELETE | student | delete | 원생 삭제 | ❌ false |
| ATTENDANCE_VIEW | attendance | view | 출석 조회 | ✅ true |
| ATTENDANCE_UPDATE | attendance | update | 출석 체크/수정 | ✅ true |
| PAYMENT_VIEW | payment | view | 수납 조회 | ✅ true |
| PAYMENT_UPDATE | payment | update | 청구서/수납 관리 | ✅ true |
| DOJANG_UPDATE_INFO | dojang | updateInfo | 도장 정보 수정 | ❌ false |
| DOJANG_MANAGE_CLASS | dojang | manageClass | 수련반 관리 | ✅ true |
| STATS_VIEW_DASHBOARD | stats | viewDashboard | 대시보드 조회 | ✅ true |

### 권한 그룹 (프론트엔드 UI용)

| 그룹명 | 권한 |
|--------|------|
| 원생 관리 | STUDENT_VIEW, STUDENT_CREATE, STUDENT_UPDATE, STUDENT_DELETE |
| 출석 관리 | ATTENDANCE_VIEW, ATTENDANCE_UPDATE |
| 수납 관리 | PAYMENT_VIEW, PAYMENT_UPDATE |
| 도장 관리 | DOJANG_UPDATE_INFO, DOJANG_MANAGE_CLASS, STATS_VIEW_DASHBOARD |

---

## 관장 권한 검증

관장(Owner)은 모든 권한이 자동 부여되며, 사범 권한 설정은 관장만 가능합니다.

```java
// 관장 검증 (EmploymentService 내부 메서드)
private void validateOwnerPermission(Employment employment, String ownerId) {
    String actualOwnerId = dojangRepository.findOwnerIdById(employment.getDojangId())
        .orElseThrow(() -> new ResourceNotFoundException(DOJANG, employment.getDojangId()));

    if (!actualOwnerId.equals(ownerId)) {
        throw new ForbiddenException("관장만 사범 권한을 수정할 수 있습니다");
    }
}
```
**Last Updated**: 2026-02-16
