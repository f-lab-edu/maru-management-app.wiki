## 서론

> 본 문서는 MARU 의 **API 명세서** 입니다.

## API 명세서

> **프로젝트명**: MARU <br>
> **작성일**: 2026-01-20 <br>
> **최종 수정일**: 2026-02-16 <br>

<details>
<summary>수정 이력</summary>

| 수정일       | 수정 내용                        |
|--------------|----------------------------------|
| 2026-01-20   | API 문서 초안 작성              |
| 2026-02-16   | 누락된 API Contract 항목 추가 |

</details>

<br>

## API 문서 Overview
- 프로젝트의 API 문서는 Swagger UI와 API Contracts Markdown 문서를 제공합니다.
- Swagger UI는 API 테스트 및 인증 토큰을 발급한 상태로 모의 테스트가 가능합니다.
- API Contracts 문서는 상세 명세 및 예시가 제공됩니다.

---


## 1. Swagger
<img src="assets/swagger_ui.png" width="700px">


### 1.1 접속 정보

| 환경 | URL                                                     |
|------|---------------------------------------------------------|
| **Production** | [MARU API 문서](https://api.maru-tkd.store/api/docs.html) |

### 1.2 주요 기능

| 기능           | 설명                                           |
|--------------|----------------------------------------------|
| **API 테스트**  | 브라우저에서 직접 API 호출이 가능합니다.                     |
| **편의 도구 지원** | 개발 도구를 지원합니다. 데모 인증 및 ID 복사가 가능합니다.        |
| **인증 지원**    | 데모 로그인 버튼으로 즉시 데모 계정 인증 및 토큰 발급이 가능합니다.      |
| **ID 복사**    | 개발도구로 응답에서 추출된 ID를 볼 수 있습니다. 클릭 시 클립보드로 복사합니다. |


### 1.3 데모 계정

Swagger UI에서 **데모 계정으로 로그인** 버튼 클릭 시:
- 소셜 로그인 없이 즉시 인증이 가능합니다.
- 테스트용 도장/원생 데이터에 접근이 가능합니다.
- 데모 계정은 데이터 보호를 위해 DELETE 요청과 SMS 발송이 차단됩니다. API 응답은 정상적으로 표시되지만 실제로 처리되지 않습니다.


---

## 2. API Contracts (API 상세 문서)

### 2.1 문서 목록

| 파일 | 도메인 | 주요 엔드포인트 |
|------|--------|-----------------|
| [auth](auth) | 인증 | `/api/v1/auth/**` |
| [users](users) | 사용자 | `/api/v1/users/**` |
| [students](students) | 원생 | `/api/v1/students/**` |
| [divisions](divisions) | 수업 편성 | `/api/v1/divisions/**` |
| [sections](sections) | 수련부 관리 | `/api/v1/sections/**` |
| [enrollments](enrollments) | 수강 등록 | `/api/v1/enrollments/**` |
| [attendance](attendance) | 출결 | `/api/v1/attendance/**` |
| [payments](payments) | 수납 | `/api/v1/payments/**` |
| [notifications](notifications) | 알림/발송 현황 | `/api/v1/notifications/**` |
| [messages](messages) | 메시지 | `/api/v1/messages/**` |
| [broadcasts](broadcasts) | 일괄 발송 | `/api/v1/broadcasts/**` |
| [employments](employments) | 사범 고용 관리 | `/api/v1/employments/**` |
| [dojangs](dojangs) | 도장 관리 | `/api/v1/dojangs/**` |
| [sms](sms) | SMS 인증 | `/api/v1/sms/**` |
| [sub-merchants](sub-merchants) | 하위가맹점 | `/api/v1/sub-merchants/**` |
| [refunds](refunds) | 환불 | `/api/v1/payments/{paymentId}/refunds` |
| [payment-links](payment-links) | 결제 링크 | `/api/v1/pay/**` |
| [pg-payments](pg-payments) | PG 결제 | `/api/v1/invoices/**/payment-links` |
| [permissions](permissions) | 권한 | 역할 기반 접근 제어 |
| [dashboard](dashboard) | 대시보드 | `/api/v1/dashboard/**` |

### 2.2 Contract 문서 구조

각 Contract 문서는 다음 형식으로 작성되어 있습니다 :

```markdown
## API 엔드포인트

### POST /api/v1/example
설명: ...

#### Request
- Headers: ...
- Body: ...

#### Response
- 200 OK: ...
- 400 Bad Request: ...
```

---