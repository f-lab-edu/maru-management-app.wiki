# API: 테넌트/도장 (Tenant & Dojang)

**Domain**: 테넌트 및 도장 관리 <br>
**Base Path**: `/api/v1/dojangs`, `/api/v1/tenants`

---

## 엔드포인트 목록

| 메서드 | 경로 | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/dojangs/search` | 도장 검색 | ✅ |

> **Note**: Tenant/Dojang 생성은 온보딩 플로우에서 처리됩니다. (`POST /api/v1/users/onboarding/dojang`)

---

## 1. 도장 검색

**Endpoint**: `GET /api/v1/dojangs/search`

**설명**: 사범이 소속할 도장을 검색합니다. 도장명, 주소, 관장명으로 통합 검색합니다.

**Request**:
```http
GET /api/v1/dojangs/search?keyword=마루&page=0&size=10 HTTP/1.1
Host: api.example.com
Cookie: accessToken=eyJhbGciOi...
```

**Query Parameters**:

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| keyword | string | ✅ | 검색어 (도장명/주소/관장명 통합 검색) |
| page | integer | ❌ | 페이지 번호 (기본: 0) |
| size | integer | ❌ | 페이지 크기 (기본: 10) |

**Response** (200 OK):
```json
{
  "content": [
    {
      "id": "0J5FX8XNCSRPS",
      "name": "마루 태권도장",
      "address": "서울시 강남구 테헤란로 123",
      "ownerName": "홍길동"
    },
    {
      "id": "0J5FX8XNCSRPT",
      "name": "마루 무도관",
      "address": "서울시 서초구 반포대로 456",
      "ownerName": "김철수"
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 10
  },
  "totalElements": 2,
  "totalPages": 1,
  "last": true,
  "first": true
}
```

**Response Fields**:

| 필드 | 타입 | 설명 |
|------|------|------|
| content | array | 도장 목록 |
| content[].id | string | 도장 ID (TSID) |
| content[].name | string | 도장명 |
| content[].address | string | 주소 |
| content[].ownerName | string | 관장명 |
| totalElements | integer | 전체 검색 결과 수 |
| totalPages | integer | 전체 페이지 수 |

**Business Logic**:
1. keyword로 도장명, 주소, 관장명 LIKE 검색
2. 페이지네이션 적용
3. 사범 온보딩 시 도장 선택에 사용

---

## 도메인 구조

### Tenant (테넌트)
- 하나의 조직 단위 (결제/구독의 주체)
- 여러 Dojang을 소유할 수 있음 (현재는 1:1)

### Dojang (도장)
- 실제 운영되는 도장
- Tenant에 소속됨
- Owner(관장)가 관리

```
Tenant (1) ──── (N) Dojang
                    │
                    └── Owner (관장)
                    └── Instructors (사범들)
                    └── Students (원생들)
```

---

**Last Updated**: 2026-01-20
