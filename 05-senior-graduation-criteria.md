# 05 — Senior Fullstack Graduation Criteria

> File này định nghĩa **Senior Fullstack** trong context của path 200 ngày này. Đây là tiêu chí "tốt nghiệp" Day 200.
>
> Senior **không phải** là YOE (years of experience). Senior là **mức độ owner** + **độ rộng skills** + **judgment**.

---

## 🎯 Senior Fullstack Definition

Một Senior Fullstack engineer ở 2026 phải có thể:

1. **Design** một hệ thống cho 1M-10M users từ đầu
2. **Build** hệ thống đó với chất lượng production (test, security, observability)
3. **Operate** hệ thống đó (on-call, incident, post-mortem)
4. **Lead** technically: review PR, mentor junior, viết RFC để convince team
5. **Ship** AI features production-grade với cost/quality controls
6. **Communicate** với non-engineers (PM, exec, stakeholder)

3 graduation checkpoints trong path:

| Level | Day | Bao gồm |
|---|---|---|
| Middle Fullstack | 60 | Phase 0-6 |
| Microservices-ready Middle | 70 | + Phase 7 |
| **Senior Fullstack** | 200 | + Phase 8-16 |

---

## ✅ Senior Graduation Checklist

### A. System Design & Architecture (từ Phase 8)

- [ ] Estimate được capacity (QPS, storage, bandwidth) cho 1 system mô tả qua text
- [ ] Vẽ được high-level architecture (component, data flow, trust boundaries) trong 30 phút
- [ ] Giải thích trade-off giữa SQL vs NoSQL, monolith vs microservices, sync vs async
- [ ] Áp dụng Hexagonal Architecture trong code thực tế (không chỉ lý thuyết)
- [ ] Biết khi nào dùng CQRS, Event Sourcing, multi-tenancy patterns
- [ ] Viết được ADR / RFC document đủ thuyết phục để approve
- [ ] Hoàn thành **Capstone Day 85**: TaskFlow Architecture Doc 14 sections

### B. Backend Mastery (Phase 1-2 + 7)

- [ ] Spring Boot 4 deep: auto-config, profiles, properties, observability
- [ ] Spring Data JPA: hiểu lifecycle, N+1, Specifications, projections
- [ ] Spring Security 7: JWT, OAuth2 resource server, method security
- [ ] Testing: unit (Mockito), integration (Testcontainers), contract (Pact)
- [ ] Microservices: Feign / WebClient, Resilience4j, distributed tracing
- [ ] Kafka: producers, consumers, consumer groups, ordering, idempotency
- [ ] Database migrations: Flyway, zero-downtime migrations strategy

### C. Frontend Mastery (Phase 3-4 + 12)

- [ ] Angular 21+ deep: Signals, Standalone, Control Flow, SSR
- [ ] State management: hiểu rõ khi nào Signals, NgRx, RxJS
- [ ] Module Federation cho micro-frontends (đã build 1 lần)
- [ ] Accessibility: WCAG 2.2 AA compliance trên 1 project
- [ ] i18n: Angular i18n hoặc Transloco với multi-locale
- [ ] PWA: offline-first với service worker và background sync
- [ ] Design system: dùng Storybook + design tokens
- [ ] Real-time collab: 1 project với CRDT (Yjs hoặc tương tự)
- [ ] Hoàn thành **Capstone Day 145**: Real-time Collaborative Editor

### D. Performance Engineering (Phase 9)

- [ ] Tune được JVM (heap, GC, container-aware sizing)
- [ ] Đọc được flame graph (JFR / async-profiler)
- [ ] Tìm và fix được memory leak qua heap dump (Eclipse MAT)
- [ ] Đọc EXPLAIN ANALYZE và design index đúng
- [ ] Setup load test với k6 hoặc Gatling, có realistic scenarios
- [ ] Optimize Core Web Vitals: LCP < 2.5s, INP < 200ms, CLS < 0.1
- [ ] Reduce bundle size 50%+ trên 1 project
- [ ] Hoàn thành **Capstone Day 100**: TaskFlow Performance Audit Report (5-10x improvement)

### E. Security Engineering (Phase 10)

- [ ] Threat model 1 project bằng STRIDE (DFD + 30+ threats)
- [ ] OWASP Top 10 2025: hiểu cả 10 + cách mitigate
- [ ] OAuth2.1 + OIDC flows: Authorization Code + PKCE
- [ ] Authorization patterns: RBAC, ABAC, ReBAC — biết khi nào dùng
- [ ] Secrets management: zero plaintext secrets trong codebase
- [ ] Input validation: defend SQL injection, XSS, SSRF, command injection
- [ ] Container security: SBOM, signed images, minimal base images
- [ ] CI security gates: SAST + DAST + dependency scan + secret scan
- [ ] Hoàn thành **Capstone Day 115**: TaskFlow Security Audit (6 layers)

### F. SRE & Operations (Phase 11)

- [ ] Define SLI/SLO cho 1 service (availability + latency + correctness)
- [ ] Multi-window burn rate alerts (Sloth hoặc tương đương)
- [ ] Viết runbook chuẩn (5 runbooks)
- [ ] Run chaos experiments với LitmusChaos hoặc tương đương
- [ ] DR plan với RTO/RPO rõ ràng + đã drill ít nhất 1 lần
- [ ] IaC với Terraform hoặc Pulumi cho 1 môi trường
- [ ] GitOps với ArgoCD app-of-apps
- [ ] FinOps: cost dashboard + 20% cost reduction trên 1 project
- [ ] Viết được post-mortem blameless chuẩn
- [ ] Hoàn thành **Capstone Day 130**: TaskFlow SRE Implementation

### G. Data Engineering (Phase 13)

- [ ] Advanced SQL: window functions, CTEs, recursive queries, JSON ops
- [ ] Postgres deep: index types, partitioning, vacuum tuning
- [ ] Vector search với pgvector: build 1 semantic search demo
- [ ] OLAP với ClickHouse hoặc BigQuery: query 100M+ rows
- [ ] dbt: 1 project với dbt models + tests
- [ ] CDC với Debezium: Postgres → Kafka pipeline working
- [ ] Search relevance: tune BM25 + hybrid search
- [ ] Hoàn thành **Capstone Day 160**: TaskFlow Analytics Dashboard

### H. AI Engineering (Phase 14)

- [ ] Hiểu khi nào dùng prompt-only / RAG / agent / fine-tune
- [ ] Build RAG pipeline đầy đủ: chunking → embedding → retrieval → reranking → generation
- [ ] Hybrid search (BM25 + vector) + reranking
- [ ] LLM agent với tool calling (ReAct hoặc tương tự)
- [ ] Build MCP server (Model Context Protocol)
- [ ] Spring AI: chat, RAG, tools trong production
- [ ] LLM evals: golden set + LLM-as-judge + regression tests
- [ ] LLM observability: Langfuse hoặc Phoenix
- [ ] Cost optimization: caching, routing, batching → giảm 30-50% cost
- [ ] Prompt injection defense + PII filtering
- [ ] Hoàn thành **Capstone Day 175**: AI Feature with 7 production controls

### I. Engineering Leadership (Phase 15)

- [ ] Tech lead role: hiểu rõ shift từ IC → tech lead
- [ ] Code review: viết review constructive, có architectural feedback
- [ ] Mentor 1 junior với growth plan rõ ràng
- [ ] Viết 1 RFC convince được team chọn 1 approach
- [ ] Design interview rubric + conduct interview với calibration
- [ ] Estimation: dùng story points / t-shirt sizing đúng cách
- [ ] Stakeholder comm: viết weekly update / exec summary
- [ ] Hoàn thành **Capstone Day 185**: Senior interview prep (mock loop + CV/LinkedIn polish)

### J. Senior Capstone & Career (Phase 16)

- [ ] **Senior Capstone Project (Day 186-195)**: 1 production-grade fullstack project có:
  - Architecture: hexagonal/clean, ADR documented
  - Microservices hoặc modular monolith with rationale
  - Data: Postgres + Redis + (optional Kafka/ClickHouse)
  - AI feature: ít nhất 1 (RAG hoặc agent) với production controls
  - Frontend: Angular 21 với accessibility + i18n
  - Quality: > 80% test coverage, contract tests, E2E tests
  - Ops: K8s deployment, Helm/ArgoCD, SLO + alerts, runbooks
  - Docs: README, ADRs, system design doc, runbooks
  - Deployment: live URL hoặc demo video
- [ ] Tech blog post (1 publishable)
- [ ] Tech talk (20-30 phút prepared)
- [ ] Open source contribution: 1 meaningful PR merged
- [ ] Personal brand: GitHub README + LinkedIn About + portfolio polished
- [ ] 1-year plan sau Senior path

---

## 🎤 Senior Behavioral Bar

Ngoài skill checklist, Senior phải thể hiện được:

### Ownership
- [ ] Khi system down, tự nhảy vào triage không cần ai assign
- [ ] Khi spec mơ hồ, hỏi đúng câu để clarify thay vì code đại
- [ ] Khi dependency block, proactively unblock thay vì chờ

### Judgment
- [ ] Biết khi nào "good enough", khi nào cần đầu tư thêm
- [ ] Biết khi nào dùng pattern, khi nào pattern là overkill
- [ ] Biết khi nào tự code, khi nào dùng library, khi nào pay vendor

### Communication
- [ ] Viết được async doc rõ, có context cho người đọc sau 6 tháng
- [ ] Trình bày trade-off đa chiều thay vì "X tốt hơn Y"
- [ ] Disagree and commit khi cần

### Mentorship
- [ ] Junior trong team grow rõ rệt khi làm với bạn
- [ ] PR review của bạn được junior thấy "học được"
- [ ] Tự nguyện viết doc cho team không phải nhiệm vụ của bạn

---

## 📊 Self-Assessment Rubric

Cho mỗi mục trong checklist trên, tự rate 1-5:

- **1** — Chưa biết / chưa làm
- **2** — Đã đọc / hiểu lý thuyết
- **3** — Đã làm 1 lần với hand-holding (tutorial / AI guidance)
- **4** — Đã làm độc lập 1 lần production
- **5** — Đã làm nhiều lần, có thể teach lại

**Senior threshold**:
- Mỗi section A-J: trung bình ≥ 3.5
- Behavioral: trung bình ≥ 4
- Capstone Day 85, 100, 115, 130, 145, 160, 175, 185, 186-195: hoàn thành

Nếu một section nào < 3, đầu tư thêm trước khi claim Senior.

---

## 🚪 Sau Senior — Branching Paths

Senior là **plateau với nhiều exit ramps**, không phải đỉnh:

| Path | Focus | Day-200+ direction |
|---|---|---|
| **Staff Engineer** | Cross-team technical leadership | System design, technical strategy |
| **Engineering Manager** | People management | 1-on-1, hiring, performance management |
| **Platform Engineer** | Internal tooling, DX | Backstage, golden paths, IDP |
| **SRE / DevOps Lead** | Reliability, infra | SLO mature, chaos, FinOps depth |
| **Security Engineer** | AppSec, ProdSec | OWASP, IR, red team |
| **AI / ML Engineer** | LLMOps, ML infra | Vector DBs, RAG at scale, fine-tuning |
| **Distributed Systems** | Database internals, consensus | Build internal data platform |
| **Founding Engineer** | Startup, full ownership | Build from 0 với AI leverage |

Phase 16 Day 200 là milestone để **chọn** path tiếp theo, không phải dừng lại.

---

## 🎓 Khi nào tự claim "Senior Fullstack"?

Khi bạn:

1. ✅ Tick được ≥ 90% checklist trên với mỗi mục ≥ 3/5
2. ✅ Hoàn thành tất cả capstone (Day 60, 70, 85, 100, 115, 130, 145, 160, 175, 185, 186-195)
3. ✅ Có thể đứng trước hiring panel 4 vòng (system design, coding, behavioral, leadership) và pass
4. ✅ Có capstone project sống trên internet để show
5. ✅ Có blog/talk/OSS contribution chứng minh "doing the work"

Không phải đợi job title đổi thành Senior. **Skill đến trước, title đến sau.**

---

**Liên quan**:
- `04-evaluation-rubric.md` — Rubric cho từng phase
- `phase-16-senior-capstone/README.md` — Capstone cuối cùng
- `phase-15-leadership/day-185.md` — Senior interview prep
