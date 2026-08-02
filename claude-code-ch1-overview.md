# [Claude Code Deep Dive] Ch1. Overview — 설치부터 워크플로 패턴까지 한 번에 정리

> Claude Code Deep Dive Workshop의 Chapter 1 (Overview)을 개인적으로 스터디하고 정리한 노트입니다.
> Chapter 1은 "Claude Code가 무엇이고, 어떻게 설치·인증하고, 어떤 도구로 어떻게 일하는가"를 다루는 입문 챕터로,
> 총 10개 파트 / 약 200장의 슬라이드로 구성되어 있습니다.

---

## 목차

1. [Claude Code란 무엇인가](#1-claude-code란-무엇인가)
2. [아키텍처](#2-아키텍처)
3. [설치](#3-설치)
4. [인증 (4가지 방법)](#4-인증-4가지-방법)
5. [퀵스타트 — 첫 세션과 필수 슬래시 명령](#5-퀵스타트--첫-세션과-필수-슬래시-명령)
6. [핵심 도구 (Core Capabilities)](#6-핵심-도구-core-capabilities)
7. [IDE 통합](#7-ide-통합)
8. [CLAUDE.md와 메모리 계층](#8-claudemd와-메모리-계층)
9. [워크플로 패턴 8가지](#9-워크플로-패턴-8가지)
10. [FAQ & 실습 랩](#10-faq--실습-랩)

---

## 1. Claude Code란 무엇인가

Claude Code는 터미널에서 동작하는 **에이전틱(agentic) 코딩 도구**다. 일반 챗봇과의 결정적인 차이는 "말만 하는 것"이 아니라 **파일을 읽고, 수정하고, 명령을 실행하고, 결과를 검증하는 자율 루프**를 돈다는 점이다.

```mermaid
flowchart LR
    U["사용자<br/>자연어 요청"] --> C["Claude<br/>분석 & 판단"]
    C --> T["도구 호출<br/>Read / Edit / Bash / Grep ..."]
    T --> R["실행 결과"]
    R --> C
    C -->|"작업 완료"| O["결과 보고<br/>수정 파일 · 테스트 결과 · 요약"]
```

워크샵에서는 대표 사용 사례 5가지를 실제 도구 호출 흐름과 함께 소개한다.

### Case 1. 디버깅 — 에러 메시지만 던지면 끝

```
User: 다음 에러가 발생합니다. 원인을 찾고 수정해 주세요.

  TypeError: Cannot read property 'id' of undefined
    at UserService.findById (src/services/user.js:42)

Claude:
  1. Read   src/services/user.js (line 30-60)
  2. Read   src/controllers/auth.js (line 60-90)
  3. Grep   "findById" → 3 callsites
  4. Edit   src/services/user.js  (null check 추가)
  5. Bash   npm test -- user.test.js
```

핵심은 **사용자가 단계마다 지시할 필요가 없다**는 점이다. 스택 트레이스 하나만 주면 추적 → 수정 → 검증까지 한 번에 처리한다.

### Case 2~5 요약

| 사례 | 흐름 | 포인트 |
|---|---|---|
| 리팩토링 | Grep으로 47곳 식별 → Plan → 일괄 Edit → lint/test | 영향 범위 식별 → 계획 → 일괄 적용 → 자동 검증의 4단계 |
| 신기능 개발 | Read → Plan(사용자 합의) → Edit/Write → test → 브랜치/커밋/PR | 요구사항 한 줄 → 리뷰 가능한 PR까지 |
| 코드베이스 학습 | package.json/README → Glob → Read → 다이어그램과 함께 설명 | 온보딩 기간을 며칠 → 몇 시간으로 단축 |
| 테스트 작성 | coverage 측정(67%) → 미커버 분기 분석 → 테스트 작성 → 92% 달성 | 라인 커버리지 채우기가 아닌 분기/예외 케이스까지 |

---

## 2. 아키텍처

### 전체 구조

Claude Code는 크게 **클라이언트 계층 → 코어(에이전트 루프 + 도구 시스템 + 권한 계층) → 모델 API**로 구성된다.

```mermaid
flowchart TB
    subgraph Client["클라이언트 계층"]
        CLI["CLI / REPL"]
        IDE["IDE 확장<br/>VS Code · JetBrains"]
        SDK["Agent SDK<br/>Python · TypeScript"]
    end

    subgraph Core["Claude Code 코어"]
        LOOP["에이전트 루프"]
        ROUTER["Tool Router"]
        PERM["Permission Layer<br/>allow / ask / deny"]
        EXEC["Tool Executor"]
    end

    subgraph Tools["도구"]
        BUILTIN["내장 도구<br/>Read · Edit · Write · Bash<br/>Grep · Glob · WebSearch ..."]
        MCP["MCP 도구<br/>외부 서버 제공"]
    end

    API["Claude 모델 API<br/>Anthropic / Bedrock / Vertex AI"]

    Client --> LOOP
    LOOP <--> API
    LOOP --> ROUTER --> PERM --> EXEC
    EXEC --> BUILTIN
    EXEC --> MCP
```

Agent SDK를 쓰면 동일한 기능을 코드에서 프로그래매틱하게 호출할 수 있다 (Ch6에서 심화).

```python
from claude_agent_sdk import ClaudeAgent

agent = ClaudeAgent(
    cwd="/path/to/repo",
    allowed_tools=["Read", "Edit", "Bash"],
    model="claude-sonnet-4-5",
)
result = agent.run("사용자 모델에 deleted_at 컬럼을 추가하고 마이그레이션을 생성해 주세요.")
print(result.summary, result.modified_files)
```

### 도구 호출 사이클 (Tool Call Flow)

모든 도구 호출은 5단계 사이클을 거친다. 특히 3단계 **권한 검사**가 Claude Code 안전성의 핵심이다.

```mermaid
sequenceDiagram
    participant M as Claude 모델
    participant R as Tool Router
    participant P as Permission Layer
    participant E as Tool Executor

    M->>R: ① tool_use 블록 (name, input)
    R->>P: ② 도구 식별 → 권한 검사 요청
    P->>P: ③ allow / ask / deny 결정
    Note over P: ask이면 사용자 확인 대기
    P->>E: ④ 실행 승인
    E->>E: 실제 도구 실행 (Read/Edit/Bash ...)
    E-->>M: ⑤ tool_result → 다음 호출의 컨텍스트로
```

### 권한 모델 (Permission Model)

`settings.json`의 `permissions` 섹션에서 글롭 패턴으로 세밀하게 제어한다.

```json
{
  "permissions": {
    "allow": [
      "Read(**)",
      "Bash(npm test:*)",
      "Bash(git status)",
      "Bash(git diff:*)"
    ],
    "ask": [
      "Edit(**)",
      "Write(**)"
    ],
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(sudo:*)",
      "Bash(curl * | sh)"
    ]
  }
}
```

- **allow**: 자동 허용 (읽기·검색·비파괴 명령)
- **ask**: 매번 사용자 확인 (파일 수정, push 등)
- **deny**: 무조건 거부 (`rm -rf`, `sudo`, `curl | sh` …)
- 규칙은 사용자별 / 프로젝트별 / 엔터프라이즈 정책별로 **계층적으로** 적용된다.

---

## 3. 설치

설치 경로가 꽤 다양한데, 상황별로 고르면 된다.

```mermaid
flowchart TD
    S["설치 방법 선택"] --> Q1{"환경은?"}
    Q1 -->|"macOS / Linux"| Q2{"Node 환경 관리?"}
    Q1 -->|"Windows"| W["WSL2 강력 권장<br/>wsl --install -d Ubuntu-22.04"]
    Q1 -->|"CI/CD · 격리 필요"| D["Docker<br/>anthropic/claude-code 이미지"]
    Q1 -->|"팀 표준화"| DC["Devcontainer<br/>.devcontainer/devcontainer.json"]

    Q2 -->|"이미 Node 있음"| NPM["npm install -g<br/>@anthropic-ai/claude-code"]
    Q2 -->|"버전 매니저 사용"| NVM["nvm / fnm / Volta<br/>→ sudo 없이 글로벌 설치"]
    Q2 -->|"Node 불필요"| NATIVE["Native Installer<br/>curl install.sh | bash · brew · MSI"]

    W --> NPM
    NPM --> V["claude --version<br/>claude doctor"]
    NVM --> V
    NATIVE --> V
    D --> V
    DC --> V
```

### 대표 설치 명령 (macOS/Linux, npm)

```bash
# 1. Node.js 18 LTS 이상 확인
node --version

# 2. 글로벌 설치
npm install -g @anthropic-ai/claude-code

# 3. 검증
claude --version
claude doctor      # 환경 자가 진단
```

### 기억해 둘 포인트

- **Windows는 WSL2 권장.** Native Windows는 일부 쉘 명령 호환 제약이 있다. 단, WSL2에서 `/mnt/c` 접근은 매우 느리므로 **작업 파일은 WSL 네이티브 파일 시스템**(`~/projects` 등)에 둘 것.
- **sudo 회피**: `npm config set prefix '~/.npm-global'` 후 PATH 추가, 또는 nvm/fnm/Volta 사용.
- **claude doctor**: System / Network / Auth / Config 4개 섹션을 자가 진단. 설치 직후와 문제 발생 시 가장 먼저 실행.
- **업그레이드**: `claude update` 하나로 설치 방식(npm/brew/native)에 맞게 자동 처리. CI에서는 `CLAUDE_DISABLE_UPDATE_CHECK=1`로 업데이트 체크를 끈다.
- **엔터프라이즈**: 특정 버전 고정(`@1.4.2`) + 사내 검증 후 업데이트가 안전. 사내 표준 Docker 이미지에 CLAUDE.md 템플릿과 MCP 설정을 미리 심어 배포하는 패턴도 소개된다.

---

## 4. 인증 (4가지 방법)

```mermaid
flowchart TD
    A["인증 방법 선택"] --> Q1{"Claude Pro/Max<br/>구독 있음?"}
    Q1 -->|"예"| OAUTH["① OAuth<br/>브라우저 로그인 · PKCE<br/>가장 빠른 시작"]
    Q1 -->|"아니오"| Q2{"클라우드 청구<br/>통합 필요?"}
    Q2 -->|"아니오 · 종량제"| KEY["② Anthropic API Key<br/>ANTHROPIC_API_KEY 환경변수"]
    Q2 -->|"AWS"| BR["③ AWS Bedrock<br/>CLAUDE_CODE_USE_BEDROCK=1<br/>IAM Role 권장"]
    Q2 -->|"GCP"| VX["④ Vertex AI<br/>CLAUDE_CODE_USE_VERTEX=1<br/>ADC / Workload Identity"]
```

### ① OAuth (Pro/Max 구독자)

`claude` 첫 실행 → Enter → 브라우저에서 "Authorize Claude Code" → CLI 자동 복귀. `/logout`으로 해제하고, `/cost`로 세션 토큰 사용량과 일일 플랜 사용률을 모니터링한다 (85% 도달 시 경고).

### ② Anthropic API Key (종량제)

```bash
export ANTHROPIC_API_KEY="sk-ant-..."   # 값은 시크릿 매니저에서
claude
```

평문 저장은 위험하므로 **macOS Keychain, 1Password CLI 같은 시크릿 매니저 연동**이 권장된다. direnv(`.envrc`)를 쓰면 반드시 `.gitignore`에 추가. Kubernetes에서는 Secret 리소스로 주입한다.

### ③ AWS Bedrock (엔터프라이즈 선호)

```bash
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=us-west-2
export ANTHROPIC_MODEL=anthropic.claude-sonnet-4-5-20250929-v1:0
claude
```

자격증명은 `AWS_PROFILE` / 액세스 키 / **EC2·EKS IAM Role 자동 감지** 중 선택 — 운영 환경에서는 IAM Role이 가장 안전하다. IAM 정책에는 최소 `bedrock:InvokeModel` + `bedrock:InvokeModelWithResponseStream` 두 액션이 필요하며, Resource는 모델 ARN으로 최소 권한을 지킨다.

### ④ Google Vertex AI

```bash
export CLAUDE_CODE_USE_VERTEX=1
export CLOUD_ML_REGION=us-east5
export ANTHROPIC_VERTEX_PROJECT_ID=my-gcp-project
gcloud auth application-default login   # ADC
claude
```

사전에 `aiplatform.googleapis.com` API 활성화 + Model Garden에서 Claude Enable + `roles/aiplatform.user` 부여가 필요하다. CI/CD는 Service Account, GKE는 Workload Identity(키 파일 없음)가 가장 안전.

> 세션 내에서는 `/login`(4가지 방식 선택), `/logout`, `/status`(인증 방식·플랜·사용량 확인)로 관리한다.

---

## 5. 퀵스타트 — 첫 세션과 필수 슬래시 명령

### 첫 세션

```bash
$ cd ~/projects/my-app
$ claude
> 안녕 Claude, 이 프로젝트 구조 좀 봐 줄래?
```

**현재 디렉토리가 곧 Claude의 워크스페이스**가 된다. 자연어로 요청하면 Read/Glob 등을 자동 호출해 분석 결과를 보고한다.

### 필수 슬래시 명령 요약

| 명령 | 역할 |
|---|---|
| `/init` | 프로젝트 자동 분석 → CLAUDE.md 초안 생성 (시작 시 가장 먼저) |
| `/help` | 전체 명령 목록 |
| `/status` | 세션·인증·모델·권한·토큰 사용량 종합 상태 |
| `/clear` | 컨텍스트 초기화 (작업 전환 시 필수, CLAUDE.md는 자동 재로드) |
| `/compact` | 오래된 메시지 요약으로 컨텍스트 압축 |
| `/cost` | 토큰 사용량과 비용 |
| `/model` | 모델 전환 (sonnet / opus / haiku) |

> `/clear`는 단순 정리가 아니라 **이전 작업 잔재가 새 작업을 오염시키는 것을 막고 토큰 비용도 줄이는** 실전 습관이다.

### Plan 모드 — 큰 변경의 안전장치

```mermaid
flowchart LR
    T["Shift+Tab<br/>Plan 모드 ON"] --> P["Claude가 계획 제시<br/>수정 파일 · 테스트 · 위험 분석"]
    P --> D{"사용자 결정"}
    D -->|"y 승인"| E["실행<br/>Edit / Write / Bash"]
    D -->|"edit 수정"| P
    D -->|"n 거부"| X["재논의"]
    E --> V["테스트 · lint · git diff 검증"]
```

- 활성화: REPL에서 `Shift+Tab` 토글, `claude --plan-mode` 플래그, 또는 `settings.json`의 `"defaultMode": "plan"`
- 전용 명령: `/plan`(계획 보기), `/accept`(승인), `/reject`(거부)

워크샵의 시나리오 2(기능 추가)에서는 cursor 기반 페이지네이션 요구사항을 상세히 명시하고 Plan 모드로 진행해 **4분 23초 / 18,742 토큰 / 약 $0.18**로 리뷰 가능한 PR까지 만들어지는 과정을 보여준다. 교훈: **요구사항(파라미터, 헤더, 정렬, 호환성)을 구체적으로 쓸수록 의도와 다른 구현이 나올 확률이 급감한다.**

### 세션 관리

```bash
claude -c                    # 같은 디렉토리의 가장 최근 세션 이어가기
claude -r sess_abc123        # 세션 ID로 명시적 재개
claude --list-sessions       # 세션 목록
claude --search-sessions "pagination"   # 키워드 검색
```

`-c(--continue)`는 "디렉토리별 마지막 세션 자동", `-r(--resume)`은 "ID 지정" — 이 구분만 기억하면 된다.

---

## 6. 핵심 도구 (Core Capabilities)

```mermaid
mindmap
  root(("Claude Code<br/>도구"))
    파일
      Read("Read — 텍스트·이미지·PDF·ipynb")
      Edit("Edit — Find&Replace, 유일 매칭")
      Write("Write — 신규 파일 전용")
      NotebookEdit("NotebookEdit — 셀 단위")
    검색
      Grep("Grep — ripgrep 기반 내용 검색")
      Glob("Glob — 경로 패턴 매칭")
    실행
      Bash("Bash — 동기 실행")
      BashBG("Bash background + BashOutput/KillShell")
    웹
      WebSearch("WebSearch — 검색")
      WebFetch("WebFetch — URL 분석, 15분 캐시")
```

### 도구별 핵심 규칙

**Read** — 수정 전 반드시 Read 필수(안 하면 Edit이 에러). 기본 2,000줄, `offset/limit`으로 범위 지정. PNG/PDF/ipynb 같은 **멀티모달 입력**도 지원해 "design.png 보고 React 컴포넌트 만들어줘"가 가능하다.

**Edit** — `old_str`은 파일 내에서 **유일**해야 하며 들여쓰기까지 정확히 일치해야 한다. 앞뒤 2~3줄 컨텍스트를 포함하는 것이 요령. `replace_all: true`로 전체 치환. 원자적 적용이라 중간 상태가 없다.

**Write** — 신규 파일 전용(기존 파일이면 Edit 사용). 부모 디렉토리 자동 생성.

**Bash** — `description` 필수(권한 승인 화면에 표시), timeout 기본 120초/최대 600초. 위험 명령(`rm -rf`, `sudo`, `curl|sh`)은 자동 차단. **파일 변경은 Bash 대신 Edit/Write**가 원칙. 개발 서버·watch·장시간 빌드는 `run_in_background: true` → `BashOutput`으로 폴링, `KillShell`로 종료.

**Grep/Glob** — Grep은 내용, Glob은 경로. ripgrep이 `.gitignore`를 자동 인식해 `node_modules`가 알아서 제외된다. 대용량 파일은 "Grep으로 위치 찾기 → 그 주변만 Read"가 토큰 절약 정석 패턴.

```bash
# 보안 점검에 유용한 Grep 패턴 (하드코딩된 비밀 찾기)
Grep(pattern: "(sk-|api[_-]?key|secret)['\"]?[:=]['\"]")
```

**Git 워크플로** — 커밋 메시지는 diff를 분석해 Conventional Commits 형식으로 자동 작성, `gh pr create`로 Summary/Changes/Test Plan 갖춘 PR까지 생성. AI가 작성한 커밋/PR임을 표기(Co-Authored-By)하는 것이 투명성 측면에서 권장된다.

### 권한 3모드 비교

```mermaid
flowchart TD
    subgraph ASK["Ask 모드 (기본)"]
        A1["파일 수정·변경 명령마다<br/>y / N / q / a / d 확인"]
    end
    subgraph AUTO["Auto-accept 모드"]
        A2["ask 목록도 자동 진행<br/>deny는 여전히 차단<br/>Shift+Tab 토글"]
    end
    subgraph YOLO["Yolo 모드 ⚠️"]
        A3["--dangerously-skip-permissions<br/>모든 정책 무시 · 즉시 실행"]
    end
    ASK -->|"신뢰 가능한 반복 작업"| AUTO
    AUTO -->|"격리된 컨테이너/VM 한정"| YOLO
```

| 모드 | deny 동작 | 적합한 상황 |
|---|---|---|
| Ask (기본) | 차단 | 일상 대화형 작업 |
| Auto-accept | **여전히 차단** | 대량 반복 변경 + 사용자 모니터링 중 |
| Yolo | 무시됨 | 격리된 컨테이너/VM의 일회성 자동화만. 프로덕션 연결 머신·자격증명 있는 머신에서는 절대 금지 |

---

## 7. IDE 통합

| 환경 | 설치 | 특징 |
|---|---|---|
| VS Code | Marketplace "Claude Code" (Publisher: Anthropic) 또는 `code --install-extension anthropic.claude-code` | 사이드바, 선택 영역 전송, Plan 모드 토글, 우클릭 컨텍스트 메뉴 |
| JetBrains | Settings → Plugins → Marketplace | IntelliJ/PyCharm/WebStorm/GoLand 등 전 IDE 동일 플러그인 |
| Vim | tmux 분할(권장) + 커뮤니티 플러그인 | 한쪽 vim, 한쪽 claude |
| Neovim/Emacs | claude.nvim / claude.el (커뮤니티) | 내부적으로 claude CLI 호출 — CLI만 있으면 즉시 동작 |

VS Code에서 가장 강력한 기능은 **선택 영역 컨텍스트**다. 코드를 드래그 → "Ask Claude about this code" → 자연어 질문. `Cmd/Ctrl+Click`으로 여러 영역을 한 번에 보내 함수 간 관계 분석도 가능하다.

---

## 8. CLAUDE.md와 메모리 계층

Claude Code의 "기억"은 4계층 CLAUDE.md 파일로 관리되고, 세션 시작 시 **자동 병합되어 단일 컨텍스트**로 전달된다.

```mermaid
flowchart TD
    E["Enterprise — /etc/claude/CLAUDE.md<br/>조직 정책 · 보안 요건 · 표준 도구"]
    U["User — ~/.claude/CLAUDE.md<br/>개인 선호 · 코드 스타일 · 자주 쓰는 명령"]
    P["Project — ./CLAUDE.md<br/>프로젝트 구조 · 빌드/테스트 명령 · 컨벤션 (Git 공유)"]
    L["Local — ./.claude/local.md<br/>gitignore 처리 · 개인 로컬 환경 메모"]

    E --> U --> P --> L
    L --> M["병합 → 단일 컨텍스트로 Claude에 전달"]

    style E fill:#e8f0fe,stroke:#4285f4,color:#000
    style P fill:#e6f4ea,stroke:#34a853,color:#000
```

**충돌 시 우선순위: Local > Project > User > Enterprise** — 더 구체적이고 가까운 컨텍스트가 이긴다 (단, 보안 정책 같은 강제 사항은 Enterprise가 명시적으로 강제 가능).

### 실전 CLAUDE.md 예시 (Project)

```markdown
# Project: my-app

## Stack
- TypeScript 5.4 / React 18 / Vite 5
- Express 4 / Prisma / PostgreSQL 15

## Commands
- 개발: pnpm dev
- 테스트: pnpm test (감시: pnpm test:watch)
- 린트: pnpm lint

## Conventions
- 함수형 컴포넌트 + Hooks (Class 금지)
- 신규 API는 src/server/routes/ 아래 추가
- 모든 PR에는 테스트 동반 필수
```

### 관리 명령과 문법

| 기능 | 사용법 |
|---|---|
| 초안 자동 생성 | `/init` — 스택·구조·명령을 자동 분석해 초안 작성. 생성 후 팀 컨벤션은 직접 보강 |
| 대화형 편집 | `/memory` — 4개 파일 중 선택해 `$EDITOR`로 열기, 저장 즉시 반영 |
| 빠른 추가 | 메시지 맨 앞에 `#` — 적절한 섹션을 추론해 한 줄 추가 (`# pnpm 사용 (npm/yarn 대신)`) |
| 파일 임포트 | `@./docs/architecture.md` — 큰 CLAUDE.md 분할 관리, 재귀 임포트 지원 |

> 팁: `Don't` 섹션(예: "DB 직접 SQL 금지, ORM 사용")처럼 **금지 사항을 명시**하면 효과가 크다. Local Memory에는 비밀번호나 실제 API Key를 절대 적지 않는다.

---

## 9. 워크플로 패턴 8가지

Chapter 1의 하이라이트. 실무에서 Claude Code를 쓰는 8가지 대표 패턴이다.

### Pattern 1. EPC (Explore → Plan → Code)

```mermaid
flowchart LR
    EX["Explore<br/>Read · Grep으로<br/>현재 코드 파악"] --> PL["Plan<br/>단계별 계획 제시<br/>사용자 승인"] --> CO["Code<br/>합의된 범위 안에서<br/>Edit · Write · 테스트"]
```

Plan 모드와 결합해 "결제 모듈 재시도 로직 추가" 같은 작업을 탐색 → 계획(backoff 전략, 멱등성, 재시도 한도) → 승인 후 구현으로 진행한다.

### Pattern 2. TDD

```mermaid
flowchart LR
    R["① 실패 테스트 작성<br/>Red"] --> G["② 최소 구현<br/>Green"] --> F["③ 리팩토링<br/>테스트 유지"] --> R
```

실패하는 테스트가 **명확한 목표**가 되어 Claude가 헤매지 않는다 — TDD는 에이전트와 궁합이 특히 좋은 패턴.

### Pattern 3. 코드 리뷰

```bash
# 셀프 리뷰
> diff main..HEAD 한 후 발견 가능한 잠재적 이슈를 알려 줘
# → N+1 query 위험, precision 손실, 커버리지 미달 등 지적

# 타인 PR 리뷰
$ gh pr checkout 123
$ claude -p "이 PR이 우리 CLAUDE.md 컨벤션을 따르는지 검토해 줘"
```

### Pattern 4. Multi-Agent (Subagents)

```mermaid
flowchart TD
    M["Main Claude<br/>47개 파일 → 5개 영역 분할"] --> S1["Subagent 1<br/>src/api/*"]
    M --> S2["Subagent 2<br/>src/services/*"]
    M --> S3["Subagent 3<br/>src/components/*"]
    M --> S4["Subagent 4<br/>tests/*"]
    S1 & S2 & S3 & S4 --> S5["Subagent 5<br/>docs/* (의존성: 1~4 완료 후)"]
    S5 --> PR["결과 취합 → 통합 PR"]
```

각 Subagent는 **격리된 컨텍스트**에서 병렬 실행되어 시간 단축과 안전성을 동시에 얻는다 (Ch2에서 심화).

### Pattern 5. Visual — 이미지 입력

디자인 시안 PNG → React 컴포넌트 구현, 버그 스크린샷 → 원인 추정(overflow 등) 후 수정. 멀티모달 Read의 실전 활용.

### Pattern 6~7. Headless & Pipeline

```bash
# 일회성 헤드리스
$ claude -p "package.json에서 outdated 패키지 알려줘"

# Unix 파이프라인의 한 단계로
$ git log --since="1 week ago" --pretty=format:"%h %s" \
   | claude -p "지난 주 변경 사항을 카테고리별로 분류해 줘"

# JSON 출력 + jq 후처리
$ claude -p "사용된 환경변수 목록" --output-format json | jq '.structured_output'

# 안전한 자동화: 읽기 전용 도구만 허용 + 저렴한 모델
$ claude -p "코드베이스의 보안 이슈 스캔" \
    --allowed-tools "Read,Grep,Glob" --output-format json
```

`--output-format json`은 모델·토큰·비용·사용 도구·수정/읽은 파일·구조화 출력을 모두 담아 반환하므로, issues만 뽑아 GitHub Issue 자동 생성 같은 후속 자동화가 쉽다.

### Pattern 8. CI/CD 통합

```mermaid
sequenceDiagram
    participant PR as Pull Request
    participant GA as GitHub Actions
    participant CC as Claude Code (headless)
    participant GH as gh CLI

    PR->>GA: pull_request 이벤트
    GA->>GA: checkout (fetch-depth 0) + npm install -g
    GA->>CC: git diff | claude -p "리뷰해 줘"<br/>--allowed-tools "Read,Grep,Glob" --output-format json
    CC-->>GA: review.json
    GA->>GH: gh pr comment --body-file review.json
    GH-->>PR: 자동 리뷰 댓글
```

포인트: API Key는 GitHub Secrets 주입, `CLAUDE_DISABLE_UPDATE_CHECK=1`, **읽기 전용 도구만 허용**해 안전성 확보.

### 비용 관리

`/cost`로 모델별 토큰·비용, 캐시 효율, 일일 한도 대비 사용률을 확인한다. 절감 5원칙:

1. Sonnet을 기본으로 사용
2. `/cost` 상시 모니터링
3. 큰 작업은 분할
4. `/clear`로 컨텍스트 정기 초기화
5. 단순 작업은 `--model haiku` / Subagent에 작은 모델 위임

---

## 10. FAQ & 실습 랩

### FAQ 요약

| 질문 | 답 |
|---|---|
| Claude.ai 챗과 차이? | 챗은 범용 인터페이스, Claude Code는 도구 호출·파일 시스템·권한 모델을 갖춘 **코딩 전용 에이전트** |
| 사내망에서 사용? | Bedrock 또는 Vertex AI 경로 + 사내 프록시 (Ch3 Admin Setup에서 상세) |
| 내 코드가 학습에 사용? | 기본적으로 사용되지 않음. ZDR(Zero Data Retention) 옵션도 제공 |
| 다른 LLM 사용 가능? | Claude 모델 전용. 단 Bedrock/Vertex로 청구 경로만 다르게 선택 가능 |

### 실습 랩 5개

| Lab | 내용 | 시간 | 성공 기준 |
|---|---|---|---|
| 1 | 설치 + 첫 세션 | 15분 | doctor 통과, 인증 완료, Read 도구 호출 관찰 |
| 2 | CLAUDE.md 작성 (`/init` → 편집) | 20분 | 새 세션에서 컨벤션 자동 준수 확인 |
| 3 | 디버깅 시나리오 | 20분 | Read→Grep→Edit→test 자율 흐름 관찰 |
| 4 | Plan 모드 (soft delete 기능) | 20분 | 계획 검토·수정 요청·승인 사이클 경험 |
| 5 | Headless 자동화 (`-p`, JSON, 파이프) | 25분 | review.sh 자동화 스크립트 작성 |

> Lab 3의 조언이 인상적이다 — *"단순히 결과만 받지 말고 과정을 관찰하는 것이 학습에 더 중요하다."*

---

## 스터디 후기 — 핵심 3줄 요약

1. **Claude Code는 "도구를 가진 에이전트"다.** Read/Edit/Bash/Grep을 자율 루프로 돌리되, allow/ask/deny 권한 계층이 안전을 담보한다.
2. **CLAUDE.md가 반복 품질의 핵심이다.** 4계층 메모리(Enterprise > … > Local 우선순위)에 스택·명령·컨벤션·금지사항을 적어두면 매 세션이 정확해진다.
3. **패턴으로 일하라.** EPC + Plan 모드로 계획하고, TDD로 목표를 고정하고, Headless/JSON으로 파이프라인·CI까지 확장한다. 비용은 `/cost`와 `/clear`, 모델 선택으로 통제한다.

## 참고 자료

- 공식 문서: <https://code.claude.com/docs/ko/overview>
- GitHub: <https://github.com/anthropics/claude-code> / <https://github.com/anthropics/anthropic-cookbook>
- AWS Bedrock: <https://aws.amazon.com/bedrock/claude/>
- GCP Vertex AI: <https://cloud.google.com/vertex-ai/generative-ai>
- Model Context Protocol: <https://modelcontextprotocol.io>

---

*다음 글: Ch2. Agents & Subagents — 서브에이전트 시스템 깊이 파보기*
