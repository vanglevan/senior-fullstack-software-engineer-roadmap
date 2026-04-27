# 04 — Evaluation Rubric: Cách Đánh Giá Tiến Độ

> File này dành cho **mentor** dùng để đánh giá mentee. Mentee cũng nên đọc để biết tiêu chí.

---

## 🎯 Triết lý đánh giá

**Không quan trọng "biết bao nhiêu", quan trọng "làm được gì".** Đánh giá qua:
1. Code quality (đọc code mentee viết)
2. Problem-solving process (xem cách mentee tiếp cận task lạ)
3. Communication (giải thích quyết định technical)
4. AI literacy (cách dùng AI hiệu quả)

Không qua: số dòng code, số commit, số bài tập làm xong (có thể fake).

---

## 📊 4 Levels per skill

| Level | Description |
|---|---|
| **L1 — Aware** | Biết khái niệm, có thể nói cơ bản |
| **L2 — Functional** | Code được khi có example/template |
| **L3 — Independent** | Tự làm từ scratch, không cần hand-holding |
| **L4 — Mentoring** | Giải thích cho người khác, refactor code tệ |

**Mục tiêu sau 60 ngày**: 70% skills ở L3, 20% ở L4, không skill nào < L2.

---

## 🧪 Phase Milestones — Đánh giá cuối mỗi phase

### After Phase 0 (Day 3)
- [ ] L2: Setup hoàn chỉnh dev env không cần help
- [ ] L2: Dùng được Claude Code với 1 task đơn giản
- [ ] L1: Hiểu MCP là gì, role của AI trong workflow
- [ ] L2: Viết được CLAUDE.md cho 1 project

**Quick test**: Cho 1 repo lạ, hỏi mentee "Làm sao để start AI work với repo này?" — phải biết viết CLAUDE.md.

### After Phase 1 (Day 10)
- [ ] L3: Java 25 syntax (records, sealed, pattern matching, switch expressions)
- [ ] L2: Streams + Optional + functional interfaces
- [ ] L2: Virtual threads — biết khi nào dùng
- [ ] L3: Maven 4 — POM, lifecycle, dependencies
- [ ] L2: JUnit 5 + AssertJ + Mockito basics

**Quick test**: Yêu cầu refactor 1 đoạn code Java 8 sang Java 25 idiomatic. Phải dùng được records + pattern matching + switch expressions.

### After Phase 2 (Day 22)
- [ ] L3: Build REST API với Spring Boot 4 từ scratch
- [ ] L3: JPA — entities, relationships, queries
- [ ] L2: Spring Security 7 — JWT auth flow
- [ ] L3: Unit + integration testing
- [ ] L2: Observability — Actuator, Micrometer, structured logs
- [ ] L2: Validation + Exception handling đúng RFC 7807

**Quick test**: Cho 1 user story (e.g., "User có thể create order, view order list paginated, có search by status"). Yêu cầu code endpoint + entity + service + test trong 90 phút. Đánh giá:
- Endpoint design (REST conventions)
- Validation đầy đủ?
- Error response chuẩn?
- Test có meaningful không?
- N+1 query?

### After Phase 3 (Day 32)
- [ ] L3: Angular 21 standalone + signals architecture
- [ ] L3: Components + new control flow
- [ ] L3: Services + DI với `inject()`
- [ ] L3: Routing functional
- [ ] L2: Reactive Forms + Signal Forms
- [ ] L2: HttpClient + interceptors + signals integration
- [ ] L2: RxJS basics (when to use)

**Quick test**: Cho 1 wireframe đơn giản (form + list + detail). Build SPA trong 90 phút. Dùng signals đúng cách (không leak Observable nếu không cần).

### After Phase 4 (Day 40)
- [ ] L3: NgRx Signal Store
- [ ] L2: Lazy loading + `@defer`
- [ ] L2: SSR + hydration concept
- [ ] L3: Component testing với Vitest
- [ ] L2: E2E với Playwright
- [ ] L2: Performance — bundle analysis, OnPush

**Quick test**: Cho Angular app sẵn → yêu cầu (a) add state management bằng Signal Store, (b) lazy load 1 route, (c) viết test cho 1 component.

### After Phase 5 (Day 50)
- [ ] L3: Connect Angular ↔ Spring Boot với JWT auth
- [ ] L2: OpenAPI spec + codegen
- [ ] L2: Docker multi-stage builds
- [ ] L2: docker-compose
- [ ] L2: GitHub Actions CI/CD
- [ ] L1: Deploy to cloud

**Quick test**: Cho fullstack repo có sẵn (BE+FE riêng). Yêu cầu:
- Dockerize cả 2
- Viết docker-compose
- Setup GitHub Action chạy test
- Trong 2-3 tiếng

### After Phase 6 (Day 60) — CAPSTONE
- [ ] L4: Agentic engineering workflow (spec → plan → implement → review)
- [ ] L3: AI code review patterns
- [ ] L3: AI test generation
- [ ] L2: Build custom MCP server
- [ ] L4: Capstone project — production-ready, demo được

**Quick test**: Capstone demo 30 phút. Mentor sẽ:
- Hỏi về architecture decisions
- Yêu cầu live debug 1 issue
- Yêu cầu show 1 feature build với agentic workflow
- Code review 1 file ngẫu nhiên trong project

---

## 📝 Daily Code Review Rubric

Mentor sample-review code mỗi 2-3 ngày. Đánh giá theo 5 dimension:

### 1. Correctness (40%)
- Code có chạy đúng spec không?
- Edge cases handled?
- No obvious bugs?

### 2. Code Quality (20%)
- Naming meaningful?
- Functions ngắn, single responsibility?
- DRY (không lặp code không cần thiết)?
- Format/style consistent?

### 3. Testing (20%)
- Có test cho logic mới?
- Test quality (cover edge case, không trivial)?
- Test maintainability?

### 4. Security & Performance (10%)
- Input validation?
- No injection risks?
- N+1 queries?
- Caching đúng chỗ?

### 5. AI Usage (10%)
- Có dùng AI không (qua git commit messages, daily journal)?
- Có review code AI generate không?
- Có hiểu code mình commit không (test bằng cách hỏi)?

**Scoring**: A (90-100), B (80-89), C (70-79), D (60-69), F (<60).
- Trung bình ≥ B trong 2 tuần liên tiếp = đang on-track.
- C trong 1 tuần = warning.
- D-F trong 1 tuần = pause, debug nguyên nhân.

---

## 🎤 Weekly Check-in Format (45-60 min)

**Đề xuất**: Cuối mỗi Chủ Nhật.

### Phần 1 (10 min): Mentee tự reflect
- Tuần này học được gì?
- Khó khăn lớn nhất?
- Có gì confused / chưa rõ?

### Phần 2 (15 min): Code walk-through
- Mentee chọn 1 piece of code tự hào nhất → giải thích
- Mentor hỏi sâu: "Tại sao chọn cách này?", "Cách khác không?"

### Phần 3 (15 min): Live coding small task
- Mentor đưa 1 task nhỏ (15-20 phút)
- Quan sát: cách break down, dùng AI thế nào, debug ra sao?

### Phần 4 (10 min): Q&A + planning tuần sau
- Mentee hỏi gì cũng được
- Chốt focus area cho tuần sau

### Phần 5 (5 min): Feedback
- Mentor: 1 thứ đang làm tốt, 1 thứ cần cải thiện
- Mentee: gì muốn mentor làm khác?

---

## 🚦 Red Flags (mentor cần can thiệp ngay)

🚨 **Dấu hiệu đang gặp vấn đề:**
- 3 ngày liên tiếp commit chỉ "WIP" không có thực chất
- Skip > 50% bài tập 🟢 cơ bản
- Daily journal copy-paste, không reflect
- Hỏi cùng 1 câu hỏi 3 lần
- Code commit có lỗi compile / test fail
- Không thể giải thích được code mình vừa commit

**Action**: 1-on-1 ngay, không đợi cuối tuần. Tìm root cause:
- Quá tải? → Reduce pace
- Thiếu fundamentals? → Pause, refresh
- Mất động lực? → Adjust mentoring style
- Personal issue? → Pause plan, support cá nhân

---

## 🏆 Capstone Project Rubric (Day 60)

Capstone đánh giá riêng theo 6 tiêu chí, mỗi tiêu chí 0-10:

### 1. Functionality (10đ)
- Tất cả core features chạy được?
- Không bug rõ ràng?

### 2. Code Quality (10đ)
- Architecture clear?
- Modularization tốt?
- Naming + style consistent?
- Không có code smell rõ ràng?

### 3. Testing (10đ)
- Test coverage > 70%?
- Có cả unit + integration test?
- E2E test cho critical flow?

### 4. Security (10đ)
- Auth/AuthZ implement đúng?
- Validate inputs?
- No leaked secrets?
- Dependencies không có CVE high?

### 5. DevOps & Production-readiness (10đ)
- Dockerized?
- CI/CD?
- Logging/monitoring setup?
- Có deployment guide?

### 6. AI/Agentic Workflow (10đ)
- Có dùng spec-driven workflow không?
- Có CLAUDE.md đầy đủ?
- Có demo được agentic task khi mentor yêu cầu?
- ADRs (Architecture Decision Records) thể hiện thinking?

**Total**:
- 50-60: Pass with distinction → ready cho middle role
- 40-49: Pass → có thể middle với supervision
- 30-39: Conditional pass → cần thêm 2-4 tuần practice
- < 30: Fail → re-do Phase 5-6

---

## 📈 Progression Examples

### Mentee A — On track
Week 1-2: All ✅, journal có depth
Week 3-4: Mini-project quality good, code review thấy thinking
Week 5-6: Capstone start, có spec rõ ràng
Week 7-8: Capstone polish, demo tốt
→ Pass with distinction

### Mentee B — Needs help
Week 1-2: Skip exercises, journal sơ sài
Week 3: Code review thấy không hiểu Spring Boot fundamentals
**Mentor action**: Pause, dành 1 tuần ôn lại Phase 1-2
Week 4 (extended): Catch up
Week 5-8: Continue plan với pace giảm
→ Conditional pass, cần extend 2 tuần

### Mentee C — Mismatch
Week 1: Setup không xong, không follow agentic playbook
Week 2: Còn confused về basics
**Mentor action**: 1-on-1 → discover prerequisite chưa đủ
→ Pause plan, do prerequisite refresh 4 tuần, sau đó restart

---

## 📊 Tracking Template (mentor dùng)

```markdown
# Mentee Progress Tracker — [Name]

## Phase Completion
- [ ] Phase 0 (Day 3): _/4 milestones | Notes: ___
- [ ] Phase 1 (Day 10): _/5 milestones | Notes: ___
- [ ] Phase 2 (Day 22): _/6 milestones | Notes: ___
- [ ] Phase 3 (Day 32): _/7 milestones | Notes: ___
- [ ] Phase 4 (Day 40): _/6 milestones | Notes: ___
- [ ] Phase 5 (Day 50): _/6 milestones | Notes: ___
- [ ] Phase 6 (Day 60): _/5 milestones | Notes: ___

## Weekly Scores (avg of code reviews)
| Week | Correctness | Quality | Test | Sec/Perf | AI | Avg |
|------|-------------|---------|------|----------|----|----|
| 1    |             |         |      |          |    |    |
| 2    |             |         |      |          |    |    |
| ...  |             |         |      |          |    |    |

## Strengths observed
- 

## Growth areas
- 

## Action items
- [ ] 

## Capstone Score
| Dimension | Score (0-10) | Notes |
|-----------|--------------|-------|
| Functionality |  |  |
| Code Quality  |  |  |
| Testing       |  |  |
| Security      |  |  |
| DevOps        |  |  |
| AI Workflow   |  |  |
| **TOTAL**     |  | /60 |
```

---

## 💡 Tips cho mentor

1. **Đọc code thật, không chỉ nhìn output** — ai cũng có thể make-it-work, ít người make-it-right
2. **Hỏi "tại sao" hơn là "thế nào"** — rèn judgment
3. **Pair-program 1 buổi/phase** — thấy được process thật
4. **Khen specific, không generic** — "Cách bạn handle null ở đây tốt vì..." > "Code OK"
5. **Đừng giải hộ** — gợi ý, đặt câu hỏi, để mentee tự tìm ra
6. **Update plan nếu cần** — plan này không phải kinh thánh

---

**Sẵn sàng đánh giá. Bây giờ vào `phase-0-setup/day-01.md`!**
