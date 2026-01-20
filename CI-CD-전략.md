# CI/CD 전략

## 서론

> 본 문서는 MARU 의 **CI/CD 전략** 입니다.

## CI/CD 전략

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

## 개요

GitHub Actions로 **프론트엔드는 S3+CloudFront**, **백엔드는 EC2 JAR 직접 배포**하는 경량 파이프라인 입니다.



## 아키텍처 다이어그램
<img src="assets/ci-cd-diagram.png" width="700">

## 1. 브랜치 전략

```
feature/* ──→ dev ──→ main ──→ EC2/S3
    │          │        │
 로컬 테스트   통합     프로덕션 배포
```

**paths 필터로 FE/BE 분리**:
- `frontend/**` 변경 → frontend-deploy만 실행
- `backend/**` 변경 → backend-deploy만 실행
- 둘 다 변경 → 둘 다 실행 (병렬)

---

## 2. Frontend 배포

```
npm ci → npm run build → S3 sync → CloudFront Invalidation
```

| 단계 | 명령어 | 설명 |
|------|--------|------|
| 빌드 | `npm ci && npm run build` | Vite 빌드 |
| 배포 | `aws s3 sync build/ s3://bucket --delete` | S3 동기화 |
| 캐시 | `aws cloudfront create-invalidation` | CDN 캐시 무효화 |

---

## 3. Backend 배포

```
gradlew build → SCP 업로드 → 원자적 교체 → systemctl restart → 헬스체크
```

| 단계 | 명령어 | 설명 |
|------|--------|------|
| 빌드 | `./gradlew clean build` | Spring Boot JAR 생성 |
| 업로드 | `scp maru-backend.jar ec2:/tmp/` | SCP로 JAR 전송 |
| 교체 | `mv .jar.new .jar` | 원자적 파일 교체 |
| 재시작 | `systemctl restart maru-backend` | 서비스 재시작 |
| 검증 | `curl /internal/healthz` | 스모크 테스트 |

---

## 4. 안전장치

### 원자적 교체

```
/tmp/maru-backend.jar (업로드)
        ↓
maru-backend.jar.new (이동)
        ↓
maru-backend.jar (mv 원자적 교체)
```

파일 전송 완료 전 프로세스가 미완성된 JAR를 참조하여 발생하는 런타임 에러를 방지합니다. <br>
리눅스 환경에서 mv 명령어는 원자적 연산을 보장합니다.  

### 자동 롤백

```bash
# 배포 전 백업
cp maru-backend.jar maru-backend.jar.bak

# 헬스체크 실패 시 (5초 × 12회 = 60초 대기 후)
mv maru-backend.jar.bak maru-backend.jar
systemctl restart maru-backend
exit 1  # 워크플로우 실패 처리
```

### CI 전용 헬스체크

```java
@GetMapping("/internal/healthz")
public String healthz() {
    return "OK";
}
```

Security, DB 연결 등 외부 의존성과 관계없이 CI 전용 헬스 체크 API 를 사용합니다. <br>
해당 API 는 '서버가 정상적으로 요청을 받을 수 있는 상태인가' 를 확인하는 최소 진입점이 됩니다.

### 배포 충돌 방지

```yaml
concurrency:
  group: maru-backend-prod
  cancel-in-progress: true
```

연속 push 시 이전 배포를 취소하고 최신 버전의 Jar 를 실행합니다.

---

## 5. 환경 변수 관리

**원칙**: 서버에 직접 수정하지 않고 CI가 env 파일을 주입합니다.

```yaml
- name: Create env file
  run: |
    printf 'SPRING_DATASOURCE_URL=%s\n' "${{ secrets.SPRING_DATASOURCE_URL }}"
    printf 'JWT_SECRET=%s\n' "${{ secrets.JWT_SECRET }}"
    # ...
  > maru-backend.env
```