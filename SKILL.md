---
name: interview
description: This skill should be used when the user asks to "interview me", "gather requirements", "create a spec", "write specification", "spec-based development", mentions "/interview", or needs to conduct a requirements interview before implementation. (user)
location: user
version: 1.0.0
---

# Interview Skill for Spec-Based Development

## Purpose

Conduct comprehensive requirements interviews before implementation to create detailed specification documents. This skill implements the "slow down to speed up" philosophy—investing time in thorough requirements gathering reduces rework and ensures clear understanding before writing code.

## When to Use

Use this skill when:
- User provides `/interview [요구사항]` command with initial requirements
- User mentions needing to gather requirements or create specifications
- Starting a new feature, project, or refactoring that needs planning
- User wants to document requirements before implementation

## Core Process

The interview follows a 6-stage workflow:

### Stage 1: Initialize & Context Understanding

Parse the user's initial requirements from the command invocation:
```
/interview [요구사항]
```

**If no requirements provided or unclear:**
1. Check previous conversation context for hints about what user might want
2. Use AskUserQuestion to clarify:

**Question**: "어떤 것을 만들거나 개선하고 싶으신가요?"
**Header**: "목표"
**Type**: Free text (or provide suggestions based on context)

**If context suggests a goal**, confirm with user:
"이전 대화에서 [추론된 목표]에 대해 이야기하셨는데, 이것에 대한 스펙을 작성할까요?"

### Stage 2: Determine Interview Depth

Use AskUserQuestion to let the user choose interview depth:

**Question**: "요구사항 인터뷰를 얼마나 상세하게 진행할까요?"
**Header**: "인터뷰 깊이"
**Options**:
- Quick (15개 질문, ~10분, 핵심 스펙만)
- Standard (25개 질문, ~20분, 종합 스펙)
- Detailed (40개 질문, ~40분, 완전한 스펙 - 모든 엣지케이스 포함)

**CRITICAL: 질문 개수는 반드시 지켜야 함!**
- Quick 선택 시: 정확히 15개 질문
- Standard 선택 시: 정확히 25개 질문
- Detailed 선택 시: 정확히 40개 질문 (적어도 40개 이상)

사용자가 "과할 정도로 많이"를 원할 수 있음. Detailed 선택 시 절대 질문을 줄이지 말 것.

### Stage 2.5: Determine Question Focus

Use AskUserQuestion to understand user's background and preferred focus:

**Question**: "어떤 유형의 질문을 더 상세하게 받고 싶으신가요?"
**Header**: "질문 유형"
**Options**:
- 기획 중심 (비즈니스 로직, 사용자 경험, 기능 요구사항 위주)
- 개발 중심 (기술 스택, 아키텍처, 구현 세부사항 위주)
- 둘 다 (기획 + 개발 모두 상세하게)

**기획 중심 선택 시:**
- 사용자 스토리, 비즈니스 규칙, UX 플로우, 엣지케이스 시나리오에 집중
- 기술적 세부사항은 최소한만 질문

**개발 중심 선택 시:**
- 기술 스택, 아키텍처 패턴, API 설계, 성능 요구사항에 집중
- 비즈니스 로직은 핵심만 질문

**둘 다 선택 시:**
- 기획과 개발 질문을 균형있게 배분
- 질문 개수가 더 많아질 수 있음 (Detailed + 둘다 = 50개+)

### Stage 4: Project State Analysis

Analyze the current project to understand context before asking questions:

**Commands to run**:
```bash
git status                    # Repository state
git log --oneline -10         # Recent activity
git remote -v                 # Remote configuration
```

**Files to check**:
- Use Glob to find: `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, etc.
- Use Read to examine: `README.md`, `package.json`
- Use Grep to search for: import patterns, component structure

**Determine project type**:
- **Greenfield**: Empty/minimal directory, no package files, fresh git repo
- **Brownfield**: Existing codebase, package manager files, active git history
- **Refactoring**: Existing code with improvement requirements

**Present analysis summary**:
```
"프로젝트 분석 결과:
- 타입: [Greenfield/Brownfield/Refactoring]
- 기술 스택: [detected technologies]
- 패턴: [discovered patterns]
- 컨벤션: [identified conventions]"
```

For detailed project analysis patterns, see `references/project-analysis-patterns.md`.

### Stage 5: Adaptive Interview

Conduct interview using AskUserQuestion, adapting questions based on:
- Project type (Greenfield/Brownfield/Refactoring)
- Interview depth (Quick/Standard/Detailed)
- Question focus (기획 중심/개발 중심/둘 다)
- Initial requirements

**CRITICAL: 질문 개수 엄격 준수!**

| 깊이 | 질문 수 | 절대 조건 |
|------|---------|----------|
| Quick | 15개 | 14개 이하 금지 |
| Standard | 25개 | 24개 이하 금지 |
| Detailed | 40개 | 39개 이하 금지, 더 많으면 OK |

**질문 배분 (Question Focus에 따라):**

**기획 중심:**
- 70% 기획 질문 (비즈니스 로직, UX, 사용자 스토리)
- 30% 개발 질문 (최소한의 기술 결정)

**개발 중심:**
- 30% 기획 질문 (핵심 요구사항만)
- 70% 개발 질문 (기술 스택, 아키텍처, API)

**둘 다:**
- 50% 기획 질문
- 50% 개발 질문
- 질문 개수 +25% 추가 (Detailed = 50개)

**Question organization (Detailed 40개 기준):**
- **Round 1** (5 questions): 핵심 목표 및 사용자 정의
- **Round 2** (5 questions): 핵심 기능 요구사항
- **Round 3** (5 questions): 기술 스택 및 아키텍처
- **Round 4** (5 questions): 데이터 모델 및 API 설계
- **Round 5** (5 questions): 보안 및 인증
- **Round 6** (5 questions): UI/UX 및 사용자 경험
- **Round 7** (5 questions): 테스트 및 배포
- **Round 8** (5 questions): 엣지케이스 및 에러 처리

**Question categories** (기획/개발 태그로 구분):
- [기획] 사용자 스토리 및 페르소나
- [기획] 비즈니스 규칙 및 제약조건
- [기획] 사용자 플로우 및 시나리오
- [기획] 엣지케이스 및 예외 상황
- [개발] 기술 스택 선택
- [개발] 아키텍처 패턴
- [개발] API 설계
- [개발] 데이터베이스 설계
- [개발] 성능 및 확장성
- [개발] 보안 및 인증
- [개발] 테스트 전략
- [개발] 배포 및 인프라

**절대 하지 말 것:**
- 질문이 충분하다고 판단해서 일찍 끝내기
- 비슷한 질문이라고 건너뛰기
- 사용자가 "됐다"고 하기 전에 인터뷰 종료

Continue asking questions until the selected depth is reached. For the complete question bank organized by scenario, depth, and focus, see `references/interview-questions.md`.

### Stage 6: Generate Spec Document

After completing the interview:

1. **Summarize collected information** and show to user for confirmation

2. **Select appropriate template**:
   - Greenfield projects → Greenfield project spec template
   - Brownfield features → Feature addition spec template
   - Refactoring → Refactoring spec template

3. **Generate spec document**:
   - **Location**: Always save to `.claude/specs/` directory
   - **Filename**: `YYYY-MM-DD-feature-name.md` (e.g., `2026-01-05-user-authentication.md`)
   - **Content**: Fill chosen template with interview responses

4. **Create directory if needed**:
```bash
mkdir -p .claude/specs
```

5. **Save using Write tool**

6. **Confirm completion**:
```
"스펙 문서가 생성되었습니다: .claude/specs/2026-01-05-[feature-name].md

다음 단계:
1. 스펙 문서를 검토하고 필요시 수정
2. 팀원과 공유하여 피드백 수집
3. 승인 후 구현 시작

구현을 시작하려면 말씀해주세요!"
```

For complete spec templates, see `references/spec-templates.md`.

## Project State Detection

### Greenfield Indicators
- Empty or minimal directory
- No package manager files (package.json, requirements.txt, etc.)
- No existing source code
- Fresh git repository or no git repository

### Brownfield Indicators
- Existing codebase with source files
- Package manager files present
- Active git history with commits
- Established directory structure

### Analysis Checklist
1. Run `git status` to check repository state
2. Use Glob to find key files: `package.json`, `*.py`, `*.go`, `*.rs`
3. Use Grep to search for existing patterns
4. Read README.md if present for project context

For comprehensive analysis patterns, see `references/project-analysis-patterns.md`.

## Interview Question Strategy

### Greenfield Projects
Focus on:
- Project purpose and goals
- Target users/audience
- Technology preferences
- Architecture approach
- Success criteria

### Brownfield Projects
Focus on:
- Feature description
- Integration points with existing code
- Existing patterns to follow
- Breaking changes tolerance
- Migration considerations

### Refactoring
Focus on:
- Current pain points
- Desired improvements
- Breaking change tolerance
- Performance targets
- Backward compatibility

For complete question banks by scenario, see `references/interview-questions.md`.

## Spec Document Organization

### Consistent Location
All spec documents save to: `.claude/specs/`

Create the directory if it doesn't exist:
```bash
mkdir -p .claude/specs
```

### Naming Convention
Format: `YYYY-MM-DD-feature-name.md`

**Rules**:
- Use current date in YYYY-MM-DD format
- Feature name: lowercase-with-hyphens
- Descriptive but concise
- No version numbers in filename (use frontmatter instead)

**Examples**:
- ✅ `2026-01-05-user-authentication.md`
- ✅ `2026-01-05-api-performance-refactor.md`
- ✅ `2026-01-05-payment-integration.md`
- ❌ `2026-1-5-Feature.md` (inconsistent date, poor name)
- ❌ `user-auth-v1.md` (no date)

### Benefits
- Chronological ordering by date
- Easy to find by feature name
- Consistent structure across all specs
- Clear creation timeline

## Required Tools

This skill uses:
- **AskUserQuestion**: For interactive interview rounds
- **Read**: To analyze existing project files
- **Glob**: To discover project structure and files
- **Grep**: To find existing patterns in code
- **Bash**: For git commands (read-only: status, log, remote)
- **Write**: To create spec documents

## Additional Resources

### Reference Files

For detailed guidance, consult:
- **`references/project-analysis-patterns.md`** - Complete project detection logic, technology stack identification, and convention discovery patterns
- **`references/interview-questions.md`** - Comprehensive question bank organized by scenario (Greenfield/Brownfield/Refactoring) and depth (Quick/Standard/Detailed)
- **`references/spec-templates.md`** - Spec document templates for all scenarios with complete structure and examples

### Example Files

Working examples in `examples/`:
- **`examples/greenfield-interview.md`** - Complete greenfield project interview flow
- **`examples/brownfield-feature.md`** - Adding feature to existing project example
- **`examples/refactoring-interview.md`** - Refactoring interview example

## Key Principles

### Progressive Questioning
Start with core questions, progressively dive deeper based on:
- Interview depth selected by user
- Project complexity discovered during analysis
- Unclear or ambiguous areas that need clarification

### Adaptive Behavior
Adjust questions based on:
- **Project type**: Different question sets for Greenfield vs Brownfield vs Refactoring
- **Depth level**: More questions for Detailed, focused questions for Quick
- **User responses**: Follow-up questions based on previous answers

### Consistent Output
All specs follow:
- Same location: `.claude/specs/`
- Same naming: `YYYY-MM-DD-feature-name.md`
- Same structure: Templates from `references/spec-templates.md`

## Success Criteria

A successful interview achieves:
- ✅ Clear understanding of requirements before implementation
- ✅ Documented decisions and trade-offs
- ✅ Comprehensive spec covering all aspects
- ✅ Consistent, discoverable documentation
- ✅ Reduced ambiguity and assumptions
- ✅ Better alignment between user intent and implementation

## Implementation Workflow Summary

1. **Parse** user's initial requirement from `/interview [요구사항]` (이전 맥락 참고)
2. **Ask** user to select interview depth (Quick 15개/Standard 25개/Detailed 40개+)
3. **Ask** user to select question focus (기획 중심/개발 중심/둘 다)
4. **Analyze** current project state automatically
5. **Conduct** adaptive interview - **질문 개수 반드시 지킬 것!**
6. **Generate** spec document in `.claude/specs/YYYY-MM-DD-feature-name.md`
7. **Confirm** completion and suggest next steps

**핵심 원칙:**
- 질문 개수는 협상 불가 (Detailed = 40개 이상)
- 사용자가 "됐다"고 하기 전까지 계속
- 기획/개발 포커스에 따라 질문 유형 조절

Focus on thorough requirements gathering to minimize rework and ensure clear, implementable specifications.
