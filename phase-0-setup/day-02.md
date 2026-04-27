# Day 02 — AI Tooling Deep Dive (Claude Code, MCP, Prompt Patterns)

> 🎯 **Mục tiêu hôm nay**: Master Claude Code workflow, hiểu MCP, áp dụng được 5+ prompt patterns vào task thực tế.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Phân loại AI coding tools

| Loại | Ví dụ | Use case |
|---|---|---|
| **Inline autocomplete** | GitHub Copilot, Cursor Tab | Suggest next line/block |
| **IDE chat** | Cursor Chat, Cline, Continue | Chat về code đang xem |
| **Agentic CLI** | Claude Code, Aider, Goose | Autonomous tasks, cross-file |
| **Custom agents** | LangChain, AutoGPT-style | Specialized workflows |

**Tư duy đúng 2026**: Không phải "AI có hay không", mà là **right tool for right task**.

### 2. Claude Code architecture

```
┌─────────────────────────────────┐
│         Claude Code CLI          │
│  ┌─────────┐    ┌─────────────┐ │
│  │  Agent  │←──→│ Tool runtime│ │
│  └────┬────┘    └──────┬──────┘ │
└───────┼────────────────┼─────────┘
        │                │
        ↓                ↓
   [Anthropic         [Local: 
    Claude API]        FS, Bash, 
                       MCP servers]
```

Key concepts:
- **Conversation context**: AI nhớ cả session
- **Tool use**: AI có thể đọc/sửa file, chạy command, query MCP servers
- **Plan mode**: AI plan trước, hỏi confirmation
- **Autonomous mode**: AI tự thực thi (cần verify cuối)

### 3. MCP (Model Context Protocol) — sâu hơn

**Vấn đề MCP giải quyết**: Mỗi AI tool có cách kết nối tools/data riêng. → Fragmentation.

**MCP**: Open standard. AI tool A và B đều có thể dùng cùng MCP server (e.g., GitHub server).

**Architecture:**
```
┌──────────┐     MCP protocol      ┌──────────────┐
│  AI Tool │ ─────(JSON-RPC)─────→ │  MCP Server  │
│ (Client) │ ←───── Resources, ─── │ (Filesystem, │
│          │       Tools, Prompts  │   GitHub,..) │
└──────────┘                       └──────────────┘
```

**3 primitives của MCP**:
- **Resources**: Data có thể read (e.g., files, DB queries)
- **Tools**: Actions có thể call (e.g., create issue, send email)
- **Prompts**: Templated prompts (e.g., "Review code style")

### 4. Khi nào dùng cái gì?

| Tình huống | Tool tốt nhất |
|---|---|
| Viết tiếp 1 dòng code | Copilot inline |
| "Refactor function này" | Cursor Cmd+K |
| "Implement feature từ spec, chạy test, fix nếu fail" | Claude Code agent |
| "Giải thích codebase này cho tôi" | Claude Code (cd vào repo) |
| "Generate boilerplate CRUD" | Claude Code hoặc Cursor |
| "Brainstorm design options" | Claude.ai chat (web) |
| "Debug 1 error specific" | Cursor chat (đã có file context) |

---

## 🧪 Code-along (120 min)

### Part 1: Master Claude Code basics

#### Cài đặt (nếu chưa)
```bash
npm install -g @anthropic-ai/claude-code
claude auth login
```

#### Modes của Claude Code

```bash
# Interactive REPL
claude

# One-shot mode
claude -p "Generate Java record User with name, email, age"

# Continue last session
claude --resume

# With specific working directory
cd ~/my-project && claude
```

#### Slash commands trong REPL
- `/help` — list commands
- `/init` — generate CLAUDE.md
- `/clear` — clear conversation, keep CLAUDE.md
- `/cost` — show token/cost usage
- `/model` — switch model
- `/exit` — quit

### Part 2: Build CLAUDE.md đúng cách

Tạo project test:
```bash
mkdir ~/dev/playground/day02 && cd ~/dev/playground/day02
git init
mkdir hello-claude-md && cd hello-claude-md
git init
```

Tạo `CLAUDE.md`:
```markdown
# CLAUDE.md

## Project: User Management Service

A simple Spring Boot 4 service to manage users (CRUD).

## Tech stack
- Language: Java 25
- Framework: Spring Boot 4.0.5 (Spring 7, Security 7)
- Build: Maven 4
- Database: PostgreSQL 17 (via Testcontainers in tests)
- Test: JUnit 5, AssertJ, Mockito, Testcontainers

## Code conventions
- **No Lombok** — use Java records and explicit code
- Package structure:
  - `controller/` — REST controllers
  - `service/` — Business logic
  - `repository/` — Data access (JPA)
  - `domain/` — Entities, value objects
  - `dto/` — Request/Response DTOs
  - `config/` — Spring configurations
- Java style: Google Java Style, max 120 chars/line
- Naming:
  - Records for DTO: `UserCreateRequest`, `UserResponse`
  - Entity: `UserEntity` (suffix to avoid clash)
  - Service interface + impl: `UserService` + `UserServiceImpl`

## Testing requirements
- Unit tests for service layer (Mockito)
- Integration tests for controllers (@SpringBootTest + Testcontainers)
- Min coverage: 75%
- Test naming: `methodName_should_doX_when_conditionY`

## Constraints
- DO NOT add new dependencies without asking
- DO NOT use `field injection` — constructor injection only
- DO NOT swallow exceptions — log + rethrow or convert
- DO NOT log sensitive data (passwords, tokens, PII)

## How to run
- `./mvnw spring-boot:run` — start app
- `./mvnw test` — run tests
- `docker compose up postgres -d` — start local DB
```

### Part 3: Test plan-first prompting

Trong Claude Code:
```
> Tôi muốn implement endpoint POST /users để tạo user mới.
> Body: { "name": "...", "email": "...", "age": ... }
> Validate: name 2-100 chars, email format, age 0-150.
> Lưu vào DB Postgres. Trả 201 Created.
> 
> Trước khi code, hãy:
> 1. List files sẽ tạo
> 2. Define DTO + entity (chỉ schema, không impl)
> 3. List test cases (positive + edge + negative)
> 4. Identify potential issues
> CHỜ tôi confirm.
```

### Part 4: MCP setup demo

#### Cài đặt MCP filesystem server
```bash
# Nếu dùng Claude Desktop, edit config:
# macOS: ~/Library/Application Support/Claude/claude_desktop_config.json
# Windows: %APPDATA%/Claude/claude_desktop_config.json
```

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/yourname/dev/playground"
      ]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."
      }
    }
  }
}
```

#### Test với MCP Inspector
```bash
npx @modelcontextprotocol/inspector

# Mở browser http://localhost:5173
# Chọn server: filesystem
# Test list_directory, read_file, write_file
```

> 💡 Day 57 sẽ build custom MCP server. Hôm nay chỉ cần biết khái niệm.

### Part 5: Cursor / Windsurf workflow

Mở Cursor (hoặc VS Code + Cline). Open project `hello-spring` Day 1.

**Test 3 modes**:

1. **Tab autocomplete**: Trong code, gõ `@GetMapping("/products` → đợi suggestion → đọc kỹ → Tab nếu OK.

2. **Cmd+K (inline edit)**: Highlight method → Cmd+K → "Add input validation".

3. **Chat mode (Cmd+L)**: "How does Spring Boot auto-configure my datasource?".

→ Quan sát: tool nào tự nhiên cho task nào?

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 2.1 — Viết CLAUDE.md cho 1 project có sẵn

Clone https://github.com/spring-projects/spring-petclinic (đây là canonical Spring example):

```bash
git clone https://github.com/spring-projects/spring-petclinic ~/dev/playground/day02/petclinic
cd ~/dev/playground/day02/petclinic
```

Yêu cầu:
1. Đọc README + browse code 15 phút
2. Viết CLAUDE.md mô tả project (như nếu bạn là maintainer)
3. Bao gồm: tech stack, conventions, how to run, what NOT to change

**Acceptance**: CLAUDE.md đủ để 1 AI tool mới hiểu project mà không cần thêm context.

### Bài 2.2 — Plan-first prompt template

Tạo file `prompts/plan-first.md` ở `~/dev/playground/day02/`:
```markdown
# Plan-first prompt template

Yêu cầu: [TASK_DESCRIPTION]

Trước khi code, hãy plan:
1. Files sẽ tạo/sửa: ...
2. Tóm tắt thay đổi: ...
3. Edge cases cần handle: ...
4. Test cases: ...
5. Potential issues (security, perf, breaking change): ...
6. Open questions cho tôi: ...

CHỜ confirm rồi mới implement.
```

→ Save làm template để reuse hằng ngày.

### Bài 2.3 — So sánh prompt quality

Cho yêu cầu: "Add password reset feature".

Viết 2 prompts:
- **Bad**: 1-2 câu vague
- **Good**: detailed với constraints

Run cả 2 với Claude Code, so sánh output. Note:
- Output nào dùng được hơn?
- AI hiểu đúng intent của bạn ở prompt nào?

---

## 🟡 Bài tập trung bình (90 min)

### Bài 2.4 — Reverse-engineer 1 codebase với Claude Code

Clone repo lạ (chưa biết): https://github.com/karatelabs/karate

```bash
cd ~/dev/playground/day02
git clone https://github.com/karatelabs/karate
cd karate
claude
```

Trong Claude Code:
```
> Tôi mới clone repo này. Hãy giúp tôi hiểu:
> 1. Project này làm gì (main use case)?
> 2. Architecture chính như thế nào?
> 3. Entry point ở đâu (file/class nào)?
> 4. Modules chính và relationship?
> 5. Patterns đáng học?
>
> Output dạng markdown summary, dài khoảng 500 từ.
```

**Acceptance**: 
- Save output thành `karate-walkthrough.md`
- Verify lại bằng cách đọc README — AI mô tả có đúng không?

> 💡 Đây là **superpower của AI**: onboard codebase nhanh hơn 10x.

### Bài 2.5 — Test-driven prompting

Trong project `hello-spring` (Day 1), thêm endpoint `/users`. Sử dụng test-driven prompt:

```
> Tôi muốn endpoint POST /users.
> Body: { "name": "...", "email": "...", "age": ... }
> 
> Step 1: Hãy viết JUnit test cho controller (@WebMvcTest) với test cases:
> - Happy path: tạo user thành công, trả 201
> - Invalid name (rỗng): trả 400 với message rõ ràng
> - Invalid email (không có @): trả 400
> - Age âm: trả 400
> - Age > 150: trả 400
> - Missing field: trả 400
> 
> KHÔNG implement controller/service/entity. Chỉ test trước.
> Tôi sẽ approve test, sau đó bạn implement code pass tests.
```

Sau khi AI viết test:
- Đọc kỹ test
- Run test (sẽ fail vì chưa có code)
- Approve và yêu cầu implement code

**Acceptance**: Test-first workflow chạy được. Code pass tất cả tests.

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 2.6 — Spec-driven mini-project

Viết spec file `spec/feature-todo.md`:

```markdown
# Feature Spec: Todo List API

## Goal
Provide REST API to manage personal todos.

## User stories
- As a user, I can create a todo with title and optional description
- As a user, I can list my todos (paginated)
- As a user, I can mark a todo as done
- As a user, I can delete a todo
- As a user, I can filter todos by status (open/done)

## Acceptance criteria
- POST /api/v1/todos: 201 Created with location header
- GET /api/v1/todos?page=0&size=20&status=open: 200 with paginated response
- PATCH /api/v1/todos/{id}/done: 200 OK
- DELETE /api/v1/todos/{id}: 204 No Content
- All endpoints must validate inputs
- Response in RFC 7807 ProblemDetail when error

## Out of scope
- Authentication (later)
- Categories/tags (later)
- Sharing (later)

## Tech requirements
- Java 25, Spring Boot 4.0.5
- In-memory storage (Map<UUID, Todo>) for now
- Records for DTOs
- Tests: @WebMvcTest for controller, @SpringBootTest for integration
```

Yêu cầu Claude Code implement từ spec này. Quan sát:
- AI có hiểu hết spec không?
- Có miss điểm nào không?
- Test có đủ không?

**Acceptance**:
- Toàn bộ feature implement được
- Test coverage > 80%
- Bạn hiểu mọi dòng code

### Bài 2.7 — Custom slash command (advanced)

Claude Code support custom commands. Tạo `~/.claude/commands/review.md`:

```markdown
Review the changed files in current git status.

For each file:
1. List potential issues (security, performance, code quality)
2. Suggest improvements
3. Rate quality 1-10 with reason

Output as markdown.
```

Trong Claude Code:
```
/review
```

→ AI sẽ chạy git status, đọc files, review.

**Acceptance**: Custom command hoạt động trên project bài 2.6.

---

## 🤖 AI Pair Programming Task

### Task: Refactor với constraints

Trong project `petclinic` (clone bài 2.1), pick 1 controller bất kỳ (e.g., `OwnerController`).

Yêu cầu Claude Code:
```
> Refactor `OwnerController` trong project petclinic này:
> 
> Constraints (HARD):
> - KHÔNG thay đổi public API (URL, method signatures, return types)
> - KHÔNG thêm dependency mới
> - Tất cả test phải vẫn pass
> - Java 25 idiomatic preferred
> 
> Goals:
> - Improve readability
> - Extract helpers nếu method dài > 30 dòng
> - Replace if-else chains bằng pattern matching nếu phù hợp
> - Add Javadoc cho public methods
> 
> Trước khi refactor, hãy plan: list các thay đổi sẽ làm với reasoning.
> Sau khi refactor, run tests và confirm pass.
```

Quan sát:
- AI có tuân thủ constraints không?
- Test có pass không?
- Code thực sự "clean hơn" hay chỉ "khác hơn"?

**Reflection trong daily journal**:
- 1 thay đổi của AI bạn agree
- 1 thay đổi bạn disagree (và tại sao)
- 1 điều AI làm tốt mà bạn không nghĩ tới
- 1 điều bạn cần dạy AI lần sau

---

## ✅ Self-check Checklist

- [ ] Đã viết được CLAUDE.md từ scratch cho 1 project
- [ ] Master 5+ slash commands của Claude Code
- [ ] Hiểu MCP architecture (3 primitives)
- [ ] Đã setup ít nhất 1 MCP server (filesystem hoặc github)
- [ ] Áp dụng được plan-first prompting
- [ ] Áp dụng được test-driven prompting
- [ ] Refactor 1 file với constraint-stacked prompt
- [ ] So sánh được Copilot vs Cursor vs Claude Code use cases

---

## 📎 References

### Claude Code official
- [Claude Code documentation](https://docs.claude.com/en/docs/claude-code)
- [Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices)

### MCP
- [Model Context Protocol intro](https://modelcontextprotocol.io/introduction)
- [MCP Server Examples](https://github.com/modelcontextprotocol/servers)
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector)

### Prompt patterns
- [Anthropic prompt library](https://docs.claude.com/en/prompt-library/library)
- [Simon Willison's LLM resources](https://simonwillison.net/tags/prompt-engineering/)

### Comparing tools
- [Cursor vs Claude Code (community discussions)](https://www.reddit.com/r/ClaudeAI/)

---

## 📝 Daily Journal Prompt

1. Hôm nay AI tool nào surprise bạn nhất? Bằng cách nào?
2. Anti-pattern nào bạn thấy mình hay mắc?
3. 1 prompt pattern nào bạn nghĩ sẽ dùng hằng ngày?

---

**Tomorrow**: `day-03.md` — Project Workflow (Conventional Commits, Branching, PR Process).
