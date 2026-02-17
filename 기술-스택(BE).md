## 서론

> 본 문서는 MARU 의 **기술 스택(BE)** 입니다.

## 기술 스택(BE)

> **프로젝트명**: MARU <br>
> **작성일**: 2026-01-19 <br>
> **최종 수정일**: 2026-02-16 <br>

<details>
<summary>수정 이력</summary>

| 수정일 | 수정 내용 |
| ------- | ---------- |
| 2026-01-19 | 기술 스택(BE) 초안 작성 |
| 2026-02-16 | springdoc 버전 업데이트, therapi-runtime-javadoc 추가 |

</details>

<br>

## Overview

| 카테고리 | 기술 | 버전 | 용도 |
|----------|------|------|------|
| **Language** | Java | 21 | LTS 버전 |
| **Framework** | Spring Boot | 3.5.5 | 웹 애플리케이션 프레임워크 |
| **Build** | Gradle | - | 빌드 도구 |
| **Dependency Management** | Spring Dependency Management | 1.1.6 | 의존성 버전 관리 |

---

## Core

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| spring-boot-starter-web | 3.5.5 | REST API (Spring MVC, Embedded Tomcat) |
| spring-boot-starter-validation | 3.5.5 | Bean Validation (Hibernate Validator) |
| spring-boot-starter-actuator | 3.5.5 | Health Check, Metrics, 모니터링 엔드포인트 |
| spring-boot-devtools | 3.5.5 | 개발 편의 (Hot Reload, LiveReload) |

---

## Database

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| spring-boot-starter-data-jpa | 3.5.5 | ORM (Hibernate 6.x, HikariCP 포함) |
| mysql-connector-j | 8.0.33 | MySQL JDBC 드라이버 |
| flyway-core | 10.16.0 | DB 마이그레이션 관리 |
| flyway-mysql | 10.16.0 | MySQL 전용 Flyway 확장 |
| hypersistence-tsid | 2.1.4 | Time-Sorted Unique ID 생성 |

---

## Security & Authentication

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| spring-boot-starter-security | 3.5.5 | 인증/인가 프레임워크 |
| jjwt-api | 0.12.3 | JWT 토큰 생성/검증 API |
| jjwt-impl | 0.12.3 | JWT 구현체 |
| jjwt-jackson | 0.12.3 | JWT JSON 직렬화 (Jackson 연동) |

---

## Caching

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| spring-boot-starter-cache | 3.5.5 | 캐시 추상화 레이어 |
| caffeine | - | 고성능 인메모리 캐시 (Spring 관리 버전) |

---

## API Documentation

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| springdoc-openapi-starter-webmvc-ui | 2.8.4 | OpenAPI 3.0 / Swagger UI 자동 생성 |
| therapi-runtime-javadoc | 0.15.0 | JavaDoc을 Swagger 문서에 반영 |

---

## External Services

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| solapi-sdk | 1.0.3 | SMS 문자 발송 (솔라피 API) |

---

## Development Tools

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| lombok | 1.18.30 | 보일러플레이트 코드 제거 (@Getter, @Builder 등) |

---

## Test

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| spring-boot-starter-test | 3.5.5 | 테스트 통합 (JUnit 5, Mockito, AssertJ) |

---

## Infrastructure

| 기술 | 버전 | 용도 |
|------|------|------|
| Docker | - | 컨테이너화 |
| Docker Compose | - | 멀티 컨테이너 오케스트레이션 |
| MySQL | 8.0 | RDBMS |

**주의 :** 현재 Docker 는 배포 단계에서 활용하지 않고 있습니다. 향후 테스트 용도 또는 다중 서버 환경에서 활용합니다. 

## Version Management

`build.gradle`에서 버전을 중앙 관리합니다.

```groovy
ext {
    springBootVersion = '3.5.5'
    javaVersion = '21'
    lombokVersion = '1.18.30'
    jjwtVersion = '0.12.3'
    springdocVersion = '2.8.4'
    hypersistenceTsidVersion = '2.1.4'
}
```

---
