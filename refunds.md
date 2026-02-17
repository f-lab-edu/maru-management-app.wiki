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

---

## 참고: RefundStatus

| 값 | 설명 |
|----|------|
| `PENDING` | 환불 처리 중 |
| `COMPLETED` | 환불 완료 |
| `FAILED` | 환불 실패 |
