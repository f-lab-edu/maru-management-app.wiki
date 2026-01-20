# ERD-DIAGRAM

> **프로젝트명**: MARU
> **최종 수정일**: 2025-01-20

## 서론

> 본 문서는 MARU 의 **ERD-DIAGRAM** 입니다.

## ERD-DIAGRAM 전략

> **프로젝트명**: MARU <br>
> **작성일**: 2026-01-19 <br>
> **최종 수정일**: 2026-01-19 <br>

<details>
<summary>수정 이력</summary>

| 수정일 | 수정 내용 |
|--------|-----------|
| 2026-01-19 | 최초 작성 |

</details>

<br>


## ERD 다이어그램
### [DB Diagram.io](https://dbdiagram.io/d/68c8335c1ff9c616bdc32f52)
![erd-diagram.png](assets/erd-diagram.png)

## 테이블 목록

| 테이블 | 설명 | 주요 FK |
|--------|------|---------|
| `tenant` | 조직/사업자 | `owner_id` → users |
| `dojang` | 도장 | `tenant_id`, `owner_id` → users |
| `users` | 사용자 | - |
| `oauth_account` | OAuth 연동 | `user_id` → users |
| `employment` | 고용 관계 | `user_id`, `tenant_id`, `dojang_id` |
| `section` | 수련부 | `dojang_id` |
| `division` | 수련반 | `dojang_id`, `section_id` → section |
| `student` | 원생 | `tenant_id`, `dojang_id` |
| `enrollment` | 수업 등록 | `dojang_id`, `division_id`, `student_id` |
| `guardian` | 보호자 | - |
| `guardianship` | 보호자-원생 관계 | `guardian_id` → guardian, `student_id` |
| `attendance` | 출결 | `tenant_id`, `dojang_id`, `student_id` |
| `invoice` | 청구서 | `tenant_id`, `dojang_id`, `student_id` |
| `payment` | 수납 | `tenant_id`, `dojang_id`, `invoice_id` → invoice |
| `message_queue` | 메시지 큐 | `tenant_id`, `guardian_id`, `student_id` |


