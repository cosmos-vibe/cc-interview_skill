# Interview Skill for Claude Code

요구사항 인터뷰를 통해 상세한 스펙 문서를 생성하는 Claude Code 스킬입니다.

> "Slow down to speed up" - 구현 전 충분한 요구사항 수집으로 재작업을 줄이고 명확한 스펙을 확보합니다.

## 특징

- **3가지 프로젝트 타입 지원**: Greenfield, Brownfield, Refactoring
- **3단계 인터뷰 깊이**: Quick (15개), Standard (25개), Detailed (40개+)
- **질문 방향 선택**: 기획 중심 / 개발 중심 / 둘 다
- **자동 프로젝트 분석**: 기술 스택, 패턴, 컨벤션 자동 감지
- **스펙 문서 자동 생성**: `.claude/specs/YYYY-MM-DD-feature-name.md`

## 설치 방법

### 1. 스킬 폴더 복사

```bash
# Claude Code 스킬 디렉토리로 복사
cp -r interview ~/.claude/skills/
```

### 2. 디렉토리 구조 확인

```
~/.claude/skills/interview/
├── SKILL.md                              # 메인 스킬 정의
├── references/
│   ├── interview-questions.md            # 질문 뱅크 (135개+)
│   ├── spec-templates.md                 # 스펙 문서 템플릿
│   └── project-analysis-patterns.md      # 프로젝트 분석 패턴
└── examples/
    └── brownfield-feature.md             # 사용 예시
```

## 사용법

### 기본 사용

```
/interview 사용자 인증 기능을 추가하고 싶어
```

### 단계별 플로우

1. **목표 확인**: 이전 대화 맥락을 참고하거나 직접 질문
2. **인터뷰 깊이 선택**:
   - Quick (15개 질문, ~10분)
   - Standard (25개 질문, ~20분)
   - Detailed (40개+ 질문, ~40분)
3. **질문 방향 선택**:
   - 기획 중심: 비즈니스 로직, UX, 사용자 스토리 위주
   - 개발 중심: 기술 스택, 아키텍처, API 설계 위주
   - 둘 다: 균형있게 (질문 수 +25%)
4. **프로젝트 분석**: 자동으로 기술 스택, 패턴 감지
5. **인터뷰 진행**: 라운드별 질문 (한 번에 3-4개)
6. **스펙 문서 생성**: `.claude/specs/` 폴더에 저장

## 질문 뱅크

### Greenfield (새 프로젝트)
- 55개 질문
- 기술 스택, 아키텍처, MVP 범위, 성공 기준 등

### Brownfield (기능 추가)
- 40개 질문
- 통합 지점, Breaking changes, 마이그레이션, 롤백 계획 등

### Refactoring (리팩토링)
- 40개 질문
- 현재 문제점, 목표 아키텍처, 리스크, 테스트 전략 등

## 생성되는 스펙 문서

### 저장 위치
```
.claude/specs/2024-01-15-user-authentication.md
```

### 포함 내용
- 프로젝트 개요 및 목표
- 기능/비기능 요구사항
- 기술 스택 및 아키텍처
- 데이터 모델 및 API 설계
- 구현 계획 및 테스트 전략
- 보안 고려사항
- 배포 및 운영 계획

## 핵심 원칙

### 질문 개수는 협상 불가

| 깊이 | 질문 수 | 절대 조건 |
|------|---------|----------|
| Quick | 15개 | 14개 이하 금지 |
| Standard | 25개 | 24개 이하 금지 |
| Detailed | 40개+ | 39개 이하 금지 |

### 절대 하지 않는 것
- 질문이 충분하다고 판단해서 일찍 끝내기
- 비슷한 질문이라고 건너뛰기
- 사용자가 "됐다"고 하기 전에 인터뷰 종료

## 예시

### Brownfield 기능 추가 예시

```
User: /interview 사용자 인증 기능을 추가하고 싶어

Claude: 인터뷰 깊이를 선택해주세요.
[Quick] [Standard] [Detailed]

User: Standard

Claude: 질문 방향을 선택해주세요.
[기획 중심] [개발 중심] [둘 다]

User: 둘 다

Claude: 프로젝트 분석 결과...
(25개 질문 진행)

Claude: 스펙 문서가 생성되었습니다: .claude/specs/2024-01-15-user-authentication.md
```

## 커스터마이징

### 질문 추가/수정
`references/interview-questions.md` 파일에서 질문을 추가하거나 수정할 수 있습니다.

각 질문에는 `[기획]` 또는 `[개발]` 태그가 붙어있어 질문 방향에 따라 자동 선택됩니다.

### 템플릿 수정
`references/spec-templates.md` 파일에서 스펙 문서 템플릿을 수정할 수 있습니다.

## 요구사항

- Claude Code CLI
- Git (프로젝트 분석용)

## 라이선스

MIT License

## 기여

이슈와 PR을 환영합니다!

---

Made with Claude Code
