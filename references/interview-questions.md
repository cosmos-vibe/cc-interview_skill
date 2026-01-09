# Interview Questions Bank

Comprehensive question bank organized by project scenario, interview depth, and question focus (기획/개발). Use AskUserQuestion tool to present these questions to users.

## Question Tags

모든 질문은 다음 태그 중 하나로 분류됨:
- **[기획]** - 비즈니스 로직, 사용자 경험, 기능 요구사항
- **[개발]** - 기술 스택, 아키텍처, 구현 세부사항

## Question Depth Guidelines (엄격 준수!)

### Quick Interview (정확히 15개 질문)
- 핵심 기능만 집중
- 기본 요구사항과 주요 기능
- ~10분
- **14개 이하 금지!**

### Standard Interview (정확히 25개 질문)
- 핵심 기능 + 중요 세부사항
- 일부 엣지케이스
- 비기능 요구사항
- ~20분
- **24개 이하 금지!**

### Detailed Interview (최소 40개 질문)
- 완전한 커버리지
- 모든 엣지케이스
- 고급 고려사항
- 미래 계획
- ~40분 이상
- **39개 이하 금지! 더 많으면 OK**

## Question Focus에 따른 선택

### 기획 중심 선택 시
- [기획] 태그 질문 70%, [개발] 태그 질문 30%

### 개발 중심 선택 시
- [기획] 태그 질문 30%, [개발] 태그 질문 70%

### 둘 다 선택 시
- [기획] 50%, [개발] 50%
- 질문 개수 +25% (Detailed = 50개)

---

# Greenfield Project Questions

## Quick Interview Questions (15개 - 모두 필수)

### 1. [기획] Project Purpose and Goals

**Question**: "이 프로젝트의 주요 목적은 무엇인가요?"
**Header**: "목적"
**Type**: Free text

**Follow-up prompts**:
- 누가 사용하나요?
- 어떤 문제를 해결하나요?
- 왜 이 프로젝트가 필요한가요?

### 2. [개발] Technology Stack Preference

**Question**: "어떤 기술 스택을 사용하고 싶으신가요?"
**Header**: "기술 스택"
**multiSelect**: true
**Options**:
- Node.js + JavaScript
- Node.js + TypeScript
- Python + Flask
- Python + Django
- Python + FastAPI
- Go
- Rust
- Java + Spring Boot
- Other (specify)

### 3. [개발] Frontend Framework

**Question**: "프론트엔드는 어떤 프레임워크를 사용할까요?"
**Header**: "프론트엔드"
**Options**:
- React
- Vue
- Next.js (React)
- Nuxt (Vue)
- Svelte
- Angular
- Vanilla JavaScript
- No frontend (API only)

### 4. [개발] Database Choice

**Question**: "데이터베이스는 무엇을 사용할까요?"
**Header**: "데이터베이스"
**Options**:
- PostgreSQL
- MySQL
- MongoDB
- SQLite
- Redis (cache/primary)
- Not needed
- Other (specify)

### 5. [개발] Architecture Pattern

**Question**: "어떤 아키텍처 패턴이 적합할까요?"
**Header**: "아키텍처"
**Options**:
- Monolith (all-in-one)
- Microservices
- Serverless
- JAMstack
- MVC pattern
- Not sure (recommend)

### 6. [개발] Deployment Environment

**Question**: "어디에 배포할 계획인가요?"
**Header**: "배포"
**Options**:
- Vercel
- Netlify
- AWS (EC2, Lambda, etc.)
- Google Cloud
- Azure
- Heroku
- Self-hosted / On-premise
- Not decided yet

### 7. [개발] Authentication Requirements

**Question**: "사용자 인증이 필요한가요?"
**Header**: "인증"
**Options**:
- Yes - JWT
- Yes - Session-based
- Yes - OAuth (Google, GitHub, etc.)
- Yes - Auth service (Auth0, WorkOS, Clerk)
- No authentication needed

### 8. [기획] User Roles

**Question**: "사용자 역할이나 권한 시스템이 필요한가요?"
**Header**: "권한"
**Options**:
- No roles needed (all users equal)
- Simple (admin/user)
- Complex (multiple roles)
- RBAC (Role-Based Access Control)
- ABAC (Attribute-Based Access Control)

### 9. [개발] API Design

**Question**: "API 스타일은 어떻게 할까요?"
**Header**: "API"
**Options**:
- REST API
- GraphQL
- tRPC
- gRPC
- No API (server-side rendering)

### 10. [개발] Testing Requirements

**Question**: "테스트는 어느 수준까지 필요한가요?"
**Header**: "테스트"
**multiSelect**: true
**Options**:
- Unit tests
- Integration tests
- E2E tests
- No tests initially
- Add later

### 11. [개발] CI/CD Pipeline

**Question**: "CI/CD 파이프라인을 설정할까요?"
**Header**: "CI/CD"
**Options**:
- Yes - GitHub Actions
- Yes - GitLab CI
- Yes - CircleCI
- Yes - Jenkins
- Set up later
- Not needed

### 12. [기획] Core Features (Primary)

**Question**: "가장 중요한 핵심 기능 3가지는 무엇인가요?"
**Header**: "핵심 기능"
**Type**: Free text

**Prompt**: "우선순위가 높은 3가지 기능을 나열해주세요"

### 13. [기획] MVP Scope

**Question**: "MVP(최소 기능 제품)에 포함될 기능은?"
**Header**: "MVP 범위"
**Type**: Free text

**Prompt**: "첫 번째 버전에 꼭 필요한 기능들을 설명해주세요"

### 14. [기획] Timeline Expectations

**Question**: "프로젝트 일정에 제약이 있나요?"
**Header**: "일정"
**Options**:
- No rush, quality first
- Moderate timeline (few weeks)
- Tight deadline (urgent)
- Specific date (specify)

### 15. [기획] Success Criteria

**Question**: "이 프로젝트가 성공했다고 판단하는 기준은?"
**Header**: "성공 기준"
**Type**: Free text

**Prompt**: "프로젝트가 잘 되었다고 생각하는 지표나 결과는?"

---

## Standard Interview Additional Questions (16-25번, Quick 15개 + 이것 10개 = 25개)

### 16. [개발] State Management (Frontend)

**Question**: "프론트엔드 상태 관리는 어떻게 할까요?"
**Header**: "상태 관리"
**Options**:
- Context API (React)
- Redux
- Zustand
- MobX
- Pinia (Vue)
- Vuex (Vue)
- No complex state

### 17. [개발] Styling Approach

**Question**: "스타일링은 어떤 방식을 선호하나요?"
**Header**: "스타일링"
**Options**:
- CSS Modules
- Styled Components
- Tailwind CSS
- SASS/SCSS
- Plain CSS
- CSS-in-JS (Emotion)

### 18. [기획] File Upload

**Question**: "파일 업로드 기능이 필요한가요?"
**Header**: "파일 업로드"
**Options**:
- Yes - images only
- Yes - documents (PDF, etc.)
- Yes - any file type
- No

### 19. [개발] Real-time Features

**Question**: "실시간 기능이 필요한가요?"
**Header**: "실시간"
**multiSelect**: true
**Options**:
- WebSockets
- Server-Sent Events (SSE)
- Polling
- Not needed

### 20. [개발] Caching Strategy

**Question**: "캐싱 전략은?"
**Header**: "캐싱"
**Options**:
- No caching initially
- Client-side only
- Server-side (Redis)
- CDN caching
- Multi-layer caching

### 21. [기획] Email Notifications

**Question**: "이메일 알림 기능이 필요한가요?"
**Header**: "이메일"
**Options**:
- Yes - transactional emails
- Yes - marketing emails
- Yes - both
- No

### 22. [개발] Third-party Integrations

**Question**: "외부 서비스 연동이 필요한가요?"
**Header**: "외부 연동"
**multiSelect**: true
**Options**:
- Payment (Stripe, PayPal)
- Analytics (Google Analytics, Mixpanel)
- Email service (SendGrid, Mailgun)
- Cloud storage (S3, Cloudinary)
- Social media
- None

### 23. [기획] Internationalization (i18n)

**Question**: "다국어 지원이 필요한가요?"
**Header**: "다국어"
**Options**:
- Yes - from the start
- Yes - add later
- No - single language only

### 24. [기획] Mobile Responsiveness

**Question**: "모바일 반응형이 필요한가요?"
**Header**: "모바일"
**Options**:
- Yes - mobile-first
- Yes - desktop-first
- Desktop only
- Mobile only

### 25. [기획] SEO Requirements

**Question**: "SEO가 중요한가요?"
**Header**: "SEO"
**Options**:
- Critical (SSR/SSG needed)
- Important (meta tags, sitemap)
- Not important (admin panel, etc.)

---

## Detailed Interview Additional Questions (26-40번, Quick 15개 + Standard 10개 + 이것 15개 = 40개)

### 26. [개발] Performance Requirements

**Question**: "성능 요구사항이 있나요?"
**Header**: "성능"
**Type**: Free text

**Prompts**:
- 예상 동시 사용자 수는?
- 페이지 로드 시간 목표는?
- 특별한 성능 제약이 있나요?

### 27. [개발] Data Privacy/Security

**Question**: "특별한 보안이나 개인정보 요구사항이 있나요?"
**Header**: "보안"
**multiSelect**: true
**Options**:
- GDPR compliance
- HIPAA compliance
- Data encryption
- Audit logs
- Two-factor authentication
- No special requirements

### 28. [개발] Backup and Recovery

**Question**: "백업 및 복구 전략이 필요한가요?"
**Header**: "백업"
**Options**:
- Automated daily backups
- Manual backups
- Not initially
- Critical (specify RPO/RTO)

### 29. [개발] Monitoring and Logging

**Question**: "모니터링과 로깅은 어느 정도로?"
**Header**: "모니터링"
**Options**:
- Basic (errors only)
- Standard (errors + performance)
- Advanced (APM, distributed tracing)
- Not needed initially

### 30. [기획] Documentation Needs

**Question**: "문서화는 어느 수준까지 필요한가요?"
**Header**: "문서화"
**multiSelect**: true
**Options**:
- README only
- API documentation
- User guide
- Developer guide
- Architecture docs

### 31. [개발] Code Quality Standards

**Question**: "코드 품질 기준이 있나요?"
**Header**: "코드 품질"
**multiSelect**: true
**Options**:
- Linting (ESLint, Pylint)
- Code formatting (Prettier, Black)
- Type checking (TypeScript, mypy)
- Code review required
- Coverage requirements
- No specific standards

### 32. [개발] Git Workflow

**Question**: "Git 워크플로우는?"
**Header**: "Git 워크플로우"
**Options**:
- Trunk-based development
- Git Flow
- GitHub Flow
- GitLab Flow
- Not decided

### 33. [개발] Branch Protection

**Question**: "브랜치 보호 정책이 필요한가요?"
**Header**: "브랜치 보호"
**multiSelect**: true
**Options**:
- Require PR reviews
- Require CI passing
- No direct commits to main
- Require admin approval
- No protection

### 34. [개발] Code Coverage Requirements

**Question**: "테스트 커버리지 목표가 있나요?"
**Header**: "커버리지"
**Options**:
- No specific target
- 70%+
- 80%+
- 90%+
- 100% (critical paths only)

### 35. [개발] Error Tracking

**Question**: "에러 추적 도구를 사용할까요?"
**Header**: "에러 추적"
**Options**:
- Sentry
- Rollbar
- Bugsnag
- Custom solution
- Not needed

### 36. [기획] A/B Testing

**Question**: "A/B 테스트가 필요한가요?"
**Header**: "A/B 테스트"
**Options**:
- Yes - from the start
- Yes - add later
- No

### 37. [개발] Rate Limiting

**Question**: "API rate limiting이 필요한가요?"
**Header**: "Rate Limiting"
**Options**:
- Yes - per user
- Yes - per IP
- Yes - both
- No

### 38. [개발] API Versioning

**Question**: "API 버저닝 전략은?"
**Header**: "API 버저닝"
**Options**:
- URL versioning (/v1/, /v2/)
- Header versioning
- No versioning initially

### 39. [기획] Search Functionality

**Question**: "검색 기능이 필요한가요?"
**Header**: "검색"
**Options**:
- Basic (database query)
- Full-text search (Elasticsearch, Algolia)
- No search needed

### 40. [기획] Data Export

**Question**: "데이터 내보내기 기능이 필요한가요?"
**Header**: "데이터 내보내기"
**multiSelect**: true
**Options**:
- CSV export
- Excel export
- JSON export
- PDF reports
- Not needed

---

## Detailed Interview Extended Questions (41-55번, 40개 이상을 위한 추가 질문)

### 41. [개발] Feature Flags

**Question**: "기능 플래그를 사용할까요?"
**Header**: "기능 플래그"
**Options**:
- Yes - LaunchDarkly
- Yes - custom solution
- Not initially
- Not needed

### 42. [개발] WebHooks

**Question**: "웹훅 지원이 필요한가요?"
**Header**: "웹훅"
**Options**:
- Yes - outgoing webhooks
- Yes - incoming webhooks
- Yes - both
- No

### 43. [개발] Scheduled Jobs

**Question**: "예약된 작업(cron jobs)이 필요한가요?"
**Header**: "스케줄링"
**Type**: Free text

**Prompt**: "어떤 백그라운드 작업이나 스케줄링이 필요한가요?"

### 44. [기획] Pagination Strategy

**Question**: "페이지네이션 방식은?"
**Header**: "페이지네이션"
**Options**:
- Offset-based (page numbers)
- Cursor-based (infinite scroll)
- Both
- Not needed

### 45. [기획] Audit Trail

**Question**: "변경 이력 추적이 필요한가요?"
**Header**: "이력 추적"
**Options**:
- Yes - all changes
- Yes - critical changes only
- No

### 46. [개발] Multi-tenancy

**Question**: "멀티 테넌시가 필요한가요?"
**Header**: "멀티 테넌시"
**Options**:
- Yes - separate databases
- Yes - shared database
- No - single tenant

### 47. [개발] Environment Stages

**Question**: "몇 개의 환경이 필요한가요?"
**Header**: "환경"
**multiSelect**: true
**Options**:
- Development
- Staging
- Production
- QA/Testing

### 48. [개발] Database Migrations

**Question**: "데이터베이스 마이그레이션 도구는?"
**Header**: "마이그레이션"
**Options**:
- Prisma Migrate
- TypeORM migrations
- Alembic (Python)
- Flyway
- Manual SQL scripts

### 49. [개발] API Documentation Tool

**Question**: "API 문서화 도구는?"
**Header**: "API 문서"
**Options**:
- Swagger/OpenAPI
- Postman
- GraphQL Playground
- Custom docs
- Not needed

### 50. [기획] Mobile App Plans

**Question**: "모바일 앱 계획이 있나요?"
**Header**: "모바일 앱"
**Options**:
- Yes - React Native
- Yes - Flutter
- Yes - Native (iOS/Android)
- No - web only
- Maybe later

### 51. [기획] User Onboarding Flow

**Question**: "사용자 온보딩 플로우가 필요한가요?"
**Header**: "온보딩"
**Options**:
- Yes - guided tutorial
- Yes - simple welcome screen
- Yes - progressive disclosure
- No

### 52. [기획] Notification System

**Question**: "알림 시스템이 필요한가요?"
**Header**: "알림"
**multiSelect**: true
**Options**:
- In-app notifications
- Push notifications
- SMS notifications
- Email notifications
- Not needed

### 53. [기획] User Settings/Preferences

**Question**: "사용자 설정/환경설정 기능이 필요한가요?"
**Header**: "사용자 설정"
**multiSelect**: true
**Options**:
- Theme (dark/light mode)
- Language preference
- Notification preferences
- Privacy settings
- Not needed

### 54. [기획] Error States & Empty States

**Question**: "에러 상태와 빈 상태 디자인이 필요한가요?"
**Header**: "에러/빈 상태"
**Options**:
- Yes - detailed error messages
- Yes - with retry options
- Basic error handling only
- No special handling

### 55. [기획] Loading States

**Question**: "로딩 상태 UX를 어떻게 처리할까요?"
**Header**: "로딩 상태"
**Options**:
- Skeleton screens
- Spinner/loader
- Progress indicator
- Optimistic updates
- Basic loading only

---

# Brownfield Project Questions (Feature Addition)

## Quick Interview Questions (15개 - 모두 필수)

### 1. [기획] Feature Description

**Question**: "추가할 기능을 구체적으로 설명해주세요"
**Header**: "기능 설명"
**Type**: Free text

### 2. [기획] User Story

**Question**: "사용자 관점에서 이 기능이 필요한 이유는?"
**Header**: "사용자 스토리"
**Type**: Free text

**Prompt**: "As a [role], I want [feature] so that [benefit]"

### 3. [개발] Integration Points

**Question**: "이 기능은 어떤 기존 컴포넌트와 통합되나요?"
**Header**: "통합 지점"
**multiSelect**: true
**Options**: [Dynamically generated from codebase analysis]

**Note**: Use project analysis to discover existing components/modules

### 4. [개발] Pattern Following

**Question**: "기존 패턴을 따를까요, 새로운 패턴을 도입할까요?"
**Header**: "접근법"
**Options**:
- Follow existing patterns (recommended)
- Introduce new pattern (explain why)
- Hybrid approach

### 5. [개발] Breaking Changes Tolerance

**Question**: "Breaking changes가 허용되나요?"
**Header**: "Breaking Changes"
**Options**:
- No - maintain backward compatibility
- Yes - minor breaking changes OK
- Yes - major refactoring allowed
- Only in major version

### 6. [개발] Data Migration Needs

**Question**: "기존 데이터 마이그레이션이 필요한가요?"
**Header**: "데이터 마이그레이션"
**Options**:
- No - new feature only
- Yes - schema changes needed
- Yes - data transformation needed
- Not sure

### 7. [기획] Affected User Base

**Question**: "이 기능은 어떤 사용자에게 영향을 미치나요?"
**Header**: "영향 범위"
**Options**:
- All users
- Specific user roles
- New users only
- Opt-in feature

### 8. [개발] Dependencies

**Question**: "새로운 외부 라이브러리나 서비스가 필요한가요?"
**Header**: "의존성"
**Type**: Free text

### 9. [개발] Testing Approach

**Question**: "기존 테스트를 업데이트해야 하나요?"
**Header**: "테스트"
**multiSelect**: true
**Options**:
- Update existing tests
- Add new unit tests
- Add integration tests
- Add E2E tests
- No test changes

### 10. [개발] Deployment Strategy

**Question**: "배포 전략은?"
**Header**: "배포"
**Options**:
- Deploy with next release
- Feature flag (gradual rollout)
- Immediate deployment
- Canary deployment

### 11. [개발] Rollback Plan

**Question**: "문제 발생 시 롤백 계획이 필요한가요?"
**Header**: "롤백"
**Options**:
- Simple rollback (revert commit)
- Complex (migration rollback needed)
- Feature flag disable
- Not needed

### 12. [개발] Performance Impact

**Question**: "성능에 미치는 영향이 있나요?"
**Header**: "성능 영향"
**Options**:
- No impact expected
- Minor impact acceptable
- Needs optimization
- Performance improvement

### 13. [개발] Security Considerations

**Question**: "보안 관련 고려사항이 있나요?"
**Header**: "보안"
**multiSelect**: true
**Options**:
- Authentication changes
- Authorization changes
- Data encryption
- Input validation
- None

### 14. [기획] UI/UX Changes

**Question**: "UI/UX 변경이 필요한가요?"
**Header**: "UI/UX"
**Options**:
- No UI changes
- Minor UI updates
- New UI components
- Major redesign

### 15. [기획] Documentation Updates

**Question**: "어떤 문서를 업데이트해야 하나요?"
**Header**: "문서화"
**multiSelect**: true
**Options**:
- README
- API docs
- User guide
- Developer guide
- No updates needed

---

## Standard Interview Additional Questions (16-25번)

### 16. [기획] Version Target

**Question**: "어떤 버전에 포함될 계획인가요?"
**Header**: "버전"
**Type**: Free text

### 17. [개발] Code Location

**Question**: "코드를 어디에 추가할까요?"
**Header**: "코드 위치"
**Type**: Free text based on codebase structure

### 18. [개발] API Changes

**Question**: "기존 API를 변경해야 하나요?"
**Header**: "API 변경"
**Options**:
- New endpoints only
- Modify existing endpoints
- Remove endpoints
- No API changes

### 19. [개발] Database Schema Changes

**Question**: "데이터베이스 스키마 변경이 필요한가요?"
**Header**: "스키마 변경"
**Options**:
- New tables
- Add columns to existing tables
- Modify existing columns
- Remove columns/tables
- No schema changes

### 20. [개발] Backwards Compatibility

**Question**: "이전 버전과의 호환성을 유지해야 하나요?"
**Header**: "호환성"
**Options**:
- Full compatibility required
- Deprecation period allowed
- Breaking change acceptable

### 21. [개발] Migration Scripts

**Question**: "마이그레이션 스크립트가 필요한가요?"
**Header**: "마이그레이션"
**Type**: Free text if yes

### 22. [개발] Feature Flag Strategy

**Question**: "기능 플래그를 사용할까요?"
**Header**: "기능 플래그"
**Options**:
- Yes - gradual rollout
- Yes - A/B testing
- No - deploy to all

### 23. [개발] Monitoring Requirements

**Question**: "추가 모니터링이 필요한가요?"
**Header**: "모니터링"
**multiSelect**: true
**Options**:
- New metrics
- New alerts
- Dashboard updates
- Not needed

### 24. [개발] Load Testing

**Question**: "로드 테스트가 필요한가요?"
**Header**: "로드 테스트"
**Options**:
- Yes - critical feature
- Maybe - if time permits
- No

### 25. [개발] Code Review Process

**Question**: "특별한 코드 리뷰 요구사항이 있나요?"
**Header**: "코드 리뷰"
**Options**:
- Standard review
- Security review
- Architecture review
- All of above

---

## Detailed Interview Additional Questions (26-40번)

### 26. [기획] Business Rules

**Question**: "이 기능과 관련된 비즈니스 규칙이 있나요?"
**Header**: "비즈니스 규칙"
**Type**: Free text

**Prompt**: "예: 주문 금액 제한, 특정 조건에서만 활성화 등"

### 27. [기획] Edge Cases

**Question**: "예상되는 엣지케이스는 무엇인가요?"
**Header**: "엣지케이스"
**Type**: Free text

**Prompt**: "사용자가 예상치 못한 방식으로 사용할 수 있는 시나리오"

### 28. [기획] Error Scenarios

**Question**: "에러 상황에서 어떻게 처리해야 하나요?"
**Header**: "에러 처리"
**Type**: Free text

**Prompt**: "네트워크 오류, 데이터 불일치, 타임아웃 등"

### 29. [기획] Success Metrics

**Question**: "이 기능의 성공을 어떻게 측정할까요?"
**Header**: "성공 지표"
**Type**: Free text

### 30. [개발] Caching Implications

**Question**: "기존 캐시에 영향을 미치나요?"
**Header**: "캐시 영향"
**Options**:
- No cache impact
- Cache invalidation needed
- New cache entries
- Cache strategy redesign

### 31. [개발] Transaction Handling

**Question**: "트랜잭션 처리가 필요한가요?"
**Header**: "트랜잭션"
**Options**:
- Single operation (no transaction)
- Simple transaction
- Distributed transaction
- Saga pattern

### 32. [기획] User Feedback Flow

**Question**: "사용자에게 피드백을 어떻게 제공할까요?"
**Header**: "사용자 피드백"
**multiSelect**: true
**Options**:
- Success messages
- Error messages
- Loading indicators
- Progress tracking
- Notifications

### 33. [기획] Accessibility Requirements

**Question**: "접근성 요구사항이 있나요?"
**Header**: "접근성"
**Options**:
- WCAG 2.1 AA
- Screen reader support
- Keyboard navigation
- No specific requirements

### 34. [개발] Logging Strategy

**Question**: "로깅 전략은?"
**Header**: "로깅"
**multiSelect**: true
**Options**:
- Debug logs
- Audit logs
- Performance logs
- Error logs
- No new logging

### 35. [개발] API Response Format

**Question**: "API 응답 형식은?"
**Header**: "응답 형식"
**Options**:
- Follow existing format
- New format needed
- Pagination support
- Filtering support

### 36. [기획] Concurrent User Scenarios

**Question**: "동시 사용자 시나리오는?"
**Header**: "동시성"
**Type**: Free text

**Prompt**: "여러 사용자가 동시에 같은 데이터를 수정하는 경우"

### 37. [개발] Data Validation Rules

**Question**: "데이터 유효성 검사 규칙은?"
**Header**: "유효성 검사"
**Type**: Free text

### 38. [기획] Offline/Degraded Mode

**Question**: "오프라인이나 서비스 장애 시 동작은?"
**Header**: "오프라인 모드"
**Options**:
- Not applicable
- Graceful degradation
- Offline support
- Queue for later

### 39. [개발] Integration Testing Plan

**Question**: "통합 테스트 계획은?"
**Header**: "통합 테스트"
**Type**: Free text

### 40. [기획] Rollout Communication

**Question**: "사용자에게 새 기능을 어떻게 알릴까요?"
**Header**: "롤아웃 커뮤니케이션"
**Options**:
- In-app announcement
- Email notification
- Documentation update
- No announcement needed

---

# Refactoring Questions

## Quick Interview Questions (15개 - 모두 필수)

### 1. [기획] Current Problems

**Question**: "현재 코드의 주요 문제는 무엇인가요?"
**Header**: "문제점"
**multiSelect**: true
**Options**:
- Performance issues
- Hard to maintain
- Hard to test
- Poor scalability
- Security vulnerabilities
- Code duplication
- Poor architecture
- Other (specify)

### 2. [기획] Refactoring Goals

**Question**: "리팩토링의 주요 목표는?"
**Header**: "목표"
**multiSelect**: true
**Options**:
- Improve performance
- Improve maintainability
- Add testability
- Better architecture
- Reduce technical debt
- Enable new features
- Security hardening

### 3. [개발] Scope of Refactoring

**Question**: "리팩토링 범위는?"
**Header**: "범위"
**Options**:
- Single module/component
- Multiple related modules
- Entire layer (e.g., all controllers)
- Full system refactor
- Specific to [specify]

### 4. [개발] Breaking Changes Allowed

**Question**: "Breaking changes가 허용되나요?"
**Header**: "Breaking Changes"
**Options**:
- No - must maintain compatibility
- Yes - internal only
- Yes - external API can change
- Yes - major version bump

### 5. [개발] Backward Compatibility

**Question**: "하위 호환성을 유지해야 하나요?"
**Header**: "하위 호환성"
**Options**:
- Full compatibility required
- Deprecation period (specify duration)
- No compatibility needed

### 6. [개발] Performance Targets

**Question**: "성능 개선 목표가 있나요?"
**Header**: "성능 목표"
**Type**: Free text

**Prompts**:
- 현재 성능 지표는?
- 목표 성능 지표는?
- 어떤 메트릭을 개선하고 싶나요?

### 7. [개발] Testing Strategy

**Question**: "리팩토링 중 테스트 전략은?"
**Header**: "테스트"
**Options**:
- Keep all existing tests passing
- Rewrite tests
- Add missing tests first
- Test after refactoring

### 8. [개발] Migration Path

**Question**: "마이그레이션 경로는?"
**Header**: "마이그레이션"
**Options**:
- Big bang (all at once)
- Gradual (incremental)
- Parallel run (old + new)
- Feature flag toggle

### 9. [기획] Risk Tolerance

**Question**: "리팩토링 리스크 허용 수준은?"
**Header**: "리스크"
**Options**:
- Low risk only (safe refactoring)
- Medium risk acceptable
- High risk acceptable (major changes)

### 10. [기획] Timeline

**Question**: "리팩토링 완료 시점은?"
**Header**: "일정"
**Options**:
- ASAP
- Next sprint
- Next quarter
- Background work (no deadline)

### 11. [기획] User Impact

**Question**: "사용자에게 영향이 있나요?"
**Header**: "사용자 영향"
**Options**:
- No user-facing changes
- Performance improvement only
- UI/UX changes
- Downtime required

### 12. [개발] Rollback Strategy

**Question**: "문제 발생 시 롤백 전략은?"
**Header**: "롤백"
**Type**: Free text

### 13. [개발] Code Review Requirements

**Question**: "코드 리뷰 요구사항은?"
**Header**: "코드 리뷰"
**Options**:
- Standard review
- Architecture review required
- Multiple reviewers
- Pair programming

### 14. [기획] Documentation Updates

**Question**: "문서 업데이트가 필요한가요?"
**Header**: "문서화"
**multiSelect**: true
**Options**:
- Architecture docs
- API docs
- Developer guide
- Migration guide
- None

### 15. [기획] Success Metrics

**Question**: "리팩토링 성공 지표는?"
**Header**: "성공 지표"
**Type**: Free text

---

## Standard Interview Additional Questions (16-25번)

### 16. [개발] Current Architecture

**Question**: "현재 아키텍처를 설명해주세요"
**Header**: "현재 아키텍처"
**Type**: Free text

### 17. [개발] Target Architecture

**Question**: "목표 아키텍처는?"
**Header**: "목표 아키텍처"
**Type**: Free text

### 18. [개발] Dependencies to Update

**Question**: "업데이트해야 할 의존성이 있나요?"
**Header**: "의존성 업데이트"
**Type**: Free text

### 19. [개발] Code Smell Patterns

**Question**: "주요 코드 스멜 패턴은?"
**Header**: "코드 스멜"
**multiSelect**: true
**Options**:
- Long methods
- God classes
- Feature envy
- Data clumps
- Duplicate code
- Other

### 20. [개발] Refactoring Patterns to Apply

**Question**: "적용할 리팩토링 패턴은?"
**Header**: "리팩토링 패턴"
**multiSelect**: true
**Options**:
- Extract Method
- Extract Class
- Move Method
- Replace Conditional with Polymorphism
- Introduce Parameter Object
- Other

### 21. [기획] Stakeholder Approval

**Question**: "이해관계자 승인이 필요한가요?"
**Header**: "승인"
**Options**:
- Tech lead only
- Product owner
- Full team
- No approval needed

### 22. [개발] Database Changes

**Question**: "데이터베이스 변경이 필요한가요?"
**Header**: "DB 변경"
**Options**:
- No changes
- Schema optimization
- Index changes
- Query optimization

### 23. [개발] API Changes

**Question**: "API 변경이 필요한가요?"
**Header**: "API 변경"
**Options**:
- No changes
- Internal refactor only
- Backward compatible changes
- Breaking changes

### 24. [개발] Test Coverage Before

**Question**: "현재 테스트 커버리지는?"
**Header**: "현재 커버리지"
**Options**:
- No tests
- < 50%
- 50-80%
- > 80%

### 25. [기획] Team Involvement

**Question**: "팀원들의 참여 수준은?"
**Header**: "팀 참여"
**Options**:
- Solo work
- Pair programming
- Mob programming
- Distributed work

---

## Detailed Interview Additional Questions (26-40번)

### 26. [개발] Performance Profiling

**Question**: "성능 프로파일링을 했나요?"
**Header**: "프로파일링"
**Options**:
- Yes - CPU profiling
- Yes - Memory profiling
- Yes - Database profiling
- Not yet

### 27. [개발] Complexity Metrics

**Question**: "복잡도 메트릭을 측정했나요?"
**Header**: "복잡도"
**Type**: Free text

**Prompt**: "Cyclomatic complexity, Cognitive complexity 등"

### 28. [기획] Business Continuity

**Question**: "리팩토링 중 비즈니스 연속성은?"
**Header**: "연속성"
**Options**:
- Zero downtime required
- Maintenance window OK
- Can pause features
- Flexible

### 29. [개발] Strangler Fig Pattern

**Question**: "점진적 교체 패턴을 사용할까요?"
**Header**: "점진적 교체"
**Options**:
- Yes - Strangler Fig
- Yes - Branch by Abstraction
- No - Direct replacement
- Not applicable

### 30. [개발] Module Boundaries

**Question**: "모듈 경계를 재정의해야 하나요?"
**Header**: "모듈 경계"
**Options**:
- No changes
- Minor adjustments
- Major restructuring
- Complete redesign

### 31. [기획] Technical Debt Prioritization

**Question**: "기술 부채 우선순위는?"
**Header**: "기술 부채"
**Type**: Free text

**Prompt**: "가장 먼저 해결해야 할 기술 부채는?"

### 32. [개발] Error Handling Improvement

**Question**: "에러 처리를 개선해야 하나요?"
**Header**: "에러 처리"
**Options**:
- No changes needed
- Standardize error types
- Add error recovery
- Complete overhaul

### 33. [개발] Logging Improvement

**Question**: "로깅을 개선해야 하나요?"
**Header**: "로깅 개선"
**Options**:
- No changes
- Add structured logging
- Improve log levels
- Add tracing

### 34. [개발] Security Hardening

**Question**: "보안 강화가 필요한가요?"
**Header**: "보안 강화"
**multiSelect**: true
**Options**:
- Input validation
- Authentication
- Authorization
- Data encryption
- Not needed

### 35. [기획] Deprecation Strategy

**Question**: "기존 코드 deprecation 전략은?"
**Header**: "Deprecation"
**Options**:
- Immediate removal
- Deprecation warnings
- Parallel operation
- Not applicable

### 36. [개발] Monitoring Updates

**Question**: "모니터링을 업데이트해야 하나요?"
**Header**: "모니터링"
**Options**:
- No changes
- Add new metrics
- Update dashboards
- Complete redesign

### 37. [개발] Configuration Management

**Question**: "설정 관리를 개선해야 하나요?"
**Header**: "설정 관리"
**Options**:
- No changes
- Centralize configs
- Add validation
- Environment separation

### 38. [기획] Communication Plan

**Question**: "리팩토링 진행 상황 공유 계획은?"
**Header**: "커뮤니케이션"
**Options**:
- Daily standup
- Weekly updates
- Milestone reports
- No formal updates

### 39. [개발] Code Review Checklist

**Question**: "리팩토링 코드 리뷰 체크리스트가 있나요?"
**Header**: "리뷰 체크리스트"
**Options**:
- Yes - existing checklist
- Yes - create new one
- No - standard review
- Not needed

### 40. [기획] Post-Refactoring Validation

**Question**: "리팩토링 후 검증 계획은?"
**Header**: "사후 검증"
**multiSelect**: true
**Options**:
- Automated tests
- Manual testing
- Performance benchmarks
- User acceptance testing
- A/B testing

---

# AskUserQuestion Usage Examples

## Single Question Example

```javascript
AskUserQuestion({
  questions: [{
    question: "이 프로젝트의 주요 목적은 무엇인가요?",
    header: "목적",
    multiSelect: false,
    options: [
      {
        label: "웹 애플리케이션",
        description: "사용자 인터페이스가 있는 웹앱"
      },
      {
        label: "API 서비스",
        description: "백엔드 API만 제공"
      },
      {
        label: "라이브러리/패키지",
        description: "재사용 가능한 코드 라이브러리"
      }
    ]
  }]
})
```

## Multiple Questions in One Round

```javascript
AskUserQuestion({
  questions: [
    {
      question: "어떤 기술 스택을 사용하고 싶으신가요?",
      header: "기술 스택",
      multiSelect: true,
      options: [...]
    },
    {
      question: "데이터베이스는 무엇을 사용할까요?",
      header: "데이터베이스",
      multiSelect: false,
      options: [...]
    }
  ]
})
```

## Adaptive Question Selection (엄격 준수!)

Based on interview depth, project type, and question focus, select appropriate questions:

### 질문 개수 (절대 조건!)

| 깊이 | Greenfield | Brownfield | Refactoring |
|------|------------|------------|-------------|
| Quick | 15개 | 15개 | 15개 |
| Standard | 25개 | 25개 | 25개 |
| Detailed | 40개+ | 40개+ | 40개+ |

**질문 포커스에 따른 선택:**

### 기획 중심 (70% 기획 / 30% 개발)
- [기획] 태그 질문 우선 선택
- [개발] 태그는 필수적인 것만

### 개발 중심 (30% 기획 / 70% 개발)
- [개발] 태그 질문 우선 선택
- [기획] 태그는 핵심만

### 둘 다 (50% / 50% + 추가 질문)
- 모든 태그 균형있게
- Detailed = 50개 질문

### 질문 선택 매트릭스

**Quick Greenfield (15개)**:
- 기획 중심: 1, 8, 12, 13, 14, 15 + 개발 2, 3, 4, 5, 6, 7, 9, 10, 11
- 개발 중심: 2, 3, 4, 5, 6, 7, 9, 10, 11 + 기획 1, 8, 12, 13, 14, 15

**Standard Greenfield (25개)**: Questions 1-25
**Detailed Greenfield (40개+)**: Questions 1-55 중 40개 이상

**Quick Brownfield (15개)**: Questions 1-15 (Brownfield section)
**Standard Brownfield (25개)**: Questions 1-25 (Brownfield section)
**Detailed Brownfield (40개)**: Questions 1-40 (Brownfield section)

**Quick Refactoring (15개)**: Questions 1-15 (Refactoring section)
**Standard Refactoring (25개)**: Questions 1-25 (Refactoring section)
**Detailed Refactoring (40개)**: Questions 1-40 (Refactoring section)

---

## 중요 원칙

**절대 하지 말 것:**
- 질문 개수를 줄이기 (사용자가 "됐다"고 하기 전까지)
- "충분하다"고 판단해서 일찍 끝내기
- 비슷한 질문이라고 건너뛰기

**반드시 할 것:**
- 선택된 깊이의 질문 개수 채우기
- 포커스에 맞는 태그 비율 유지
- 라운드별로 질문 제시 (한 번에 3-4개)
