# API: 환불 (Refund)

**Domain**: 결제 환불 처리 <br>
**Base Path**: `/api/v1/payments/{paymentId}/refunds`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | `/payments/{paymentId}/refunds` | 환불 요청 | ✅ |

---

## 1. 환불 요청

**Endpoint**: `POST /api/v1/payments/{paymentId}/refunds`

**설명**: 결제 건에 대해 환불을 요청합니다. 부분 환불을 지원합니다.

**Request**:
```http
POST /api/v1/payments/0J5GX1ABC1234/refunds?dojangId=0J5FX8XNCSRPS HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
Content-Type: application/json

{
  "amount": 50000,
  "reason": "수강 취소로 인한 환불"
}
```

**Path Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| paymentId | string | ✅ | 결제 ID |

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| amount | BigDecimal | ✅ | 환불 금액 (0보다 커야 함) |
| reason | string | ✅ | 환불 사유 (최대 200자) |

**Response** (201 Created):
```json
{
  "id": "0J5GX2DEF5678",
  "amount": 50000,
  "reason": "수강 취소로 인한 환불",
  "status": "COMPLETED",
  "completedAt": "2026-02-17T10:30:00"
}
```

**Response Fields (RefundRes)**:

| 필드 | 타입 | 설명 |
|------|------|------|
| id | string | 환불 ID |
| amount | BigDecimal | 환불 금액 |
| reason | string | 환불 사유 |
| status | RefundStatus | 환불 상태 |
| completedAt | LocalDateTime | 환불 완료 일시 (nullable) |

**Error Responses**:

| 코드 | 에러 코드 | 설명 |
|------|----------|------|
| 400 | REFUND_301 | 환불 금액은 0보다 커야 합니다 |
| 400 | REFUND_302 | 환불 금액이 결제 금액을 초과합니다 |
| 400 | REFUND_303 | 이미 환불된 결제입니다 |
| 400 | INVOICE_309 | 무효화된 청구서에는 환불할 수 없습니다 |
| 404 | PAYMENT_001 | 결제 내역을 찾을 수 없습니다 |
| 502 | REFUND_501 | PG 환불 요청에 실패했습니다 |

---

## Business Logic

### 채널별 환불 처리

결제 채널(`Payment.channel`)에 따라 환불 처리 방식이 다릅니다.

| 채널 | 처리 방식 | 초기 상태 |
|------|-----------|-----------|
| `ONSITE` | 즉시 환불 완료 처리 | `COMPLETED` |
| `PG` | 토스페이먼츠 cancel API 호출 후 결과에 따라 상태 변경 | `PENDING` → `COMPLETED` 또는 `FAILED` |

### 환불 금액 검증

`Refund.validateAmount`에서 다음 2가지를 검증합니다:

1. **양수 검증**: 환불 금액이 0보다 큰지 확인 (`REFUND_301`)
2. **초과 검증**: 환불 금액이 해당 결제 건의 금액(`Payment.amount`)을 초과하지 않는지 확인 (`REFUND_302`)

### 사전 검증

- **이미 환불된 결제**: `Payment.status == REFUNDED`이면 `REFUND_303` 에러
- **무효화된 청구서**: `Invoice.status == VOID`이면 `INVOICE_309` 에러

### PG 환불 실패 시 보상 로직

PG 결제 환불 시 토스페이먼츠 cancel API 호출 전에 `invoice.subtractPayment()`가 먼저 실행됩니다.
API 호출이 실패하면 `invoice.addPayment()`를 호출하여 차감된 `paidAmount`를 복구하고, Refund 상태를 `FAILED`로 변경합니다.

### Invoice 상태 재계산

환불 시 `invoice.subtractPayment(amount)` 호출로 `paidAmount`에서 환불 금액이 차감되며,
`calculateStatus()`에 의해 Invoice 상태가 자동으로 재계산됩니다 (예: PAID → PARTIAL → OPEN).

---

## 참고: RefundStatus

| 값 | 설명 |
|----|------|
| `PENDING` | PG 환불 처리 중 (토스 cancel API 호출 전) |
| `COMPLETED` | 환불 완료 (ONSITE: 즉시, PG: cancel 성공) |
| `FAILED` | PG 환불 실패 (토스 cancel API 에러) |

---

**Last Updated**: 2026-02-19
