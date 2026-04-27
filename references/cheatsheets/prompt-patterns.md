# 🤖 AI Prompt Patterns Cheatsheet

> Library các prompt patterns cho Claude Code, Cursor, Copilot — dành cho fullstack engineer 2026.
> Copy → adapt → use. Càng cụ thể càng tốt.

---

## 1. Anatomy of a Good Prompt

```
[ROLE]      Bạn là <role cụ thể>
[CONTEXT]   <Tech stack, file structure, conventions — link CLAUDE.md>
[TASK]      <Việc cụ thể, đo được>
[CONSTRAINTS] <Phải/không được>
[OUTPUT]    <Format mong muốn>
[EXAMPLES]  <1–2 ví dụ tốt nếu có>
```

**Anti-pattern**: "Help me with this code" → quá chung chung, AI sẽ guess sai.

---

## 2. The 7 Core Patterns

### 2.1. PLAN-FIRST (cho task lớn)

```
Tôi cần thêm feature: <description>.

KHÔNG VIẾT CODE NGAY. Trước tiên, hãy:

1. Hỏi 3–5 câu để clarify nếu thiếu thông tin.
2. List các file sẽ tạo/sửa (path + lý do mỗi file).
3. Outline approach (3–7 bullets).
4. List edge cases / risks.
5. Estimate effort (XS/S/M/L).

Sau khi tôi review plan, tôi sẽ approve hoặc điều chỉnh.
Chỉ implement khi tôi nói "approved".
```

**Khi dùng**: feature mới, refactor lớn, task > 200 LOC.

---

### 2.2. TEST-FIRST (TDD)

```
Tôi cần implement: <description>.

Acceptance criteria:
- <criterion 1>
- <criterion 2>
- <criterion 3>

Bước 1: Viết failing tests (JUnit 5 + AssertJ + Mockito) cover toàn bộ acceptance criteria.
Đừng implement gì cả. Chỉ tests.

Sau khi tôi confirm tests đúng intent, mới implement code.
```

**Khi dùng**: business logic phức tạp, edge cases nhiều.

---

### 2.3. DIFF-ONLY (sửa code có sẵn)

```
File hiện tại đính kèm.

Sửa duy nhất: <vấn đề cụ thể>.

Yêu cầu:
- Chỉ thay đổi tối thiểu cần thiết.
- KHÔNG refactor những phần khác.
- KHÔNG đổi format/import sort.
- Giữ nguyên naming convention hiện tại.
- Output dạng unified diff hoặc liệt kê chính xác từng thay đổi.

Trước khi đổi, giải thích trong 2–3 dòng vì sao thay đổi đó fix bug.
```

**Khi dùng**: bugfix, hotfix, sửa code legacy.

---

### 2.4. CONSTRAINT-STACKED (controlled generation)

```
Generate <thing>.

CONSTRAINTS:
1. Java 25 syntax (records, pattern matching where applicable)
2. Spring Boot 4.x (KHÔNG dùng API deprecated)
3. Constructor injection only — no @Autowired field
4. Tests: AssertJ (KHÔNG dùng Hamcrest, KHÔNG dùng JUnit assertions)
5. Naming: methods camelCase, classes PascalCase, packages lowercase
6. Mỗi public method: 1 dòng Javadoc tiếng Anh
7. Max method length: 30 lines

Nếu một constraint mâu thuẫn với best practice, dừng và hỏi tôi.
```

**Khi dùng**: maintain consistency với codebase có style đặc biệt.

---

### 2.5. CRITIQUE-LOOP (self-review)

```
Đây là code tôi vừa viết: <paste>.

Phân tích từ 3 góc nhìn:

1. SECURITY ENGINEER:
   - Có lỗ hổng nào không?
   - Input validation đầy đủ?
   - Authentication/authorization đúng?

2. PERFORMANCE ENGINEER:
   - N+1 query?
   - Memory leak?
   - Unnecessary allocations?

3. TEAM LEAD:
   - Naming rõ ràng?
   - Có over-engineer / under-engineer?
   - Maintenance khó hay dễ?

List top 5 issues, ưu tiên theo severity.
KHÔNG sửa code. Chỉ list. Tôi sẽ quyết định fix gì.
```

**Khi dùng**: trước khi tạo PR, hoặc tự review code AI generate.

---

### 2.6. HYPOTHESIS-DRIVEN (debug)

```
Bug: <symptom cụ thể>

Repro:
1. <step 1>
2. <step 2>
Expected: <X>
Actual: <Y>

Stack trace / log:
<paste>

Code liên quan: <file paths>

KHÔNG sửa gì cả. Trước hết:

1. List 3–5 hypothesis về nguyên nhân, từ likely → unlikely.
2. Với mỗi hypothesis, đề xuất 1 cách verify (log, breakpoint, test case).
3. Sau khi tôi verify, mới đề xuất fix.
```

**Khi dùng**: bug khó, nghi ngờ root cause không hiển nhiên.

---

### 2.7. SPEC-DRIVEN (đặc tả → code)

```
Đặc tả feature: <paste spec từ /docs/specs/>

Bước 1: Tóm tắt spec trong 5 bullets, mỗi bullet 1 acceptance criterion.

Bước 2: Liệt kê:
- Domain entities cần tạo/sửa
- API endpoints (method + path + DTO request/response)
- DB migrations cần
- Risks / open questions

Bước 3: Confirm với tôi spec đã đầy đủ chưa, có gì cần clarify không.

Chỉ chuyển sang code khi tôi nói "spec OK, generate scaffolding".
```

**Khi dùng**: feature lớn, có spec/PRD trong docs.

---

## 3. Domain-Specific Patterns

### 3.1. Spring Boot — generate REST endpoint

```
Generate REST endpoint cho:

Resource: <e.g., Tasks>
Operations: GET (list+pagination), GET by id, POST, PUT, DELETE

Codebase context:
- Spring Boot 4.0
- Existing pattern in `UserController` (đính kèm)
- DTO: record types, immutable
- Mapper: MapStruct
- Validation: Bean Validation
- Error: ProblemDetail (RFC 7807)
- Test: integration test với Testcontainers + REST-assured

Generate:
1. <Resource>Controller.java
2. <Resource>Service.java (method signature only, body = throw new UnsupportedOperationException)
3. CreateXxxReq, UpdateXxxReq DTOs
4. <Resource>ControllerIT.java với 5 test cases (200, 201, 400, 404, 422)

Mỗi file riêng, có file path comment trên đầu.
```

---

### 3.2. Angular — scaffold feature module

```
Scaffold feature module cho: <feature name>.

Tech stack:
- Angular 21, standalone, signals, OnPush
- NgRx Signal Store
- Angular Material UI
- Vitest + Angular Testing Library

Files cần generate:
1. `features/<name>/<name>.routes.ts` — lazy routes
2. `features/<name>/pages/<name>-list/<name>-list.ts` — list page (signal-based)
3. `features/<name>/pages/<name>-detail/<name>-detail.ts` — detail page
4. `features/<name>/data/<name>.store.ts` — Signal Store
5. `features/<name>/data/<name>.service.ts` — HTTP service
6. `features/<name>/<name>-list.spec.ts` — test với Testing Library

Pattern cụ thể: <attach existing feature như TasksFeature>.

Sau khi generate xong, list file paths + 1 dòng mô tả mỗi file.
```

---

### 3.3. SQL Migration — generate Flyway file

```
Tạo Flyway migration cho:

Goal: <e.g., "add notifications table">

Schema:
- table: notifications
- columns: id (uuid pk), user_id (uuid fk → users.id), type (varchar), message (text),
  read_at (timestamp null), created_at (timestamp not null default now)
- indexes: (user_id, created_at desc), (user_id, read_at) where read_at is null

CONSTRAINTS:
- File: `V<utc_timestamp>__add_notifications_table.sql`
- Idempotent (CREATE TABLE IF NOT EXISTS, CREATE INDEX IF NOT EXISTS)
- Postgres 17 syntax
- Comment trên mỗi block giải thích lý do

Output: chỉ file SQL. Không cần explanation kèm.
```

---

### 3.4. Test generation — focus on edge cases

```
Đính kèm: `OrderService.placeOrder` method.

Generate JUnit 5 tests với AssertJ + Mockito.

Coverage tối thiểu:
1. Happy path
2. Empty cart → throw IllegalStateException
3. Insufficient stock → throw InsufficientStockException
4. Concurrent stock decrement (mock 2 threads)
5. Payment failure → rollback (verify no order created)
6. User not authorized → throw AccessDeniedException
7. Quantity = 0 → throw ValidationException
8. Quantity = MAX_VALUE → throw ValidationException

Naming: `should<Behavior>When<Condition>`.
AAA pattern (Arrange / Act / Assert) explicit comments.
KHÔNG dùng @MockBean (slow). Dùng @Mock + @InjectMocks.
```

---

## 4. Bugfix Patterns

### 4.1. "Code này có vẻ chạy nhưng tôi không tin"

```
Phân tích code này: <paste>

Trả lời:

1. Code này thực sự làm gì? (mô tả từng dòng)
2. Có bug nào không? Liệt kê + severity.
3. Edge cases bị bỏ?
4. Test cases nào sẽ fail?

KHÔNG sửa code. Chỉ phân tích.
```

### 4.2. "Test pass nhưng feature vẫn lỗi"

```
- Code: <paste>
- Test: <paste>
- Bug repro: <steps>

Phân tích:

1. Test có thực sự test scenario của bug không?
2. Test có giả định gì không match production (mock, fixture, config)?
3. Test có miss assertion nào không?

Đề xuất 2–3 test cases mới để catch bug này.
```

### 4.3. "Performance regression"

```
- Endpoint: <e.g., GET /api/tasks>
- Trước: 50ms p95. Bây giờ: 800ms p95.
- Thay đổi gần đây: <PR links>

Hypothesize 3 nguyên nhân (DB query? cache miss? new validation? etc.)

Đề xuất:
1. Cách verify từng hypothesis (query log, profiler, EXPLAIN)
2. Quick fix (rollback?) vs proper fix
3. Cách test/monitor để không regress lại
```

---

## 5. Refactor Patterns

### 5.1. Extract method/component

```
Class này quá lớn: <paste>

Refactor:

1. Identify SRP violations — class này có mấy responsibilities?
2. Đề xuất split thành mấy class/component?
3. Mỗi class mới: tên, responsibility 1 dòng, methods nào move sang.
4. Migration plan: bước nào trước, bước nào sau, có break test nào không?

KHÔNG generate code. Plan trước, code sau khi tôi approve.
```

### 5.2. Modernize legacy code

```
Code Java 8 cũ: <paste>

Modernize sang Java 25:
- var thay những verbose declaration
- text blocks cho multiline string
- pattern matching trong switch / instanceof
- records thay POJO immutable
- streams thay imperative loop khi rõ ràng hơn
- Optional thay null check khi appropriate

KHÔNG đổi behavior. KHÔNG đổi public API.
Output: diff format với comment giải thích từng thay đổi.
```

---

## 6. Documentation Patterns

### 6.1. Generate README

```
Repo: <attach package.json + pom.xml + key files>

Tạo README.md với cấu trúc:

1. Title + 1-line description
2. Badges (build, coverage, license)
3. Demo screenshot/GIF placeholder
4. Quick start (3 commands max)
5. Tech stack
6. Folder structure
7. Development setup (chi tiết)
8. Testing
9. Deployment
10. Contributing
11. License

Tone: clear, concise, concrete. Không dùng marketing fluff.
Mọi command đều test được copy-paste ngay.
```

### 6.2. Generate ADR (Architecture Decision Record)

```
Tạo ADR theo template Michael Nygard.

Decision: <e.g., "Use Signal Store over NgRx classic">

Sections:
- Title
- Status (proposed / accepted / superseded)
- Context (vấn đề là gì, constraint nào)
- Decision (ta chọn gì)
- Consequences (positive + negative + risks)
- Alternatives considered (3–5 lựa chọn khác, vì sao loại)

Tone: factual, không "we believe", "we feel". Chỉ "we chose X because Y".
Length: 300–500 từ.
```

---

## 7. Anti-Patterns (đừng làm)

❌ **"Fix this code"** — không nói fix gì → AI fix theo intuition, có thể hỏng feature đang work.
✅ "Fix bug: khi user click Save với form rỗng, app crash thay vì show validation error."

❌ **Quá nhiều requirement trong 1 prompt** — AI sẽ làm nửa vời.
✅ Break thành 3–5 prompts tuần tự.

❌ **"Use best practices"** — AI không biết "best" cho codebase nào.
✅ "Follow patterns in `UserController.java` đính kèm."

❌ **Không đính kèm CLAUDE.md / context** — AI guess từ memory model.
✅ Luôn link / paste relevant files.

❌ **"Optimize this"** — AI optimize ngẫu nhiên, có thể hại.
✅ "p95 latency hiện tại 800ms, target 200ms. Endpoint này attached. Identify bottleneck."

❌ **Trust output mù** — copy-paste AI code mà không hiểu.
✅ Luôn đọc, hiểu, test trước khi commit.

---

## 8. Meta Patterns

### 8.1. "Teach me, don't just give answer"

```
Tôi đang học <topic>.

Đừng cho tôi đáp án ngay. Hướng dẫn theo Socratic method:

1. Hỏi tôi 1 câu để check hiểu hiện tại.
2. Sau khi tôi trả lời, đánh giá đúng/sai/missing.
3. Cho 1 hint nhỏ, hỏi tiếp.
4. Lặp đến khi tôi tự tìm ra.

Đừng skip steps cho dù tôi mất kiên nhẫn.
```

### 8.2. "Explain like I'm 5 / a senior"

```
Giải thích <concept> ở 3 levels:

1. ELI5 (5 tuổi): metaphor cuộc sống thường ngày, không thuật ngữ.
2. Junior dev: định nghĩa + 1 ví dụ code đơn giản.
3. Senior dev: trade-offs, edge cases, alternative approaches, when NOT to use.

Mỗi level <100 từ.
```

### 8.3. "Pre-mortem"

```
Tôi sắp làm <plan>.

Pre-mortem: giả sử 3 tháng sau dự án này thất bại. List 5 nguyên nhân thất bại likely nhất, từ technical → process → people.

Với mỗi nguyên nhân: 1 cách phòng ngừa.
```

---

## 9. Iteration Patterns

### 9.1. "Round 2"

```
Code bạn vừa generate: <paste hoặc reference>.

Issues:
- <issue 1>
- <issue 2>

Fix CHỈ những issue trên. KHÔNG đổi gì khác.
Output: diff hoặc updated file.
```

### 9.2. "Try again, but…"

```
Approach trước không phù hợp vì <lý do>.

Try lại với constraint mới:
- <new constraint 1>
- <new constraint 2>

Tóm tắt approach mới trong 3 dòng trước khi code.
```

---

## 10. Quick Templates (paste & fill)

```
ROLE: Senior Java engineer.
CONTEXT: <paste CLAUDE.md or summary>.
TASK: <one sentence>.
CONSTRAINTS: <bullets>.
OUTPUT: <expected format>.
```

```
Implement <feature> following the pattern in <existing file>.
Keep behavior identical to <reference>. Only change <specific aspect>.
Run tests after. Show diff.
```

```
Code review this PR:
<paste diff>

Focus on: security, N+1, edge cases.
Format: blocking / suggest / nit.
```

---

## 11. Tool-Specific Tips

### Claude Code
- Đặt `CLAUDE.md` ở root.
- Dùng slash commands `/plan`, `/test`, `/critique`.
- Long task: Plan → Approve → Implement → Test → Critique → Commit.

### Cursor
- Dùng `@file`, `@folder` để inject context.
- `@docs` để pin docs cụ thể (Spring, Angular).
- `Cmd-K` cho inline edit có scope.

### Copilot
- Comment giàu thông tin → completion tốt.
- "// Step 1: …" pattern guides multi-line completion.
- Không tin Copilot mù — luôn read suggestion.

---

## 12. Personal Best Prompts (lưu tại `prompts/best.md`)

> Sau mỗi tuần, copy 2–3 prompts hiệu quả nhất vào file riêng. Cuối 60 ngày sẽ có 30+ prompts đã proven.

```markdown
# My Best Prompts — week N

## P1: <slug>
Context: <when used>
Why effective: <1 line>

```
<prompt>
```

Result: <outcome>
```

---

> 🎯 **Cuối cùng**: Prompt là **kỹ năng kỹ thuật**. Treat it như viết code:
> - Versioning (lưu, iterate)
> - Testing (output có như expected?)
> - Sharing (PR review prompts với team)
