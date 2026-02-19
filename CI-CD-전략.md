# CI/CD 전략

## 서론

> 본 문서는 MARU 의 **CI/CD 전략** 입니다.

## CI/CD 전략

> **프로젝트명**: MARU <br>
> **작성일**: 2026-01-19 <br>
> **최종 수정일**: 2026-02-19 <br>

<details>
<summary>수정 이력</summary>

| 수정일        | 수정 내용                     |
|------------|---------------------------|
| 2026-01-19 | 최초 작성                     |
| 2026-01-21 | 배포 전략 변경 (22번 포트(SSH) 폐쇄, S3/SSM 도입) |
| 2026-02-16 | Schema Drift Check 워크플로우, Frontend Type check 단계 추가 |
| 2026-02-19 | SSM 명령 모니터링 방식 변경 (블로킹 대기 → 폴링 기반) |

</details>

<br>

## 개요

GitHub Actions 를 컨트롤 타워로 활용하며, 보안을 위해 22번 포트(SSH)를 폐쇄하고, <br>
AWS S3와 SSM 을 통해 배포를 Pull 기반 배포 파이프라인 입니다.



## 아키텍처 다이어그램
<img src="assets/ci-cd-diagram-fix.png" width="800">

## 1. 브랜치 전략

```
feature/* ──→ dev ──→ main ──→ EC2/S3
    │          │        │
 로컬 테스트     통합     프로덕션 배포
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
| Type check | `npm run type-check` | TypeScript 타입 검사 |
| 빌드 | `npm ci && npm run build` | Vite 빌드 |
| 배포 | `aws s3 sync build/ s3://bucket --delete` | S3 동기화 |
| 캐시 | `aws cloudfront create-invalidation` | CDN 캐시 무효화 |

---

## 3. Backend 배포

```
gradlew build → S3 업로드 → SSM 명령 전송 → [EC2: S3 다운로드 → 원자적 교체 → 재시작 → 헬스체크 → 롤백]
```

| 단계     | 명령어 | 설명                               |
|--------|--------|----------------------------------|
| 빌드     | `./gradlew clean build` | Spring Boot JAR 생성               |
| 업로드    | `aws s3 cp` | JAR 및 .env 파일을 백엔드 전용 S3 버킷으로 전송 |
| 명령     | `aws ssm send-command` | EC2에 deploy.sh 실행 명령 하달 (timeout: 300초) |
| 모니터링  | `aws ssm get-command-invocation` | 폴링 기반 상태 확인 (10초 간격, 최대 5분) |
| Pull   | `aws s3 cp (EC2 내부)` | EC2가 S3에서 최신 빌드 결과물을 직접 다운로드     |
| 교체/재시작 | `mv & systemctl` | 원자적 파일 교체 후 서비스 재시작                        |
| 검증/롤백  | `curl & exit 1` | 60초간 헬스체크 실패 시 즉시 이전 버전으로 롤백                          |

---

## 4. 안전장치

### 4.1 포트 폐쇄 및 원자적 교체
- 인바운드 22번 포트를 차단하여 외부 SSH 공격 노출을 방지합니다.
- 파일 전송 중 프로세스가 미완성된 JAR를 참조하는 것을 방지하기 위해 linux 의 mv 명령어를 사용합니다.
- linux 환경에서 mv 명령어는 원자적 연산을 보장합니다.

```
# S3에서 .new 확장자로 다운로드
aws s3 cp s3://bucket/maru-backend.jar maru-backend.jar.new

# mv 명령어로 Inode 정보 변경
mv maru-backend.jar.new maru-backend.jar
```


### 4.2 자동 롤백
- 배포 시점의 안정성을 보장하기 위해 헬스 체크와 연동된 자동 복구 로직을 수행합니다.

```bash
# 배포 전 백업
cp maru-backend.jar maru-backend.jar.bak

# 헬스체크 실패 시 (5초 × 12회 = 60초 대기 후)
mv maru-backend.jar.bak maru-backend.jar
systemctl restart maru-backend
exit 1  # 워크플로우 실패 처리
```

### 4.3 CI 전용 헬스체크
- 외부 의존성(DB, Security)과 무관하게 서버의 기동 여부만 확인하는 전용 엔드포인트를 사용합니다.
- 해당 API 는 서버가 정상적으로 요청을 받을 수 있는 상태인가를 확인하는 최소 진입지점이 됩니다.

```java
@GetMapping("/internal/healthz")
public String healthz() {
    return "OK";
}
```


### 4.4 SSM 명령 폴링 기반 모니터링
- `aws ssm wait command-executed` 대신 직접 폴링으로 SSM 명령 상태를 확인합니다.
- 10초 간격으로 최대 30회(5분) 폴링하며, 상태별로 명시적으로 처리합니다.

```bash
for i in $(seq 1 30); do
  STATUS=$(aws ssm get-command-invocation \
    --command-id "$COMMAND_ID" \
    --instance-id "$INSTANCE_ID" \
    --query "Status" --output text)

  if [ "$STATUS" = "Success" ]; then
    # 배포 성공 → 표준 출력 로그 출력 후 종료
    exit 0
  elif [ "$STATUS" = "Failed" ] || [ "$STATUS" = "TimedOut" ] || [ "$STATUS" = "Cancelled" ]; then
    # 배포 실패 → 에러 로그 출력 후 실패 처리
    exit 1
  fi

  sleep 10
done

# 5분 초과 시 타임아웃 처리
exit 1
```

### 4.5 배포 충돌 방지
- 연속적인 Push 발생 시, 이전 배포 워크플로우를 즉시 취소합니다.

```yaml
concurrency:
  group: maru-backend-prod
  cancel-in-progress: true
```


---

## 5. 환경 변수 관리
- 데이터 저장 및 전송 전 과정에서 암호화를 유지하며, IAM Role 기반의 최소 권한 원칙을 준수합니다.
- 권한이 부여된 IAM Role(EC2-SSM-Role)을 통해서만 복호화된 데이터에 접근할 수 있도록 통제합니다.

```yaml
- name: Create env file
  run: |
    printf 'SPRING_DATASOURCE_URL=%s\n' "${{ secrets.SPRING_DATASOURCE_URL }}"
    printf 'JWT_SECRET=%s\n' "${{ secrets.JWT_SECRET }}"
    # ...
  > maru-backend.env
```

## 6. 배포 스크립트 (deploy.sh)
- EC2 내부에서 SSM Agent 에 의해 실행되는 실제 배포 스크립트 입니다.

```shell
#!/bin/bash
REPO=/home/ec2-user
S3_BUCKET=maru-backend-artifacts 
JAR=maru-backend.jar
ENV=maru-backend.env
HEALTH_URL="http://localhost:8080/internal/healthz"

# S3에서 최신 아티팩트 다운로드
aws s3 cp s3://$S3_BUCKET/backend/$JAR $REPO/$JAR.new
aws s3 cp s3://$S3_BUCKET/backend/$ENV $REPO/$ENV.new

# 기존 버전 백업 및 환경 설정
cp $REPO/$JAR $REPO/$JAR.bak || true
sudo mkdir -p /etc/maru
sudo mv -f $REPO/$ENV.new /etc/maru/$ENV
sudo chmod 600 /etc/maru/$ENV

# 원자적 파일 교체 및 재시작
mv -f $REPO/$JAR.new $REPO/$JAR
sudo systemctl restart maru-backend

# 스모크 테스트 및 자동 롤백
for i in {1..12}; do
  sleep 5
  if curl -sf $HEALTH_URL > /dev/null 2>&1; then
    echo "Health check passed"
    exit 0
  fi
done

echo "Health check failed. Rolling back..."
mv -f $REPO/$JAR.bak $REPO/$JAR || true
sudo systemctl restart maru-backend
exit 1
```

---

## 7. Schema Drift Check

main 브랜치 PR 시 Flyway 마이그레이션과 JPA 엔티티 간의 스키마 정합성을 자동 검증하는 CI 워크플로우입니다.

**트리거**: main 브랜치 대상 PR에서 `backend/**` 변경 시

**동작 과정**:

| 단계 | 설명 |
|------|------|
| MySQL 서비스 컨테이너 기동 | MySQL 8.0 서비스 컨테이너 실행 |
| Flyway 마이그레이션 적용 | 모든 마이그레이션 스크립트를 순서대로 실행 |
| JPA 스키마 검증 테스트 | `SchemaValidationTest` 실행으로 JPA 엔티티와 실제 DB 스키마 비교 |
| DB 스키마 덤프 | 마이그레이션 적용 후 스키마를 아티팩트로 저장 |

**워크플로우 파일**: `.github/workflows/schema-drift.yml`