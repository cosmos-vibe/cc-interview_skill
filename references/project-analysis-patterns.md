# Project Analysis Patterns

Complete guide for detecting project state, technology stack, and conventions before conducting requirements interviews.

## Git Repository Analysis

### Checking Repository State

**Command**: `git status`

**Interpretations**:

```bash
# New/Empty Project
"fatal: not a git repository"
→ No git initialized yet

"No commits yet"
→ Git initialized but no commits
→ Brand new project

# Clean Project
"nothing to commit, working tree clean"
→ Stable state, good for new features
→ All changes committed

# Active Development
"Changes not staged for commit:"
"Untracked files:"
→ Active development in progress
→ Working tree has modifications
```

### Analyzing Commit History

**Command**: `git log --oneline -10`

**Interpretations**:

```bash
# No commits
"fatal: your current branch 'main' does not have any commits yet"
→ Empty repository

# Few commits (1-5)
→ Early-stage project
→ Recently started

# Many commits (20+)
→ Mature project
→ Established patterns likely exist

# Recent activity
→ Check commit dates
→ Active if commits within last week
→ Dormant if months old
```

### Checking Remote Configuration

**Command**: `git remote -v`

**Interpretations**:

```bash
# No remotes
→ Local-only project
→ Personal/experimental

# Has remote
origin  https://github.com/user/repo.git (fetch)
origin  https://github.com/user/repo.git (push)
→ Collaborative project
→ May have team conventions
```

### Identifying Main Branch

**Command**: `git branch -a`

**Common patterns**:
- `main` - Modern default
- `master` - Traditional default
- `develop` - Git-flow pattern
- Multiple branches → Established workflow

## Technology Stack Detection

### Node.js Projects

**Indicator files**:
```bash
package.json          # Primary indicator
package-lock.json     # npm lock file
yarn.lock            # Yarn lock file
pnpm-lock.yaml       # pnpm lock file
node_modules/        # Dependencies directory
```

**Detection strategy**:
```bash
# Check for package.json
Glob: "package.json"

# Read package.json to identify:
- "dependencies": Runtime dependencies
- "devDependencies": Dev tools
- "scripts": Common commands
- "type": "module" vs "commonjs"
```

**Framework identification** (from package.json):
- `"react"` → React application
- `"next"` → Next.js application
- `"vue"` → Vue.js application
- `"express"` → Express backend
- `"@nestjs/core"` → NestJS backend
- `"svelte"` → Svelte application

### Python Projects

**Indicator files**:
```bash
requirements.txt     # pip dependencies
setup.py            # Package setup
pyproject.toml      # Modern Python projects
Pipfile             # Pipenv projects
poetry.lock         # Poetry projects
__pycache__/        # Python cache
*.py                # Python source files
```

**Detection strategy**:
```bash
# Check for Python package files
Glob: "requirements.txt" OR "pyproject.toml" OR "setup.py"

# Read requirements.txt to identify:
- Django → "Django=="
- Flask → "Flask=="
- FastAPI → "fastapi"
- pytest → "pytest"
```

**Virtual environment indicators**:
- `venv/`, `.venv/`, `env/` → Virtual environment

### Go Projects

**Indicator files**:
```bash
go.mod              # Go modules file
go.sum              # Dependencies checksum
*.go                # Go source files
```

**Detection strategy**:
```bash
# Check for go.mod
Glob: "go.mod"

# Read go.mod to identify:
- Go version
- Module path
- Dependencies
```

**Common frameworks** (from go.mod):
- `gin-gonic/gin` → Gin web framework
- `labstack/echo` → Echo framework
- `gorilla/mux` → Gorilla router

### Rust Projects

**Indicator files**:
```bash
Cargo.toml          # Rust package manifest
Cargo.lock          # Dependencies lock
src/                # Source directory
target/             # Build output
```

**Detection strategy**:
```bash
# Check for Cargo.toml
Glob: "Cargo.toml"

# Read Cargo.toml to identify:
- Package name
- Version
- Dependencies
- Workspace structure
```

### Java/Kotlin Projects

**Indicator files**:
```bash
pom.xml             # Maven
build.gradle        # Gradle
build.gradle.kts    # Gradle Kotlin DSL
*.java, *.kt        # Source files
```

**Framework identification**:
- Spring Boot → `spring-boot-starter` in dependencies
- Micronaut → `micronaut-core`
- Quarkus → `quarkus-`

### Frontend Detection

**React**:
```json
{
  "dependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  }
}
```

**Vue**:
```json
{
  "dependencies": {
    "vue": "^3.0.0"
  }
}
```

**Angular**:
```json
{
  "dependencies": {
    "@angular/core": "^15.0.0"
  }
}
```

**Svelte**:
```json
{
  "devDependencies": {
    "svelte": "^3.0.0"
  }
}
```

**Next.js**:
```json
{
  "dependencies": {
    "next": "^13.0.0"
  }
}
```

## Directory Structure Analysis

### Common Project Structures

**Monorepo indicators**:
```
packages/
apps/
libs/
lerna.json
nx.json
pnpm-workspace.yaml
```

**Frontend project structure**:
```
src/
  components/    → Component-based architecture
  pages/         → Page-based routing
  routes/        → Route definitions
  assets/        → Static assets
  styles/        → Stylesheets
  utils/         → Utility functions
```

**Backend project structure**:
```
src/
  controllers/   → MVC pattern
  routes/        → Express-style
  models/        → Data models
  services/      → Service layer
  middleware/    → Express middleware
  api/           → API-first design
```

**Full-stack project structure**:
```
client/          → Frontend code
server/          → Backend code
shared/          → Shared code
api/             → API layer
```

### Detection Commands

**Find source directories**:
```bash
Glob: "src/**"
Glob: "lib/**"
Glob: "app/**"
```

**Find configuration files**:
```bash
Glob: "*.config.js"
Glob: "*.config.ts"
Glob: ".*rc"
Glob: ".*rc.json"
```

## Convention Discovery

### Import/Module Patterns

**ES6 imports** (modern JavaScript):
```bash
Grep: "^import .* from"
→ ES6 modules in use
```

**CommonJS** (traditional Node.js):
```bash
Grep: "^const .* = require\\("
→ CommonJS in use
```

**TypeScript**:
```bash
Glob: "*.ts" OR "*.tsx"
Glob: "tsconfig.json"
→ TypeScript project
```

### Code Style Detection

**Semicolons**:
```bash
Grep: ";$" in *.js files
→ Count lines ending with semicolons
→ High count = semicolon style
```

**Quotes**:
```bash
Grep: "'" vs "\""
→ Single vs double quotes preference
```

**Indentation**:
```bash
Check .editorconfig or .prettierrc
→ tabs vs spaces
→ indent size
```

### Testing Framework Detection

**JavaScript/TypeScript**:
```bash
# Check package.json devDependencies
"jest"           → Jest
"mocha"          → Mocha
"vitest"         → Vitest
"@testing-library" → React Testing Library
"cypress"        → Cypress (E2E)
"playwright"     → Playwright (E2E)
```

**Python**:
```bash
# Check requirements.txt or pyproject.toml
"pytest"         → pytest
"unittest"       → unittest (built-in)
```

**Test file patterns**:
```bash
Glob: "*.test.js"
Glob: "*.spec.ts"
Glob: "__tests__/**"
Glob: "tests/**"
```

### Linting and Formatting

**JavaScript/TypeScript**:
```bash
# Check for config files
.eslintrc.js
.prettierrc
.eslintignore
```

**Python**:
```bash
.pylintrc
.flake8
pyproject.toml (with [tool.black])
```

## Database Detection

### SQL Databases

**PostgreSQL indicators**:
```bash
# In package.json
"pg"             → Node.js PostgreSQL client
"psycopg2"       → Python PostgreSQL adapter

# Migration files
migrations/
*.sql
```

**MySQL indicators**:
```bash
"mysql2"         → Node.js MySQL client
"PyMySQL"        → Python MySQL client
```

**SQLite indicators**:
```bash
"better-sqlite3" → Node.js SQLite
"sqlite3"        → Python SQLite
*.db, *.sqlite
```

### NoSQL Databases

**MongoDB**:
```bash
"mongodb"        → Native driver
"mongoose"       → ODM
```

**Redis**:
```bash
"redis"          → Redis client
"ioredis"        → Alternative Redis client
```

### ORM Detection

**JavaScript/TypeScript**:
```bash
"prisma"         → Prisma ORM
"typeorm"        → TypeORM
"sequelize"      → Sequelize ORM
"drizzle-orm"    → Drizzle ORM
```

**Python**:
```bash
"sqlalchemy"     → SQLAlchemy ORM
"django"         → Django ORM (built-in)
```

**Check for schema files**:
```bash
Glob: "schema.prisma"    → Prisma
Glob: "models/*.py"      → Django models
Glob: "models/*.ts"      → TypeORM models
```

## Build Tool and Bundler Detection

### JavaScript/TypeScript

**Vite**:
```bash
"vite"
vite.config.js
vite.config.ts
```

**Webpack**:
```bash
"webpack"
webpack.config.js
```

**Rollup**:
```bash
"rollup"
rollup.config.js
```

**Parcel**:
```bash
"parcel"
.parcelrc
```

**esbuild**:
```bash
"esbuild"
```

### Package Managers

**Detect from lock files**:
```bash
package-lock.json → npm
yarn.lock        → Yarn
pnpm-lock.yaml   → pnpm
bun.lockb        → Bun
```

## Deployment and Infrastructure

### Containerization

**Docker**:
```bash
Dockerfile
docker-compose.yml
.dockerignore
```

**Kubernetes**:
```bash
k8s/
*.yaml in deployment configs
```

### CI/CD Detection

**GitHub Actions**:
```bash
.github/workflows/*.yml
```

**GitLab CI**:
```bash
.gitlab-ci.yml
```

**CircleCI**:
```bash
.circleci/config.yml
```

**Jenkins**:
```bash
Jenkinsfile
```

### Hosting Platform Indicators

**Vercel**:
```bash
vercel.json
.vercel/
```

**Netlify**:
```bash
netlify.toml
.netlify/
```

**Heroku**:
```bash
Procfile
app.json
```

**AWS**:
```bash
serverless.yml    → Serverless Framework
.aws/
```

## Environment Configuration

### Environment Variables

**Check for**:
```bash
.env
.env.example
.env.local
.env.development
.env.production
```

**Read .env.example** to understand required configuration:
```bash
Read: ".env.example"
→ Lists required environment variables
→ Shows expected configuration
```

## API and GraphQL Detection

### REST API

**Express routes**:
```bash
Grep: "app.get\\(|app.post\\(|app.put\\(|app.delete\\("
→ Express REST endpoints
```

**FastAPI routes**:
```bash
Grep: "@app.get\\(|@app.post\\("
→ FastAPI endpoints
```

### GraphQL

**Indicators**:
```bash
# In package.json
"apollo-server"
"@apollo/server"
"graphql"

# Schema files
Glob: "*.graphql"
Glob: "schema.gql"
```

## Documentation Detection

**README**:
```bash
README.md
README.rst
README.txt
```

**Documentation directories**:
```bash
docs/
documentation/
.github/
```

**API documentation**:
```bash
swagger.json      → Swagger/OpenAPI
openapi.yaml      → OpenAPI
```

## Project Maturity Assessment

### Early Stage Indicators
- Few commits (< 10)
- No tests
- No CI/CD
- No documentation
- Minimal dependencies

### Mature Project Indicators
- Many commits (100+)
- Test coverage
- CI/CD configured
- Comprehensive README
- Established patterns
- Multiple contributors

### Active vs Dormant

**Active**:
- Recent commits (within 2 weeks)
- Open pull requests
- Recent releases

**Dormant**:
- No commits in 6+ months
- No recent activity
- Outdated dependencies

## Analysis Workflow

### Complete Analysis Steps

1. **Git Analysis**:
   ```bash
   git status
   git log --oneline -10
   git remote -v
   git branch -a
   ```

2. **Technology Stack**:
   ```bash
   Glob: "package.json"
   Glob: "requirements.txt"
   Glob: "go.mod"
   Glob: "Cargo.toml"
   Glob: "pom.xml"
   ```

3. **Directory Structure**:
   ```bash
   Glob: "src/**"
   Glob: "lib/**"
   Glob: "tests/**"
   ```

4. **Configuration Files**:
   ```bash
   Read: "package.json"
   Read: "README.md"
   Glob: "*.config.*"
   ```

5. **Conventions**:
   ```bash
   Grep: "import .* from"
   Grep: "const .* = require"
   Glob: "*.test.*"
   Glob: "*.spec.*"
   ```

6. **Summary Generation**:
   Combine all findings into a concise summary for the user.

## Summary Template

After analysis, present findings:

```
프로젝트 분석 결과:

**타입**: [Greenfield/Brownfield/Refactoring]

**기술 스택**:
- 언어: [JavaScript/Python/Go/Rust/etc.]
- 프레임워크: [React/Vue/Express/Django/etc.]
- 데이터베이스: [PostgreSQL/MongoDB/etc.]
- 패키지 매니저: [npm/yarn/pnpm/pip/etc.]

**프로젝트 구조**:
- [src/, components/, etc.]

**컨벤션**:
- 모듈 시스템: [ES6/CommonJS]
- 테스트: [Jest/pytest/etc.]
- 스타일: [ESLint/Prettier/etc.]

**성숙도**: [초기/중간/성숙]
**활동 상태**: [활발/보통/휴면]

이 정보를 바탕으로 인터뷰를 진행하겠습니다.
```

Use this analysis to adapt interview questions to the project's specific context.
