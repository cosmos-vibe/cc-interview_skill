# Example: Brownfield Feature Addition Interview

Complete walkthrough of adding a feature to an existing project.

## Initial Command

```
User: /interview 사용자 인증 기능을 추가하고 싶어
```

## Stage 1: Initialize

**Claude**: "사용자 인증 기능 추가 요구사항을 확인했습니다. 인터뷰를 통해 상세한 스펙을 작성하겠습니다."

## Stage 2: Depth Selection

**Claude uses AskUserQuestion**:

```
질문: "요구사항 인터뷰를 얼마나 상세하게 진행할까요?"
헤더: "인터뷰 깊이"
옵션:
  - Quick (10-15개 질문, ~10-15분, 기본 스펙)
  - Standard (20-30개 질문, ~20-30분, 종합 스펙)
  - Detailed (40+개 질문, ~40분 이상, 완전한 스펙)
```

**User selects**: Standard

## Stage 3: Project Analysis

**Claude runs**:
```bash
git status
git log --oneline -10
git remote -v
```

**Claude uses Glob**:
```
Glob: "package.json"
→ Found: /project/package.json
```

**Claude reads**:
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.0",
    "pg": "^8.11.0"
  }
}
```

**Claude presents analysis**:

```
프로젝트 분석 결과:

**타입**: Brownfield (기존 프로젝트에 기능 추가)

**기술 스택**:
- 언어: Node.js + JavaScript
- 프레임워크: Express.js
- 데이터베이스: PostgreSQL
- 패키지 매니저: npm

**프로젝트 구조**:
- src/
  - routes/
  - controllers/
  - models/
- tests/

**컨벤션**:
- 모듈 시스템: CommonJS (require)
- 테스트: Jest
- 스타일: ESLint

**성숙도**: 중간 (35 commits)
**활동 상태**: 활발 (최근 커밋 2일 전)

이 정보를 바탕으로 인터뷰를 진행하겠습니다.
```

## Stage 4: Adaptive Interview (Standard Depth - 20-30 questions)

### Round 1: Core Requirements (4 questions)

**Question 1**:
```
질문: "추가할 인증 기능을 구체적으로 설명해주세요"
헤더: "기능 설명"
```

**User답변**: "이메일/비밀번호 로그인과 JWT 토큰 기반 인증을 구현하고 싶습니다."

**Question 2**:
```
질문: "사용자 관점에서 이 기능이 필요한 이유는?"
헤더: "사용자 스토리"
```

**User답변**: "현재 누구나 API에 접근할 수 있어서 보안이 취약합니다. 사용자별로 데이터를 관리하고 싶습니다."

**Question 3**:
```
질문: "이 기능은 어떤 기존 컴포넌트와 통합되나요?"
헤더: "통합 지점"
multiSelect: true
옵션:
  - API routes (src/routes/)
  - Database models (src/models/)
  - Middleware
  - 모두
```

**User선택**: "모두"

**Question 4**:
```
질문: "기존 패턴을 따를까요, 새로운 패턴을 도입할까요?"
헤더: "접근법"
옵션:
  - Follow existing patterns (권장)
  - Introduce new pattern
  - Hybrid approach
```

**User선택**: "Follow existing patterns"

### Round 2: Technical Details (4 questions)

**Question 5**:
```
질문: "Breaking changes가 허용되나요?"
헤더: "Breaking Changes"
옵션:
  - No - 하위 호환성 유지
  - Yes - 작은 변경 허용
  - Yes - 큰 리팩토링 허용
```

**User선택**: "Yes - 작은 변경 허용"

**Question 6**:
```
질문: "데이터베이스 스키마 변경이 필요한가요?"
헤더: "스키마 변경"
옵션:
  - 새 테이블 추가
  - 기존 테이블에 컬럼 추가
  - 기존 컬럼 수정
  - 스키마 변경 없음
```

**User선택**: "새 테이블 추가"

**Question 7**:
```
질문: "새로운 외부 라이브러리가 필요한가요?"
헤더: "의존성"
```

**User답변**: "jsonwebtoken, bcrypt가 필요할 것 같습니다"

**Question 8**:
```
질문: "배포 전략은?"
헤더: "배포"
옵션:
  - 다음 릴리스와 함께
  - Feature flag (점진적 배포)
  - 즉시 배포
```

**User선택**: "다음 릴리스와 함께"

### Round 3: Non-functional Requirements (4 questions)

**Question 9**:
```
질문: "사용자 역할이나 권한 시스템이 필요한가요?"
헤더: "권한"
옵션:
  - No (모든 사용자 동일)
  - Simple (admin/user)
  - Complex (여러 역할)
```

**User선택**: "Simple (admin/user)"

**Question 10**:
```
질문: "비밀번호 정책이 있나요?"
헤더: "비밀번호 정책"
```

**User답변**: "최소 8자, 최소 1개의 숫자와 특수문자 포함"

**Question 11**:
```
질문: "JWT 토큰 만료 시간은?"
헤더: "토큰 만료"
```

**User답변**: "Access token 1시간, Refresh token 7일"

**Question 12**:
```
질문: "테스트는 어떻게 할까요?"
헤더: "테스트"
multiSelect: true
옵션:
  - 단위 테스트
  - 통합 테스트
  - E2E 테스트
```

**User선택**: "단위 테스트", "통합 테스트"

### Round 4: Integration & Edge Cases (4 questions)

**Question 13**:
```
질문: "비밀번호 재설정 기능이 필요한가요?"
헤더: "비밀번호 재설정"
옵션:
  - Yes - 이메일로
  - Yes - 다른 방법
  - No - 나중에
```

**User선택**: "Yes - 이메일로"

**Question 14**:
```
질문: "이메일 인증이 필요한가요?"
헤더: "이메일 인증"
옵션:
  - Yes - 회원가입 시
  - No - 바로 활성화
```

**User선택**: "Yes - 회원가입 시"

**Question 15**:
```
질문: "소셜 로그인도 지원할까요?"
헤더: "소셜 로그인"
옵션:
  - Yes - Google
  - Yes - GitHub
  - Yes - 여러 개
  - No
```

**User선택**: "No"

**Question 16**:
```
질문: "로그인 실패 시 계정 잠금 정책이 있나요?"
헤더: "계정 잠금"
옵션:
  - Yes - N회 실패 시 잠금
  - No
```

**User선택**: "Yes - 5회 실패 시 30분 잠금"

### Round 5: Documentation & Deployment (4 questions)

**Question 17**:
```
질문: "API 문서를 업데이트해야 하나요?"
헤더: "API 문서"
옵션:
  - Yes - Swagger/OpenAPI
  - Yes - README
  - No
```

**User선택**: "Yes - README"

**Question 18**:
```
질문: "기존 데이터 마이그레이션이 필요한가요?"
헤더: "데이터 마이그레이션"
옵션:
  - Yes - 기존 사용자 데이터
  - No - 새로운 기능만
```

**User선택**: "No - 새로운 기능만"

**Question 19**:
```
질문: "모니터링이 필요한가요?"
헤더: "모니터링"
multiSelect: true
옵션:
  - 로그인 실패 횟수
  - 토큰 발급 횟수
  - 활성 사용자 수
  - 없음
```

**User선택**: "로그인 실패 횟수", "활성 사용자 수"

**Question 20**:
```
질문: "롤백 계획이 필요한가요?"
헤더: "롤백"
옵션:
  - Simple (commit revert)
  - Complex (DB rollback 포함)
  - Not needed
```

**User선택**: "Complex (DB rollback 포함)"

## Stage 5: Generate Spec Document

**Claude summarizes**:

```
인터뷰 결과 요약:

**기능**: 이메일/비밀번호 JWT 인증
**통합**: 전체 시스템 (routes, models, middleware)
**DB 변경**: 새 users 테이블
**의존성**: jsonwebtoken, bcrypt
**권한**: admin/user 2단계
**추가 기능**: 이메일 인증, 비밀번호 재설정, 계정 잠금
**테스트**: 단위 + 통합
**배포**: 다음 릴리스

이 내용으로 스펙 문서를 작성하겠습니다.
```

**Claude creates directory**:
```bash
mkdir -p .claude/specs
```

**Claude writes spec** to `.claude/specs/2026-01-05-user-authentication.md`:

```markdown
# 기능: 사용자 인증 시스템

**생성일**: 2026-01-05
**타입**: 기능 추가 (Brownfield)
**상태**: 계획 중
**대상 버전**: v2.0.0
**프로젝트**: my-app

## 요약

이메일/비밀번호 기반 사용자 인증 시스템을 추가합니다. JWT 토큰을 사용하여 API 접근을 제어하고, admin/user 권한 시스템을 구현합니다.

## 배경 및 동기

### 현재 상황
현재 API는 인증 없이 누구나 접근 가능한 상태입니다.

### 필요성
- 보안 강화
- 사용자별 데이터 관리
- 권한 기반 접근 제어

### 기대 효과
- API 보안 향상
- 사용자별 맞춤 기능 제공 가능
- 감사 로그 구현 기반 마련

## 사용자 스토리

- **As a** 사용자, **I want** 이메일/비밀번호로 회원가입 **so that** 내 계정을 만들 수 있다
- **As a** 사용자, **I want** 로그인 **so that** API를 사용할 수 있다
- **As a** 사용자, **I want** 비밀번호 재설정 **so that** 잊어버린 비밀번호를 복구할 수 있다
- **As a** 관리자, **I want** 사용자 권한 관리 **so that** 접근을 제어할 수 있다

## 요구사항

### 기능 요구사항

#### FR-1: 회원가입
- **설명**: 이메일/비밀번호로 신규 계정 생성
- **우선순위**: High
- **수용 기준**:
  - [ ] 이메일 형식 검증
  - [ ] 비밀번호 정책 검증 (최소 8자, 숫자 1개, 특수문자 1개)
  - [ ] 이메일 중복 검사
  - [ ] 비밀번호 해싱 (bcrypt)
  - [ ] 이메일 인증 메일 발송

#### FR-2: 이메일 인증
- **설명**: 회원가입 후 이메일 인증 필요
- **우선순위**: High
- **수용 기준**:
  - [ ] 인증 토큰 생성 및 이메일 발송
  - [ ] 인증 링크 클릭으로 계정 활성화
  - [ ] 인증 토큰 만료 시간 24시간

#### FR-3: 로그인
- **설명**: 이메일/비밀번호로 로그인하여 JWT 토큰 발급
- **우선순위**: High
- **수용 기준**:
  - [ ] 이메일/비밀번호 검증
  - [ ] Access token 발급 (만료: 1시간)
  - [ ] Refresh token 발급 (만료: 7일)
  - [ ] 로그인 실패 카운트

#### FR-4: 계정 잠금
- **설명**: 5회 로그인 실패 시 30분 동안 계정 잠금
- **우선순위**: Medium
- **수용 기준**:
  - [ ] 실패 횟수 추적
  - [ ] 5회 실패 시 잠금
  - [ ] 30분 후 자동 해제

#### FR-5: 비밀번호 재설정
- **설명**: 이메일로 비밀번호 재설정 링크 발송
- **우선순위**: Medium
- **수용 기준**:
  - [ ] 재설정 토큰 생성 및 이메일 발송
  - [ ] 토큰 검증 및 새 비밀번호 설정
  - [ ] 토큰 만료 시간 1시간

#### FR-6: 토큰 갱신
- **설명**: Refresh token으로 새 Access token 발급
- **우선순위**: High
- **수용 기준**:
  - [ ] Refresh token 검증
  - [ ] 새 Access token 발급

#### FR-7: 권한 관리
- **설명**: admin/user 2단계 권한 시스템
- **우선순위**: Medium
- **수용 기준**:
  - [ ] 사용자 역할 저장
  - [ ] 역할 기반 접근 제어 미들웨어

### 비기능 요구사항

#### NFR-1: 보안
- 비밀번호 bcrypt 해싱 (salt rounds: 10)
- JWT 비밀키 환경 변수 관리
- HTTPS 강제
- 토큰 블랙리스트 (로그아웃 시)

#### NFR-2: 성능
- 로그인 응답 시간 < 300ms
- 토큰 검증 < 50ms

### 제약사항

- 기존 API 엔드포인트 URL 변경 최소화
- CommonJS 모듈 시스템 유지
- Jest 테스트 프레임워크 사용

## 영향 분석

### 영향받는 컴포넌트

#### 1. All Routes (`src/routes/*.js`)
- **영향도**: High
- **변경 유형**: 수정 (미들웨어 추가)
- **변경 사항**: 인증 미들웨어 적용
```javascript
// Before
router.get('/api/items', itemController.getAll);

// After
router.get('/api/items', authMiddleware, itemController.getAll);
```

#### 2. Models (`src/models/`)
- **영향도**: Medium
- **변경 유형**: 확장
- **변경 사항**: User 모델 추가

### 신규 컴포넌트

#### 1. User Model
- **목적**: 사용자 데이터 관리
- **위치**: `src/models/user.js`

#### 2. Auth Controller
- **목적**: 인증 로직 처리
- **위치**: `src/controllers/authController.js`

#### 3. Auth Middleware
- **목적**: JWT 토큰 검증
- **위치**: `src/middleware/auth.js`

#### 4. Auth Routes
- **목적**: 인증 관련 엔드포인트
- **위치**: `src/routes/auth.js`

### 새로운 의존성

- **jsonwebtoken** v9.0.0 - JWT 생성/검증
- **bcrypt** v5.1.0 - 비밀번호 해싱
- **nodemailer** v6.9.0 - 이메일 발송

[... 나머지 스펙 문서 내용 ...]
```

## Claude confirms:

```
스펙 문서가 생성되었습니다: .claude/specs/2026-01-05-user-authentication.md

다음 단계:
1. 스펙 문서를 검토하고 필요시 수정
2. 팀원과 공유하여 피드백 수집
3. 승인 후 구현 시작

구현을 시작하려면 말씀해주세요!
```

---

## Key Takeaways

This example demonstrates:

1. **Adaptive questioning**: Questions tailored to brownfield scenario
2. **Project analysis**: Automatic detection of existing tech stack
3. **Standard depth**: 20 questions covering core requirements, technical details, non-functional requirements, integration, and deployment
4. **Comprehensive spec**: Detailed specification document ready for implementation
5. **Consistent output**: Saved to `.claude/specs/2026-01-05-user-authentication.md` following naming convention

The entire interview took ~25 minutes and produced a complete specification document that serves as the single source of truth for implementing the feature.
