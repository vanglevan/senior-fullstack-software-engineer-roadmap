# 🏆 Capstone Project: TaskFlow

> **Mục tiêu**: Build một fullstack production-ready application chứng minh mentee đã đạt level **Middle Fullstack Engineer**.

---

## 1. Đề bài

**TaskFlow** = task management & collaboration platform (kiểu Trello/Linear thu nhỏ) cho team nhỏ (5–20 người).

Mentee phải tự **design, implement, test, deploy** end-to-end trong **Days 51–60** (~30–40 giờ effective work).

---

## 2. Functional Requirements

### 2.1. User & Auth
- Đăng ký / đăng nhập bằng **email + password** (BCrypt).
- Đăng nhập qua **OAuth2** (GitHub hoặc Google) — *bonus*.
- JWT access token (15 min) + refresh token (7 days, stored in DB, rotatable).
- Roles: `USER`, `ADMIN`. Admin có dashboard riêng để xem tất cả workspace.
- Quên mật khẩu — gửi email với reset link (có thể dùng MailHog / Mailtrap).

### 2.2. Workspace & Membership
- User có thể **tạo workspace**, mời người khác qua email.
- Mỗi workspace có nhiều **members**, mỗi member có role `OWNER` / `EDITOR` / `VIEWER`.
- Owner có thể remove members, đổi role.

### 2.3. Tasks (core)
- Trong mỗi workspace: nhiều **boards**. Trong mỗi board: nhiều **columns** (To Do / In Progress / Done — customizable).
- **Task** (Card) gồm: title, description (markdown), assignee, due date, priority (LOW/MED/HIGH), labels, attachments, checklist, comments.
- **Drag & drop** giữa các columns (Angular CDK).
- **Filter & search**: theo assignee, label, due date, full-text search title+description.
- **Activity log** cho mỗi task (ai làm gì, khi nào).

### 2.4. Real-time Collaboration
- Khi user A move/edit task, user B (cùng board) thấy update **không cần F5**.
- Implement bằng **WebSocket (STOMP)** hoặc **SSE**.
- Show "X is typing…" khi ai đó đang comment.
- Presence indicator: ai đang online trong board.

### 2.5. File Upload
- Attach files (image, pdf) lên task.
- Lưu trữ: local filesystem (dev) hoặc **S3/MinIO** (prod).
- Image preview, file size limit 10MB.

### 2.6. Notifications
- In-app notification (badge, dropdown) khi:
  - Có người assign task cho bạn.
  - Có người mention `@username` trong comment.
  - Task của bạn bị move sang Done.
- Email notification (cấu hình được on/off trong settings).

### 2.7. Dashboard & Reports
- **Personal dashboard**: my tasks, due this week, overdue.
- **Workspace dashboard**: tasks per status (chart), velocity (tasks done/week), top contributors.
- Export tasks ra CSV.

### 2.8. Admin Panel
- List all users, suspend account.
- View system metrics (Actuator).

---

## 3. Non-Functional Requirements

### 3.1. Performance
| Metric | Target |
|---|---|
| API p95 latency | < 200ms |
| Initial bundle (Angular) | < 250 KB gzipped |
| LCP | < 2.5s |
| WebSocket message delivery | < 100ms |

### 3.2. Security
- ✅ HTTPS only (in prod).
- ✅ CSP, X-Frame-Options, HSTS headers.
- ✅ Rate limiting (Bucket4j): 100 req/min/IP cho public endpoints.
- ✅ SQL injection — không có (dùng JPA params, no string concat).
- ✅ XSS — Angular sanitize default + DomSanitizer khi dùng `[innerHTML]`.
- ✅ CORS — whitelist domains.
- ✅ Secrets không commit (dùng `.env`, GitHub Secrets).

### 3.3. Quality
- ✅ Backend test coverage **>= 80%** (line + branch).
- ✅ Frontend test coverage **>= 70%**.
- ✅ E2E tests cho 3 critical flows (signup → login → create task; collaborate; admin suspend).
- ✅ Zero critical SonarQube/SpotBugs issues.
- ✅ All PRs có CI pass.

### 3.4. Observability
- ✅ Structured JSON logs (correlation ID per request).
- ✅ Prometheus `/actuator/prometheus` endpoint.
- ✅ Grafana dashboard (HTTP RPS, p95 latency, error rate, JVM heap, DB pool).
- ✅ Health checks (`/actuator/health`).

### 3.5. Documentation
- ✅ `README.md` rõ ràng (setup, run, deploy).
- ✅ `ARCHITECTURE.md` (C4 diagrams: context, container, component).
- ✅ `API.md` (link đến Swagger UI + OpenAPI yaml).
- ✅ `CLAUDE.md` (quy ước project cho AI agent).
- ✅ ADRs (Architecture Decision Records) cho ít nhất 3 quyết định lớn.

---

## 4. Tech Stack (bắt buộc)

### Backend
- Java 25, Spring Boot 4.0.x, Spring Security 7, Spring Data JPA, Hibernate 7
- PostgreSQL 17 (data) + Redis 7 (cache + rate limit + WebSocket pub/sub)
- Flyway migrations
- Maven 4
- JUnit 5, Mockito, AssertJ, Testcontainers, REST-assured (or Spring MockMvc)
- Bucket4j (rate limit), springdoc-openapi (Swagger UI)
- MapStruct (entity ↔ DTO), Hibernate Validator

### Frontend
- Angular 21 (standalone, signals, new control flow, signal forms)
- NgRx Signal Store (state management)
- Angular CDK Drag-Drop
- Angular Material hoặc PrimeNG (UI library — chọn 1)
- Vitest + Angular Testing Library
- Playwright (E2E)
- TypeScript 5.9+ strict mode

### DevOps
- Docker (multi-stage), docker-compose (full stack local)
- GitHub Actions CI: lint → test → build → publish image to GHCR
- Deploy: **Fly.io / Railway / Render** (frontend tĩnh + backend container + Postgres/Redis managed)
- Monitoring: Prometheus + Grafana (self-hosted or Grafana Cloud free tier)

### AI Tooling
- `CLAUDE.md` ở root
- Ít nhất 1 custom **MCP server** (e.g., MCP server expose project's metrics)
- Sử dụng `/spec`, `/plan`, `/test` workflow (xem Day 52)

---

## 5. Architecture (high-level)

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│  Browser    │◄───►│  Angular SPA │     │  CDN (assets)│
│             │     │  (SSR)       │     │              │
└──────┬──────┘     └──────────────┘     └──────────────┘
       │ HTTPS / WSS
       ▼
┌──────────────────────────────────────────────────────┐
│            API Gateway / Reverse Proxy               │
│            (Caddy / Nginx / Fly proxy)               │
└──────┬───────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────┐  ┌──────────────────┐
│  Spring Boot Backend    │◄►│   Redis          │
│  - REST API             │  │   - cache        │
│  - WebSocket (STOMP)    │  │   - rate limit   │
│  - Scheduled jobs       │  │   - pub/sub      │
└──────┬──────────────────┘  └──────────────────┘
       │
       ▼
┌──────────────────┐
│   PostgreSQL 17  │
└──────────────────┘
```

---

## 6. Timeline (Days 51–60)

| Day | Focus | Deliverable |
|---|---|---|
| 51 | Setup repo, scaffolding, CLAUDE.md, ADR-001 (tech stack chosen) | Skeleton runs |
| 52 | Spec writing + plan, schema design, Flyway migrations V1 | `/specs/*.md`, schema.sql |
| 53 | Auth (JWT, register, login, refresh) + tests | Auth E2E xanh |
| 54 | Workspace + Membership CRUD + tests | API + Postman collection |
| 55 | Tasks CRUD + Boards + Columns + Drag-drop | Frontend MVP |
| 56 | Real-time (WebSocket), comments, mentions | Demo collab 2 browsers |
| 57 | File upload + Notifications + Email | Notifications working |
| 58 | Dashboard + Reports + Admin panel | Analytics page |
| 59 | Polish: a11y, i18n, perf, deploy to cloud | Live URL |
| 60 | Demo + retrospective | Slide + recording |

> **Tip**: dùng GitHub Projects board cho chính capstone (meta!).

---

## 7. Deliverables (cuối Day 60)

1. ✅ **GitHub repo public** với README chuẩn, license MIT.
2. ✅ **Live demo URL** (deploy thành công).
3. ✅ **Recording 10–15 phút**: demo features + walkthrough kiến trúc.
4. ✅ **Architecture document** (C4 diagrams).
5. ✅ **Test reports** (coverage HTML).
6. ✅ **Performance report**: Lighthouse, k6 load test (1000 concurrent users).
7. ✅ **Retrospective document**: cái gì học được, làm lại sẽ làm khác gì.

---

## 8. Grading Rubric (60 điểm — xem `04-evaluation-rubric.md`)

| Hạng mục | Điểm tối đa |
|---|---|
| Functional completeness | 15 |
| Code quality (review + linter) | 10 |
| Test coverage & quality | 10 |
| Architecture & docs | 8 |
| Security | 6 |
| Performance | 5 |
| AI/agentic usage hợp lý | 3 |
| Demo & presentation | 3 |
| **Tổng** | **60** |

- **>= 48** = Pass (Middle Fullstack confirmed) 🎉
- **36–47** = Conditional pass (làm lại 1–2 phần yếu)
- **< 36** = Cần extension 1–2 tuần

---

## 9. Stretch Goals (bonus, không bắt buộc)

- 🌟 Mobile-responsive PWA, install được như app.
- 🌟 Dark mode + theme switcher.
- 🌟 i18n (Anh + Việt).
- 🌟 GraphQL endpoint song song với REST.
- 🌟 AI-powered: auto-summarize comments thread, suggest task labels (gọi Claude API).
- 🌟 Kanban view + Calendar view + Timeline (Gantt) view.
- 🌟 Slack/Discord webhook integration.
- 🌟 Kubernetes deployment (Helm chart).

---

## 10. AI Pair Programming Guidelines

Trong 10 ngày capstone, mentee **PHẢI**:

1. Maintain `CLAUDE.md` cập nhật.
2. Mỗi feature lớn: `/spec` → review → `/plan` → review → `/implement` (xem Day 52).
3. Lưu ít nhất **5 prompts hữu ích nhất** vào `prompts/` folder để chia sẻ với team sau.
4. Document **2 lần AI gây lỗi** (hallucination, sai pattern) và cách phát hiện.
5. Một lần dùng **`/critique`** để tự review trước khi PR.

> **Đây là phần khác biệt giữa engineer 2026 và engineer 2024**: không chỉ dùng AI, mà dùng có chiến lược.

---

## 11. Common Pitfalls (tránh từ đầu)

❌ Spend 3 ngày đầu chỉ build UI đẹp → không kịp backend.
✅ **Vertical slice**: làm 1 feature end-to-end (DB → API → UI → test) rồi mới sang feature 2.

❌ Test coverage = 80% nhưng chỉ test happy path.
✅ Test edge cases: empty list, null, 401/403/404, race condition.

❌ Quên security cho đến ngày deploy.
✅ Security từ Day 1: secrets management, BCrypt, validation.

❌ Deploy lần đầu ở Day 60 → bug nửa đêm.
✅ Deploy sớm Day 55, iterate → "deploy is a habit, not an event".

❌ Commit `node_modules`, `target/`, `.env`.
✅ `.gitignore` đầy đủ ngay từ đầu.

❌ Một mình "đẽo cày" → cuối tuần phát hiện sai hướng.
✅ End of day mỗi ngày: 5 phút review với mentor, dù chỉ qua chat.

---

## 12. Mentor Touchpoints

| Day | Touchpoint | Format |
|---|---|---|
| 51 | Kickoff | 30 min, review spec/plan |
| 53 | Auth review | 30 min, code review |
| 56 | Mid-checkpoint | 60 min, demo + feedback |
| 58 | Pre-demo | 30 min, dry-run |
| 60 | Final demo | 60 min, formal review |

---

🚀 **Ready, set, ship!**
