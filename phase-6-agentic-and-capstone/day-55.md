# Day 55: AI Documentation - Tài liệu sống cho code và team

## 🎯 Mục tiêu

- Hiểu các tầng documentation: code, API, architecture, runbook, onboarding
- Dùng AI sinh + maintain docs mà không "rot" (lỗi thời sau 1 tháng)
- Setup pipeline: code change → docs update tự động
- Viết được ADR (Architecture Decision Record), C4 diagrams, runbook
- Tránh "AI-generated wall of text" → docs ngắn gọn, actionable

**Time budget**: 6 hours

---

## 📚 Lý thuyết (75 min)

### 1. Tầng documentation và ai đọc

| Tầng | Audience | Lifetime | AI giúp được |
|---|---|---|---|
| Inline comments | Devs đọc code | Vĩnh viễn (đến khi xóa code) | Cao (explain WHY) |
| Javadoc/JSDoc | Devs gọi API | Lâu | Cao (sinh template) |
| OpenAPI/AsyncAPI | API consumers | Lâu, version | Trung (sinh từ code) |
| README | Người mới | Cập nhật khi setup đổi | Cao |
| ADR | Future devs (tại sao chọn X?) | Vĩnh viễn (immutable) | Trung (giúp viết, KHÔNG quyết định) |
| Architecture diagrams | Architects, leads | Cập nhật mỗi major change | Cao (Mermaid/PlantUML) |
| Runbook | Ops, on-call | Live (update sau mỗi incident) | Cao |
| Onboarding doc | New hires | Cập nhật mỗi quý | Cao |

### 2. Documentation rot — vấn đề số 1

**Triệu chứng**:
- README nói chạy `npm start` nhưng giờ là `pnpm dev`
- Architecture diagram vẽ 3 services, thực tế 7 services
- API docs nói endpoint `/users` returns `{name}`, thực tế `{firstName, lastName}`
- Runbook nói restart bằng `service X restart`, thực tế đã chuyển sang Kubernetes

**Cause**: Docs không phải part of "definition of done". Code change merge mà không cập nhật docs.

**Cách giải quyết**:
1. **Docs as code**: docs trong cùng repo, PR ép update docs khi code đổi
2. **Generated docs**: phần nào generate được thì generate (OpenAPI từ controller, types từ schema)
3. **Linkrot detection**: CI check tất cả links còn hoạt động
4. **Doc tests**: code examples trong docs phải compile/run được
5. **AI-assisted detection**: subagent so sánh diff code với docs liên quan, flag inconsistency

### 3. Comment WHY, không phải WHAT

```java
// BAD: comment lặp lại code
// Loop through users
for (User u : users) {
    // Check if active
    if (u.isActive()) {
        // Send email
        sendEmail(u);
    }
}

// GOOD: comment WHY
// Send weekly digest only to active users.
// We exclude inactive users to comply with GDPR Article 21
// (right to object to direct marketing).
for (User u : users) {
    if (u.isActive()) {
        sendEmail(u);
    }
}
```

**AI tip**: Bảo Claude
> "Add comments to this code, but ONLY for non-obvious logic. Skip comments that just paraphrase the code. Focus on WHY, business reasons, edge cases, gotchas."

### 4. ADR — Architecture Decision Record

ADR = ghi lại quyết định quan trọng + lý do + alternatives + consequences. **Immutable** — đã merge thì không sửa, chỉ tạo ADR mới superseding.

**Template**:
```markdown
# ADR-007: Use Spring Modulith for monolith modularization

**Status**: Accepted
**Date**: 2026-03-15
**Deciders**: @alice, @bob, @carol

## Context
Codebase đang là monolith ~80k LOC. Modules ngầm bị couple (User module import OrderService trực tiếp). Khó test, refactor.

## Decision
Use Spring Modulith để định nghĩa module boundaries explicit. Mỗi module có public API + internal package. Cross-module communication qua events.

## Alternatives considered
1. **Microservices**: too early, team 5 người, ops overhead cao
2. **Maven multi-module**: cần restructure massive, ROI thấp
3. **Manual ArchUnit rules**: maintain rules thủ công, không có event support

## Consequences
**Positive**:
- Module boundaries enforced tại build time
- Events giữa modules → test được trong isolation
- Migration path sẵn nếu cần split thành microservices

**Negative**:
- Learning curve Spring Modulith ~ 1 tuần/dev
- Refactor existing code ~ 2 tháng
- Một số patterns hiện tại (direct service call) phải thay đổi

## References
- https://spring.io/projects/spring-modulith
- ADR-003: Monolith-first architecture
```

**AI prompt cho ADR**:
> "Tôi đang quyết định giữa A và B cho [vấn đề]. Context: [bối cảnh]. Generate ADR template, fill in alternatives + consequences. Nhấn mạnh trade-offs negative, đừng chỉ nói tốt."

### 5. C4 model + Mermaid diagrams

C4 = 4 levels: Context → Container → Component → Code

**Level 1 — System Context** (Mermaid):
```mermaid
graph TB
    User[User] -->|HTTPS| App[TaskFlow App]
    App -->|REST| Auth[Auth0]
    App -->|S3 API| Storage[AWS S3]
    App -->|SMTP| Mail[SendGrid]
```

**Level 2 — Container**:
```mermaid
graph TB
    Browser[Browser SPA] -->|HTTPS/JSON| API[Spring Boot API]
    Browser -->|WSS| WS[WebSocket Server]
    API --> DB[(PostgreSQL)]
    API --> Cache[(Redis)]
    WS --> DB
```

**AI prompt**:
> "Generate Mermaid C4 Container diagram cho TaskFlow. Components: Angular SPA, Spring Boot API, PostgreSQL, Redis cache, WebSocket. External: Auth0, S3, SendGrid. Show key flows."

### 6. Runbook — sống cho on-call

**Template** (mỗi alert/incident type):
```markdown
# Runbook: API 5xx rate > 1%

## Severity: P1

## Detection
- Alert: Grafana panel "API 5xx rate" > 1% in 5min window
- Slack channel: #alerts-prod

## Triage steps
1. Check `kubectl top pods -n prod` — pods OOM/CPU?
2. Check Grafana "DB connection pool" — exhausted?
3. Check Loki: `{app="api"} |= "ERROR"` last 10min
4. Check recent deploys: `argocd app list | grep api`

## Common causes & fixes
| Symptom | Cause | Fix |
|---|---|---|
| OOMKilled pods | Memory leak in feature X | `kubectl rollout undo deploy/api` |
| DB pool exhausted | Long query | Find via pg_stat_activity, kill, escalate |
| Recent deploy failed | Bug | Rollback via ArgoCD |

## Escalation
- 15 min không fix → page secondary on-call
- 30 min → page engineering lead
- 60 min → incident commander (P1 IC rotation)

## Post-mortem
- Within 48h, write post-mortem in `/docs/postmortems/`
- Update this runbook với new symptoms/fixes
```

**AI useful**:
- Sau incident, prompt: "Đây là timeline incident X. Generate runbook update — thêm symptoms/fixes mới."
- Maintain "what changed" log: code diff vs runbook diff

---

## 🧪 Code-along (120 min)

### Exercise A: Generate OpenAPI từ Spring Boot

Add to `pom.xml`:
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.7.0</version>
</dependency>
```

Annotate controller:
```java
@RestController
@RequestMapping("/api/v1/orders")
@Tag(name = "Orders", description = "Order management API")
public class OrderController {
    @Operation(summary = "Place new order", description = "Creates order, deducts inventory.")
    @ApiResponses({
        @ApiResponse(responseCode = "201", description = "Created"),
        @ApiResponse(responseCode = "400", description = "Validation error"),
        @ApiResponse(responseCode = "409", description = "Out of stock")
    })
    @PostMapping
    public ResponseEntity<OrderResponse> placeOrder(@Valid @RequestBody PlaceOrderRequest req) {
        // ...
    }
}
```

Run app → visit `http://localhost:8080/swagger-ui.html`. Export JSON từ `/v3/api-docs`.

**AI task**: Cho file controller, prompt:
> "Add comprehensive OpenAPI annotations: @Operation, @ApiResponses, @Schema for DTOs, examples for request/response. Don't change business logic."

### Exercise B: Generate ADR cho design decision

Pick 1 design decision trong project hiện tại (vd "tại sao dùng JWT thay vì session?"). Prompt Claude:
> "Generate ADR cho quyết định dùng JWT cho stateless auth. Alternatives: session cookies, OAuth opaque tokens. Context: Spring Boot API + Angular SPA, multi-instance deployment."

Save tại `docs/adr/0008-jwt-auth.md`.

### Exercise C: README quality pass

Cho README hiện tại của project, prompt:
> "Review README. Check:
> 1. Quick-start (cd + run command) — đúng không?
> 2. Prerequisites (versions Java, Node) — đầy đủ không?
> 3. Common dev tasks (test, lint, build) — có không?
> 4. Troubleshooting — có không?
> 5. Outdated info — gì lỗi thời?
> Output: gap analysis + suggested rewrite (concise, max 200 lines)."

### Exercise D: CHANGELOG generation từ commits

```bash
git log --pretty=format:"%h %s" v1.2.0..HEAD > /tmp/commits.txt
```

Prompt:
> "Đây là commit log từ v1.2.0 đến HEAD. Generate CHANGELOG.md theo Keep a Changelog format:
> ## [Unreleased]
> ### Added
> ### Changed
> ### Fixed
> ### Security
> Group commits theo type (feat/fix/refactor). Skip merge commits, chore. Audience: end users + integrators."

---

## 🟢 Bài tập cơ bản (60 min)

### Exercise 1: Inline comments WHY

Cho file `OrderService.java` (200 LOC, ít comment), prompt AI:
> "Add inline comments cho non-obvious logic. Focus WHY, business rules, edge cases. Skip nếu code self-explanatory. Max 1 comment / 5 lines."

So sánh với file gốc — diff bao nhiêu? Chỗ nào AI add comment thừa?

### Exercise 2: Javadoc cho public API

Cho 1 service class, prompt:
> "Add Javadoc cho tất cả public methods. Include: @param với constraints, @return với null/exception cases, @throws explicit. KHÔNG add Javadoc cho private methods."

### Exercise 3: README skeleton

Project mới, prompt:
> "Generate README skeleton cho Spring Boot 4 + Angular 21 monorepo. Sections: Overview, Architecture diagram (Mermaid), Quick start, Project structure, Common tasks, Testing, Deployment, Contributing, License."

---

## 🟡 Bài tập trung bình (45 min)

### Exercise 4: ADR backfill

Project hiện tại có 5+ design decisions không document. Pick 3, prompt AI generate ADR cho mỗi cái. Review lại — quyết định nào AI guess sai context?

### Exercise 5: Mermaid C4 diagrams

Generate 3 diagrams cho project hiện tại:
1. Context level (system + external)
2. Container level (services)
3. Component level (1 service)

Test: copy paste Mermaid vào https://mermaid.live → render đúng không?

---

## 🔴 Bài tập nâng cao (60 min)

### Exercise 6: Doc-rot detector

Build CLI tool:
1. Parse `git log --since="3 months ago" --name-only` → file changes
2. Cho mỗi file `.java/.ts` change: tìm docs reference file đó (grep `*.md`)
3. Nếu code đổi mà docs không đổi cùng PR → flag
4. Use Claude API để compare: "Code này thay đổi X, docs có nói Y. Inconsistency?"
5. Output: `doc-rot-report.md` với severity (high/medium/low)

Run trên project hiện tại. Bao nhiêu false positives? Real issues bao nhiêu?

---

## 🤖 AI Pair Programming Task (mandatory)

**Onboarding doc audit**:

Đóng vai new hire. Mở README + onboarding docs. Theo từng bước, không hỏi ai.

Mỗi lần stuck, ghi lại:
- Stuck ở đâu?
- Cần info gì? (tự đoán, gửi #help, hỏi senior)
- Time wasted

Sau 2 hours, prompt Claude:
> "Tôi là new hire, đây là log stuck points (paste). Suggest concrete additions to onboarding doc. Prioritize top 5 highest-impact gaps."

Apply suggestions. Test với 1 colleague (đóng vai new hire) tuần sau.

---

## ✅ Self-check

- [ ] OpenAPI spec generate tự động + accurate
- [ ] Có ít nhất 3 ADRs trong `docs/adr/`
- [ ] Mermaid diagrams render được
- [ ] Runbook cover top 5 alerts
- [ ] Doc-rot detector chạy trong CI
- [ ] README quick-start work cho new hire (test thật)

## 📎 References

- [Diátaxis Framework](https://diataxis.fr/) — 4 loại docs (tutorial/how-to/reference/explanation)
- [arc42 Architecture Documentation Template](https://arc42.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [adr-tools](https://github.com/npryce/adr-tools)
- [C4 Model](https://c4model.com/)
- Google — *Documentation Style Guide*
- Heidi Waterhouse — *Tools and Techniques for Good Documentation*

## 📝 Daily journal

> Lần cuối bạn đọc README và nó wrong/incomplete? Bạn fix nó không (PR), hay chỉ "fix mental model" cá nhân? Có gì block bạn không fix? Sample 1 ADR project hiện tại — nó còn relevant không?
