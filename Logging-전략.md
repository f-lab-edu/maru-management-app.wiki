## 서론

> 본 문서는 MARU 의 **Logging 전략** 입니다.

## Logging 전략

> **프로젝트명**: MARU <br>
> **작성일**: 2025-12-01 <br>
> **최종 수정일**: 2025-12-01 <br>

<details>
<summary>수정 이력</summary>

| 수정일 | 수정 내용 |
| ------- | ---------- |
| 2025-12-01 | 로깅 전략 초안 작성 |

</details>

<br>

## 로그 레벨 기준

| 레벨 | 사용 시점 | 예시 |
|------|----------|------|
| **ERROR** | 개발자가 당장 개입해야 함 | DB 연결 실패, 외부 API 장애, 예상치 못한 예외 |
| **WARN** | 정상적인 거절이지만 주의 필요 | JWT 만료, 로그인 실패, 권한 거부, 인증 시도 초과 |
| **INFO** | 중요한 비즈니스 이벤트 | 회원가입 완료, 도장 생성, 결제 성공 |
| **DEBUG** | 개발용 추적 (운영 환경에서는 OFF) | SQL 쿼리, 캐시 히트, 변수 값 확인 |

### 사용 예시

```java
// ERROR - 외부 시스템 장애, 예상치 못한 예외
log.error("외부 API 호출 실패", e);
log.error("DB 연결 실패", e);

// WARN - 정상적인 비즈니스 거절
log.warn("JWT 토큰 만료: path={}", request.getRequestURI());
        log.warn("권한 거부: userId={}, permission={}", userId, permission);

// INFO - 중요 비즈니스 이벤트
log.info("회원가입 완료: userId={}", userId);
log.info("도장 생성 완료: dojangId={}", dojangId);

// DEBUG - 개발용 추적
log.debug("캐시 히트: key={}", key);
log.debug("JWT 인증 성공: userId={}", userId);
```

<br>

## MDC (Mapped Diagnostic Context)

### 개념
- 요청마다 고유한 ID를 부여하여 로그를 추적할 수 있게 함
- ThreadLocal 기반으로 동작

### 적용된 MDC 키

| 키 | 설명 | 설정 위치 |
|----|------|----------|
| `requestId` | 요청별 고유 ID (UUID 앞 8자리) | `MdcLoggingFilter` |
| `userId` | 로그인한 사용자 ID | `JwtAuthenticationFilter` |

### 로그 출력 예시

```
2025-12-01 12:00:00 INFO [http-nio-8080-exec-1] [requestId:a1b2c3d4] [userId:123] UserService - 로그인 시도
2025-12-01 12:00:01 INFO [http-nio-8080-exec-1] [requestId:a1b2c3d4] [userId:anonymous] SmsService - 인증번호 발송
```

- `[requestId:a1b2c3d4]`: Request ID (동일 요청 추적용)
- `[userId:123]` 또는 `[userId:anonymous]`: User ID

### 검색 예시

```bash
# 특정 요청 추적
grep "requestId:a1b2c3d4" application.log

# 특정 사용자 로그
grep "userId:123" application.log
```

<br>

## 로그 메시지 형식

### 필수 규칙

```java
// Bad - 문자열 더하기 (메모리 낭비)
log.info("로그인 성공 " + userId);

// Good - Placeholder 사용
log.info("로그인 성공: userId={}", userId);
```

### 권장 형식

```java
// 단일 값
log.info("작업 완료: targetId={}", id);

// 복수 값
log.info("권한 부여: userId={}, dojangId={}, permission={}", userId, dojangId, permission);

// 에러 (스택트레이스 포함)
log.error("처리 중 오류 발생: targetId={}", id, e);
```

<br>

## 민감정보 마스킹

### 절대 로그에 남기면 안 되는 정보
- 비밀번호
- 전화번호 전체
- 주민등록번호
- 카드번호
- 토큰 값

### MaskingUtil 사용

```java
// Bad - 전화번호 전체 노출
log.info("인증번호 발송: phone={}", phone);

// Good - 마스킹 처리
log.info("인증번호 발송: phone={}", MaskingUtil.phone(phone));
// 출력: phone=010****5678
```

### MaskingUtil 제공 메서드

| 메서드 | 입력 | 출력 |
|--------|------|------|
| `MaskingUtil.phone(phone)` | `01012345678` | `010****5678` |

<br>

## 로그 위치 원칙

### 로그를 찍어야 하는 곳

| 위치 | 이유 |
|------|------|
| 외부 시스템 호출 결과 | 장애 추적 |
| 중요 비즈니스 이벤트 | 운영 모니터링 |
| 예외/에러 발생 | 디버깅 |
| 보안 관련 이벤트 | 감사 로그 |

### 로그를 찍지 않아도 되는 곳

| 위치 | 이유 |
|------|------|
| 단순 CRUD 조회 | 로그 양 폭증 |
| 내부 유틸 메서드 | 불필요 |
| getter/setter | 불필요 |
| 정상 흐름의 모든 단계 | 과도한 로깅 |

### 도메인 엔티티에서 로깅 금지

```java
// Bad - 엔티티에서 로깅
@Entity
public class Employment {
    public void grantPermission(PermissionType permission) {
        this.permissions.add(permission);
        log.info("권한 부여: {}", permission);  // X
    }
}

// Good - 서비스에서 로깅
@Service
public class EmploymentService {
    public void grantPermission(Long employmentId, PermissionType permission) {
        Employment employment = findById(employmentId);
        employment.grantPermission(permission);
        log.info("권한 부여 완료: employmentId={}, permission={}", employmentId, permission);
    }
}
```

<br>

## 예외 처리와 로깅

### 원칙: GlobalExceptionHandler에서 통합 로깅

```java
// Bad - 서비스에서 로깅 후 throw (중복 로깅)
public void doSomething() {
    try {
        // ...
    } catch (Exception e) {
        log.error("에러 발생", e);  // X - 여기서 로깅하면
        throw new BusinessException(INTERNAL_ERROR);  // GlobalExceptionHandler에서 또 로깅됨
    }
}

// Good - 예외만 throw, 로깅은 GlobalExceptionHandler에서
public void doSomething() {
    // 예외 발생 시 그냥 throw
    throw new BusinessException(INTERNAL_ERROR);
}
```

<br>

## 로그 파일 확인

### 파일 위치

```
backend/logs/application.log
```

> **참고**: `build.gradle`에서 `LOG_PATH`를 `${projectDir}/logs`로 고정했기 때문에,
> 어디서 서버를 실행해도 항상 `backend/logs/`에 로그가 쌓입니다.

### CLI 도구

```bash
# 실시간 로그 보기
tail -f backend/logs/application.log

# 특정 requestId로 필터링
grep "requestId:a1b2c3d4" backend/logs/application.log

# 특정 userId로 필터링
grep "userId:123" backend/logs/application.log
```

### lnav (권장)

```bash
# 설치
brew install lnav

# 사용
lnav backend/logs/application.log
```

**lnav 단축키**:

| 키 | 기능 |
|----|------|
| `/` | 검색 |
| `e` / `E` | 다음/이전 ERROR |
| `w` / `W` | 다음/이전 WARN |
| `;` | SQL 모드 |
| `q` | 종료 |

<br>

## Logback 설정

### 파일 위치

```
backend/src/main/resources/logback-spring.xml
```

### Profile별 로그 레벨

| Profile | com.maru | Hibernate SQL | 출력 |
|---------|----------|---------------|------|
| `local` | DEBUG | DEBUG | Console + File |
| `prod` | INFO | WARN | File only |

### 로그 패턴

```
%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] [requestId:%X{requestId}] [userId:%X{userId:-anonymous}] %logger{36} - %msg%n
```

---
