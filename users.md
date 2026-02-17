# API: 사용자 (Users)

**Domain**: 사용자 프로필 및 온보딩 <br>
**Base Path**: `/api/v1/users`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/me` | 현재 사용자 정보 조회 | ✅ |
| POST | `/onboarding/profile` | 온보딩 프로필 입력 | ✅ |
| POST | `/onboarding/role` | 역할 선택 | ✅ |
| POST | `/onboarding/dojang` | 도장 개설 (관장) | ✅ |
| POST | `/onboarding/step/previous` | 온보딩 이전 단계로 롤백 | ✅ |
| GET | `/me/dojangs` | 소속 도장 목록 조회 | ✅ |
| PATCH | `/me` | 사용자 프로필 수정 | ✅ |

---

## 온보딩 플로우 개요

소셜 로그인 후 사용자는 다음 단계를 거쳐 온보딩을 완료합니다:

<img src="assets/onboarding_flow.png">

### 온보딩 단계 (onboardingStep)

| 단계 | 설명 | 다음 단계 |
|------|------|----------|
| `PROFILE_INPUT` | 추가정보 입력 필요 (name, email, phone) | ROLE_SELECT |
| `ROLE_SELECT` | 역할 선택 필요 (OWNER/INSTRUCTOR) | DOJANG_INFO |
| `DOJANG_INFO` | 도장 개설(관장) 또는 검색(사범) 필요 | COMPLETED (관장) / APPROVAL_WAIT (사범) |
| `APPROVAL_WAIT` | 사범 승인 대기 중 | COMPLETED |
| `COMPLETED` | 온보딩 완료 | - |

### 소셜 로그인 시 받아오는 정보

| Provider | name | email | phone |
|----------|------|-------|-------|
| Google | 닉네임 (Google 계정명) | ✅ 정상 | ❌ 없음 |
| Kakao | "카카오 사용자" (비즈앱 필요) | ❌ null (비즈앱 필요) | ❌ 없음 |

**문제점**: 소셜 로그인만으로는 정확한 사용자 정보를 얻을 수 없음
**해결책**: 추가정보 입력 단계에서 사용자가 직접 확인/수정

---

## 1. 현재 사용자 정보 조회

**Endpoint**: `GET /api/v1/users/me`

**설명**: 현재 로그인한 사용자의 정보를 조회합니다.

**Request**:
```http
GET /api/v1/users/me HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK) - `UserMeRes`:
```json
{
  "id": "0J5FX8XNCSRPQ",
  "name": "홍길동",
  "email": "hong@example.com",
  "phone": "010-1234-5678",
  "profileImageUrl": null,
  "role": "OWNER",
  "onboardingStep": "COMPLETED",
  "oauthProvider": "GOOGLE",
  "createdAt": "2026-01-08T10:00:00",
  "lastLoginAt": "2026-01-08T12:00:00"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| id | string | 사용자 고유 ID (TSID) |
| name | string | 이름 (null - 온보딩 미완료 시) |
| email | string | 이메일 (null - Kakao 비즈앱 아닌 경우) |
| phone | string | 전화번호 (null - 온보딩 미완료 시) |
| profileImageUrl | string | 프로필 이미지 URL (현재 null) |
| role | enum | 역할 (OWNER, INSTRUCTOR, null) |
| onboardingStep | enum | 현재 온보딩 단계 |
| oauthProvider | enum | OAuth 제공자 (GOOGLE, KAKAO) |
| createdAt | datetime | 가입일시 |
| lastLoginAt | datetime | 마지막 로그인 일시 |

---

## 2. 온보딩 프로필 입력

**Endpoint**: `POST /api/v1/users/onboarding/profile`

**설명**: 소셜 로그인 후 추가정보를 입력합니다. 소셜에서 가져온 정보가 pre-fill되며, 사용자가 수정할 수 있습니다.

**Request** - `OnboardingProfileReq`:
```http
POST /api/v1/users/onboarding/profile HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "name": "홍길동",
  "email": "hong@example.com",
  "phone": "010-1234-5678"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| name | string | ✅ | 이름 (2-50자) |
| email | string | ❌ | 이메일 (유효한 형식) |
| phone | string | ❌ | 전화번호 (01X-XXXX-XXXX 형식) |

**Response** (200 OK) - `OnboardingProfileRes`:
```json
{
  "userId": "0J5FX8XNCSRPQ",
  "name": "홍길동",
  "email": "hong@example.com",
  "phone": "010-1234-5678",
  "onboardingStep": "ROLE_SELECT"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| userId | string | 사용자 ID (TSID) |
| name | string | 이름 |
| email | string | 이메일 |
| phone | string | 전화번호 |
| onboardingStep | enum | 다음 온보딩 단계 |

**Business Logic**:
1. 현재 사용자의 `onboardingStep`이 `PROFILE_INPUT`인지 확인
2. User 테이블의 name, email, phone 업데이트
3. `onboardingStep`을 `ROLE_SELECT`로 변경

**Error Responses**:

- **400 Bad Request** (유효성 검증 실패):
```json
{
  "code": "VALIDATION_FAILED",
  "message": "입력값이 올바르지 않습니다",
  "errors": [
    {
      "field": "name",
      "message": "이름은 2~50자 사이여야 합니다"
    }
  ],
  "timestamp": "2026-01-08T12:00:00Z"
}
```

---

## 3. 역할 선택

**Endpoint**: `POST /api/v1/users/onboarding/role`

**설명**: 사용자의 역할(관장/사범)을 선택합니다.

**Request** - `OnboardingRoleReq`:
```http
POST /api/v1/users/onboarding/role HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "role": "OWNER"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| role | enum | ✅ | `OWNER` 또는 `INSTRUCTOR` |

**Response** (200 OK) - `OnboardingRoleRes`:
```json
{
  "userId": "0J5FX8XNCSRPQ",
  "role": "OWNER",
  "onboardingStep": "DOJANG_INFO"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| userId | string | 사용자 ID (TSID) |
| role | enum | 선택된 역할 |
| onboardingStep | enum | 다음 온보딩 단계 |

**Business Logic**:
1. 현재 사용자의 `onboardingStep`이 `ROLE_SELECT`인지 확인
2. User 테이블의 role 업데이트
3. `onboardingStep`을 `DOJANG_INFO`로 변경

---

## 4. 도장 개설 (관장)

**Endpoint**: `POST /api/v1/users/onboarding/dojang`

**설명**: 관장이 새 도장을 개설합니다. 테넌트와 도장이 함께 생성됩니다.

**Request** - `OnboardingDojangReq`:
```http
POST /api/v1/users/onboarding/dojang HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "name": "마루 태권도장",
  "address": "서울시 강남구 테헤란로 123",
  "phone": "02-1234-5678"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| name | string | ✅ | 도장 이름 (2-100자) |
| address | string | ✅ | 주소 |
| phone | string | ✅ | 전화번호 |

**Response** (200 OK) - `OnboardingDojangRes`:
```json
{
  "userId": "0J5FX8XNCSRPQ",
  "tenantId": "0J5FX8XNCSRPR",
  "dojang": {
    "id": "0J5FX8XNCSRPS",
    "name": "마루 태권도장",
    "address": "서울시 강남구 테헤란로 123",
    "phone": "02-1234-5678"
  },
  "onboardingStep": "COMPLETED"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| userId | string | 사용자 ID (TSID) |
| tenantId | string | 생성된 테넌트 ID (TSID) |
| dojang | object | 생성된 도장 정보 |
| dojang.id | string | 도장 ID (TSID) |
| dojang.name | string | 도장 이름 |
| dojang.address | string | 주소 |
| dojang.phone | string | 전화번호 |
| onboardingStep | enum | 온보딩 완료 상태 |

**Business Logic**:
1. 현재 사용자의 `onboardingStep`이 `DOJANG_INFO`인지 확인
2. 사용자의 `role`이 `OWNER`인지 확인
3. Tenant 생성
4. Dojang 생성 (Tenant에 연결)
5. Employment 생성 (User-Dojang 연결, role=OWNER, status=ACTIVE)
6. `onboardingStep`을 `COMPLETED`로 변경

**Error Responses**:

- **403 Forbidden** (권한 없음):
```json
{
  "code": "FORBIDDEN",
  "message": "관장만 도장을 개설할 수 있습니다",
  "timestamp": "2026-01-08T12:00:00Z"
}
```

---

## 5. 온보딩 이전 단계로 롤백

**Endpoint**: `POST /api/v1/users/onboarding/step/previous`

**설명**: 온보딩 단계를 이전 단계로 되돌립니다.

**Request**:
```http
POST /api/v1/users/onboarding/step/previous HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK) - `UserMeRes`:
```json
{
  "id": "0J5FX8XNCSRPQ",
  "name": "홍길동",
  "email": "hong@example.com",
  "phone": "010-1234-5678",
  "profileImageUrl": null,
  "role": "OWNER",
  "onboardingStep": "ROLE_SELECT",
  "oauthProvider": "GOOGLE",
  "createdAt": "2026-01-08T10:00:00",
  "lastLoginAt": "2026-01-08T12:00:00"
}
```

**Business Logic**:
1. 현재 `onboardingStep`의 이전 단계로 변경
2. `PROFILE` 단계에서는 더 이상 롤백 불가
3. `COMPLETED` 단계에서는 롤백 불가

**롤백 경로**:
- `DOJANG_INFO` → `ROLE_SELECT`
- `ROLE_SELECT` → `PROFILE_INPUT`
- `PROFILE_INPUT` → 변경 없음

---

## 6. 소속 도장 목록 조회

**Endpoint**: `GET /api/v1/users/me/dojangs`

**설명**: 현재 사용자가 소속된 도장 목록을 조회합니다.

**Request**:
```http
GET /api/v1/users/me/dojangs HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK) - `MyDojangsRes`:
```json
{
  "dojangs": [
    {
      "dojangId": "0J5FX8XNCSRPS",
      "dojangName": "마루 태권도장",
      "tenantId": "0J5FX8XNCSRPR",
      "role": "OWNER",
      "permissions": ["student.view", "student.create", "student.update", "student.delete"]
    },
    {
      "dojangId": "0J5FX8XNCSRPT",
      "dojangName": "강남 태권도장",
      "tenantId": "0J5FX8XNCSRPU",
      "role": "INSTRUCTOR",
      "permissions": ["student.view", "attendance.view", "attendance.create"]
    }
  ],
  "count": 2
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| dojangs | array | 소속 도장 목록 |
| dojangs[].dojangId | string | 도장 ID (TSID) |
| dojangs[].dojangName | string | 도장 이름 |
| dojangs[].tenantId | string | 테넌트 ID (TSID) |
| dojangs[].role | enum | 해당 도장에서의 역할 |
| dojangs[].permissions | Set\<String\> | 해당 도장에서의 권한 목록 |
| count | integer | 도장 수 |

---

## 7. 사용자 프로필 수정

**Endpoint**: `PATCH /api/v1/users/me`

**설명**: 현재 로그인한 사용자의 이름, 전화번호를 수정합니다.

**Request** - `UserProfileUpdateReq`:
```http
PATCH /api/v1/users/me HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "name": "홍길동",
  "phone": "010-9999-8888"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| name | string | ✅ | 이름 (1-50자) |
| phone | string | ❌ | 전화번호 |

**Response** (200 OK) - `UserMeRes`:
```json
{
  "id": "0J5FX8XNCSRPQ",
  "name": "홍길동",
  "email": "hong@example.com",
  "phone": "010-9999-8888",
  "profileImageUrl": null,
  "role": "OWNER",
  "onboardingStep": "COMPLETED",
  "oauthProvider": "GOOGLE",
  "createdAt": "2026-01-08T10:00:00",
  "lastLoginAt": "2026-01-08T12:00:00"
}
```

---

## 프론트엔드 플로우

### 온보딩 페이지 라우팅

```typescript
// App.tsx 또는 Router 설정
const OnboardingRoutes = () => {
  const { user } = useAuth();

  // 온보딩 단계별 리다이렉트
  switch (user.onboardingStep) {
    case 'PROFILE_INPUT':
      return <Navigate to="/onboarding/profile" />;
    case 'ROLE_SELECT':
      return <Navigate to="/onboarding/role-select" />;
    case 'DOJANG_INFO':
      return user.role === 'OWNER'
        ? <Navigate to="/onboarding/dojang-info" />
        : <Navigate to="/onboarding/dojang-search" />;
    case 'APPROVAL_WAIT':
      return <Navigate to="/onboarding/approval-wait" />;
    case 'COMPLETED':
      return <Navigate to="/dashboard" />;
  }
};
```

### 프로필 입력 페이지 예시

```typescript
// pages/onboarding/ProfilePage.tsx
const ProfilePage = () => {
  const { user } = useAuth();

  // 소셜 로그인에서 가져온 정보로 pre-fill
  const defaultValues = {
    name: user.name || '',      // Google: 닉네임, Kakao: "카카오 사용자"
    email: user.email || '',    // Google: 이메일, Kakao: null
    phone: '',                  // 항상 빈 값 (소셜에서 제공 안함)
  };

  return (
    <form onSubmit={handleSubmit}>
      <Input name="name" defaultValue={defaultValues.name} required />
      <Input name="email" defaultValue={defaultValues.email} />
      <Input name="phone" placeholder="010-0000-0000" />
      <Button type="submit">다음</Button>
    </form>
  );
};
```

---

**Last Updated**: 2026-02-16
