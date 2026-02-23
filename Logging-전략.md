``## 서론

> 본 문서는 MARU 의 **Logging 전략** 입니다.

## Logging 전략

> **프로젝트명**: MARU <br>
> **작성일**: 2025-12-01 <br>
> **최종 수정일**: 2026-02-19 <br>

<details>
<summary>수정 이력</summary>

| 수정일       | 수정 내용                      |
|------------|----------------------------|
| 2025-12-01 | 로깅 전략 초안 작성                |
| 2026-01-19 | 프로젝트 실제 구현과 동기화            |
| 2026-02-19 | logback-spring.xml 실제 설정 반영, 롤링 정책 추가 |

</details>

<br>

## 1. 로그 레벨 운용 기준

| 레벨 | 상세 기준                      | 사례                              |
|------|----------------------------|---------------------------------|
| **ERROR** | 즉각적인 확인 및 조치가 필요한 장애 상황    | DB 연결 실패, 외부 API 장애, 예상치 못한 예외  |
| **WARN** | 시스템은 정상이나 추적 및 주의가 필요한 상황  | JWT 만료, 로그인 실패, 권한 거부, 인증 시도 초과 |
| **INFO** | 주요 비즈니스 흐름을 파악하기 위한 정보     | 회원가입 완료, 도장 생성, 결제 성공           |
| **DEBUG** | 로컬/개발 환경에서의 상세 로직 추적 및 디버깅 | SQL 쿼리, 캐시 히트, 변수 값 확인          |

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

## 2. MDC (Mapped Diagnostic Context) 추적
분산 환경이나 복잡한 요청 흐름에서 로그의 연속성으 보장하기 위해 MDC 를 활용합니다.

### 2.1 적용된 MDC 키

| 키 | 설명                                               | 설정 위치 |
|----|--------------------------------------------------|----------|
| `requestId` | 요청별 고유 ID (UUID 앞 8자리). 하나의 요청으로 발생하는 모든 로그를 묶습니다. | `MdcLoggingFilter` |
| `userId` | 로그를 생성한 사용자 식별자 ID (TSID)                        | `JwtAuthenticationFilter` |

### 2.2 로그 출력 예시

```
2025-12-01 12:00:00.123 INFO  [http-nio-8080-exec-1] [requestId:a1b2c3d4] [userId:123] UserService - 로그인 시도
2025-12-01 12:00:01.456 INFO  [http-nio-8080-exec-1] [requestId:a1b2c3d4] [userId:none] SmsService - 인증번호 발송
```

- `[requestId:a1b2c3d4]`: Request ID (동일 요청 추적용, 미설정 시 `system`)
- `[userId:123]` 또는 `[userId:none]`: User ID (미로그인 시 `none`)

### 2.3 검색 예시

```bash
# 특정 요청 추적
grep "requestId:a1b2c3d4" application.log

# 특정 사용자 로그
grep "userId:123" application.log
```

<br>

## 3. 로그 작성 및 메시지 규칙

### 3.1 필수 규칙

- Placeholder({}) 를 사용합니다. 문자열 연산은 로그 출력 여부와 관계없이 메모리를 소모하므로 지양합니다.
- 문맥 정보를 포함합니다. 단순히 성공이라고 남기기 보다 어떤 작업이, 누구에 의해 수행되었는지 함께 기록합니다.

```java
// Bad - 문자열 더하기 (메모리 낭비)
log.info("로그인 성공 " + userId);

// Good - Placeholder 사용
log.info("로그인 성공: userId={}", userId);
```

### 3.2 권장 형식

```java
// 단일 값
log.info("작업 완료: targetId={}", id);

// 복수 값
log.info("권한 부여: userId={}, dojangId={}, permission={}", userId, dojangId, permission);

// 에러 (스택트레이스 포함)
log.error("처리 중 오류 발생: targetId={}", id, e);
```

<br>

## 4. 보안 및 마스킹

개인정보는 로그에 원문 그대로 남기지 않도록 주의합니다.

### 4.1 로그 금지 항목
- 비밀번호
- 전화번호 전체
- 주민등록번호
- 카드번호
- 토큰 값
- 그밖에 개인정보가 포함된 모든 데이터

### 4.2 MaskingUtil 사용

```java
// Bad - 전화번호 전체 노출
log.info("인증번호 발송: phone={}", phone);

// Good - 마스킹 처리
log.info("인증번호 발송: phone={}", MaskingUtil.phone(phone));
// 출력: phone=010****5678
```

### 4.3 MaskingUtil 제공 메서드

| 메서드 | 입력 | 출력 |
|--------|------|------|
| `MaskingUtil.phone(phone)` | `01012345678` | `010****5678` |

<br>

## 5. 로깅 위치 및 범위 원칙
불필요한 로그는 지양하고 의미있는 로그를 남기기 위한 원칙입니다.

### 5.1 로깅 권장 지점

| 위치 | 이유 |
|------|------|
| 외부 시스템 호출 결과 | 장애 추적 |
| 중요 비즈니스 이벤트 | 운영 모니터링 |
| 예외/에러 발생 | 디버깅 |
| 보안 관련 이벤트 | 감사 로그 |

### 5.2 로그 지양 지점

| 위치 | 이유          |
|------|-------------|
| 단순 CRUD 조회 | 불필요한 로그의 증가 |
| 내부 유틸 메서드 | 불필요         |
| getter/setter | 불필요         |
| 정상 흐름의 모든 단계 | 과도한 로깅      |

### 5.3 도메인 엔티티에서 로깅 금지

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

## 6. 예외 처리와 로깅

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

## 7. 로그 파일 확인

### 7.1 파일 위치

```
backend/logs/application.log
```

> **중요**: `build.gradle`에서 `LOG_PATH`를 `${projectDir}/logs`로 고정했기 때문에,
> 어디서 서버를 실행해도 항상 `backend/logs/`에 로그가 쌓입니다.

### 7.2 로그 파일 확인 예시

```bash
# 실시간 로그 보기
tail -f backend/logs/application.log

# 특정 requestId로 필터링
grep "requestId:a1b2c3d4" backend/logs/application.log

# 특정 userId로 필터링
grep "userId:123" backend/logs/application.log
```

<br>

## 8. Logback 설정

### 8.1 파일 위치

```
backend/src/main/resources/logback-spring.xml
```

### 8.2 Profile별 로그 레벨

| Profile | com.maru | org.springframework | org.hibernate | org.hibernate.SQL | Root | 출력 |
|---------|----------|---------------------|---------------|-------------------|------|------|
| `local` | DEBUG | INFO | WARN | DEBUG | INFO | Console + File |
| `prod` | INFO | INFO | WARN | (WARN 상속) | INFO | File only |

### 8.3 logback-spring.xml 설정 발췌

```xml
<!-- 개발 환경 (local) 로그 레벨 -->
<springProfile name="local">
    <logger name="com.maru" level="DEBUG"/>
    <logger name="org.springframework" level="INFO"/>
    <logger name="org.hibernate" level="WARN"/>
    <logger name="org.hibernate.SQL" level="DEBUG"/>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>
</springProfile>

<!-- 운영 환경 (prod) 로그 레벨 -->
<springProfile name="prod">
    <logger name="com.maru" level="INFO"/>
    <logger name="org.springframework" level="INFO"/>
    <logger name="org.hibernate" level="WARN"/>

    <root level="INFO">
        <appender-ref ref="FILE"/>
    </root>
</springProfile>
```

### 8.4 로그 파일 롤링 정책

| 항목 | 값 | 설명 |
|------|-----|------|
| **롤링 방식** | SizeAndTimeBasedRollingPolicy | 일별 + 파일 크기 기반 |
| **최대 파일 크기** | 10MB | 단일 파일 최대 크기 |
| **최대 보관 기간** | 30일 | 보관 기간 초과 시 자동 삭제 |
| **총 용량 제한** | 3GB | 전체 로그 파일 합산 최대 용량 |
| **파일명 패턴** | `application-{날짜}.{인덱스}.log.gz` | 예: `application-2025-11-10.0.log.gz` |

### 8.5 로그 패턴

**Console (local 전용, 색상 포함):**
```
%d{yyyy-MM-dd HH:mm:ss.SSS} %highlight(%-5level) [%thread] [requestId:%X{requestId:-system}] [userId:%X{userId:-none}] %cyan(%logger{36}) - %msg%n
```

**File (모든 환경):**
```
%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] [requestId:%X{requestId:-system}] [userId:%X{userId:-none}] %logger{36} - %msg%n
```

---
