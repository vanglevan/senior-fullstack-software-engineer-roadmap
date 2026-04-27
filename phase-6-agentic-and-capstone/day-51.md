# Day 51 — Agentic Engineering Deep Dive

## 🎯 Mục tiêu hôm nay

- Hiểu **agent loop**: perceive → plan → act → observe → reflect
- Phân biệt **chat assistant** vs **autonomous agent** vs **orchestrated agents**
- Master Claude Code workflow nâng cao: subagents, hooks, slash commands
- Build personal **agentic toolkit**: scripts + prompts + MCP servers
- Hiểu khi nào **không** dùng agent (over-engineering trap)

**Time budget**: 6-7 giờ

---

## 📚 Lý thuyết (90 min)

### Spectrum of AI usage

```
[Chat]              [Augmented]         [Agentic]            [Autonomous]
"giải thích..."  →  "viết code này..."  →  "implement feature  →  "monitor prod,
                                            X từ A→Z"             auto-rollback nếu lỗi"

CONTROL: ████████  CONTROL: ██████      CONTROL: ████        CONTROL: ██
RISK:    ░░░░░░░░  RISK:    ███         RISK:    ██████      RISK:    ████████
```

> **Engineer's job (2026)**: dịch chuyển bên trái (control cao) sang bên phải (control thấp) **một cách an toàn** — không nhảy thẳng sang autonomy.

### Agent loop chi tiết

```
┌─────────────────────────────────────────────────────────────┐
│                    ┌──────────┐                             │
│                    │ PERCEIVE │ ← context (files, tools)    │
│                    └────┬─────┘                             │
│                         ▼                                   │
│                    ┌──────────┐                             │
│                    │   PLAN   │ ← decompose into steps      │
│                    └────┬─────┘                             │
│                         ▼                                   │
│                    ┌──────────┐                             │
│                    │   ACT    │ ← call tools (read/edit/run)│
│                    └────┬─────┘                             │
│                         ▼                                   │
│                    ┌──────────┐                             │
│                    │ OBSERVE  │ ← read outputs, errors      │
│                    └────┬─────┘                             │
│                         ▼                                   │
│                    ┌──────────┐                             │
│                    │ REFLECT  │ ← did it work? if not, why? │
│                    └────┬─────┘                             │
│                         ▼                                   │
│                    [done? → exit]                           │
│                    [no? → loop]                             │
└─────────────────────────────────────────────────────────────┘
```

### Khi nào dùng agent vs không

| Dùng agent ✅ | Không dùng ❌ |
|---|---|
| Task có thể verify (test, build) | Task subjective ("đẹp hơn") |
| Lặp lại pattern (CRUD, refactor) | Critical security code |
| Lớn (> 4h human effort) | Quick fix (< 5 phút) |
| Cần nhiều context (đọc 20+ files) | Đã biết chính xác phải làm gì |
| Có guardrails (test suite, types) | Codebase không có test |

---

## 🧪 Code-along: Claude Code advanced (90 min)

### CLAUDE.md production-grade

```markdown
# TaskFlow — Claude Code Project Memory

## Project overview
TaskFlow is a task management SaaS. Stack: Java 25 + Spring Boot 4 + Angular 21.

## Architecture decisions
- DB: Postgres 17 with Flyway migrations
- Cache: Redis (cache-aside pattern, see UserService for canonical example)
- Auth: JWT access (15min) + refresh token rotation (cookie httpOnly)
- API style: REST with OpenAPI spec (/openapi.yaml is source of truth for public endpoints)
- Frontend state: Angular Signals + NgRx Signal Store (no NgRx classic)
- Test: JUnit 5 + AssertJ + Testcontainers (BE), Vitest + Playwright (FE)

## Conventions
- Java: package by feature (`com.taskflow.tasks`, `com.taskflow.users`)
- Java: records for DTOs, sealed interfaces for events
- Java: prefer constructor injection (no @Autowired field)
- TS: standalone components, OnPush change detection always
- TS: signals for state, RxJS only at boundaries (HTTP, WebSocket)
- Commits: Conventional Commits enforced via commitlint
- PR: max 400 LOC, otherwise split

## Forbidden
- DON'T add new dependencies without asking
- DON'T modify migrations after they're applied (create new ones)
- DON'T touch security/* without explicit instruction
- DON'T use `any` in TS, prefer `unknown` then narrow
- DON'T disable tests to make CI pass

## Common commands
- `./mvnw verify` — full backend test
- `./mvnw spring-boot:run` — run backend
- `pnpm dev` — frontend dev server
- `pnpm test` — frontend unit tests
- `docker compose up --watch` — full stack hot reload
- `./scripts/migrate.sh` — apply Flyway migrations

## Testing rules
- Unit test: 1 file per class, mock externals
- Integration: Testcontainers, test against real Postgres + Redis
- E2E: Playwright, 1 happy path + 1 unhappy per feature
- Coverage: keep > 80% for BE, > 70% for FE

## Key files (read these for context)
- @backend/src/main/java/com/taskflow/tasks/TaskService.java — canonical service pattern
- @backend/src/main/java/com/taskflow/common/exception/GlobalExceptionHandler.java — error handling
- @frontend/src/app/features/tasks/task.store.ts — signal store pattern
- @docs/architecture/decisions/ — ADRs
```

### Slash commands (`.claude/commands/`)

`.claude/commands/new-feature.md`:
```markdown
---
description: Scaffold a new feature from a one-line spec
allowed-tools: Read, Edit, Write, Bash(./mvnw test:*), Bash(pnpm test:*)
---

Read the user's request below and:

1. **PLAN PHASE** — Output plan in this format, no code yet:
   - Backend: entities, services, controllers needed
   - Frontend: components, services, routes needed
   - Tests: list test cases (BE + FE)
   - Migrations: SQL needed
   STOP and ask for approval.

2. **IMPLEMENT PHASE** — only after I say "approved":
   - Generate migration first
   - Backend: entity → repository → service → controller (TDD)
   - Frontend: service → component → route
   - Run `./mvnw test` and `pnpm test` after each layer
   - Stop on first test failure, report

3. **REVIEW PHASE** — at end:
   - Diff summary
   - List edge cases NOT handled (pagination? auth? validation?)
   - Suggest follow-up tickets

User request: $ARGUMENTS
```

Usage:
```
/new-feature add task comments with @mentions
```

### Subagents

`.claude/agents/security-reviewer.md`:
```markdown
---
description: Reviews code changes for security issues
tools: Read, Grep, Bash(git diff:*)
---

You are a security-focused code reviewer. Your ONLY job is to find security issues.

Review the diff and report:
1. **CRITICAL** — must block merge (SQL injection, XSS, auth bypass, secrets in code)
2. **HIGH** — fix before deploy (missing input validation, weak crypto)
3. **MEDIUM** — fix this sprint (verbose error messages, missing rate limit)
4. **LOW** — track in backlog

For each finding:
- File:line
- Vulnerability type (OWASP / CWE)
- Why it matters
- Concrete fix

Don't comment on code style. Don't suggest features. Only security.

Format: Markdown table, sorted by severity.
```

Trong main thread:
```
> Use the security-reviewer subagent to review my last 3 commits.
```

### Hooks

`.claude/hooks/before-edit.sh`:
```bash
#!/bin/bash
# Block edits to migrations
if [[ "$1" == *db/migration* ]]; then
    echo "ERROR: Cannot modify applied migrations. Create a new one." >&2
    exit 1
fi
```

`.claude/hooks/after-edit.sh`:
```bash
#!/bin/bash
# Auto-format on save
case "$1" in
    *.java) ./mvnw -q spotless:apply -DspotlessFiles="$1" ;;
    *.ts|*.tsx) pnpm prettier --write "$1" ;;
esac
```

---

## 🧪 Build agentic toolkit (60 min)

### Personal scripts collection (`~/agent-toolkit/`)

```
~/agent-toolkit/
├── prompts/
│   ├── plan-first.md
│   ├── critique.md
│   ├── refactor.md
│   └── debug-loop.md
├── claude-md/
│   ├── spring-boot.md         (template)
│   ├── angular.md             (template)
│   └── monorepo.md            (template)
├── workflows/
│   ├── new-feature.sh
│   ├── code-review.sh
│   └── test-coverage.sh
└── README.md
```

### Example: refactor prompt

```markdown
# Refactor Prompt Template

You are refactoring code. Rules:
1. Behavior must NOT change. All existing tests must pass.
2. Make ONE type of change at a time. Don't mix renaming + extracting + inlining.
3. After each change, run tests. Don't proceed if red.
4. If tests don't exist for the code being refactored, STOP and write characterization tests first.
5. Commit after each successful refactor with message `refactor: <what>`.

Refactoring requested: $REFACTOR_TYPE
Target file(s): $FILES
```

---

## 🟢 Bài tập cơ bản (60 min)

1. Tạo `CLAUDE.md` đầy đủ cho TaskFlow theo template trên.
2. Tạo 3 slash commands: `/new-feature`, `/fix-bug`, `/add-test`.
3. Test mỗi command với 1 task thật → đo thời gian saved vs without.

## 🟡 Bài tập trung bình (90 min)

**Build subagent suite**:
- `architect.md` — high-level design, không code
- `implementer.md` — viết code dựa trên plan
- `reviewer.md` — review code thay đổi
- `documenter.md` — viết docs sau implementation

Workflow: Architect plan → Implementer code → Reviewer critique → Implementer fix → Documenter docs.

So sánh với 1-shot prompt (mọi thứ trong 1 conversation) → cái nào quality cao hơn?

## 🔴 Bài tập nâng cao (90 min)

**Self-correcting agent**:
Setup pipeline:
1. Claude Code generates code cho 1 ticket
2. Auto run `./mvnw verify` + `pnpm test`
3. Nếu fail → output passed back vào Claude, yêu cầu fix
4. Lặp tối đa 5 lần
5. Nếu vẫn fail sau 5 lần → halt + tag human

Implementation:
```bash
#!/bin/bash
MAX_ITER=5
for i in $(seq 1 $MAX_ITER); do
    claude run "Implement ticket $1" --output-file output.diff
    git apply output.diff
    if ./mvnw verify && cd frontend && pnpm test; then
        echo "✅ Passed at iteration $i"
        exit 0
    fi
    echo "❌ Failed iteration $i, feeding back..."
    # capture errors and feed to next iteration
done
echo "🚨 Max iterations reached. Tagging human."
exit 1
```

Đo: ticket nào dùng được pattern này, ticket nào không.

---

## 🤖 AI Pair Programming Task (mandatory)

**Meta task**: Hôm nay bạn không dùng AI để viết feature mà dùng AI để **build hệ thống dùng AI**.

> "Help me design a personal agentic engineering toolkit. Output:
> 1. Folder structure (~/agent-toolkit/)
> 2. 5 most useful prompt templates (with rationale why each one)
> 3. 3 most useful slash commands cho daily Spring Boot + Angular work
> 4. 1 self-correcting workflow tôi có thể setup trong < 1h
> 5. Anti-patterns: 3 thứ tôi nên TRÁNH khi build agent (over-automation, hallucination amplification, etc.)"

Apply outputs vào real toolkit. Document trong git repo riêng `agent-toolkit/`.

---

## ✅ Self-check

- [ ] CLAUDE.md có đầy đủ project context (architecture, conventions, forbidden, commands, key files)
- [ ] Có ít nhất 3 slash commands custom
- [ ] Hiểu khi nào dùng subagent (separate context, focused role)
- [ ] Phân biệt augmented vs agentic vs autonomous
- [ ] List được 5 anti-patterns của AI engineering

## 📎 References

- [Anthropic Engineering — Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Claude Code Subagents Docs](https://docs.claude.com/en/docs/claude-code/sub-agents)
- [LangChain Agent Docs (concepts apply broadly)](https://python.langchain.com/docs/concepts/agents/)
- Book: *AI Engineering* by Chip Huyen (2025)

## 📝 Daily journal

> Đến hôm nay bạn đã làm việc với AI 51 ngày liên tục. List:
> 1. 3 task AI làm tốt hơn bạn rất nhiều
> 2. 3 task AI vẫn tệ hơn bạn rõ ràng
> 3. 3 thói quen "AI-paranoia" bạn đã hình thành (luôn review diff, luôn run test, luôn commit nhỏ...)
