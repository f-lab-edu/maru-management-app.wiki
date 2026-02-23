# API: 인증 (Authentication)

**Domain**: 인증 및 권한 <br>
**Base Path**: `/api/v1/auth`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/oauth/google` | Google OAuth URL 요청 | ❌ |
| POST | `/oauth/callback/google` | Google OAuth 콜백 처리 | ❌ |
| GET | `/oauth/kakao` | Kakao OAuth URL 요청 | ❌ |
| POST | `/oauth/callback/kakao` | Kakao OAuth 콜백 처리 | ❌ |
| POST | `/refresh` | Access Token 갱신 | ✅ (Refresh Token 쿠키) |
| POST | `/select-dojang` | 도장 선택 및 토큰 재발급 | ✅ |
| POST | `/demo` | 데모 계정 로그인 | ❌ |
| POST | `/logout` | 로그아웃 | ✅ |

---

## 1. Google/Kakao OAuth 로그인 (관장/사범)

### 1.1 OAuth URL 요청

**Endpoint**: `GET /api/v1/auth/oauth/google` 또는 `GET /api/v1/auth/oauth/kakao`

**설명**: OAuth 인증 URL을 반환합니다. Provider별로 별도의 엔드포인트입니다.

**Request**:
```http
GET /api/v1/auth/oauth/google HTTP/1.1
Host: api.example.com
```

**Response** (200 OK) - `OAuthUrlRes`:
```json
{
  "authorizationUrl": "https://accounts.google.com/o/oauth2/v2/auth?client_id=...&redirect_uri=...&scope=openid%20email%20profile"
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| authorizationUrl | string | OAuth 인증 URL |

**프론트엔드 처리**:
```typescript
// 1. OAuth URL 요청
const { authorizationUrl } = await fetch('/api/v1/auth/oauth/google').then(r => r.json());

// 2. 사용자를 OAuth 페이지로 리다이렉트
window.location.href = authorizationUrl;
```

---

### 1.2 OAuth 콜백 처리 (POST)

**Endpoint**: `POST /api/v1/auth/oauth/callback/google` 또는 `POST /api/v1/auth/oauth/callback/kakao`

**설명**: OAuth 인증 완료 후 프론트엔드가 Authorization Code를 백엔드로 전송합니다. 백엔드에서 JWT를 발급하고 httpOnly 쿠키로 설정합니다.

**Request** - `OAuthCallbackReq`:
```http
POST /api/v1/auth/oauth/callback/google HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "code": "4/0AdQt8qg..."
}
```

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| code | string | ✅ | OAuth Authorization Code |

**Response** (200 OK):

> 응답 body는 비어있습니다 (`ResponseEntity<Void>`). JWT는 Set-Cookie 헤더로만 전달됩니다.
> Refresh Token이 발급된 경우에만 refreshToken 쿠키가 설정됩니다.

```http
HTTP/1.1 200 OK
Set-Cookie: accessToken=eyJhbGciOi...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
Set-Cookie: refreshToken=eyJhbGciOi...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

**프론트엔드 처리**:
```typescript
// OAuth redirect URI에서 code 추출
const params = new URLSearchParams(window.location.search);
const code = params.get('code');

// Backend로 code 전송
await fetch('/api/v1/auth/oauth/callback/google', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ code }),
  credentials: 'include'  // httpOnly 쿠키 자동 설정
});

// 사용자 정보 조회 후 온보딩 상태에 따라 리다이렉트
const user = await fetch('/api/v1/users/me', { credentials: 'include' }).then(r => r.json());
if (user.onboardingStep === 'COMPLETED') {
  navigate('/dashboard');
} else {
  navigate('/onboarding');
}
```

**Business Logic**:
1. Authorization code로 Google/Kakao에서 Access Token 요청
2. Access Token으로 사용자 정보 조회 (email, name, profile_image)
3. `(oauth_provider, oauth_id)` 조합으로 기존 USER 검색
4. 신규 사용자 시:
   - USER 레코드 생성 (status=INCOMPLETE)
   - onboarding_step=PROFILE
5. 기존 사용자 시:
   - 마지막 로그인 시간 업데이트
6. JWT Access Token + Refresh Token 발급
7. httpOnly Cookie로 설정

---

## 2. Token 갱신

**Endpoint**: `POST /api/v1/auth/refresh`

**설명**: Refresh Token 쿠키로 새로운 Access Token을 발급합니다.

**Request**:
```http
POST /api/v1/auth/refresh HTTP/1.1
Host: api.example.com
Cookie: refreshToken=eyJhbGciOi...
```

**Response** (200 OK):

> 응답 body는 비어있습니다 (`ResponseEntity<Void>`). 새 토큰은 Set-Cookie 헤더로 전달됩니다.

```http
HTTP/1.1 200 OK
Set-Cookie: accessToken=eyJhbGciOi...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
Set-Cookie: refreshToken=eyJhbGciOi...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

**Business Logic**:
1. Refresh Token 쿠키에서 토큰 추출 (`@CookieValue`)
2. Refresh Token이 없거나 빈 문자열이면 `REFRESH_TOKEN_REQUIRED` 에러
3. 토큰 유효성 검증
4. 새로운 Access Token + Refresh Token 발급
5. httpOnly Cookie로 설정

**Error Responses**:

- **401 Unauthorized** (Refresh Token 없음):
```json
{
  "code": "REFRESH_TOKEN_REQUIRED",
  "message": "Refresh Token이 필요합니다",
  "timestamp": "2026-01-08T12:00:00Z"
}
```

- **401 Unauthorized** (Refresh Token 만료):
```json
{
  "code": "TOKEN_EXPIRED",
  "message": "다시 로그인해주세요",
  "timestamp": "2026-01-08T12:00:00Z"
}
```

---

## 3. 도장 선택

**Endpoint**: `POST /api/v1/auth/select-dojang`

**설명**: 사용자가 소속된 여러 도장 중 하나를 선택하면, 해당 도장 정보가 포함된 새 JWT를 발급합니다.

**Request**:
```http
POST /api/v1/auth/select-dojang?dojangId=0J5FX8XNCSRPQ HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 선택할 도장 ID (TSID) |

**Response** (204 No Content):
```http
HTTP/1.1 204 No Content
Set-Cookie: accessToken=eyJhbGciOi...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
Set-Cookie: refreshToken=eyJhbGciOi...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

**Business Logic**:
1. 현재 사용자가 해당 도장에 소속되어 있는지 확인
2. JWT claims에 dojangId, tenantId 포함하여 새 토큰 발급
3. httpOnly Cookie로 설정

**Error Responses**:

- **403 Forbidden** (권한 없음):
```json
{
  "code": "FORBIDDEN",
  "message": "해당 도장에 접근 권한이 없습니다",
  "timestamp": "2026-01-08T12:00:00Z"
}
```

---

## 4. 데모 계정 로그인

**Endpoint**: `POST /api/v1/auth/demo`

**설명**: 소셜 로그인 없이 데모 계정으로 바로 로그인합니다. 체험용 계정이 자동 생성되며, JWT가 httpOnly 쿠키로 설정됩니다.

**Request**:
```http
POST /api/v1/auth/demo HTTP/1.1
Host: api.example.com
```

**Response** (200 OK):

> 응답 body는 비어있습니다 (`ResponseEntity<Void>`). JWT는 Set-Cookie 헤더로만 전달됩니다.

```http
HTTP/1.1 200 OK
Set-Cookie: accessToken=eyJhbGciOi...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
Set-Cookie: refreshToken=eyJhbGciOi...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

**Business Logic**:
1. 데모용 사용자 계정 생성/조회
2. JWT Access Token + Refresh Token 발급
3. httpOnly Cookie로 설정

---

## 5. 로그아웃

**Endpoint**: `POST /api/v1/auth/logout`

**설명**: 인증 쿠키(Access Token, Refresh Token)를 삭제하여 로그아웃합니다.

**Request**:
```http
POST /api/v1/auth/logout HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Response** (200 OK):

> 응답 body는 비어있습니다 (`ResponseEntity<Void>`).

```http
HTTP/1.1 200 OK
Set-Cookie: accessToken=; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=0
Set-Cookie: refreshToken=; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=0
```

**Business Logic**:
1. Access Token 쿠키 삭제 (Max-Age=0)
2. Refresh Token 쿠키 삭제 (Max-Age=0)

---

## 6. SMS 인증 (전화번호 인증)

> **Note**: SMS 인증은 학부모 로그인용이 아닌 **온보딩 시 전화번호 인증**을 위한 API입니다.
> 별도의 컨트롤러(`/api/v1/sms`)로 분리되어 있으며, 인증이 필요합니다.

**Base Path**: `/api/v1/sms`

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | `/send` | SMS 인증번호 발송 | ✅ |
| POST | `/verify` | SMS 인증번호 검증 | ✅ |

### 6.1 SMS 인증번호 발송

**Endpoint**: `POST /api/v1/sms/send`

**설명**: 온보딩 중 전화번호 인증을 위해 6자리 인증번호를 SMS로 발송합니다.

**Request** - `SmsSendReq`:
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
| phone | string | ✅ | 전화번호 (010-XXXX-XXXX 형식) |

**Response** (200 OK) - `SmsSendRes`:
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
| phone | string | 발송된 전화번호 |
| expiresIn | integer | 인증번호 유효시간 (초) |
| message | string | 결과 메시지 |

**Error Responses**:

- **400 Bad Request** (잘못된 전화번호 형식):
```json
{
  "code": "VALIDATION_FAILED",
  "message": "입력값이 올바르지 않습니다",
  "errors": [
    {
      "field": "phone",
      "message": "010-XXXX-XXXX 형식으로 입력해주세요"
    }
  ],
  "timestamp": "2026-01-08T12:00:00Z"
}
```

---

### 6.2 SMS 인증번호 검증

**Endpoint**: `POST /api/v1/sms/verify`

**설명**: 인증번호를 검증하고, 해당 전화번호로 이미 등록된 사용자가 있으면 계정을 통합합니다.

**Request** - `SmsVerifyReq`:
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
| phone | string | ✅ | 전화번호 |
| code | string | ✅ | 6자리 인증번호 |

**Response** (200 OK) - `SmsVerifyRes`:
```json
{
  "verified": true,
  "userId": "0J5FX8XNCSRPQ",
  "isExistingUser": false
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| verified | boolean | 인증 성공 여부 |
| userId | string | 사용자 ID (TSID) |
| isExistingUser | boolean | 기존 사용자와 통합되었는지 여부 |

**Business Logic**:
1. 인증번호 검증
2. 해당 전화번호로 이미 등록된 계정이 있으면 계정 통합
3. 사용자 전화번호 업데이트

---

## Cookie 설정 상세

> Access Token 쿠키와 Refresh Token 쿠키는 동일한 `CookieProperties` 설정을 공유합니다.
> 쿠키 Max-Age와 JWT 토큰 만료시간은 별도로 관리됩니다.
> - **쿠키 Max-Age**: 1시간 (Access Token, Refresh Token 동일)
> - **JWT 만료시간**: Access Token 1시간, Refresh Token 14일
>
> Refresh Token은 `TokenRes.refreshToken()`이 null이 아닌 경우에만 설정됩니다.

### Access Token Cookie

```
Set-Cookie: accessToken=eyJhbGciOi...
  HttpOnly;           # JavaScript 접근 불가 (XSS 방지)
  Secure;             # HTTPS 전용
  SameSite=Lax;       # CSRF 방지 (Lax 모드)
  Path=/;             # 모든 경로에서 사용
  Max-Age=3600        # 1시간
```

### Refresh Token Cookie

```
Set-Cookie: refreshToken=eyJhbGciOi...
  HttpOnly;
  Secure;
  SameSite=Lax;
  Path=/;
  Max-Age=3600        # 1시간 (쿠키 속성은 Access Token과 동일, JWT 자체 만료는 14일)
```

---

## CORS 설정

```java
@Configuration
public class CorsConfig {
    @Bean
    public CorsFilter corsFilter() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowCredentials(true);  // 쿠키 허용
        config.setAllowedOrigins(List.of("https://your-frontend.com"));
        config.setAllowedMethods(List.of("GET", "POST", "PATCH", "DELETE"));
        config.setAllowedHeaders(List.of("*"));

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return new CorsFilter(source);
    }
}
```

---

**Last Updated**: 2026-02-19
