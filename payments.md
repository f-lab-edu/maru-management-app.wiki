# API: 수납 관리 (Payments)

**Domain**: 청구서 및 수납 관리 <br>
**Base Path**: `/api/v1`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 권한 |
|--------|------|------|------|
| GET | `/invoices` | 청구서 목록 조회 | payment.view |
| GET | `/invoices/:id` | 청구서 상세 조회 | payment.view |
| POST | `/invoices` | 청구서 생성 | payment.create |
| POST | `/invoices/bulk` | 일괄 청구서 생성 | payment.create |
| POST | `/invoices/bulk-issue` | 일괄 청구서 발행 | payment.create |
| PATCH | `/invoices/:id` | 청구서 수정 (DRAFT/OPEN만) | payment.create |
| PATCH | `/invoices/bulk-update` | 일괄 청구서 수정 (DRAFT/OPEN만) | payment.create |
| PATCH | `/invoices/:id/issue` | 청구서 발행 | payment.create |
| PATCH | `/invoices/:id/void` | 청구서 무효화 | payment.create |
| PATCH | `/invoices/:id/restore` | 청구서 복구 (VOID → DRAFT) | payment.create |
| DELETE | `/invoices/:id` | 청구서 삭제 (DRAFT만) | payment.create |
| GET | `/payments/unpaid` | 미납자 목록 조회 | payment.viewStats |
| POST | `/invoices/:id/payments` | 수납 기록 | payment.record |
| DELETE | `/invoices/:id/payments/:paymentId` | 수납 취소/환불 | payment.record |
| POST | `/invoices/prepaid-payment` | 선납 수납 (여러 월 일괄) | payment.record |
| GET | `/payments/statistics` | 수납 통계 조회 (월별) | payment.viewStats |
| GET | `/payments/statistics/yearly` | 수납 통계 조회 (연간) | payment.viewStats |
| GET | `/payments/students/:studentId/history` | 원생별 납부 내역 | payment.view |
| POST | `/invoices/:invoiceId/payment-links` | 결제 링크 생성 | payment.create |
| POST | `/invoices/payment-links/batch` | 결제 링크 일괄 생성 | payment.create |
| GET | `/pay/:token` | 결제 페이지 정보 조회 | (인증 불필요) |
| POST | `/pay/:token/confirm` | PG 결제 승인 | (인증 불필요) |
| POST | `/payments/:paymentId/refunds` | 환불 요청 | payment.record |
| POST | `/sub-merchants` | 서브몰 등록 | 관장 |
| GET | `/sub-merchants/:dojangId` | 서브몰 조회 | 관장 |
| PATCH | `/sub-merchants/:dojangId/status` | 서브몰 상태 변경 | 관장 |

---

## 청구서 상태 전이

<img src="assets/invoice-status.png" width="400px" height="500px" alt="invoice status">

| 상태 | 설명 | 가능한 동작 |
|------|------|------------|
| DRAFT | 초안 (미발행) | 수정, 발행, 삭제 |
| OPEN | 발행됨 (미납) | 수정, 수납 기록, 무효화 |
| PARTIAL | 부분납 | 수납 기록, 무효화 |
| PAID | 완납 | - |
| VOID | 무효화됨 | 복구 |

---

## 1. 청구서 목록 조회

**Endpoint**: `GET /api/v1/invoices`

**설명**: 도장의 청구서 목록을 조회합니다.

**Request**:
```http
GET /api/v1/invoices?dojangId=xxx&status=OPEN HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| status | ENUM | ❌ | DRAFT, OPEN, PARTIAL, PAID, VOID |
| sectionId | string | ❌ | 수련부 ID (필터링) |
| divisionId | string | ❌ | 수련반 ID (필터링) |

**Response** (200 OK):
```json
[
  {
    "id": "123",
    "studentName": "홍길동",
    "amount": 150000,
    "paidAmount": 50000,
    "remainingAmount": 100000,
    "status": "PARTIAL",
    "dueDate": "2025-01-31",
    "issueDate": "2025-01-05",
    "billingYearMonth": "2025-01",
    "studentDeleted": false
  }
]
```

---

## 2. 청구서 상세 조회

**Endpoint**: `GET /api/v1/invoices/:id`

**설명**: 특정 청구서의 상세 정보와 수납 이력을 조회합니다.

**Request**:
```http
GET /api/v1/invoices/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "id": 123,
  "studentId": 456,
  "studentName": "홍길동",
  "amount": 150000,
  "paidAmount": 50000,
  "remainingAmount": 100000,
  "status": "PARTIAL",
  "billingYearMonth": "2025-01",
  "issueDate": "2025-01-05",
  "dueDate": "2025-01-31",
  "note": "1월 수련비",
  "studentDeleted": false,
  "payments": [
    {
      "id": 789,
      "amount": 50000,
      "method": "CARD",
      "channel": "ONSITE",
      "status": "PAID",
      "paidAt": "2025-01-10T14:30:00",
      "refundedAt": null,
      "receiptUrl": null
    }
  ]
}
```

---

## 3. 청구서 생성

**Endpoint**: `POST /api/v1/invoices`

**설명**: 새로운 청구서를 생성합니다 (DRAFT 상태).

**Request**:
```http
POST /api/v1/invoices HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "studentId": "456",
  "amount": 150000,
  "dueDate": "2025-01-31",
  "note": "1월 수련비",
  "billingYearMonth": "2025-01"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| studentId | string | ✅ | 원생 ID |
| amount | decimal | ❌ | 청구 금액 (없으면 도장 기본 수련비) |
| dueDate | date | ✅ | 납부 기한 (YYYY-MM-DD) |
| note | string | ❌ | 비고 |
| billingYearMonth | string | ❌ | 청구 연월 (YYYY-MM, 없으면 현재 연월) |

**Response** (201 Created):
```json
{
  "id": 123,
  "studentId": 456,
  "studentName": "홍길동",
  "amount": 150000,
  "paidAmount": 0,
  "remainingAmount": 150000,
  "status": "DRAFT",
  "billingYearMonth": "2025-01",
  "issueDate": null,
  "dueDate": "2025-01-31",
  "note": "1월 수련비",
  "studentDeleted": false,
  "payments": []
}
```

**Error Responses**:

|코드 | 에러 코드 | 설명 |
|------|----------|------|
| 409 | INVOICE_301 | 해당 원생의 해당 월 청구서가 이미 존재함 |

**Business Logic**:
1. 동일 원생, 동일 billingYearMonth 청구서 중복 불가 (유니크 제약)
2. amount 미입력 시 DOJANG.default_tuition_amount 자동 적용
3. billingYearMonth 미입력 시 현재 날짜 기준 자동 설정

---

## 4. 일괄 청구서 생성

**Endpoint**: `POST /api/v1/invoices/bulk`

**설명**: 여러 원생에게 청구서를 일괄로 생성합니다 (DRAFT 상태).

**Request**:
```http
POST /api/v1/invoices/bulk HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "studentIds": [123, 456, 789],
  "defaultAmount": 150000,
  "dueDate": "2025-01-31",
  "note": "1월 수련비",
  "billingYearMonth": "2025-01"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| studentIds | array | ❌ | 청구서 생성할 원생 ID 목록 (없으면 전체 ACTIVE 원생) |
| defaultAmount | decimal | ✅ | 기본 청구 금액 |
| dueDate | date | ✅ | 납부 기한 |
| note | string | ❌ | 비고 |
| billingYearMonth | string | ❌ | 청구 연월 (YYYY-MM, 없으면 현재 연월) |

**Response** (200 OK):
```json
{
  "createdCount": 42,
  "skippedCount": 3
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| createdCount | integer | 생성된 청구서 수 |
| skippedCount | integer | 건너뛴 청구서 수 (이미 존재하는 경우) |

**Business Logic**:
1. `studentIds`가 있으면 해당 원생만, 없으면 전체 ACTIVE 원생 대상
2. 휴원 상태(INACTIVE) 원생은 자동 제외 (서비스 레이어 처리)
3. 해당 billingYearMonth에 이미 청구서 있는 원생 스킵

---

## 5. 청구서 수정

**Endpoint**: `PATCH /api/v1/invoices/:id`

**설명**: DRAFT 또는 OPEN 상태의 청구서를 수정합니다. PARTIAL/PAID/VOID 상태에서는 수정 불가.

**Request**:
```http
PATCH /api/v1/invoices/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "amount": 180000,
  "dueDate": "2025-02-10",
  "note": "1월 수련비 (개인 수업료 포함)"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| amount | decimal | ❌ | 청구 금액 |
| dueDate | date | ❌ | 납부 기한 |
| note | string | ❌ | 비고 |

**수정 불가 필드**: `studentId`, `year`, `month`

**Response** (200 OK):
```json
{
  "id": 123,
  "amount": 180000,
  "dueDate": "2025-02-10",
  "note": "1월 수련비 (개인 수업료 포함)",
  "status": "DRAFT"
}
```

**Error Responses**:

|코드 | 에러 코드 | 설명 |
|------|----------|------|
| 400 | INVOICE_304 | 수납 전 상태의 청구서만 수정할 수 있습니다 (DRAFT/OPEN만 가능) |

---

## 5-1. 일괄 청구서 수정

**Endpoint**: `PATCH /api/v1/invoices/bulk-update`

**설명**: 여러 청구서를 일괄로 수정합니다 (DRAFT/OPEN 상태만 가능).

**Request**:
```http
PATCH /api/v1/invoices/bulk-update HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "invoiceIds": [123, 124, 125],
  "amount": 120000,
  "dueDate": "2025-02-15",
  "note": "수정된 비고"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| invoiceIds | array | ✅ | 수정할 청구서 ID 목록 |
| amount | decimal | ❌ | 청구 금액 (값이 있으면 일괄 수정) |
| dueDate | date | ❌ | 납부 기한 (값이 있으면 일괄 수정) |
| note | string | ❌ | 비고 (값이 있으면 일괄 수정) |

**Response** (200 OK):
```json
{
  "totalCount": 3,
  "updatedCount": 2,
  "skippedCount": 1
}
```

**Business Logic**:
1. DRAFT/OPEN 상태 청구서만 수정 가능
2. PARTIAL/PAID/VOID 상태 청구서는 스킵 (에러 아님, skippedCount에 포함)
3. null이 아닌 필드만 업데이트

---

## 6. 청구서 발행

**Endpoint**: `PATCH /api/v1/invoices/:id/issue`

**설명**: DRAFT 상태의 청구서를 OPEN 상태로 발행합니다.

**Request**:
```http
PATCH /api/v1/invoices/123/issue HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "id": 123,
  "status": "OPEN",
  "issueDate": "2025-01-05",
  "billingYearMonth": "2025-01"
}
```

**Business Logic**:
1. status를 DRAFT → OPEN으로 변경
2. issueDate를 현재 날짜로 설정
3. issuedBy를 현재 사용자로 설정

---

## 7. 청구서 무효화

**Endpoint**: `PATCH /api/v1/invoices/:id/void`

**설명**: 청구서를 VOID 상태로 무효화합니다.

**Request**:
```http
PATCH /api/v1/invoices/123/void HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "id": 123,
  "status": "VOID",
  "billingYearMonth": "2025-01"
}
```

**Error Responses**:

|코드 | 에러 코드 | 설명 |
|------|----------|------|
| 400 | INVOICE_303 | PAID 상태의 청구서는 무효화할 수 없습니다 |
| 400 | INVOICE_302 | 유효하지 않은 상태 전이입니다 |

**Business Logic**:
- DRAFT, OPEN, PARTIAL 상태에서만 VOID 가능
- PAID 상태는 무효화 불가 (환불 처리 별도)

---

## 8. 청구서 복구

**Endpoint**: `PATCH /api/v1/invoices/:id/restore`

**설명**: VOID 상태의 청구서를 DRAFT 상태로 복구합니다.

**Request**:
```http
PATCH /api/v1/invoices/123/restore HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "id": 123,
  "status": "DRAFT",
  "billingYearMonth": "2025-01",
  "issueDate": null
}
```

**Error Responses**:

|코드 | 에러 코드 | 설명 |
|------|----------|------|
| 400 | INVOICE_305 | VOID 상태의 청구서만 복구할 수 있습니다 |

**Business Logic**:
1. status를 VOID → DRAFT로 변경
2. issueDate, issuedBy 초기화 (null)
3. 복구 후 다시 수정/발행 가능

---

## 9. 청구서 삭제

**Endpoint**: `DELETE /api/v1/invoices/:id`

**설명**: DRAFT 상태의 청구서를 물리적으로 삭제합니다.

**Request**:
```http
DELETE /api/v1/invoices/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (204 No Content)

**Error Responses**:

|코드 | 에러 코드 | 설명 |
|------|----------|------|
| 400 | INVOICE_306 | DRAFT 상태의 청구서만 삭제할 수 있습니다 |

**Business Logic**:
- DRAFT 상태에서만 삭제 가능
- 삭제 후 동일 billingYearMonth에 새 청구서 생성 가능
- 발행된 청구서(OPEN 이상)는 VOID 처리 권장

---

## 10. 일괄 청구서 발행

**Endpoint**: `POST /api/v1/invoices/bulk-issue`

**설명**: 여러 청구서를 일괄로 발행합니다.

**Request**:
```http
POST /api/v1/invoices/bulk-issue HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "invoiceIds": [123, 124, 125]
}
```

**Response** (200 OK):
```json
{
  "issuedCount": 3,
  "failedCount": 0,
  "failedInvoices": []
}
```

---

## 11. 수납 기록

**Endpoint**: `POST /api/v1/invoices/:id/payments`

**설명**: 청구서에 대한 수납을 기록합니다.

**Request**:
```http
POST /api/v1/invoices/123/payments HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "amount": 100000,
  "method": "CARD"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| amount | decimal | ✅ | 수납 금액 |
| method | ENUM | ✅ | CASH, CARD, TRANSFER, PG, OTHER |

**Response** (200 OK):
```json
{
  "id": 123,
  "studentName": "홍길동",
  "amount": 150000,
  "paidAmount": 100000,
  "remainingAmount": 50000,
  "status": "PARTIAL",
  "studentDeleted": false,
  "payments": [
    {
      "id": 789,
      "amount": 100000,
      "method": "CARD",
      "channel": "ONSITE",
      "status": "PAID",
      "paidAt": "2025-01-10T14:30:00",
      "refundedAt": null,
      "receiptUrl": null
    }
  ]
}
```

**Error Responses**:

|코드 | 에러 코드 | 설명 |
|------|----------|------|
| 400 | PAYMENT_301 | 수납 금액이 남은 금액을 초과합니다 |

**Business Logic**:
1. Payment 레코드 생성
2. Invoice.paidAmount 업데이트 (누적)
3. paidAmount >= amount 시 status를 PAID로 변경
4. paidAmount < amount 시 status를 PARTIAL로 변경

---

## 12. 수납 취소/환불

**Endpoint**: `DELETE /api/v1/invoices/:id/payments/:paymentId`

**설명**: 수납 기록을 취소(환불)합니다.

**Request**:
```http
DELETE /api/v1/invoices/123/payments/789 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "id": 123,
  "amount": 150000,
  "paidAmount": 0,
  "remainingAmount": 150000,
  "status": "OPEN",
  "payments": [
    {
      "id": 789,
      "amount": 100000,
      "method": "CARD",
      "channel": "ONSITE",
      "status": "REFUNDED",
      "paidAt": "2025-01-10T14:30:00",
      "refundedAt": "2025-01-15T10:00:00",
      "receiptUrl": null
    }
  ]
}
```

**Business Logic**:
1. Payment.status를 REFUNDED로 변경
2. Invoice.paidAmount에서 해당 금액 차감
3. Invoice.status 재계산 (PAID → PARTIAL 또는 OPEN)

---

## 12-1. 선납 수납

**Endpoint**: `POST /api/v1/invoices/prepaid-payment`

**설명**: 여러 월의 청구서를 일괄 생성하고 즉시 수납 처리합니다.

**Request**:
```http
POST /api/v1/invoices/prepaid-payment?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "studentId": "456",
  "startYearMonth": "2025-01",
  "endYearMonth": "2025-06",
  "monthlyAmount": 150000,
  "totalAmount": 850000,
  "paymentMethod": "CARD",
  "dueDate": "2025-01-31",
  "note": "6개월 선납 (1개월 할인)"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| studentId | string | ✅ | 원생 ID |
| startYearMonth | string | ✅ | 시작 연월 (YYYY-MM) |
| endYearMonth | string | ✅ | 종료 연월 (YYYY-MM) |
| monthlyAmount | decimal | ✅ | 월 수업료 |
| totalAmount | decimal | ✅ | 총 결제 금액 |
| paymentMethod | ENUM | ✅ | CASH, CARD, TRANSFER, PG, OTHER |
| dueDate | date | ❌ | 납부 기한 |
| note | string | ❌ | 비고 |

**Response** (200 OK):
```json
{
  "invoiceCount": 6,
  "totalAmount": 850000,
  "discountAmount": 50000,
  "invoiceIds": ["inv-1", "inv-2", "inv-3", "inv-4", "inv-5", "inv-6"]
}
```

**Business Logic**:
1. startYearMonth ~ endYearMonth 범위의 청구서 일괄 생성
2. 각 청구서에 대해 즉시 수납 처리 (PAID 상태)
3. 할인 금액 = (월 수업료 × 개월 수) - 총 결제 금액

---

## 13. 미납자 목록 조회

**Endpoint**: `GET /api/v1/payments/unpaid`

**설명**: 미납 청구서가 있는 원생 목록을 조회합니다.

**Request**:
```http
GET /api/v1/payments/unpaid?dojangId=xxx&sectionId=yyy&divisionId=zzz HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| sectionId | string | ❌ | 수련부 ID (필터링) |
| divisionId | string | ❌ | 수련반 ID (필터링) |

**Response** (200 OK):
```json
[
  {
    "invoiceId": "0J5FX8XNCSRPQ",
    "studentName": "홍길동",
    "guardians": [
      {
        "name": "홍어머니",
        "phone": "010-1234-5678"
      },
      {
        "name": "홍아버지",
        "phone": "010-9876-5432"
      }
    ],
    "amount": 150000,
    "paidAmount": 50000,
    "remainingAmount": 100000,
    "dueDate": "2025-01-31",
    "overdueDays": 5,
    "billingYearMonth": "2025-01"
  }
]
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| guardians | array | 보호자 목록 (복수 지원) |
| guardians[].name | string | 보호자 이름 |
| guardians[].phone | string | 보호자 연락처 |
| billingYearMonth | string | 청구 연월 (YYYY-MM) |

**Business Logic**:
- status IN (OPEN, PARTIAL)인 청구서만 포함
- overdueDays: 현재 날짜 - dueDate (음수면 0)
- 한 원생에 여러 보호자가 있을 수 있음

---

## 14. 수납 통계 조회

**Endpoint**: `GET /api/v1/payments/statistics`

**설명**: 월간 수납 통계를 조회합니다.

**Request**:
```http
GET /api/v1/payments/statistics?dojangId=xxx&year=2025&month=1 HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| year | integer | ✅ | 청구 연도 |
| month | integer | ✅ | 청구 월 (1-12) |

**Response** (200 OK):
```json
{
  "totalPaidAmount": 18750000,
  "totalUnpaidAmount": 3750000,
  "paidInvoiceCount": 120,
  "unpaidInvoiceCount": 15,
  "partialInvoiceCount": 5
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| totalPaidAmount | decimal | 총 수납 금액 |
| totalUnpaidAmount | decimal | 총 미납 금액 |
| paidInvoiceCount | integer | 완납 청구서 수 |
| unpaidInvoiceCount | integer | 미납 청구서 수 |
| partialInvoiceCount | integer | 부분납 청구서 수 |

**Business Logic**:
- year, month 기준으로 청구서 통계 집계
- VOID 상태 청구서는 제외

---

## 14-1. 연간 수납 통계 조회

**Endpoint**: `GET /api/v1/payments/statistics/yearly`

**설명**: 연간 수납 통계를 조회합니다 (12개월 월별 데이터 포함).

**Request**:
```http
GET /api/v1/payments/statistics/yearly?year=2025&dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |
| year | integer | ✅ | 조회 연도 |

**Response** (200 OK):
```json
{
  "year": 2025,
  "totalPaidAmount": 225000000,
  "totalUnpaidAmount": 37500000,
  "paidInvoiceCount": 1200,
  "unpaidInvoiceCount": 150,
  "partialInvoiceCount": 30,
  "monthlyData": [
    {
      "month": 1,
      "totalAmount": 22500000,
      "paidAmount": 18750000,
      "unpaidAmount": 3750000,
      "paidCount": 120,
      "unpaidCount": 15,
      "partialCount": 3
    }
  ]
}
```

**Business Logic**:
- 해당 연도의 12개월 통계를 단일 쿼리로 조회
- VOID 상태 청구서는 제외
- monthlyData는 1월~12월 순서로 정렬

---

## 15. 원생별 납부 내역 조회

**Endpoint**: `GET /api/v1/payments/students/:studentId/history`

**설명**: 특정 원생의 납부 내역을 조회합니다.

**Request**:
```http
GET /api/v1/payments/students/456/history?dojangId=xxx HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (200 OK):
```json
{
  "studentId": "0J5FX8XNCSRPQ",
  "studentName": "홍길동",
  "totalPaidAmount": 450000,
  "payments": [
    {
      "paymentId": "0J5FX8XNCSRPR",
      "invoiceId": "0J5FX8XNCSRPS",
      "billingYearMonth": "2025-01",
      "amount": 150000,
      "method": "CARD",
      "status": "PAID",
      "paidAt": "2025-01-10T14:30:00",
      "refundedAt": null
    },
    {
      "paymentId": "0J5FX8XNCSRPT",
      "invoiceId": "0J5FX8XNCSRPU",
      "billingYearMonth": "2024-12",
      "amount": 150000,
      "method": "TRANSFER",
      "status": "REFUNDED",
      "paidAt": "2024-12-05T11:00:00",
      "refundedAt": "2024-12-10T09:30:00"
    }
  ]
}
```

---

## 16. 결제 링크 생성

**Endpoint**: `POST /api/v1/invoices/:invoiceId/payment-links`

**설명**: 청구서에 대한 PG 결제 링크를 생성하고 SMS를 발송합니다.

**Request**:
```http
POST /api/v1/invoices/0J5FX8XNCSRPQ/payment-links?dojangId=0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Response** (201 Created):
```json
{
  "token": "abc123def456",
  "expiresAt": "2026-02-17T10:00:00"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| token | string | 결제 링크 토큰 |
| expiresAt | datetime | 결제 링크 만료 일시 |

---

## 17. 결제 링크 일괄 생성

**Endpoint**: `POST /api/v1/invoices/payment-links/batch`

**설명**: 여러 청구서에 대한 PG 결제 링크를 일괄 생성하고 SMS를 발송합니다.

**Request**:
```http
POST /api/v1/invoices/payment-links/batch?dojangId=0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "invoiceIds": ["0J5FX8XNCSRPQ", "0J5FX8XNCSRPR", "0J5FX8XNCSRPS"]
}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| invoiceIds | array | ✅ | 청구서 ID 목록 |

**Response** (201 Created):
```json
[
  {
    "token": "abc123def456",
    "expiresAt": "2026-02-17T10:00:00"
  },
  {
    "token": "ghi789jkl012",
    "expiresAt": "2026-02-17T10:00:00"
  }
]
```

---

## 18. 결제 페이지 정보 조회

**Endpoint**: `GET /api/v1/pay/:token`

**설명**: 결제 링크 토큰으로 결제 페이지에 표시할 정보를 조회합니다. **인증 불필요**.

**Request**:
```http
GET /api/v1/pay/abc123def456 HTTP/1.1
Host: api.example.com
```

**Response** (200 OK):
```json
{
  "invoiceId": "0J5FX8XNCSRPQ",
  "studentName": "홍길동",
  "billingYearMonth": "2026-02",
  "totalAmount": 150000,
  "remainingAmount": 100000,
  "dojangName": "무적태권도",
  "clientKey": "test_ck_xxx",
  "orderId": "ORDER-0J5FX8XNCSRPQ"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| invoiceId | string | 청구서 ID |
| studentName | string | 원생 이름 |
| billingYearMonth | string | 청구 연월 |
| totalAmount | decimal | 총 청구 금액 |
| remainingAmount | decimal | 남은 금액 |
| dojangName | string | 도장 이름 |
| clientKey | string | PG 클라이언트 키 |
| orderId | string | 주문 ID |

---

## 19. PG 결제 승인

**Endpoint**: `POST /api/v1/pay/:token/confirm`

**설명**: PG 결제를 승인합니다. **인증 불필요**.

**Request**:
```http
POST /api/v1/pay/abc123def456/confirm HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "paymentKey": "toss_payment_key_xxx",
  "orderId": "ORDER-0J5FX8XNCSRPQ",
  "amount": 100000
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| paymentKey | string | ✅ | PG사 발급 결제 키 |
| orderId | string | ✅ | 주문 ID |
| amount | decimal | ✅ | 결제 금액 (양수) |

**Response** (200 OK):
```json
{
  "paymentId": "0J5FX8XNCSRPQ",
  "paymentKey": "toss_payment_key_xxx",
  "orderId": "ORDER-0J5FX8XNCSRPQ",
  "amount": 100000,
  "pgMethod": "카드",
  "receiptUrl": "https://dashboard.tosspayments.com/receipts/xxx"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| paymentId | string | 수납 ID |
| paymentKey | string | PG사 결제 키 |
| orderId | string | 주문 ID |
| amount | decimal | 결제 금액 |
| pgMethod | string | PG 결제 수단 (카드, 계좌이체 등) |
| receiptUrl | string | 영수증 URL |

---

## 20. 환불 요청

**Endpoint**: `POST /api/v1/payments/:paymentId/refunds`

**설명**: PG 결제에 대한 환불을 요청합니다.

**Request**:
```http
POST /api/v1/payments/0J5FX8XNCSRPQ/refunds?dojangId=0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "amount": 100000,
  "reason": "원생 탈퇴로 인한 환불"
}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| amount | decimal | ✅ | 환불 금액 (양수) |
| reason | string | ✅ | 환불 사유 (최대 200자) |

**Response** (201 Created):
```json
{
  "id": "0J5FX8XNCSRPQ",
  "amount": 100000,
  "reason": "원생 탈퇴로 인한 환불",
  "status": "COMPLETED",
  "completedAt": "2026-02-16T10:00:00"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| id | string | 환불 ID |
| amount | decimal | 환불 금액 |
| reason | string | 환불 사유 |
| status | RefundStatus | 환불 상태 (PENDING, COMPLETED, FAILED) |
| completedAt | datetime | 환불 완료 일시 (null 가능) |

---

## 21. 서브몰 등록

**Endpoint**: `POST /api/v1/sub-merchants`

**설명**: 도장의 PG 서브몰(정산 계좌)을 등록합니다.

**Request**:
```http
POST /api/v1/sub-merchants?dojangId=0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "feeRate": 3.5,
  "bankCode": "004",
  "accountNumber": "1234567890123",
  "accountHolder": "홍관장"
}
```

**Query Parameters**:

|파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| dojangId | string | ✅ | 도장 ID |

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| feeRate | decimal | ✅ | 수수료율 |
| bankCode | string | ✅ | 은행 코드 (최대 10자) |
| accountNumber | string | ✅ | 계좌번호 (최대 200자) |
| accountHolder | string | ✅ | 예금주명 (최대 50자) |

**Response** (201 Created):
```json
{
  "id": "0J5FX8XNCSRPQ",
  "dojangId": "0J5FX8XNCSRPT",
  "status": "PENDING",
  "feeRate": 3.5,
  "bankCode": "004",
  "maskedAccountNumber": "*********0123",
  "accountHolder": "홍관장"
}
```

**Response Fields**:

|필드 | 타입 | 설명 |
|------|------|------|
| id | string | 서브몰 ID |
| dojangId | string | 도장 ID |
| status | SubMerchantStatus | 서브몰 상태 (PENDING, ACTIVE, REJECTED, SUSPENDED) |
| feeRate | decimal | 수수료율 |
| bankCode | string | 은행 코드 |
| maskedAccountNumber | string | 마스킹된 계좌번호 |
| accountHolder | string | 예금주명 |

---

## 22. 서브몰 조회

**Endpoint**: `GET /api/v1/sub-merchants/:dojangId`

**설명**: 도장의 서브몰 정보를 조회합니다.

**Request**:
```http
GET /api/v1/sub-merchants/0J5FX8XNCSRPT HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPQ",
  "dojangId": "0J5FX8XNCSRPT",
  "status": "ACTIVE",
  "feeRate": 3.5,
  "bankCode": "004",
  "maskedAccountNumber": "*********0123",
  "accountHolder": "홍관장"
}
```

---

## 23. 서브몰 상태 변경

**Endpoint**: `PATCH /api/v1/sub-merchants/:dojangId/status`

**설명**: 서브몰의 상태를 변경합니다.

**Request**:
```http
PATCH /api/v1/sub-merchants/0J5FX8XNCSRPT/status HTTP/1.1
Host: api.example.com
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "status": "ACTIVE"
}
```

**Request Body**:

|필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| status | SubMerchantStatus | ✅ | 변경할 상태 (PENDING, ACTIVE, REJECTED, SUSPENDED) |

**Response** (200 OK):
```json
{
  "id": "0J5FX8XNCSRPQ",
  "dojangId": "0J5FX8XNCSRPT",
  "status": "ACTIVE",
  "feeRate": 3.5,
  "bankCode": "004",
  "maskedAccountNumber": "*********0123",
  "accountHolder": "홍관장"
}
```

---

**Last Updated**: 2026-02-16
