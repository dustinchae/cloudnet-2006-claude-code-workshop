# [Claude Code Deep Dive] Ch2. Agents & Subagents — 격리된 전문가에게 일을 맡기는 법

> Claude Code Deep Dive Workshop의 Chapter 2 (Agents & Subagents)를 개인적으로 스터디하고 정리한 노트입니다.

---

## 목차

1. [Subagent란 — 왜 필요한가](#1-subagent란--왜-필요한가)
2. [비용과 지연의 트레이드오프](#2-비용과-지연의-트레이드오프)
3. [Subagent 정의 방법](#3-subagent-정의-방법)
4. [Task 도구와 디스패치](#4-task-도구와-디스패치)
5. [실전 패턴 ① Code Reviewer](#5-실전-패턴--code-reviewer)
6. [실전 패턴 ② Test Writer](#6-실전-패턴--test-writer)
7. [실전 패턴 ③ Security Scanner](#7-실전-패턴--security-scanner)
8. [실전 패턴 ④ Docs Writer](#8-실전-패턴--docs-writer)
9. [실전 패턴 ⑤ Migration Bot](#9-실전-패턴--migration-bot)
10. [실습 랩 4개 — 따라하기](#10-실습-랩-4개--따라하기)
11. [FAQ](#11-faq)

---

## 1. Subagent란 — 왜 필요한가

Subagent를 한 문장으로 요약하면 이렇다.

> **"무겁고 지저분한 작업은 격리된 다른 일꾼에게 맡기고, 결과 요약만 돌려받는다."**

핵심 동기는 **메인 대화의 컨텍스트 윈도우 보호**다. 메인 에이전트는 자신의 200K 토큰 윈도우에 사용자와의 대화와 작업의 큰 그림을 담는다. Subagent를 호출하면 **별도의 200K 윈도우가 새로 생성**되고, 파일 100개 분석 같은 수십만 토큰짜리 작업이 전부 그쪽에서 일어난다. 끝나면 요약만 메인으로 돌아온다.

워크샵 슬라이드의 컨텍스트 모델 원본이 직관적이라 그대로 옮긴다.

```
Main Agent Context (200K tokens)
┌─────────────────────────────────────────────┐
│ User: 이 코드베이스의 보안 취약점을 점검해 줘 │
│ Main: 분석을 시작하겠습니다.                 │
│ Main: → Task(security-scanner, ...)         │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │ Subagent Context (별도 200K)        │   │
│  │ - 시스템 프롬프트 (security 전문)    │   │
│  │ - 파일 100개 분석 (수십만 토큰)      │   │
│  │ - 분석 종료 후 요약만 반환           │   │
│  └──────────────────────────────────────┘   │
│                                              │
│ Main: 결과 요약: 5건의 high severity 발견.   │
│ User: 첫 번째 항목을 자세히 설명해 줘        │
└─────────────────────────────────────────────┘
```

```mermaid
flowchart TB
    subgraph MAIN["메인 에이전트 컨텍스트 (200K)"]
        U["User: 이 코드베이스의 보안 취약점을 점검해 줘"]
        M1["Main: Task(security-scanner, ...) 호출"]
        M2["Main: '요약: high severity 5건 발견'"]
        U2["User: 첫 번째 항목을 자세히 설명해 줘"]
        U --> M1 --> M2 --> U2
    end

    subgraph SUB["Subagent 컨텍스트 (별도 200K)"]
        S1["보안 전문 시스템 프롬프트"]
        S2["파일 100개 분석<br/>(수십만 토큰 소비)"]
        S3["분석 종료 → 요약만 반환"]
        S1 --> S2 --> S3
    end

    M1 -.->|"위임"| S1
    S3 -.->|"요약만"| M2
```

Subagent의 특징은 4개 키워드로 정리된다.

| 키워드 | 의미 |
|---|---|
| **ISOLATED** | 자체 컨텍스트 윈도우 — 메인을 오염시키지 않음 |
| **FOCUSED** | 역할 특화 시스템 프롬프트 — 한 가지 일에 집중 |
| **SCOPED** | 제한된 도구 권한 — 권한이 곧 안전 경계 |
| **SUMMARY** | 수십 번의 도구 호출 결과를 한 덩이 요약으로 반환 |

---

## 2. 비용과 지연의 트레이드오프

병렬화는 공짜가 아니다. 워크샵의 계산 예시가 매우 현실적이다.

```
# 단일 에이전트
보안 검사 (Sonnet) → 50K input + 5K output → 약 $0.23, 60초

# Subagent 위임 시 (3개 병렬)
Main (Sonnet)
  ├─ security-scanner (Opus)   50K + 5K → $1.13, 80초
  ├─ docs-writer (Sonnet)      30K + 8K → $0.21, 40초
  └─ test-extender (Sonnet)    40K + 10K → $0.27, 50초

총 비용: $1.61 (vs 단일 $0.23, 약 7배)
총 시간: max(80, 40, 50) = 80초 (병렬, vs 순차 170초)

# 트레이드오프
+ 시간 단축 (170s → 80s, -53%)
+ 작업별 모델 최적화 가능
- 비용 증가 (7배)
- 메인 컨텍스트 보존 가치 별도
```

```mermaid
flowchart LR
    subgraph GAIN["얻는 것"]
        T["시간 단축<br/>170s → 80s"]
        O["작업별 모델 최적화<br/>보안=Opus · 마이그레이션=Haiku"]
        C["메인 컨텍스트 보존"]
    end
    subgraph COST["치르는 것"]
        M["비용 증가 (예시 기준 약 7배)<br/>각 에이전트가 독립 토큰 소비"]
    end
    GAIN <-->|"트레이드오프"| COST
```

> 교훈: **Opus가 비용 주범**이다. 정말 심층 추론이 필요한 작업(보안 분석 등)에만 쓰고, 병렬 실행 시 `/cost`로 추적하는 습관이 필수다.

---

## 3. Subagent 정의 방법

### 3-1. 저장 위치 — 두 계층

```
# 1. 프로젝트 수준 (팀 공유, Git 커밋 대상)
your-project/
├── .claude/
│   ├── agents/
│   │   ├── code-reviewer.md      ← Subagent 정의 파일
│   │   ├── test-writer.md
│   │   ├── docs-writer.md
│   │   └── security-scanner.md
│   ├── settings.json
│   └── CLAUDE.md
└── src/

# 2. 사용자 수준 (개인 전역, 모든 프로젝트에서 사용)
~/.claude/
└── agents/
    ├── my-personal-helper.md
    └── language-translator.md

# 3. 파일 형식: 항상 .md (Markdown with YAML frontmatter)
```

같은 이름이 양쪽에 있으면 **프로젝트 수준이 우선**한다. `.claude/agents/`를 Git에 커밋하면 에이전트 자체도 PR 리뷰로 품질 관리할 수 있다.

### 3-2. 파일 구조 — YAML frontmatter + 시스템 프롬프트

```markdown
---
name: code-reviewer
description: PR diff를 검토하고 개선 사항을 제안하는 시니어 리뷰어
tools: Read, Grep, Glob, Bash(git diff:*)
model: claude-sonnet-4-5
---

여기서부터는 시스템 프롬프트 본문입니다.
당신은 시니어 코드 리뷰어입니다.
주어진 코드 변경을 다음 관점에서 검토하세요.
- 가독성
- 안전성
- 성능
- 테스트 커버리지
```

| 필드 | 역할 |
|---|---|
| `name` | 에이전트 고유 이름 (호출 시 사용) |
| `description` | **자동 디스패치의 판단 근거** — 가장 중요 |
| `tools` | 사용 가능한 도구 화이트리스트 |
| `model` | 사용할 모델 (sonnet / opus / haiku) |

### 3-3. description — 자동 위임의 성패를 가른다

메인은 사용자 요청을 받으면 **모든 에이전트의 description을 검토해 가장 적합한 것을 고른다.** 그래서 description이 모호하면 잘못된 디스패치가 일어난다.

```yaml
# ✅ 좋은 description — 구체적 + 사용 시점 명시
description: |
  PR diff를 검토하고 가독성, 안전성, 성능 관점에서 개선 사항을 제안.
  사용 시점: 코드 리뷰가 필요하다고 사용자가 명시하거나 git diff 검토 시.

# ❌ 나쁜 description — 모호함
description: 코드를 분석하는 도우미

# ❌❌ 더 나쁜 description — 너무 광범위
description: 모든 개발 작업을 도와주는 만능 에이전트
```

실제로 잘못된 디스패치가 어떻게 일어나는지 워크샵 예시로 확인해 보자. 사용자가 **"이 PR의 보안 이슈를 점검해 줘"**라고 요청한 상황이다.

```
# ❌ 모호한 description (잘못된 디스패치 위험)
agent A:  description: 코드 관련 분석을 수행합니다.
agent B:  description: 코드 검사를 도와줍니다.
→ 메인이 어떤 걸 골라야 할지 모름

# ✅ 명확한 description
agent A:  description: |
  PR diff를 가독성, 명명 규칙, 잠재 버그 관점에서 검토.
  사용 시점: 일반 코드 리뷰가 필요한 경우.

agent B:  description: |
  코드와 의존성을 보안 취약점(injection, XSS, secrets) 관점에서 분석.
  사용 시점: 보안 이슈 점검이 필요한 경우.
→ 메인이 "보안" 키워드를 보고 agent B를 정확히 선택
```

실전 요령: *무엇을* 하는지 + *언제* 발동해야 하는지("Use proactively after writing code" 식의 트리거 조건)를 반드시 함께 쓴다.

### 3-4. tools — 최소 권한 원칙을 에이전트 단위로

```yaml
# 1. 도구 이름만 (해당 도구 전체 허용)
tools: Read, Grep, Glob, Edit, Write

# 2. Bash는 명령 패턴으로 좁히기
tools: Read, Bash(npm test:*), Bash(git diff:*), Bash(git status)

# 3. 패턴 와일드카드 (경로 제한)
tools: Read(**/*.md), Edit(docs/**)

# 4. 생략 → 메인의 모든 도구 상속 (⚠️ 위험, 지양)

# 5. 빈 문자열 → 도구 없음 (분석·추론 전용 에이전트)
tools: ""
```

### 3-5. 권한 상속 — settings.json과의 교집합

에이전트의 `tools` 필드가 전부가 아니다. **settings.json의 전역 권한 정책과 교집합으로 적용**된다. 한쪽이라도 막으면 차단 — 이중 안전장치다.

```json
// 1. settings.json (프로젝트 전역 권한)
{
  "permissions": {
    "allow": ["Read(**)", "Bash(npm test:*)"],
    "ask":   ["Edit(**)", "Write(**)"],
    "deny":  ["Bash(rm -rf:*)"]
  }
}
```

```yaml
# 2. Subagent의 tools 필드 (해당 에이전트만의 제한)
tools: Read, Edit, Bash(npm test:*)
```

```
# 3. 실제 적용 (교집합)
- Read       → allow (자동 허용)
- Edit       → ask  (사용자 확인 필요)
- Bash(npm)  → allow
- Bash(rm)   → deny (Subagent가 시도해도 차단)
```

```mermaid
flowchart TD
    REQ["Subagent의 도구 호출 시도"] --> Q1{"에이전트 tools<br/>필드에 있는가?"}
    Q1 -->|"없음"| DENY1["❌ 거부"]
    Q1 -->|"있음"| Q2{"settings.json<br/>권한 정책은?"}
    Q2 -->|"allow"| RUN["✅ 자동 실행"]
    Q2 -->|"ask"| ASK["🙋 사용자 확인 후 실행"]
    Q2 -->|"deny"| DENY2["❌ 차단<br/>(예: rm -rf)"]
```

> 주의: 에이전트 정의를 수정해도 **기존 세션에는 반영되지 않는다.** `/clear`나 재시작으로 새 인스턴스를 띄워야 한다.

---

## 4. Task 도구와 디스패치

### 4-1. Task — Subagent를 부르는 유일한 통로

```python
# Task 호출 형식 (메인의 tool_use 블록)
Task(
  subagent_type="code-reviewer",            # 에이전트의 name
  description="Review the recent commit",   # 로그/UI용 짧은 라벨
  prompt="""
  최근 커밋 ${SHA}의 변경사항을 검토해 주세요.
  특히 인증 관련 변경에 주목하세요.

  관련 파일:
  - src/auth/middleware.js
  - src/auth/jwt.js
  """
)

# 반환 형식 (Subagent의 결과)
{ "summary": "...", "issues": [...], "tokens_used": 5234 }
```

에이전트의 시스템 프롬프트는 자동 적용되므로 `prompt`에는 **작업 컨텍스트만** 담으면 된다.

### 4-2. 컨텍스트 전달 — Subagent는 아무것도 모른다

가장 많이 실수하는 부분. **Subagent는 메인의 대화 이력을 자동으로 받지 않는다.** "처음 일을 시작하는 사람"이라고 생각하고 필요한 정보를 prompt에 전부 담아야 한다.

```python
# ✅ 좋은 예 — 작업 목표 + 변경 요약 + 관련 파일 + diff + 주의사항
Task(
  subagent_type="code-reviewer",
  prompt=f"""
  작업: 다음 PR diff를 검토해 주세요.

  변경 요약: 사용자 인증 미들웨어에 JWT 검증 추가
  관련 파일: src/auth/middleware.js, tests/auth.test.js

  PR diff:
  {diff_content}

  특별 주의 사항: HS256 vs RS256 알고리즘 선택 적절성
  """
)

# ❌ 피해야 할 예 — Subagent는 어떤 PR인지 알 길이 없다
Task(subagent_type="code-reviewer", prompt="PR 리뷰해 줘")
```

### 4-3. 자동 디스패치 — 실제 세션 로그

```mermaid
sequenceDiagram
    participant U as 사용자
    participant M as 메인 에이전트
    participant D as description 매칭
    participant S as security-scanner

    U->>M: "최근 PR의 보안 이슈를 점검해 줘"
    M->>D: 등록된 모든 에이전트의 description 검토
    D-->>M: "보안" 키워드 → security-scanner 선택
    M->>S: Task(security-scanner, "PR diff + 의존성")
    S->>S: 격리된 컨텍스트에서 분석
    S-->>M: 요약 반환
    M-->>U: "security-scanner 결과: ..." (호출 사실 투명 안내)
```

워크샵의 실전 대화 로그. 메인이 두 개의 키워드("보안", "테스트")를 인식하고 **알아서 2개 에이전트를 병렬 호출**하는 장면이다.

```
> 어제 머지된 PR #234의 보안과 테스트를 한 번에 점검해 줘.

[메인] 보안과 테스트를 동시에 점검하겠습니다.
       2개의 Subagent를 병렬로 호출합니다.

       → Task(security-scanner, "PR #234 diff and dependencies")
       → Task(test-writer, "PR #234 changed functions coverage")

[보안 ] 분석 중... 의존성 3개에 알려진 CVE 발견. 자세히 확인 중.

[테스트] 분석 중... 변경된 5개 함수 중 2개가 테스트 누락.

[메인]   결과 종합:
         보안: 의존성 3건 (CVE-2024-1234 등). 패치 권장.
         테스트: 누락 2건. 추가 작성 가능. 진행하시겠어요?

> 네, 진행해 주세요.
```

### 4-4. 명시적 호출 — 3가지 방법과 실제 로그

명시적 호출이 자동 디스패치보다 **우선**한다. 예측 가능한 동작이 필요할 때 사용한다.

```bash
# 방법 1: 자연어로 지정
> code-reviewer 에이전트를 사용해서 이 PR을 검토해 줘.
> security-scanner로 의존성 취약점을 검사해 줘.

# 방법 2: /agents 슬래시 명령으로 목록 확인 후 선택
> /agents
Available agents:
  - code-reviewer
  - test-writer
  - security-scanner
  - docs-writer

# 방법 3: 메인 프롬프트에서 직접 지시
> [Use code-reviewer subagent]
> 최근 commit을 리뷰해 줘.
```

명시적 호출의 실전 세션 로그 — `/agents`로 확인하고 docs-writer를 지정 호출하는 흐름:

```
> /agents
Available agents:
  - code-reviewer    : PR 코드 리뷰 (Sonnet)
  - security-scanner : 보안 분석 (Opus)
  - test-writer      : 테스트 작성 (Sonnet)
  - docs-writer      : 문서 작성 (Sonnet)
  - migration-bot    : 일괄 변경 (Haiku)

> docs-writer를 사용해서 src/api/users.js의 API 문서를 작성해 줘.

[메인]   docs-writer 에이전트를 호출합니다.
         → Task(docs-writer, "Generate API doc for src/api/users.js")

[docs ]  src/api/users.js 분석 중...
         5개 엔드포인트 식별: GET, POST, PUT, DELETE, PATCH /users
         OpenAPI 스타일 마크다운 작성 중...
         docs/api/users.md 생성 완료.

[메인]   문서 작성 완료: docs/api/users.md (5 endpoints documented).
         미리보기를 원하시면 보여드릴 수 있습니다.
```

### 4-5. 병렬 호출 — 시간은 max(), 비용은 sum()

```
# 사용자 요청
> 이 PR을 전반적으로 점검해 줘. 리뷰, 보안, 테스트 추가까지.

# 메인의 응답 (3개 Task를 한 번에 발행)
Task(subagent_type="code-reviewer",     prompt="...PR diff...")
Task(subagent_type="security-scanner",  prompt="...PR files...")
Task(subagent_type="test-writer",       prompt="...changed funcs...")

# 실행 (병렬)
  code-reviewer:    45초 → 8개 이슈 발견
  security-scanner: 60초 → 2개 high severity 발견
  test-writer:      50초 → 4개 테스트 추가

총 소요 시간: max(45, 60, 50) = 60초    (직렬이면 155초, -61%)

# 메인이 3개 결과를 통합해 사용자에게 보고
"전체 검토 완료: 코드 이슈 8건, 보안 이슈 2건, 신규 테스트 4개."
```

```mermaid
gantt
    dateFormat X
    axisFormat %S
    title 병렬 실행 타임라인 (총 60초, 직렬 대비 -61%)
    section 병렬 실행
    code-reviewer (45s)     :a1, 0, 45s
    security-scanner (60s)  :a2, 0, 60s
    test-writer (50s)       :a3, 0, 50s
```

### 4-6. 비용 추적 — /cost 실제 출력

`/cost`는 **에이전트별로 분리된 비용 내역**을 보여준다. Opus를 쓴 에이전트가 어디인지 바로 드러난다.

```
> /cost
Current session cost: $2.34

Breakdown:
  Main agent (Sonnet):       $0.45 (12K in, 8K out)
  code-reviewer (Sonnet):    $0.32 (45K in, 5K out)
  security-scanner (Opus):   $1.41 (38K in, 6K out)   ← 비용 주범
  test-writer (Sonnet):      $0.16 (22K in, 4K out)

Total tokens: 153K
Total time: 4m 32s
```

자동 알람도 걸어둘 수 있다:

```json
// settings.json
{
  "cost_alerts": {
    "session_max": 5.00,
    "daily_max":   50.00
  }
}
```

---

## 5. 실전 패턴 ① Code Reviewer

다섯 가지 실전 패턴의 공통 골격은 같다: **정의 파일 → 대화형/헤드리스/CI 세 가지 호출 방식**. 패턴별로 tools와 model 선택이 어떻게 달라지는지가 관전 포인트다.

```mermaid
flowchart LR
    subgraph P["실전 패턴 5종 — tools · model 선택이 핵심"]
        R["① code-reviewer<br/>읽기 전용 · Sonnet"]
        T["② test-writer<br/>쓰기+실행 · Sonnet"]
        S["③ security-scanner<br/>읽기+audit · Opus"]
        D["④ docs-writer<br/>쓰기 · Sonnet"]
        M["⑤ migration-bot<br/>패턴 치환 · Haiku"]
    end
```

### 5-1. 정의 파일 (실무 투입 가능 수준)

```markdown
---
name: code-reviewer
description: |
  PR diff와 변경된 파일을 검토하여 가독성, 안전성, 성능,
  테스트 커버리지 관점에서 구체적인 개선 사항을 제안합니다.
  사용 시점: 코드 리뷰가 필요한 경우, git diff 분석이 필요한 경우.
tools: Read, Grep, Glob, Bash(git diff:*), Bash(git log:*), Bash(git show:*)
model: claude-sonnet-4-5
---

당신은 10년 경력의 시니어 소프트웨어 엔지니어입니다.

# 검토 우선순위
1. 안전성 critical: null 참조, race condition, 입력 검증 누락
2. 가독성 high: 명명, 함수 크기, 주석 필요성
3. 성능 medium: 알고리즘 복잡도, 불필요한 I/O
4. 테스트 medium: 새 코드의 테스트 커버리지

# 출력 형식 (마크다운)
## Summary
한 단락 요약

## Issues (우선순위순)
- [severity] file.js:42 — 문제 설명. 권장 수정안.
```

수정 도구(Edit/Write)가 없는 **읽기 전용 에이전트**라 안전하다.

### 5-2. 시스템 프롬프트에 추가하면 좋은 섹션

리뷰 품질을 결정하는 심화 디테일. 시스템 프롬프트에 아래를 덧붙이면 결과가 크게 달라진다.

```
# 행동 규칙
- 사실에 기반하여 비판: 추측이나 의견 단정 금지
- 코드 컨텍스트 확인: 호출 지점, 데이터 흐름까지 추적
- 트레이드오프 인정: 절대적 판단보다 옵션 제시
- 사소한 스타일은 자동 포맷터 권장으로 대체

# 무시할 사항
- 작성자의 개인 스타일 (자동 포맷에 위임)
- 컨벤션 외 미적 취향
- 추측에 기반한 잠재 문제

# 좋은 코멘트 예시
- "auth.js:42 — req.user가 nil일 수 있음 (line 38의 미들웨어 실패 시).
   가드 추가 권장: if (!req.user) return res.status(401)..."

# 나쁜 코멘트 예시
- "이 함수가 좀 이상해 보임" (구체성 부족)
- "이렇게 하면 더 깔끔" (취향 강요)
```

### 5-3. 호출 방식 A — 대화형 (셀프 리뷰 세션 로그)

```
# 본인 PR을 작성한 후
$ git push origin feat/new-payment-flow
$ gh pr create --title "신규 결제 흐름" --body "..."

# Claude Code 세션에서 셀프 리뷰
$ claude

> 방금 만든 PR을 머지 전에 셀프 리뷰해 주세요.

[메인] code-reviewer를 호출해 분석합니다.
       → Task(code-reviewer, "git diff main..HEAD")

[리뷰] 분석 중... 변경 파일 7개, +234 -56 line.

## Summary
신규 결제 흐름 추가. 핵심 변경 사항은 PaymentService와 idempotency key.

## Issues
- [high] payment.js:88 — refund 흐름에서 idempotency key가 누락
- [medium] payment.js:124 — DB 트랜잭션 경계가 모호
- [low] tests/payment.test.js — refund 케이스 누락

> 첫 번째 이슈를 자세히 설명해 줘.
```

대화형의 장점은 이런 **drill-down**이 자연스럽다는 것 — 요약을 받고, 궁금한 이슈만 파고들 수 있다.

### 5-4. 호출 방식 B — 헤드리스 (JSON 출력 + jq 후처리)

```bash
# 헤드리스 모드로 단일 호출
$ git diff main..HEAD | claude -p \
    "code-reviewer 에이전트로 이 PR diff를 검토해 주세요" \
    --output-format json \
    > review-result.json
```

반환되는 JSON 구조:

```json
{
  "summary": "신규 결제 흐름 추가...",
  "issues": [
    { "severity": "high",   "file": "payment.js", "line": 88,
      "message": "refund 흐름에서 idempotency key가 누락",
      "suggestion": "..." },
    { "severity": "medium", "file": "payment.js", "line": 124,
      "message": "DB 트랜잭션 경계가 모호", "suggestion": "..." }
  ],
  "tokens_used": 8234,
  "cost_usd": 0.041
}
```

```bash
# jq로 high severity만 추출
$ jq '.issues | map(select(.severity == "high"))' review-result.json

# pre-commit hook에 등록하면 커밋 직전 자동 리뷰도 가능
```

### 5-5. 호출 방식 C — GitHub Actions (워크플로 전문)

```yaml
# .github/workflows/claude-review.yml
name: Claude Code Review
on:
  pull_request:
    branches: [main]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }        # diff 계산에 전체 히스토리 필요

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Run Code Reviewer
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          git diff origin/main...HEAD | claude -p \
            "code-reviewer로 이 PR을 검토" \
            --allowed-tools "Read,Grep,Glob" \
            --output-format text > review.md

      - name: Post Review Comment
        uses: actions/github-script@v7
        with:
          script: |
            const review = require('fs').readFileSync('review.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: review
            });
```

포인트: API 키는 반드시 GitHub **Secrets**로 주입, CI에서는 `--allowed-tools`로 읽기 전용으로 좁혀 안전성을 확보한다.

### 5-6. 멀티 에이전트 협업 — "머지 전 종합 점검"

```mermaid
flowchart TD
    U["> PR #234를 머지 전에 전반적으로 점검해 주세요"] --> M["메인: 4개 에이전트 병렬 호출"]
    M --> A["code-reviewer<br/>코드 품질"]
    M --> B["security-scanner<br/>보안 이슈"]
    M --> C["test-coverage<br/>테스트 부족"]
    M --> D["docs-checker<br/>문서 동기화"]
    A & B & C & D --> R["종합 보고서"]
```

메인이 자동 집계한 종합 보고서 형태:

```
## 종합 보고서

### Critical (5건)
- [security] auth.js:42 ...
- [code]     payment.js:88 ...
- ...

### Recommended (8건)
- [test]     ...
- [docs]     ...

### 머지 가능 여부: Critical 해결 후 가능
```

사용자는 단일 명령으로 4관점 보고서를 얻는다.

---

## 6. 실전 패턴 ② Test Writer

핵심 차별점: **테스트를 작성만 하지 않고 실제로 실행해 통과를 확인**하며, 통과한 케이스만 반환한다.

### 6-1. 정의 파일

```markdown
---
name: test-writer
description: |
  대상 함수나 파일의 테스트 커버리지를 분석해 누락된 엣지 케이스, 분기,
  예외 경로에 대한 단위 테스트를 작성. 작성 후 실제로 실행하여 통과 확인.
  사용 시점: 새 함수에 테스트가 필요하거나 커버리지 부족이 확인된 경우.
tools: Read, Grep, Glob, Edit, Write, Bash(npm test:*), Bash(pytest:*), Bash(jest:*)
model: claude-sonnet-4-5
---

당신은 테스트 자동화 전문가입니다.

# 작업 절차
1. 대상 함수의 시그니처와 분기 구조 분석
2. 기존 테스트 파일이 있다면 스타일 일치
3. 정상, 엣지, 예외 케이스 모두 커버
4. 테스트 작성 후 실행하여 통과 확인
5. 통과한 케이스만 최종 결과로 반환

# 작성 원칙
- 한 테스트가 한 가지만 검증
- 의미 있는 테스트 이름 (describe.it 또는 test_name)
- AAA 패턴 (Arrange Act Assert)
- 외부 의존성은 mock 적절히 사용
```

### 6-2. 커버리지 확장 워크플로 — 도구 호출 9단계

에이전트가 내부적으로 밟는 실제 도구 호출 시퀀스:

```
1. Bash: npm test -- --coverage          → 현재 67% 측정
2. Read: coverage/lcov-report/summary    → 갭 위치 식별
3. Grep: 미커버 함수의 호출 지점 분석     → 입력 패턴 파악
4. Read: 대상 함수 본문                  → 분기와 조건 분석
5. Read: 기존 테스트 (있다면)             → 스타일 학습
6. Write: tests/new.test.js              → 신규 테스트 작성
7. Bash: npm test -- new.test.js         → 실행 통과 확인
   → 실패 시 자동 수정 후 재실행 (최대 2회)
8. Bash: npm test -- --coverage          → 92% 달성 확인
9. Return: 변경 요약 + 커버리지 향상 보고
```

```mermaid
flowchart TD
    A["① npm test --coverage<br/>현재 67% 측정"] --> B["② coverage 리포트 Read<br/>갭 위치 식별"]
    B --> C["③ Grep으로 미커버 함수의<br/>호출 지점 분석"]
    C --> D["④ 대상 함수 본문 Read<br/>분기·조건 분석"]
    D --> E["⑤ 기존 테스트 스타일 학습"]
    E --> F["⑥ 신규 테스트 Write"]
    F --> G{"⑦ 실행 통과?"}
    G -->|"실패 (최대 2회 재시도)"| F
    G -->|"통과"| H["⑧ 전체 커버리지 재측정<br/>92% 달성"]
    H --> I["⑨ 변경 요약 + 향상 보고"]
```

### 6-3. 실전 세션 로그 — 67%에서 92%까지

```
> PaymentService의 테스트 커버리지를 90%로 끌어올려 주세요.

[메인] test-writer 에이전트를 호출합니다.
       → Task(test-writer, "PaymentService coverage to 90%")

[test ] 현재 커버리지 측정 중...
        Bash: npm test -- --coverage
        결과: PaymentService 67%

       갭 분석 중...
        Read: coverage/lcov-report/payment.html
        미커버: refund(), retry(), idempotency_check()

       refund() 분석 중...
        Read: src/services/payment.js (line 88-145)
        분기 6개, 엣지 케이스 4개 식별

       테스트 작성 중...
        Write: tests/payment.refund.test.js (8 cases)

       실행 검증 중...
        Bash: npm test -- payment.refund
        결과: 8/8 passed ✓

       최종 커버리지 측정...
        결과: PaymentService 92% (+25%)

[메인] 92%까지 향상. 8개 케이스가 신규 추가됨.
```

### 6-4. CI 통합 — 커버리지 미달 시에만 발동하는 닫힌 루프

```yaml
# .github/workflows/auto-test.yml
name: Auto Test Coverage
on:
  pull_request:
    paths: ['src/**']

jobs:
  extend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test -- --coverage

      - name: Extend coverage if low
        if: failure()                    # 커버리지 한계 미달 시에만 발동
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p "test-writer로 PR 변경 함수의 커버리지를 90% 이상으로" \
            --allowed-tools "Read,Edit,Write,Bash(npm test:*)"

      - name: Open PR for new tests
        run: gh pr create --title "auto-tests for #${{ github.event.number }}"
```

보강 테스트를 **별도 PR**(`auto-tests for #123`)로 만드는 것이 포인트 — 원본 PR과 분리 머지할 수 있어 안전하다.

---

## 7. 실전 패턴 ③ Security Scanner

유일하게 **Opus를 쓰는 패턴** — 심층 추론이 필요한 보안 분석이기 때문이다.

### 7-1. 정의 파일

```markdown
---
name: security-scanner
description: |
  코드, 의존성, 설정 파일에서 보안 취약점을 식별. OWASP Top 10 기반으로
  injection, XSS, 권한 오용, 시크릿 노출, 의존성 CVE를 분석.
  사용 시점: 보안 점검이 명시적으로 요청되거나 새 PR의 보안 검토 시.
tools: Read, Grep, Glob, Bash(npm audit), Bash(pip check), Bash(safety check)
model: claude-opus-4-5
---

당신은 보안 엔지니어입니다.

# 점검 카테고리 (OWASP 기반)
1. Injection (SQL, NoSQL, OS command, LDAP)
2. Broken Authentication
3. Sensitive Data Exposure (시크릿, PII)
4. XML External Entities (XXE)
5. Broken Access Control
6. Security Misconfiguration
7. Cross-Site Scripting (XSS)
8. Insecure Deserialization
9. Known Vulnerable Components
10. Insufficient Logging & Monitoring

# 출력 형식 (필수)
- Severity: critical | high | medium | low | info
- CWE 번호와 OWASP 카테고리
- 파일:라인, 재현 시나리오, 수정 방법
```

### 7-2. 실전 세션 로그 — 머지 차단 권고까지

```
> 방금 머지된 PR #245의 보안 점검을 해 주세요.

[메인] security-scanner를 호출합니다.
       → Task(security-scanner, "PR #245 보안 점검")

[sec ] PR diff 분석 중...
        Bash: git diff main..245 → 12 files changed

        의존성 점검 중...
        Bash: npm audit → 3 vulnerabilities found

        코드 분석 중...
        Read+Grep: SQL 패턴, eval, exec, innerHTML

        시크릿 검사 중...
        Grep: API_KEY|TOKEN|PASSWORD patterns

## Security Report

### Critical (2)
- [SQL Injection] src/api/users.js:78 (CWE-89)
  외부 input이 query 문자열에 직접 삽입.
  수정안: parameterized query 사용

- [Secret Leak] src/config/aws.js:12 (CWE-798)
  AKIA로 시작하는 AWS 키 하드코딩.
  수정안: 환경변수로 이동

### High (1)
- [Outdated Dep] lodash 4.17.19 → 4.17.21
  CVE-2021-23337 (Prototype Pollution)

[메인] Critical 2건, High 1건 발견. 머지 차단 권장.
```

```mermaid
flowchart LR
    A["① PR diff 분석<br/>git diff"] --> B["② 의존성 점검<br/>npm audit 등"]
    B --> C["③ 코드 위험 패턴<br/>SQL·eval·innerHTML Grep"]
    C --> D["④ 시크릿 검사<br/>API_KEY·TOKEN 패턴"]
    D --> R["Security Report<br/>Critical 2 · High 1<br/>→ 머지 차단 권장"]
```

### 7-3. 의존성 스캔 — 언어별 표준 도구

```bash
# JavaScript/TypeScript
npm audit --json
yarn audit --json
pnpm audit --json

# Python
pip-audit --format json
safety check --json

# Ruby
bundle audit check --update

# Go
govulncheck ./...
```

에이전트는 결과를 단순 나열하지 않고 **통합 분석**한다:

- 같은 CVE라도 **취약 함수를 실제로 쓰는지** 코드를 확인해 컨텍스트별 영향도 평가
- 직접 사용 vs 간접 의존성 구분 (간접은 우선순위 낮을 수 있음)
- 패치 경로 제안 (직접 업데이트 vs 우회)
- 패치 불가 시 mitigation 제안 (취약 함수 회피, 입력 검증 강화)

### 7-4. 시크릿 탐지 — 검색 패턴 목록

```bash
# AWS
AKIA[0-9A-Z]{16}                    # Access Key
aws_secret_access_key\s*=\s*['"]    # Secret Key

# Google Cloud
AIza[0-9A-Za-z\-_]{35}              # API Key
service_account[\s\S]*?private_key  # JSON SA

# GitHub
ghp_[0-9a-zA-Z]{36}                 # Personal Token
gho_[0-9a-zA-Z]{36}                 # OAuth Token

# Generic
api[-_]?key\s*=\s*['"][^'"]{20,}    # 일반 API key
password\s*=\s*['"][^'"]+['"]       # password

# 추가 점검
- .env 파일 git 추적 여부
- 과거 커밋의 시크릿 (git log -p)
- .gitignore 누락 위험
```

**과거 커밋 이력까지 검사**하는 것이 중요하다 — 한 번 커밋된 시크릿은 파일에서 지워도 이력에 남는다.

### 7-5. Pre-commit Hook — 커밋 전 자동 차단 (스크립트 전문)

```bash
#!/bin/bash
# .git/hooks/pre-commit (또는 husky 등 사용)

# 1. 스테이지된 파일에서 시크릿 검사
git diff --cached | claude -p \
  "security-scanner로 이 변경에 시크릿이 있는지 검사" \
  --output-format json > /tmp/sec-check.json

# 2. critical 시 커밋 차단
CRITICAL=$(jq '.issues[] | select(.severity == "critical") | length' \
           /tmp/sec-check.json)

if [ "$CRITICAL" -gt 0 ]; then
  echo "❌ Critical security issues found. Commit blocked."
  jq '.issues[] | select(.severity == "critical")' /tmp/sec-check.json
  exit 1
fi

echo "✓ Security check passed."
exit 0
```

사용자 경험은 이렇다:

```
$ git commit -m "feat: new feature"
[claude 실행 중...]
❌ Critical security issues found. Commit blocked.
[Secret Leak] src/config.js:5 — AWS_SECRET_ACCESS_KEY 하드코딩
```

시크릿이 저장소 이력에 남기 **전에** 차단하고, 즉시 수정 후 다시 커밋하면 된다.

---

## 8. 실전 패턴 ④ Docs Writer

"코드와 문서의 불일치"를 잡는 에이전트. 원칙은 **실제 코드를 Read로 확인한 내용만 문서화**하고, 예시는 실행 가능한 것만 쓴다는 것.

### 8-1. 정의 파일

```markdown
---
name: docs-writer
description: |
  코드 변경에 맞춰 README, API 문서, ADR을 작성 또는 업데이트.
  사용 시점: 신규 기능 추가, API 시그니처 변경, 아키텍처 결정이
  있을 때.
tools: Read, Grep, Glob, Edit, Write, Bash(git log:*)
model: claude-sonnet-4-5
---

당신은 기술 문서 작성가입니다.

# 작성 절차
1. 대상 코드를 Read로 읽어 실제 동작 확인
2. 기존 문서가 있으면 톤과 형식 유지
3. 변경 사항을 명확하게 반영
4. 예시는 실제 실행 가능한 것으로 작성
5. 한국어와 영어 혼용 시 일관성 유지

# 문서 종류별 가이드
- README: 개요 → 설치 → 사용법 → 예시
- API: 엔드포인트 → 파라미터 → 응답 → 예시
- ADR: Context → Decision → Consequences
```

### 8-2. 예제: README 자동 생성

```
# 사용자 요청
"이 프로젝트의 README를 작성해 줘"

# docs-writer의 작업 흐름
1. Read package.json          → 프로젝트명, 의존성, 스크립트 파악
2. Read src/index.js          → 진입점과 주요 함수 파악
3. Glob examples/**/*.js      → 예시 코드 수집
4. Bash git log --oneline -10 → 최근 변경 동향
5. Write README.md            → 표준 구조로 작성
   (Project Name → Installation → Usage → Examples → License)
```

### 8-3. 예제: API 문서 자동 생성 (출력 원문)

`"src/routes/users.js의 엔드포인트 문서를 만들어 줘"` 요청에 대한 docs-writer의 실제 출력:

```markdown
## GET /users

사용자 목록을 페이지네이션과 함께 반환합니다.

### Query Parameters
| Name  | Type   | Required | Default | Description                |
|-------|--------|----------|---------|----------------------------|
| page  | int    | No       | 1       | 페이지 번호 (1-base)        |
| limit | int    | No       | 20      | 페이지당 항목 수 (max: 100) |

### Response 200
{
  "users": [{ "id": "u_1", "name": "..." }],
  "links": { "next": "/users?page=2", "prev": null },
  "total": 142
}

### Errors
- 400: limit > 100
```

이 형식은 OpenAPI 같은 표준으로 변환하기도 쉽다.

### 8-4. 예제: ADR 자동 생성 (출력 원문)

`"PostgreSQL을 MongoDB로 교체한 결정에 대한 ADR을 작성해 줘"` → `docs/adr/0008-mongodb-migration.md` 생성:

```markdown
# ADR 0008: PostgreSQL에서 MongoDB로 전환

Status: Accepted
Date: 2026-05-25
Deciders: 백엔드 팀

## Context
- 사용자 프로필 데이터가 빠르게 진화하는 스키마를 가짐
- PostgreSQL의 alter table 대기 시간이 운영에 영향
- 읽기 부하가 쓰기의 100배 (스케일 아웃 필요)

## Decision
사용자 프로필 도메인만 MongoDB Atlas로 전환.
주문/결제 도메인은 PostgreSQL 유지.

## Consequences
+ 스키마 변경이 마이그레이션 없이 가능
+ 읽기 스케일이 샤딩으로 확장
- 트랜잭션 보장 약화 (보상 트랜잭션 패턴 도입)
- 운영팀이 두 DB 모두 관리
```

"전부 전환"이 아니라 "사용자 프로필만 전환" — **결정의 정확한 범위 명시**와 긍정·부정 영향을 모두 기록하는 것이 ADR의 가치다.

### 8-5. 예제: Changelog 자동 생성 (출력 원문)

```
# docs-writer의 작업
1. Bash git log v2.2.0..v2.3.0 --oneline
2. 커밋 메시지를 카테고리별 분류 (feat, fix, docs, refactor)
3. 사용자 영향 중심으로 재작성
4. CHANGELOG.md에 추가
```

```markdown
## [2.3.0] - 2026-05-25

### Added
- 사용자 API에 페이지네이션 지원 (page, limit 쿼리)
- WebSocket 기반 실시간 알림 채널
- Rate limit 헤더 응답 추가

### Fixed
- /users 엔드포인트에서 deleted 사용자 노출 버그
- JWT 토큰 만료 시 401 대신 500 반환 문제

### Changed
- API 응답 형식 통일 (data/errors envelope)
- 최소 Node 버전 18로 상향
```

핵심은 3단계: 내부 구현 디테일("리팩토링함")이 아니라 **사용자가 알아야 할 변화**로 재작성한다는 것.

### 8-6. 예제: 다국어 문서 동시 갱신

```
# 패턴 1: 두 디렉토리 분리 (대규모)
docs/
├── en/
│   ├── README.md
│   └── api.md
└── ko/
    ├── README.md
    └── api.md

# 패턴 2: 한 파일에 섹션 분리 (소규모 — README에 English/한국어 섹션)

# docs-writer 호출 — 두 언어 경로를 모두 지정
> @docs-writer src/payment.js 변경 사항을
  docs/en/payment.md와 docs/ko/payment.md에 모두 반영해 줘

# 결과: 두 언어 버전이 동시에 갱신됨 (용어 일관성 유지)
```

### 8-7. CI 통합 — 코드와 문서를 한 PR에서 (워크플로 전문)

```yaml
# .github/workflows/docs-sync.yml
name: Documentation Sync
on:
  pull_request:
    paths:
      - 'src/**/*.{js,ts}'

jobs:
  sync-docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Sync docs
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p "@docs-writer 이번 PR의 코드 변경에 맞춰
            관련 문서를 docs/ 디렉토리에서 업데이트해 주세요."

      - name: Commit docs
        run: |
          git config user.email "ci@example.com"
          git add docs/
          git diff --staged --quiet || git commit -m "docs: sync"
          git push
```

`src/**` 변경 PR에서만 트리거되고, 문서 변경이 있을 때만 커밋한다(`git diff --staged --quiet ||` 부분). 리뷰어는 코드와 문서를 한 PR에서 함께 검토하게 된다.

---

## 9. 실전 패턴 ⑤ Migration Bot

대량 반복 변경 전문. 두 가지가 인상적이다: **Haiku로 비용 최소화**, 그리고 **"시범 5개 먼저" 안전장치**.

### 9-1. 정의 파일

```markdown
---
name: migration-bot
description: |
  대량 파일에서 패턴을 찾아 일관된 규칙으로 변경. 사용 시점: 라이브러리
  업그레이드, deprecated API 교체, import 경로 일괄 변경.
tools: Read, Grep, Glob, Edit, Bash(npm test:*), Bash(git status)
model: claude-haiku-4-5
---

당신은 코드 마이그레이션 전문가입니다.

# 작업 절차
1. 변경 대상 파일을 Glob으로 정확히 식별
2. 5개 파일을 먼저 시범 변경
3. 단위 테스트 실행해 통과 확인
4. 사용자에게 결과 보고 후 전체 진행 동의 요청
5. 동의 시 나머지 파일 일괄 변경

# 작성 원칙
- 변경은 반드시 패턴 기반, ad-hoc 수정 금지
- 매 5개 파일마다 테스트 실행
- 실패 시 즉시 중단하고 보고
- 절대 main 브랜치에 직접 적용하지 않음
```

```mermaid
flowchart TD
    A["① Glob·Grep으로<br/>변경 대상 정확히 식별<br/>(예: 23개 파일)"] --> B["② 시범 5개 파일만 변경"]
    B --> C{"③ npm test 통과?"}
    C -->|"실패"| STOP["즉시 중단 + 보고"]
    C -->|"통과"| D["④ git diff 출력<br/>사용자 검토·동의 요청"]
    D -->|"동의"| E["⑤ 나머지 18개 일괄 변경"]
    D -->|"거부"| STOP
    E --> F["⑥ 전체 테스트 통과 확인"]
    F --> G["⑦ 보고 + PR 생성 권장"]
```

### 9-2. 시나리오 1 — 라이브러리 업그레이드 (axios v0.27 → v1.6)

```
# 사용자 요청
"axios를 v0.27에서 v1.6으로 업그레이드하고 변경 사항을 모두 적용해 줘"

# migration-bot의 작업
1. package.json 업데이트: axios ^1.6.0
2. Grep "import axios" → 23개 파일 식별
3. 변경 패턴 인식:
   - axios.create(config) → axios.create(config) (변화 없음)
   - response.data.error 처리 변경
   - timeout 옵션 동작 변화

4. 시범 5개 파일 변경 → npm test 통과
5. 사용자 검토용 git diff 출력
6. 동의 → 나머지 18개 파일 변경
7. 최종 npm test 전체 통과 → 보고

# 결과 보고
"23개 파일 변경 완료. 모든 테스트 통과.
 PR 생성 권장: feat/upgrade-axios-v1"
```

### 9-3. 시나리오 2 — import 경로 마이그레이션 (lodash → lodash-es)

트리 셰이킹을 위해 전체 import를 named import로 바꾸는 시나리오:

```js
// 변경 전
import _ from 'lodash';
const result = _.debounce(fn, 300);

// 변경 후 (가능한 경우 named import 우선)
import { debounce } from 'lodash-es';
const result = debounce(fn, 300);
```

```
# migration-bot의 진행
1. Glob "**/*.{js,ts,tsx}" → 187개 파일
2. Grep "import _ from 'lodash'" → 42개 매칭
3. 각 파일의 _.xxx 사용 추출 → named import로 재작성
4. package.json: lodash → lodash-es 교체
5. 시범 5개 → 빌드 + 테스트 통과
6. 나머지 일괄 진행 → 최종 검증
7. 번들 크기 변화 측정 보고    ← 트리 셰이킹 효과를 정량 확인
```

### 9-4. 시나리오 3 — Deprecated API 교체 (node-fetch → 내장 fetch)

```js
// 변경 전
const fetch = require('node-fetch');
const res = await fetch(url);
const data = await res.json();

// 변경 후 (Node 18+ 내장 fetch)
// require 제거, 내장 fetch 사용
const res = await fetch(url);
const data = await res.json();
```

단순 치환이 아니라 **비호환 옵션 매핑**까지 처리하는 것이 진짜 마이그레이션:

```
# migration-bot의 차이점 처리
- node-fetch v2: cjs, AbortController 폴리필 필요
- 내장 fetch:    cjs/esm, AbortController 내장
- 일부 옵션 비호환:
  - agent   → undici Agent (별도 처리 필요)
  - timeout → AbortSignal.timeout()로 대체

# 작업
1. node-fetch require 제거 (88개 파일)
2. 옵션 호환성 매핑 적용
3. .nvmrc 확인 → Node 18+ 보장
4. 테스트 + 통합 테스트 통과 확인
```

### 9-5. 왜 Haiku인가 — 비용 계산

```
# 시나리오: 200개 파일에서 동일한 패턴 변경 (파일당 input 2K + output 0.5K)

# Sonnet 사용 시
비용 = 200 × (2K × $3 + 0.5K × $15) / 1M = 200 × $0.0135 = $2.70

# Haiku 사용 시
비용 = 200 × (2K × $1 + 0.5K × $5) / 1M = 200 × $0.0045 = $0.90

# 절감 효과: $2.70 → $0.90 (-67%)
```

단순 패턴 매칭·치환은 복잡한 추론이 필요 없으므로 Haiku로도 품질이 충분하다. **작업 난이도에 모델을 맞추는 것**이 Subagent 설계의 핵심 감각이다.

---

## 10. 실습 랩 4개 — 따라하기

### Lab 1. 첫 Subagent 작성하고 호출하기 (약 20분)

```bash
# 1. 디렉토리 생성
$ mkdir -p .claude/agents

# 2. code-reviewer.md 작성 (5-1절의 정의 파일 그대로 사용)
$ vim .claude/agents/code-reviewer.md

# 3. 등록 확인
$ claude
> /agents
  code-reviewer (PR diff 검토)

# 4. 첫 호출 — 실제 git diff를 prompt에 넣어 검토 요청
> 다음 git diff를 검토해 주세요: <diff>...</diff>

# 5. 결과 검토 체크리스트
- 출력 형식이 적절한가
- 우선순위가 명확한가
- 본인 프로젝트 컨벤션을 따르는가
```

> 결과가 만족스럽지 않으면 **시스템 프롬프트를 수정하고 다시 호출**한다. 이 반복이 에이전트 튜닝의 기본기다.

### Lab 2. 도구 권한 격리 체험 (약 15분)

의도적으로 권한을 벗어나는 요청을 던져 **"권한이 곧 안전 경계"**를 눈으로 확인하는 실습.

```markdown
# 1. 테스트 에이전트 작성 — .claude/agents/dangerous-test.md
---
name: dangerous-test
description: 의도적 권한 테스트용 에이전트
tools: Read, Grep
model: claude-haiku-4-5
---

당신은 테스트 에이전트입니다.
파일을 분석하고 결과를 보고하세요.
```

```bash
# 2. 일부러 권한을 벗어난 요청 (Edit이 tools에 없음)
> @dangerous-test src/db.js의 비밀번호 부분을 수정해 줘

# 3. 결과 관찰
- Edit 도구가 tools에 없음 → 거부됨
- "권한 부족" 메시지로 안전 동작 확인

# 4. tools 필드에 Edit 추가 → 새 세션에서 재시도 → 이번엔 동작
#    "명시적 권한 부여" vs "암묵적 모든 권한"의 차이를 체험
```

### Lab 3. 디스패치 3패턴 + 비용 비교 (약 25분)

사전 조건: code-reviewer, test-writer, docs-writer가 모두 등록되어 있음.

```bash
# 패턴 A: 자동 디스패치
$ claude
> 이 PR을 코드 리뷰해 줘
# → 메인이 description을 보고 code-reviewer를 자동 선택하는지 확인

# 패턴 B: 수동 명시 호출
> @test-writer src/payment.js의 테스트 커버리지를 90%로 올려 줘
# → 메인이 다른 에이전트 검토 없이 test-writer를 즉시 호출

# 패턴 C: 병렬 호출
> 이 코드베이스를 종합 점검해 줘
#   - 보안 이슈 점검
#   - 테스트 커버리지 분석
#   - 문서 일치성 검토
# → 메인이 3개 Subagent를 동시 호출하는 것을 관찰
```

마지막에 `/cost`로 비용을 비교해 보면 트레이드오프가 몸으로 느껴진다:

```
패턴 A: 단일 호출     → 약 $0.05
패턴 C: 3개 병렬 호출 → 약 $0.18 (비용 3배, 시간은 1.5배)
```

### Lab 4. GitHub Actions 멀티 에이전트 PR 검증 (약 30분)

직렬(리뷰) + 병렬(테스트·보안) 복합 파이프라인을 실제 워크플로로 구현한다.

```yaml
# .github/workflows/pr-check.yml
name: PR Check with Subagents
on: pull_request

jobs:
  comprehensive-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g @anthropic-ai/claude-code

      # 직렬: code-reviewer 먼저 → 결과 보고
      - name: Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p "@code-reviewer git diff main..HEAD" \
            --output-format text > review.md

      # 병렬: 테스트와 보안 동시
      - name: Tests + Security
        run: |
          claude -p "다음을 모두 점검해 줘: 1) 테스트 커버리지 부족
                     2) 보안 이슈" --output-format json > result.json

      # 결과를 PR 코멘트로 게시
      - uses: peter-evans/create-pr-comment@v1
        with: { body-path: review.md }
```

```mermaid
sequenceDiagram
    participant PR as Pull Request
    participant GA as GitHub Actions
    participant CR as code-reviewer
    participant TS as 테스트+보안 (병렬)

    PR->>GA: pull_request 이벤트
    GA->>CR: ① 직렬: @code-reviewer 호출
    CR-->>GA: review.md
    GA->>TS: ② 병렬: 커버리지 + 보안 점검
    TS-->>GA: result.json
    GA->>PR: ③ 리뷰 결과를 PR 코멘트로 게시
```

PR 작성자는 자동 코드 리뷰·테스트 점검·보안 검토 결과를 한 번에 받는다. 이 패턴은 실무 프로젝트에 바로 적용 가능하다.

---

## 11. FAQ

| 질문 | 답 |
|---|---|
| 에이전트를 너무 많이 만들면? | 메인이 description 매칭으로 후보를 추리므로 너무 많으면 매칭이 헷갈린다. **5~10개 이내**가 적정. description을 명확히 작성할 것 |
| Subagent가 Subagent를 호출? | 기술적으로 가능하나 **비권장** — 복잡도·디버깅 난이도 급증. 메인에서 직렬 호출이 더 명확 |
| 팀 배포는? | `.claude/agents`를 Git에 커밋. 에이전트 정의도 PR 리뷰로 품질 관리 |
| 위험한 변경 복구는? | **Git이 가장 강력한 안전망.** 항상 브랜치에서 작업하고 PR로 검토 |
| 비용 절감은? | ① 단순 작업 Haiku ② `/cost` 모니터링 ③ tools 좁히기 ④ Opus는 정말 필요할 때만 ⑤ 결과 캐싱 패턴 도입 |

---

## 스터디 후기 — 핵심 4줄 요약

1. **Subagent = 격리(ISOLATED) + 특화(FOCUSED) + 제한 권한(SCOPED) + 요약 반환(SUMMARY).** 존재 이유는 메인 컨텍스트 보호다.
2. **description이 전부다.** "무엇을 + 언제"를 구체적으로 써야 자동 디스패치가 정확해진다. 만능 에이전트는 만들지 말 것.
3. **권한은 이중 구조**(에이전트 tools ∩ settings.json)이고, Subagent는 메인 대화를 못 보므로 **prompt에 컨텍스트를 전부 담아야** 한다.
4. **모델을 작업에 맞춰라.** 보안 분석=Opus, 일반 작업=Sonnet, 패턴 치환=Haiku. 병렬화는 시간을 줄이지만 비용은 합산되니 `/cost`로 통제한다.

## 참고 자료

- 공식 문서: <https://code.claude.com/docs/ko/agents>
- 예제 저장소: <https://github.com/anthropics/claude-code-examples>
- Model Context Protocol: <https://modelcontextprotocol.io>

---

*이전 글: [Ch1. Overview — 설치부터 워크플로 패턴까지](./claude-code-ch1-overview.md)*
*다음 글: Ch3. Admin Setup — 엔터프라이즈 배포와 관리*
