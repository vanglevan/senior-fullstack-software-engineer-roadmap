# Day 52 — Spec-Driven Development (SDD)

## 🎯 Mục tiêu hôm nay

- Hiểu **Spec-Driven Development** vs vibe-coding
- Master 3-document framework: PRD → Design Doc → Tasks
- Practice viết spec đủ tốt để AI implement đúng
- Establish acceptance criteria có thể test được
- Build SDD template cho team
- Tránh các spec anti-patterns

**Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### Vibe-coding vs SDD

```
[Vibe-coding]                   [Spec-Driven Development]
─────────────────               ───────────────────────────
Prompt: "build user auth"  vs   Prompt: "implement spec at @docs/auth-spec.md"
Output: ???                     Output: matches spec acceptance criteria
Iter 1: works for happy path    Iter 1: works because edge cases in spec
Iter 2: realizes need refresh   Iter 2: not needed, spec covered it
Iter 3: bugs in edge cases      Code review: easy (spec is the contract)
```

### Spec hierarchy

```
   [Product Requirements Doc]    ← WHY + WHAT (1-2 pages)
            │
            ▼
       [Design Doc]              ← HOW (architecture, schema, API) (3-5 pages)
            │
            ▼
        [Task List]              ← Discrete work units, < 4h each
            │
            ▼
       [Implementation]          ← AI or human writes code per task
```

### Why specs help AI

1. **Reduces hallucination** — AI có context cụ thể, không phải đoán
2. **Reusable** — 1 spec → nhiều agents (impl, test, review, doc) ăn chung
3. **Auditable** — review spec trước khi review code → catch design issues sớm
4. **Verifiable** — acceptance criteria thành tests trực tiếp

---

## 🧪 Code-along: Write a spec end-to-end (90 min)

### Feature: "Task comments with @mentions"

#### 1. PRD (Product Requirements Doc)

```markdown
# PRD: Task Comments with @mentions

**Author**: [Your Name]
**Status**: Draft → Approved → Shipped
**Last updated**: 2026-04-26

## Problem
Users currently can't discuss specific tasks within TaskFlow. They use Slack/email,
losing context. Onboarding new team members requires hunting across systems.

## Goal
Enable threaded comments on tasks with @mention notifications, so context stays
inside TaskFlow.

## Non-goals
- Rich text editor (markdown only for v1)
- File attachments in comments (next quarter)
- Reactions/emoji (next quarter)
- Edit/delete history (only soft delete with "edited" indicator)

## User stories
1. As a team member, I can post a comment on a task to share an update
2. As a team member, I can reply to another comment to keep discussion threaded
3. As a team member, I can @mention a teammate so they get notified
4. As a mentioned user, I get a notification (in-app + email digest)
5. As a comment author, I can edit my comment within 5 minutes
6. As a comment author, I can soft-delete my own comment any time
7. As a project admin, I can hard-delete any comment in my project

## Success metrics
- 50% of active tasks have ≥ 1 comment within 30 days of launch
- @mention notification CTR > 60%
- < 100ms p95 read latency for comment thread

## Out of scope risks
- Real-time co-editing (would require CRDT)
- Comments on archived tasks (v1: read-only)
```

#### 2. Design Doc

```markdown
# Design: Task Comments

## Architecture overview

```
[FE comment-thread.component]
        │ HTTP
        ▼
[CommentController] ──> [CommentService] ──> [CommentRepository]
                              │                       │
                              ▼                       ▼
                       [MentionParser]         [Postgres comments table]
                              │
                              ▼
                       [NotificationEvent]
                              │
                              ▼
                       [EmailDigestJob (15min)] + [WS push]
```

## Data model

```sql
CREATE TABLE comments (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  task_id      UUID NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
  parent_id    UUID REFERENCES comments(id) ON DELETE CASCADE,  -- threading
  author_id    UUID NOT NULL REFERENCES users(id),
  body         TEXT NOT NULL CHECK (length(body) BETWEEN 1 AND 5000),
  edited_at    TIMESTAMPTZ,
  deleted_at   TIMESTAMPTZ,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comments_task_created ON comments(task_id, created_at);
CREATE INDEX idx_comments_parent ON comments(parent_id) WHERE parent_id IS NOT NULL;

CREATE TABLE comment_mentions (
  comment_id   UUID NOT NULL REFERENCES comments(id) ON DELETE CASCADE,
  user_id      UUID NOT NULL REFERENCES users(id),
  notified_at  TIMESTAMPTZ,
  PRIMARY KEY (comment_id, user_id)
);
```

## API

```
POST   /api/tasks/{taskId}/comments         { body, parentId? }       → 201 Comment
GET    /api/tasks/{taskId}/comments         ?page&size                → 200 Page<Comment>
PATCH  /api/comments/{id}                    { body }                  → 200 Comment (only within 5min, only author)
DELETE /api/comments/{id}                                              → 204 (soft)
DELETE /api/comments/{id}?hard=true                                    → 204 (admin only, hard)
```

## Mention parsing

Regex: `@([a-zA-Z0-9_-]+)` matched on `body`. Resolve to user IDs via `username` lookup.
If username not found → keep as plain text (don't error).
Limit: max 10 mentions per comment.

## Edge cases
1. Mentioning user not in project → still allowed (cross-project), notification sent
2. Mentioning yourself → no self-notification
3. Comment on deleted task → 404
4. Reply to deleted comment → still allowed (parent_id keeps reference, UI shows "[deleted]")
5. Edit window: > 5 min → 403 Forbidden
6. Soft-deleted comment in thread → show "[deleted]" placeholder, preserve thread structure

## Non-functional
- p95 latency GET thread: < 100ms (include all mentions hydrated)
- Pagination: 20 comments / page, threads load with parent + first-level children
- Rate limit: 30 comments / hour / user
```

#### 3. Task List

```markdown
# Tasks: Task Comments

## Backend
- [ ] **B1**: Flyway migration `V20260427__create_comments.sql` (1h)
- [ ] **B2**: `Comment` entity + `CommentRepository` with custom query methods (2h)
- [ ] **B3**: `MentionParser` service with unit tests (regex, edge cases) (1h)
- [ ] **B4**: `CommentService` (create, list, update with 5min window, soft delete) (3h)
- [ ] **B5**: `CommentController` with DTO mapping + validation (2h)
- [ ] **B6**: Integration tests with Testcontainers (4h)
- [ ] **B7**: Mention notification event publisher + email digest job (3h)
- [ ] **B8**: WebSocket push for new comments on task (2h)

## Frontend
- [ ] **F1**: `CommentService` (Angular service with signals) (1h)
- [ ] **F2**: `CommentThread` component (recursive, collapsible) (3h)
- [ ] **F3**: `CommentEditor` component with @mention autocomplete (Angular CDK overlay) (4h)
- [ ] **F4**: Integration with task detail page (1h)
- [ ] **F5**: Real-time update via WS service (1h)
- [ ] **F6**: Vitest unit tests + Playwright E2E "post comment, verify notification" (3h)

## Cross-cutting
- [ ] **X1**: Update OpenAPI spec (1h)
- [ ] **X2**: Add to user docs (1h)
- [ ] **X3**: Feature flag `comments.enabled` (1h)
```

Total estimate: ~33h work. Acceptance criteria from PRD section.

---

## 🧪 Use spec to drive AI (60 min)

### Prompt template

```
I have a spec at @docs/specs/task-comments.md.

Implement task **B4: CommentService** following the spec.

Constraints:
- Test-driven: write the test from acceptance criteria first
- Don't add features not in spec
- If you find ambiguity in spec, STOP and ask before implementing
- After implementation: run `./mvnw test -Dtest=CommentServiceTest` and report

Start with the test file.
```

So với prompt vibe-coding ("build comment service") → AI có 80% ít hỏi lại hơn vì spec đã trả lời câu hỏi rồi.

### Spec-as-tests

Acceptance criteria có thể chuyển trực tiếp thành test:

```java
// From PRD: "User stories #5: As a comment author, I can edit my comment within 5 minutes"
@Test
void canEditCommentWithinFiveMinutes() {
    var comment = createComment(authorId, "original");
    var result = service.update(comment.getId(), authorId, "updated");
    assertThat(result.getBody()).isEqualTo("updated");
    assertThat(result.getEditedAt()).isNotNull();
}

@Test
void cannotEditCommentAfterFiveMinutes() {
    var comment = createComment(authorId, "original");
    clock.advance(Duration.ofMinutes(6));
    assertThatThrownBy(() -> service.update(comment.getId(), authorId, "updated"))
        .isInstanceOf(EditWindowExpiredException.class);
}
```

---

## 🧪 Spec anti-patterns (30 min)

| Anti-pattern | Vấn đề | Fix |
|---|---|---|
| **Vague criteria** ("system should be fast") | Không test được | "p95 < 100ms với 1000 RPS" |
| **Implementation in PRD** ("use Redis sorted set") | Bound design quá sớm | Chuyển sang Design Doc |
| **No non-goals** | Scope creep | List 3-5 non-goals |
| **No edge cases** | AI miss boundary conditions | Đặt 1 section riêng |
| **Stale spec** | Code và spec lệch nhau | Spec live trong git, update PR cùng code |
| **God spec** (50 pages) | Không ai đọc | Chia nhỏ, mỗi feature 1 spec |

---

## 🟢 Bài tập cơ bản (60 min)

1. Đọc PRD trên, list 5 ambiguities (cụ thể) còn lại trong spec.
2. Improve spec: thêm 5 acceptance criteria mới (cụ thể, testable).
3. Convert 3 acceptance criteria thành test stub (Given-When-Then format).

## 🟡 Bài tập trung bình (90 min)

**Viết spec đầy đủ cho 1 feature TaskFlow** (chọn 1):
- Project archive/restore
- Task time tracking (start/stop timer)
- Bulk import từ CSV

3 docs đầy đủ: PRD, Design, Tasks. Tổng 4-6 pages.

## 🔴 Bài tập nâng cao (90 min)

**Spec → AI implementation E2E**:
1. Take spec từ bài tập trung bình
2. Feed to Claude Code: "implement task X.1"
3. Verify: code matches spec, tests pass
4. Deliberately introduce 1 ambiguity in spec → verify AI asks for clarification (không tự suy diễn)
5. Document ratio "spec lines : code lines" — bao nhiêu phần trăm code có thể trace ngược về spec line cụ thể?

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt**:
> "I'm writing a PRD for [feature]. Help me by acting as a 'devil's advocate':
> 1. List 10 questions the spec doesn't answer
> 2. List 5 edge cases I'm probably ignoring
> 3. List 3 ways this feature could fail in production
> 4. List 2 alternative designs (different trade-offs)
>
> Don't write the spec for me. I want to write it. Just challenge it."

After AI's challenge → revise spec, repeat 1 more time.

---

## ✅ Self-check

- [ ] Phân biệt được PRD vs Design Doc vs Task List
- [ ] Acceptance criteria của bạn testable (không vague)
- [ ] Có "Non-goals" section
- [ ] Có "Edge cases" section
- [ ] Spec live trong git, update cùng code (không phải Confluence drift)
- [ ] Có thể đưa cho AI và AI implement đúng > 80% mà không hỏi lại

## 📎 References

- [Amazon Working Backwards (PR/FAQ)](https://www.amazon.science/working-backwards)
- [Google Design Doc Template](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [Spec-Driven Development article (2024)](https://martinfowler.com/articles/exploratory-testing.html) (related ideas)
- [Cognition AI — Devin's spec workflow](https://www.cognition-labs.com/)

## 📝 Daily journal

> Vibe-coding cảm giác thoải mái, SDD cảm giác bureaucratic. Nhưng khi đã có spec, code generation chính xác hơn rõ rệt. List 3 lần bạn từng ship bug do thiếu spec, và spec dạng nào (PRD? edge cases?) sẽ catch bug đó.
