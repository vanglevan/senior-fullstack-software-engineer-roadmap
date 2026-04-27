# 03 — AI Agentic Playbook ⭐

> **File quan trọng nhất của plan này.** Đọc 2-3 lần trước Day 1. Re-read khi bắt đầu mỗi phase.

---

## 🎯 Tại sao cần file này?

Trong 2026, ai cũng dùng AI. Nhưng **dùng đúng** thì khác **dùng nhiều**. File này là kim chỉ nam giúp mentee:
1. Hiểu **AI làm được gì / không làm được gì**
2. Biết **khi nào nên / không nên** dùng AI
3. Biết các **patterns/anti-patterns** khi pair với AI
4. Biết cách **review** code AI generate

---

## 🧭 Nguyên tắc cốt lõi (đọc thuộc lòng)

### 1. **AI-augmented, không AI-dependent**

Bạn là driver, AI là copilot. Driver phải **hiểu đường đi**. Copilot có thể đề xuất route, nhưng quyết định cuối cùng là driver.

**Test thử**: Nếu đột nhiên không có AI 1 ngày, bạn vẫn code được không? Nếu không → bạn đang dependent.

### 2. **Context is everything**

AI không đọc được suy nghĩ. Output của AI = function(input context). Context tệ = output tệ.

3 lớp context cần cung cấp:
- **Goal context**: Bạn đang muốn gì?
- **Code context**: Code hiện tại ra sao?
- **Constraint context**: Không được làm gì? (style, security, perf...)

### 3. **Trust but verify**

AI có thể bịa code, bịa API, bịa version. Luôn verify:
- Code có compile/run không?
- Test có pass không?
- Có security issue không?
- Có match với spec không?

### 4. **Hiểu trước khi accept**

Nếu không hiểu code AI generate → **đừng accept**. Hỏi AI giải thích, hoặc Google. Hiểu rồi mới merge.

> ⚠️ Anti-pattern phổ biến: "Nó chạy được nên tôi cứ dùng" — trong production, đây là cách tạo bug và security hole.

### 5. **AI scale ý tưởng tốt, không scale chất lượng**

AI giúp bạn implement nhanh hơn, nhưng không thay thế judgment về:
- Architecture decisions
- Trade-offs (perf vs simplicity, security vs UX...)
- Code review (deep, not just lint)
- Domain knowledge

---

## 🛠️ AI Tools — Khi nào dùng cái nào?

### GitHub Copilot (inline autocomplete)

✅ **Tốt cho**:
- Boilerplate (getter/setter, constructors, JSDoc)
- Lặp lại pattern đã thấy trong file (e.g., test cases tương tự)
- Auto-complete obvious next step

❌ **Không tốt cho**:
- Logic phức tạp
- Cross-file reasoning
- Architecture decisions

**Workflow**: Để Copilot suggest, đọc kỹ, **Tab nếu match ý đồ**, **Esc** nếu không.

---

### Cursor / Windsurf (IDE-based AI chat + edit)

✅ **Tốt cho**:
- Chat về code đang xem
- Multi-file edit có scope rõ ràng
- Refactor 1 file
- Generate test cho file hiện tại

❌ **Không tốt cho**:
- Tasks > 30 minutes (lose context)
- Cần chạy command + verify nhiều lần
- Codebase rất lớn (cần explore + plan)

**Workflow**:
1. Highlight code → Cmd+K → mô tả thay đổi
2. Review diff → Accept / Reject
3. Test → nếu fail, feedback lại

---

### Claude Code (CLI agentic)

✅ **Tốt cho**:
- **Autonomous tasks**: refactor cross-file, implement feature từ spec
- **Long-running**: viết test suite, migrate version
- **Repetitive automation**: fix lint cả repo, rename across files
- **Spec-driven dev**: từ markdown spec → working code
- **Codebase exploration**: "Giải thích flow auth trong repo này"

❌ **Không tốt cho**:
- Quick 1-line edit (overhead lớn)
- Quyết định business / product

**Workflow** (sẽ học sâu Day 51-52):
1. Setup `CLAUDE.md` cho project
2. Viết spec rõ ràng
3. Run `claude` → cho task
4. Theo dõi nhưng không micromanage
5. Review diff cuối cùng

---

## 📐 Context Engineering Patterns

### Pattern 1: CLAUDE.md / AGENTS.md (project-level context)

File ở root project, AI tự động đọc khi work với codebase.

**Template** (xem `templates/claude-md-template.md`):

```markdown
# Project Context for AI

## Tech stack
- Backend: Java 25, Spring Boot 4.0.5, PostgreSQL 17
- Frontend: Angular 21, TypeScript 5.9, pnpm
- Test: JUnit 5 + Mockito + Testcontainers, Vitest + Playwright

## Project structure
- `apps/api`: Spring Boot REST API
- `apps/web`: Angular SPA
- `libs/shared`: shared TypeScript types

## Conventions
- Java: Google Java Style, max line 120
- TypeScript: Airbnb, strict mode
- Commits: Conventional Commits (feat/fix/chore/...)
- Branch naming: `<type>/<ticket>-<slug>` e.g., `feat/TASK-123-add-login`

## Constraints
- KHÔNG dùng Lombok (preference)
- KHÔNG commit `.env` files
- TẤT CẢ public REST endpoint phải có OpenAPI annotation
- TẤT CẢ Angular components phải standalone

## Test requirements
- Min coverage: 70%
- Service layer: must have unit test
- Controller layer: must have integration test (Testcontainers)

## How to run
- Backend: `cd apps/api && ./mvnw spring-boot:run`
- Frontend: `cd apps/web && pnpm start`
- Tests: `pnpm test:all`
```

### Pattern 2: Inline context comments

Khi cần highlight cho AI:
```typescript
// AI: This component must use signals only, NO Observable.
// AI: Performance critical — avoid recomputation.
@Component({...})
export class HotComponent { ... }
```

### Pattern 3: Reference example

Khi muốn AI follow style/pattern có sẵn:
```
> "Refactor `OrderService` theo pattern của `UserService.java`. Giữ nguyên test interface."
```

### Pattern 4: Constraint stacking

```
> "Implement `searchProducts` endpoint với:
> - Pagination (page, size, default 20)
> - Sort (multi-field)
> - Filter (status, category, price range)
> - Validation: page≥0, size≤100
> - Return RFC 7807 ProblemDetail khi error
> - Add OpenAPI annotation
> - Add integration test với Testcontainers
> - KHÔNG dùng JPA Specification, dùng QueryDSL nếu cần"
```

---

## 🎯 Prompt Patterns cho coding tasks

### 1. Plan-first prompting

Trước khi code, ép AI plan:

```
> "Trước khi viết code, hãy:
> 1. Liệt kê các files sẽ thay đổi
> 2. Mô tả ngắn từng thay đổi
> 3. Identify các potential issues (security, perf, edge case)
> Sau đó CHỜ tôi confirm rồi mới code."
```

> 💡 Khi code > 50 dòng hoặc cross-file → **luôn dùng plan-first**.

### 2. Test-driven prompting

```
> "Tôi muốn function `calculateDiscount(order, customer)`.
> Trước hết, hãy viết JUnit test cases cho:
> - VIP customer + order > $100
> - Regular customer + first purchase
> - Order with expired coupon
> - Negative cases (null inputs)
> Sau đó implement function pass tests đó."
```

### 3. Diff-only prompting

```
> "Sửa file này. Output dạng diff (chỉ lines thay đổi), không output cả file."
```

→ Tiết kiệm token, dễ review.

### 4. Constraint-driven prompting

Cho AI biết hard constraints:
```
> "Constraint:
> - Không thay đổi public API (chỉ refactor internal)
> - Không thêm dependency mới
> - Test phải pass tất cả
> - Java 25 features OK
> Task: Refactor `OrderProcessor` để dễ test hơn."
```

### 5. Critique-loop prompting

Sau khi AI generate, ép nó tự review:
```
> "Review code bạn vừa viết:
> 1. Có race condition không?
> 2. Có SQL injection / XSS / SSRF risk không?
> 3. Có N+1 query không?
> 4. Có thể fail edge case nào?
> 5. Code style có chuẩn project không?
> Liệt kê issues và đề xuất fix."
```

### 6. Hypothesis-driven debugging

Khi debug:
```
> "Bug: API trả về 500 khi user search có tiếng Việt có dấu.
> Stack trace: [paste]
> 
> Trước khi đề xuất fix, hãy:
> 1. List 3-5 hypotheses về root cause
> 2. Cho từng hypothesis: cách verify
> Sau đó tôi sẽ chỉ định 1 hypothesis để bạn investigate."
```

> 🔥 Pattern này tránh AI "fix" sai chỗ và làm code rối thêm.

---

## 🚫 Anti-patterns (tránh xa)

### ❌ AP1: "Vibe coding" trong production code

```
> "Làm cho cái này hoạt động"
```
AI sẽ guess → code có thể chạy nhưng tệ. Trong production = nợ kỹ thuật.

✅ **Thay vì**: Spec rõ ràng + test cases + constraints.

### ❌ AP2: Accept không hiểu

Nhận code mà không đọc → khi có bug, không biết debug.

✅ **Thay vì**: Đọc kỹ + hỏi AI giải thích phần khó + Google check.

### ❌ AP3: Spam prompt

```
> "Làm thử cách khác"
> "Vẫn không được, làm cách khác"
> "Vẫn không được..."
```

AI không "biết thêm" giữa các lần thử. Nó chỉ randomize.

✅ **Thay vì**: Phân tích lỗi cụ thể, đưa thông tin mới (logs, test failures).

### ❌ AP4: Không cho AI biết constraints

```
> "Thêm endpoint xóa user"
```

AI có thể tạo soft delete hoặc hard delete. Không có audit log. Không có authorization. Không có test.

✅ **Thay vì**: Liệt kê requirements rõ.

### ❌ AP5: Quên security khi AI code

AI thường generate code "happy path". Bạn phải tự thêm:
- Input validation
- Authorization check
- SQL injection / XSS guards
- Rate limiting
- Audit logging

✅ **Thay vì**: Có security checklist riêng cho mỗi PR.

### ❌ AP6: Quên cập nhật doc/test

AI sửa code nhưng không sửa README, javadoc, integration test → drift.

✅ **Thay vì**: Trong prompt include "update related docs and tests".

### ❌ AP7: Để AI quyết định architecture

```
> "Thiết kế microservices cho hệ thống e-commerce"
```

AI không biết team size, scale, ngân sách, ai là người maintain. Sẽ generate "textbook" architecture.

✅ **Thay vì**: Bạn quyết architecture, AI implement.

### ❌ AP8: Trust generated tests

AI viết test có thể test nhầm chỗ, hoặc test trivial cases. Coverage cao mà chất lượng test thấp.

✅ **Thay vì**: Review test như review code. Verify edge cases. Mutation testing nếu nghiêm túc.

---

## 🔍 Code Review Checklist (sau khi AI generate code)

In ra dán trên màn hình. Trước khi accept code AI viết, check:

### Correctness
- [ ] Logic có match với spec không?
- [ ] Edge cases (null, empty, max, negative) đã handle?
- [ ] Error handling đúng cách (không swallow exceptions)?
- [ ] Concurrency-safe nếu cần?

### Security
- [ ] Input validation?
- [ ] Authorization check?
- [ ] No hardcoded secrets / credentials?
- [ ] SQL parameterized (no string concat)?
- [ ] No XSS risk (escape output)?
- [ ] No SSRF risk (validate URLs)?
- [ ] Logs không leak PII / secrets?

### Performance
- [ ] No N+1 queries?
- [ ] Pagination ở mọi list endpoint?
- [ ] Caching đúng chỗ?
- [ ] Không block I/O trên main thread?

### Code quality
- [ ] Naming meaningful?
- [ ] Functions ngắn (< 50 dòng) và làm 1 việc?
- [ ] Không có dead code / commented code?
- [ ] Imports clean?
- [ ] Style match với project?

### Testing
- [ ] Có test mới?
- [ ] Test cover edge cases (không chỉ happy path)?
- [ ] Test fail nếu logic sai (không trivial)?
- [ ] Tests deterministic (không flaky)?

### Documentation
- [ ] Public API có Javadoc / JSDoc?
- [ ] README updated nếu cần?
- [ ] CHANGELOG updated nếu user-facing?

> 💡 Tải checklist này ở `templates/code-review-checklist.md`.

---

## 🎓 Spec-Driven Development (SDD) workflow

Workflow chuẩn cho task lớn (> 1 day work):

```
1. WRITE SPEC (markdown)
   ├─ Goal: ...
   ├─ Acceptance criteria: ...
   ├─ Out of scope: ...
   └─ Open questions: ...

2. PLAN (with AI)
   └─ AI propose: files, changes, risks
   
3. APPROVE PLAN (you)
   └─ Adjust if needed

4. IMPLEMENT (AI does, you review)
   ├─ Smaller commits
   └─ Test as you go

5. REVIEW (you + AI)
   ├─ Self-review with checklist
   └─ AI as second reviewer

6. SHIP
   └─ PR with link to spec
```

Sẽ implement chi tiết ở **Day 52**.

---

## 🤝 MCP (Model Context Protocol) — quick intro

MCP cho phép AI access tools/data ngoài LLM:
- Filesystem (read/write files)
- Database (query Postgres)
- GitHub (create PR, read issues)
- Custom tools (build trong Day 57)

**Mental model**: AI có "hands" để làm việc trong thế giới thật.

**Ví dụ workflow**:
```
You: "Tạo PR fix bug #42 từ branch fix/login-bug"

AI uses:
- GitHub MCP → đọc issue #42
- Filesystem MCP → đọc code, edit
- Run test command
- GitHub MCP → push branch, create PR
```

Học sâu ở **Day 51, 57**.

---

## 📊 Hiệu suất với AI: realistic numbers

Đừng tin các bài quảng cáo "10x productivity". Realistic:

| Task type | Speedup with AI |
|---|---|
| Boilerplate / scaffolding | **3-5x** |
| Writing tests (cho existing code) | **2-3x** |
| Refactoring trong scope nhỏ | **2x** |
| Debugging tricky bugs | **1.2-1.5x** (AI giúp brainstorm hypotheses) |
| Architecture / design | **~1x** (AI chỉ là sounding board) |
| Learning new framework | **3-5x** (AI explain + example) |

Trung bình: **1.5-2x** trên overall productivity. Không phải 10x.

---

## 🧪 Bài tập thực hành (làm trước Day 1)

### Bài 1: Setup test với Claude Code
1. Tạo repo `claude-code-test`
2. Tạo `CLAUDE.md` với context: "Đây là project tutorial Spring Boot"
3. Mở `claude` → yêu cầu: "Tạo cho tôi 1 Spring Boot project hello world có 1 endpoint GET /hello trả về JSON"
4. Quan sát: AI làm gì, plan thế nào, có chạy được không?
5. Reflect: Nếu không có AI, bạn sẽ tốn bao lâu?

### Bài 2: Prompt patterns
Cho 1 đoạn code Java:
```java
public List<String> filter(List<String> items) {
    List<String> result = new ArrayList<>();
    for (String item : items) {
        if (item != null && !item.isEmpty() && item.length() > 3) {
            result.add(item.toUpperCase());
        }
    }
    return result;
}
```

Yêu cầu AI refactor với 4 prompt khác nhau:
1. Vague: "Refactor cái này"
2. Specific: "Refactor dùng Stream API, giữ behavior identical"
3. Test-driven: "Viết test cases trước, sau đó refactor"
4. Constraint-stacked: "Refactor dùng Stream API, không tạo intermediate list, viết Javadoc, viết test"

So sánh output. Note: prompt nào ra code chất lượng cao nhất?

### Bài 3: Code review AI output
Lấy 1 đoạn code AI generate (bài 2) → review theo checklist trong file này. Tìm ít nhất 2 vấn đề.

---

## 📎 Recommended reading

- [Anthropic — Engineering with Claude Code](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Simon Willison's blog — LLM patterns](https://simonwillison.net/tags/llms/)
- [Model Context Protocol official docs](https://modelcontextprotocol.io/)
- [GitHub Copilot trust & safety](https://docs.github.com/en/copilot/responsible-use-of-github-copilot-features)
- Book: *"AI Engineering" by Chip Huyen* (2024-2025)

---

## 🎯 Tóm tắt: 10 commandments cho mentee

1. **Hiểu trước, code sau** — kể cả khi AI làm hộ
2. **Context tốt = output tốt** — đầu tư vào CLAUDE.md
3. **Plan-first cho task lớn** — đừng để AI vibe code
4. **Test là người gác cổng** — không có test thì đừng tin AI
5. **Security mindset** — AI không tự lo security cho bạn
6. **Review như review human code** — đôi khi còn kỹ hơn
7. **Don't spam prompts** — phân tích, đưa info mới
8. **Right tool for right job** — Copilot ≠ Cursor ≠ Claude Code
9. **Architecture là việc của bạn** — AI không thay thế judgment
10. **Học fundamentals đều đặn** — đó là moat của bạn

---

> *"AI doesn't replace engineers. AI replaces engineers who don't know how to use AI."*
> — Chân lý 2026

**Sẵn sàng?** → Bắt đầu `phase-0-setup/day-01.md`!
