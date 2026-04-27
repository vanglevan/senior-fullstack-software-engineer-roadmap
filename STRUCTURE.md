# 📂 STRUCTURE — Bản đồ thư mục đầy đủ

> File này cho bạn xem **toàn bộ cây thư mục** một mắt — biết file nào ở đâu, mỗi phase có những gì.

---

## 🌳 Tree đầy đủ

```
mentoring-fullstack-2026/
│
├── 📄 README.md                          ← Entry point: vision + 17 phases overview
├── 📄 STRUCTURE.md                       ← (file này) Bản đồ thư mục
│
├── 📋 Onboarding & Reference Docs
│   ├── 00-prerequisites.md               ← Yêu cầu trước khi bắt đầu
│   ├── 01-roadmap-overview.md            ← Lộ trình 200 ngày chi tiết
│   ├── 02-tools-and-setup.md             ← Cài đặt môi trường
│   ├── 03-ai-agentic-playbook.md         ← Philosophy AI-augmented dev
│   ├── 04-evaluation-rubric.md           ← Rubric tốt nghiệp Middle (Day 60)
│   └── 05-senior-graduation-criteria.md  ← Rubric tốt nghiệp Senior (Day 200)
│
├── 🟢 FOUNDATION TRACK (Days 1-60) → Junior → Middle
│   │
│   ├── phase-0-setup/                    (Days 1-3) Setup + AI tooling
│   │   ├── README.md
│   │   ├── day-01.md  Dev environment (JDK 25, Node 22, IDE)
│   │   ├── day-02.md  AI tooling sâu (Claude Code, MCP, Cursor)
│   │   └── day-03.md  Project workflow (CLAUDE.md, conventional commits)
│   │
│   ├── phase-1-java-foundation/          (Days 4-10) Modern Java 25
│   │   ├── README.md
│   │   ├── day-04.md  Java 25 syntax modern
│   │   ├── day-05.md  Records + Sealed types
│   │   ├── day-06.md  Streams + Optional + Lambdas
│   │   ├── day-07.md  Virtual Threads + Structured Concurrency
│   │   ├── day-08.md  Maven 4 deep dive
│   │   ├── day-09.md  JUnit 5 + AssertJ + Mockito
│   │   └── day-10.md  Mini-project: CLI todo manager
│   │
│   ├── phase-2-spring-boot/              (Days 11-22) Spring Boot 4 Core
│   │   ├── README.md
│   │   ├── day-11.md  Spring Core (IoC, DI, Beans)
│   │   ├── day-12.md  Spring Boot 4 fundamentals
│   │   ├── day-13.md  REST API basics
│   │   ├── day-14.md  Validation + Exception handling (RFC 7807)
│   │   ├── day-15.md  Spring Data JPA — Entities
│   │   ├── day-16.md  Spring Data JPA — Queries
│   │   ├── day-17.md  Flyway + Profiles + Config
│   │   ├── day-18.md  Unit testing (Mockito)
│   │   ├── day-19.md  Integration testing (Testcontainers)
│   │   ├── day-20.md  Spring Security 7 + JWT
│   │   ├── day-21.md  Method security + RBAC
│   │   └── day-22.md  Mini-project: Bookstore REST API
│   │
│   ├── phase-3-angular-foundation/       (Days 23-32) Angular 21 Foundation
│   │   ├── README.md
│   │   └── day-23.md → day-32.md         (10 files: Standalone, Signals, Forms,
│   │                                       HttpClient, Routing, Testing, Mini-project)
│   │
│   ├── phase-4-angular-advanced/         (Days 33-40) Angular Production
│   │   ├── README.md
│   │   └── day-33.md → day-40.md         (8 files: Signal Store, RxJS interop,
│   │                                       SSR, Performance, Testing, E2E)
│   │
│   ├── phase-5-fullstack-integration/    (Days 41-50) Connect BE + FE + Cloud
│   │   ├── README.md
│   │   └── day-41.md → day-50.md         (10 files: CORS, OpenAPI, Auth flow,
│   │                                       Docker, CI/CD, Cloud deploy, Observability)
│   │
│   └── phase-6-agentic-and-capstone/     (Days 51-60) AI workflows + 🏆 Middle Capstone
│       ├── README.md
│       └── day-51.md → day-60.md         (10 files: CLAUDE.md, MCP, Agentic patterns,
│                                          AI code review, TaskFlow capstone)
│
├── 🟡 MICROSERVICES TRACK (Days 61-70) → Microservices-ready Middle
│   │
│   └── phase-7-microservices-k8s/        (Days 61-70)
│       ├── README.md                     ← Phase overview với day-by-day
│       └── day-61.md → day-70.md         (10 files đầy đủ: DDD, Kafka, Resilience4j,
│                                          OTel, Docker, K8s, Helm + ArgoCD,
│                                          Istio, capstone)
│
├── 🔴 SENIOR TRACK (Days 71-200) → Senior Fullstack
│   │
│   ├── phase-8-system-design/            (Days 71-85) System Design & Architecture
│   │   ├── README.md                     ← 15-day outline đầy đủ
│   │   ├── day-71.md  ⭐ Foundation: System design fundamentals + capacity estimation
│   │   ├── day-75.md  ⭐ Foundation: Hexagonal Architecture refactor
│   │   └── day-85.md  🏆 Capstone: TaskFlow Architecture Doc (14 sections)
│   │
│   ├── phase-9-performance/              (Days 86-100) Performance Engineering
│   │   ├── README.md                     ← 15-day outline
│   │   ├── day-86.md  ⭐ Foundation: JVM internals + GC tuning (Java 25)
│   │   └── day-100.md 🏆 Capstone: TaskFlow Performance Audit Report
│   │
│   ├── phase-10-security/                (Days 101-115) Security Engineering
│   │   ├── README.md                     ← 15-day outline
│   │   ├── day-101.md ⭐ Foundation: Threat Modeling (STRIDE, DFD, attack trees)
│   │   └── day-115.md 🏆 Capstone: TaskFlow Security Audit (6 layers)
│   │
│   ├── phase-11-sre-ops/                 (Days 116-130) SRE & Operations
│   │   ├── README.md                     ← 15-day outline
│   │   ├── day-116.md ⭐ Foundation: SRE principles + error budgets
│   │   └── day-130.md 🏆 Capstone: TaskFlow SRE Implementation
│   │
│   ├── phase-12-advanced-frontend/       (Days 131-145) Advanced Frontend
│   │   ├── README.md                     ← 15-day outline
│   │   └── day-145.md 🏆 Capstone: Real-time Collaborative Editor (Yjs + TipTap)
│   │
│   ├── phase-13-data-engineering/        (Days 146-160) Data Engineering
│   │   ├── README.md                     ← 15-day outline
│   │   └── day-160.md 🏆 Capstone: TaskFlow Analytics Dashboard (CDC + ClickHouse)
│   │
│   ├── phase-14-ai-engineering/          (Days 161-175) AI Engineering for Products
│   │   ├── README.md                     ← 15-day outline
│   │   ├── day-162.md ⭐ Foundation: RAG architecture (5-stage pipeline)
│   │   └── day-175.md 🏆 Capstone: AI Feature with 7 production controls
│   │
│   ├── phase-15-leadership/              (Days 176-185) Engineering Leadership
│   │   ├── README.md                     ← 10-day outline
│   │   └── day-185.md 🏆 Capstone: Senior interview prep (mock loop + CV polish)
│   │
│   └── phase-16-senior-capstone/         (Days 186-200) 🏆 Senior Graduation
│       └── README.md                     ← Final capstone (10d) + Career (5d)
│                                            + 8 post-Senior paths
│
├── 🛠️ Supporting Materials
│   │
│   ├── projects/                         ← Mini-projects + capstones
│   │   ├── mini-project-week1.md → week8.md   (8 weekly mini-projects)
│   │   └── capstone-project.md           (TaskFlow capstone master doc)
│   │
│   ├── references/                       ← Curated learning resources
│   │   ├── books-and-courses.md          (Recommended books, courses)
│   │   ├── github-repos-curated.md       (Real-world reference repos)
│   │   ├── glossary.md                   (Technical glossary EN-VN)
│   │   └── cheatsheets/
│   │       ├── modern-java.md            (Java 25 features)
│   │       ├── spring-boot-4.md          (Spring Boot 4 cheatsheet)
│   │       ├── angular-21-signals.md     (Angular 21 + Signals)
│   │       └── prompt-patterns.md        (LLM prompt patterns)
│   │
│   └── templates/                        ← Reusable templates
│       ├── claude-md-template.md         (CLAUDE.md template chuẩn)
│       ├── code-review-checklist.md      (PR review checklist)
│       ├── daily-journal-template.md     (Daily learning journal)
│       └── pr-checklist.md               (PR submission checklist)
```

---

## 📊 File count theo phase

| Phase | Days | File count | Foundation/Capstone files |
|---|---|---|---|
| Onboarding | – | 7 (root MD files) | – |
| Phase 0 | 1-3 | 4 (1 README + 3 day) | All detailed |
| Phase 1 | 4-10 | 8 (1 README + 7 day) | All detailed |
| Phase 2 | 11-22 | 13 (1 README + 12 day) | All detailed |
| Phase 3 | 23-32 | 11 (1 README + 10 day) | All detailed |
| Phase 4 | 33-40 | 9 (1 README + 8 day) | All detailed |
| Phase 5 | 41-50 | 11 (1 README + 10 day) | All detailed |
| Phase 6 | 51-60 | 11 (1 README + 10 day) | All detailed |
| Phase 7 | 61-70 | 11 (1 README + 10 day) | All detailed |
| Phase 8 | 71-85 | 4 (1 README + 3 day) | Day 71, 75, 85 detailed |
| Phase 9 | 86-100 | 3 (1 README + 2 day) | Day 86, 100 detailed |
| Phase 10 | 101-115 | 3 (1 README + 2 day) | Day 101, 115 detailed |
| Phase 11 | 116-130 | 3 (1 README + 2 day) | Day 116, 130 detailed |
| Phase 12 | 131-145 | 2 (1 README + 1 day) | Day 145 detailed |
| Phase 13 | 146-160 | 2 (1 README + 1 day) | Day 160 detailed |
| Phase 14 | 161-175 | 3 (1 README + 2 day) | Day 162, 175 detailed |
| Phase 15 | 176-185 | 2 (1 README + 1 day) | Day 185 detailed |
| Phase 16 | 186-200 | 1 (README only) | Day 186-195 trong README |
| projects/ | – | 9 | – |
| references/ | – | 7 (3 + 4 cheatsheets) | – |
| templates/ | – | 4 | – |

**Tổng: ~150 files, ~700KB**

---

## 🗺️ Cách điều hướng tài liệu

### Lần đầu mở zip:
1. **Đọc `README.md`** — hiểu vision, 17 phases, 3 graduation checkpoints
2. **Đọc `STRUCTURE.md`** (file này) — hiểu cây thư mục
3. **Đọc `00-prerequisites.md`** — xác nhận đủ điều kiện
4. **Đọc `01-roadmap-overview.md`** — lộ trình 200 ngày chi tiết

### Trước khi bắt đầu mỗi phase:
1. Đọc `phase-X-name/README.md` — hiểu mục tiêu phase
2. Đọc day file đầu tiên — bắt đầu

### Phase Senior (8-16) — day không có file riêng:
1. Đọc README phase → tìm day-by-day outline
2. Mở `templates/day-template.md` (template chuẩn 10 sections)
3. Dùng AI (Claude Code) để expand outline → full day file
4. Save vào `phase-X/day-YY.md`

### Khi cần tham khảo:
- `references/cheatsheets/` — quick reference
- `templates/` — checklist + template
- `projects/` — mini-project specs

---

## 🎓 Foundation vs Senior Track — Khác biệt

| Aspect | Foundation (1-70) | Senior (71-200) |
|---|---|---|
| **Day file** | Mỗi day có file riêng đầy đủ | Foundation + capstone days có file; outline-only days expand sau |
| **Phase README** | Brief navigation | Day-by-day detailed outline |
| **Time per day** | 3-4h (Junior pace) | 4-6h (Senior depth) |
| **Output focus** | Hiểu + làm theo | Design + decide + lead |
| **AI usage** | Học cách dùng AI | AI là baseline; tập trung vào judgment |

---

**Lưu ý**: Nếu bạn fork repo này để học, recommend mở folder bằng VS Code và dùng Markdown Preview (`Ctrl+Shift+V`) để đọc.
