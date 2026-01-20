## 서론

> 본 문서는 MARU 의 **Git 브랜치 전략** 입니다.

## Git 브랜치 전략

> **프로젝트명**: MARU <br>
> **작성일**: 2025-10-23 <br>
> **최종 수정일**: 2026-01-19 <br>

<details>
<summary>수정 이력</summary>

| 수정일        | 수정 내용                                                 |
|------------|-------------------------------------------------------|
| 2025-10-26 | Git 브랜치 전략 작성                                         |
| 2025-10-30 | feature 브랜치에서 파생되는 브랜치의 이름을 feature/#~ 에서 feat/#~ 로 수정 |
| 2026-01-19 | develop → dev 브랜치명 변경, 커밋 전략 변경 및 명시                  |

</details>

<br>

## Git Flow 변형 전략

- 기본적인 Git Flow 전략을 변형하여 사용합니다.
- 사용하는 브랜치 전략은 다음과 같습니다.
  - `main` 브랜치는 운영 브랜치입니다. 실제 운영 환경에 배포되는 브랜치입니다.
  - `dev` 브랜치는 개발 브랜치입니다. 개발 환경에 배포되는 브랜치입니다.
  - `feature` 브랜치는 기능 통합 브랜치입니다. 개발 기능이 통합되는 브랜치입니다.
  - `feat/#<issue-id>-<short-description>` 브랜치는 개별 기능 개발을 위한 브랜치입니다. 티켓 번호와 간략한 설명을 브랜치 이름에 포함합니다.
  - `hotfix/#<issue-id>-<short-description>` 브랜치는 긴급 수정을 위한 브랜치입니다.
- `<issue-id>`는 이슈 번호를 의미하며 github project 의 add item 을 통해 자동으로 생성됩니다.
- `<short-description>`는 간략한 설명을 의미하며 생략할 수 있습니다. 스네이크 케이스로 작성합니다.
  <br>

## 브랜치 구조 및 병합 규칙

### 브랜치 계층 구조

```
main
  ↑
dev
  ↑
feature    <- hotfix/#3-login-bug-fix
  ↑
feat/#1-login
```

### 브랜치 생성 규칙

| 브랜치                                      | 생성 방법              | 분기 기준                            |
|------------------------------------------|--------------------| ------------------------------------ |
| `main`                                   | 생성 불가              | -                                    |
| `dev`                                    | 생성 불가              | -                                    |
| `feature`                                | 생성 불가 (조건부 dev 분기) | -                                    |
| `feat/#<issue-id>-<short-description>`   | 작업 시작 시 생성         | `feature` 브랜치에서 분기            |
| `hotfix/#<issue-id>-<short-description>` | 긴급 수정 시 생성         | `main`, `dev`, `feature` 중 선택 |

### GitHub 브랜치 보호 규칙
- ***향후 Status checks 추가***

| 브랜치    | 보호 규칙                                                         |
|-----------|-------------------------------------------------------------------|
| main      | - Require pull request reviews before merging (최소 1명 승인)<br>- Do not allow bypassing the above settings|
| dev       | - Require pull request reviews before merging (최소 1명 승인)<br>- Do not allow bypassing the above settings|
| feature   | - 현재 보호 규칙 없음                                             |

- Require status checks to pass before merging : 병합하기 전에 풀 리퀘스트를 요구하세요
- Do not allow bypassing the above settings : 위 설정을 우회하지 마십시오


### 브랜치 병합 규칙

| 브랜치                                      | 병합 가능한 소스          | 병합 대상          | 병합 후 처리 |
|------------------------------------------|--------------------| ------------------ | ------------ |
| `main`                                   | `dev`              | -                  | 브랜치 유지  |
| `dev`                                    | `feature`          | `main`             | 브랜치 유지  |
| `feature`                                | `feat/#<issue-id>` | `dev`              | 브랜치 유지  |
| `feat/#<issue-id>-<short-description>`   | -                  | `feature`          | 병합 후 삭제 |
| `hotfix/#<issue-id>-<short-description>` | -                  | 분기한 원본 브랜치 | 병합 후 삭제 |

### 브랜치 병합 방식

#### 기본 원칙

| 병합 경로                                                                   | PR 여부 | 방식         | 이유 및 조건                                                                                                |
|-------------------------------------------------------------------------| ------- | ------------ | ----------------------------------------------------------------------------------------------------------- |
| `feat/#<issue-id>-<short-description>` → `feature`                      | -       | Merge Commit | - 개발 과정의 세부 단계를 추적하기 위함<br>- 부분 revert 및 디버깅 용이 |
| `feature` → `dev`                                                       | 필수    | Merge Commit | - 여러 기능이 통합된 이력 보존<br>- 개발 환경 배포 단위 추적                                                |
| `dev` → `main`                                                          | 필수    | Merge Commit | - 운영 배포 이력을 명확히 보존<br>- 배포 시점과 포함된 기능들을 명확히 추적                                 |
| `hotfix/#<issue-id>-<short-description>` → `main`, `dev`, `feature`     | 필수    | Merge Commit | - 긴급 수정 이력 추적                                                                                       |

- 모든 브랜치 병합은 Merge Commit을 사용합니다.
- `feature`, `dev`, `main` 로의 병합은 반드시 Pull Request(PR)를 통해서만 진행합니다.

### 커밋 전략

본 프로젝트는 **세부 단계별 커밋**을 원칙으로 합니다.

#### 커밋 메시지 규칙

- 자세한 커밋 메시지 규칙은 [커밋 메시지 컨벤션]을 참고해주세요.
- Conventional Commits 형식을 따릅니다: `type: 제목`
- 각 커밋은 논리적으로 완결된 단위여야 합니다.
- 빌드가 깨지는 커밋은 지양합니다.

## Work Flow

### 1. 일반 기능 개발 플로우

#### 시나리오: 사용자 로그인 기능 개발

```bash
# 1. feature 브랜치에서 작업 브랜치 생성
git checkout feature
git pull origin feature
git checkout -b feat/#123-user-login

# 2. 기능 개발 및 커밋 (단계별로 의미 있는 커밋)
git add .
git commit -m "feat: 로그인 API 엔드포인트 구현"

git add .
git commit -m "feat: JWT 토큰 생성 로직 추가"

git add .
git commit -m "feat: 로그인 UI 컴포넌트 구현"

git add .
git commit -m "test: 로그인 통합 테스트 추가"

# 3. 로컬 테스트
docker-compose -f docker-compose.local.yml up --build
# http://localhost:3000 에서 기능 테스트

# 4. 원격 저장소에 푸시
git push origin feat/#123-user-login

# 5. feature 브랜치로 병합
git checkout feature
git pull origin feature
git merge --no-ff feat/#123-user-login
git push origin feature

# 6. 작업 브랜치 삭제
git branch -d feat/#123-user-login
git push origin --delete feat/#123-user-login
```

### 2. 개발 환경 배포 플로우

#### 시나리오: 여러 기능을 개발 환경에 배포

```bash
# 1. feature 브랜치 최신 상태 확인
git checkout feature
git pull origin feature

# 2. GitHub에서 Pull Request 생성
# feature → dev PR 생성
# 제목: "Release: 로그인 및 회원가입 기능 통합"

# 3. PR에서 통합 테스트 결과 확인 혹은 check out 후 테스트

# 4. GitHub UI에서 "Create a merge commit" 선택하여 병합
```

---

### 3. 운영 환경 배포 플로우

#### 시나리오: 검증 완료된 기능을 운영 환경에 배포

```bash
# 1. dev 브랜치에서 테스트 완료 확인

# 2. GitHub에서 Pull Request 생성
# dev → main PR 생성
# 제목: "Release v1.2.0: 사용자 인증 기능"

# 3. PR에서 최종 승인

# 4. GitHub UI에서 "Create a merge commit" 선택하여 병합

# 5. main 브랜치 pull 및 태그 생성
git checkout main
git pull origin main
git tag -a v1.2.0 -m "Release version 1.2.0 - 사용자 인증 기능"
git push origin v1.2.0
```

---

### 4. 긴급 수정 (Hotfix) 플로우

#### 시나리오: 운영 환경에서 결제 오류 발생

```bash
# 1. main 브랜치에서 hotfix 브랜치 생성
git checkout main
git pull origin main
git checkout -b hotfix/#456-payment-error

# 2. 긴급 수정 및 커밋
git add .
git commit -m "fix: 결제 오류 수정"

# 3. 원격 저장소에 푸시
git push origin hotfix/#456-payment-error

# 4. GitHub에서 Pull Request 생성
# hotfix/#456-payment-error → main PR 생성
# 제목: "Hotfix: 결제 오류 긴급 수정"

# 5. 신속한 리뷰 및 승인 (간소화된 프로세스)

# 6. GitHub UI에서 "Create a merge commit" 선택하여 병합

# 7. dev 브랜치에 동기화
git checkout dev
git pull origin dev
git cherry-pick <hotfix-commit-hash>
git push origin dev

# 8. hotfix 브랜치 삭제
git branch -d hotfix/#456-payment-error
git push origin --delete hotfix/#456-payment-error
```

---
