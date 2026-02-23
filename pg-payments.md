# API: 결제 링크 (PG Payment)

**Domain**: PG 결제 링크 생성 및 SMS 발송 <br>
**Base Path**: `/api/v1/invoices`

> **Note**: 결제 링크를 통한 결제 페이지 및 결제 승인은 [payment-links.md](payment-links)를 참조하세요.

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | `/invoices/{invoiceId}/payment-links` | 결제 링크 생성 및 SMS 발송 | ✅ |
| POST | `/invoices/payment-links/batch` | 결제 링크 일괄 생성 및 SMS 발송 | ✅ |

---

## 1. 결제 링크 생성 및 SMS 발송

**Endpoint**: `POST /api/v1/invoices/{invoiceId}/payment-links`

**설명**: 특정 청구서에 대한 결제 링크를 생성하고 학부모에게 SMS로 발송합니다.

**Request**:
```http
POST /api/v1/invoices/0J5GX1ABC1234/payment-links?dojangId=0J5FX8XNCSRPS HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| invoiceId | string | ✅ | 청구서 ID |

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (201 Created):
```json
{
  "token": "abc123token",
  "expiresAt": "2026-02-24T23:59:59"
}
```

**Response Fields (PaymentLinkRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| token | string | 결제 링크 토큰 |
| expiresAt | LocalDateTime | 만료 일시 |

---

## 2. 결제 링크 일괄 생성 및 SMS 발송

**Endpoint**: `POST /api/v1/invoices/payment-links/batch`

**설명**: 여러 청구서에 대한 결제 링크를 일괄 생성하고 학부모에게 SMS로 발송합니다.

**Request**:
```http
POST /api/v1/invoices/payment-links/batch?dojangId=0J5FX8XNCSRPS HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "invoiceIds": ["0J5GX1ABC1234", "0J5GX2DEF5678"]
}
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| invoiceIds | List\<string\> | ✅ | 청구서 ID 목록 |

**Response** (201 Created):
```json
[
  {
    "token": "abc123token",
    "expiresAt": "2026-02-24T23:59:59"
  },
  {
    "token": "def456token",
    "expiresAt": "2026-02-24T23:59:59"
  }
]
```

**Response Fields**: [PaymentLinkRes](#1-결제-링크-생성-및-sms-발송) 배열

---

**Last Updated**: 2026-02-19
