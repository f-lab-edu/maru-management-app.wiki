# API: SMS 인증 (SMS Verification)

**Domain**: SMS 인증 및 계정 통합 <br>
**Base Path**: `/api/v1/sms`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | `/sms/send` | SMS 인증번호 발송 | ✅ |
| POST | `/sms/verify` | SMS 인증번호 검증 및 계정 통합 | ✅ |

---

## 1. SMS 인증번호 발송

**Endpoint**: `POST /api/v1/sms/send`

**설명**: 전화번호로 SMS 인증번호를 발송합니다.

**Request**:
```http
POST /api/v1/sms/send HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "phone": "010-1234-5678"
}
```

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| phone | string | ✅ | 인증할 전화번호 (하이픈 포함 형식: 010-XXXX-XXXX) |

**Response** (200 OK):
```json
{
  "phone": "010-1234-5678",
  "expiresIn": 180,
  "message": "인증번호가 발송되었습니다"
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| phone | string | 발송 대상 전화번호 (하이픈 포함 형식: 010-XXXX-XXXX) |
| expiresIn | integer | 인증번호 유효시간 (초) |
| message | string | 결과 메시지 |

---

## 2. SMS 인증번호 검증 및 계정 통합

**Endpoint**: `POST /api/v1/sms/verify`

**설명**: SMS 인증번호를 검증하고, 동일 전화번호의 기존 계정이 있으면 계정을 통합합니다.

**Request**:
```http
POST /api/v1/sms/verify HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "phone": "010-1234-5678",
  "code": "123456"
}
```

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| phone | string | ✅ | 인증할 전화번호 (하이픈 포함 형식: 010-XXXX-XXXX) |
| code | string | ✅ | 인증번호 (6자리) |

**Response** (200 OK):
```json
{
  "verified": true,
  "userId": "0J5FX8XNCSRPS",
  "isExistingUser": false
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| verified | boolean | 인증 성공 여부 |
| userId | string | 사용자 ID (계정 통합 시 기존 사용자 ID, 신규 시 현재 사용자 ID) |
| isExistingUser | boolean | 기존 계정 통합 여부 (true: 계정 통합됨, false: 전화번호만 설정됨) |

**Business Logic (계정 통합 - `UserMergeService`)**:

1. 인증번호 검증 (`PhoneVerificationService.verifyCode`)
2. 동일 전화번호를 가진 기존 사용자 조회 (현재 사용자 제외)
3. **기존 사용자가 존재하는 경우** (`isExistingUser=true`):
   - 현재 사용자의 OAuth 계정(`OAuthAccount`)을 기존 사용자로 이동
   - 현재 사용자 레코드 삭제 (`User` DELETE)
   - 응답의 `userId`에 기존 사용자 ID 반환
4. **기존 사용자가 없는 경우** (`isExistingUser=false`):
   - 현재 사용자의 프로필에 전화번호 설정 (`User.updateProfile`)
   - 응답의 `userId`에 현재 사용자 ID 반환

> **Note**: 계정 통합 시 현재 사용자의 OAuth 계정만 이동됩니다. 기존 사용자에 이미 연결된 보호자/원생 관계, 권한 등은 그대로 유지됩니다.
