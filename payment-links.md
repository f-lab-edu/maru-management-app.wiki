# API: 결제 페이지 (Payment Link)

**Domain**: 학부모 결제 페이지 조회 및 PG 결제 승인 <br>
**Base Path**: `/api/v1/pay`

> **Note**: 이 API는 학부모가 결제 링크를 통해 접근하는 **공개 API**로, 인증이 필요하지 않습니다.
> 결제 링크 생성/발송은 [pg-payments.md](pg-payments)를 참조하세요.

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/pay/{token}` | 결제 페이지 정보 조회 | ❌ |
| POST | `/pay/{token}/confirm` | PG 결제 승인 | ❌ |

---

## 1. 결제 페이지 정보 조회

**Endpoint**: `GET /api/v1/pay/{token}`

**설명**: 결제 링크 토큰으로 결제 페이지에 표시할 정보를 조회합니다. 인증 불필요.

**Request**:
```http
GET /api/v1/pay/abc123token HTTP/1.1
Host: api.example.com
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| token | string | ✅ | 결제 링크 토큰 |

**Response** (200 OK):
```json
{
  "invoiceId": "0J5GX1ABC1234",
  "studentName": "김태권",
  "billingYearMonth": "2026-02",
  "totalAmount": 150000,
  "remainingAmount": 150000,
  "dojangName": "태권 도장",
  "clientKey": "test_ck_xxx",
  "orderId": "ORDER_0J5GX1ABC1234"
}
```

**Response Fields (PaymentPageRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| invoiceId | string | 청구서 ID |
| studentName | string | 원생 이름 |
| billingYearMonth | YearMonth | 청구 연월 |
| totalAmount | BigDecimal | 총 청구 금액 |
| remainingAmount | BigDecimal | 미납 금액 |
| dojangName | string | 도장 이름 |
| clientKey | string | 토스페이먼츠 클라이언트 키 |
| orderId | string | 주문 ID |

---

## 2. PG 결제 승인

**Endpoint**: `POST /api/v1/pay/{token}/confirm`

**설명**: 토스페이먼츠 결제를 승인합니다. 프론트엔드에서 결제 위젯 완료 후 호출됩니다. 인증 불필요.

**Request**:
```http
POST /api/v1/pay/abc123token/confirm HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "paymentKey": "toss_payment_key_xxx",
  "orderId": "ORDER_0J5GX1ABC1234",
  "amount": 150000
}
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| token | string | ✅ | 결제 링크 토큰 |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| paymentKey | string | ✅ | 토스페이먼츠 결제 키 |
| orderId | string | ✅ | 주문 ID |
| amount | BigDecimal | ✅ | 결제 금액 (0보다 커야 함) |

**Response** (200 OK):
```json
{
  "paymentId": "0J5GX2DEF5678",
  "paymentKey": "toss_payment_key_xxx",
  "orderId": "ORDER_0J5GX1ABC1234",
  "amount": 150000,
  "pgMethod": "카드",
  "receiptUrl": "https://dashboard.tosspayments.com/receipt/..."
}
```

**Response Fields (PgPaymentConfirmRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| paymentId | string | 결제 ID |
| paymentKey | string | 토스페이먼츠 결제 키 |
| orderId | string | 주문 ID |
| amount | BigDecimal | 결제 금액 |
| pgMethod | string | 결제 수단 (카드, 계좌이체 등) |
| receiptUrl | string | 영수증 URL |
