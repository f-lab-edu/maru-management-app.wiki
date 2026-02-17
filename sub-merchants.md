# API: 서브몰 관리 (Sub-Merchant)

**Domain**: PG 결제를 위한 하위가맹점(서브몰) 등록 및 관리 <br>
**Base Path**: `/api/v1/sub-merchants`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | `/sub-merchants` | 서브몰 등록 | ✅ |
| GET | `/sub-merchants/{dojangId}` | 서브몰 조회 | ✅ |
| PATCH | `/sub-merchants/{dojangId}/status` | 서브몰 상태 변경 | ✅ |

---

## 1. 서브몰 등록

**Endpoint**: `POST /api/v1/sub-merchants`

**설명**: 도장에 대한 서브몰을 등록합니다. 정산을 위한 계좌 정보와 수수료율을 설정합니다.

**Request**:
```http
POST /api/v1/sub-merchants?dojangId=0J5FX8XNCSRPS HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "feeRate": 3.5,
  "bankCode": "004",
  "accountNumber": "12345678901234",
  "accountHolder": "홍길동"
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| feeRate | BigDecimal | ✅ | 수수료율 |
| bankCode | string | ✅ | 은행 코드 (최대 10자) |
| accountNumber | string | ✅ | 계좌번호 (최대 200자) |
| accountHolder | string | ✅ | 예금주명 (최대 50자) |

**Response** (201 Created):
```json
{
  "id": "0J5GX1ABC1234",
  "dojangId": "0J5FX8XNCSRPS",
  "status": "PENDING",
  "feeRate": 3.5,
  "bankCode": "004",
  "maskedAccountNumber": "**********1234",
  "accountHolder": "홍길동"
}
```

**Response Fields (SubMerchantRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | 서브몰 ID |
| dojangId | string | 도장 ID |
| status | SubMerchantStatus | 서브몰 상태 |
| feeRate | BigDecimal | 수수료율 |
| bankCode | string | 은행 코드 |
| maskedAccountNumber | string | 마스킹된 계좌번호 (뒤 4자리만 표시) |
| accountHolder | string | 예금주명 |

---

## 2. 서브몰 조회

**Endpoint**: `GET /api/v1/sub-merchants/{dojangId}`

**설명**: 도장에 등록된 서브몰 정보를 조회합니다.

**Request**:
```http
GET /api/v1/sub-merchants/0J5FX8XNCSRPS HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (200 OK): [SubMerchantRes](#1-서브몰-등록) 참조

---

## 3. 서브몰 상태 변경

**Endpoint**: `PATCH /api/v1/sub-merchants/{dojangId}/status`

**설명**: 서브몰의 상태를 변경합니다.

**Request**:
```http
PATCH /api/v1/sub-merchants/0J5FX8XNCSRPS/status HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "status": "ACTIVE"
}
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| status | SubMerchantStatus | ✅ | 변경할 상태 |

**Response** (200 OK): [SubMerchantRes](#1-서브몰-등록) 참조

---

## 참고: SubMerchantStatus

| 값 | 설명 |
|----|------|
| `PENDING` | 심사 대기 |
| `ACTIVE` | 활성 |
| `REJECTED` | 거절됨 |
| `SUSPENDED` | 정지됨 |
