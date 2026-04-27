# 🚀 Mentoring Fullstack Java Spring Boot + Angular (2026 Edition)

> **Full path**: Junior → Middle → Senior Fullstack Engineer (Java + Angular + Cloud-native + AI-augmented)
>
> **Length**: **200 days** (~6.5 tháng full-time, hoặc ~9 tháng @ 5 ngày/tuần)
>
> **Modular**: dừng ở bất kỳ checkpoint nào (Day 60 / 70 / 130 / 200) tuỳ mục tiêu nghề nghiệp.

---

## 🎯 3 Checkpoint chính

| Checkpoint | Day | Level | Phù hợp với |
|---|---|---|---|
| **Middle** | Day 60 | Middle Fullstack | Junior chuyển middle, dev cần modernize stack |
| **Microservices-ready** | Day 70 | Middle+ / Senior-leaning | Job đòi hỏi μservices + k8s |
| **Senior** | Day 200 | Senior Fullstack | Apply Senior @ scale-up / big tech, tech lead role |

---

## 📌 Tech Stack chính (April 2026)

| Layer | Technology | Version |
|---|---|---|
| Backend Lang | Java | **25 LTS** |
| Backend Framework | Spring Boot | **4.0.5** (Spring 7, Security 7, Hibernate 7) |
| Build | Maven 4 / Gradle 8.10 | latest |
| DB | PostgreSQL / Redis | 17 / 7 |
| Frontend Lang | TypeScript | 5.9+ |
| Frontend Framework | Angular | **21.2** (Signals-first) |
| Test | JUnit 5 + Testcontainers / Vitest + Playwright | latest |
| Container | Docker + BuildKit | latest |
| Orchestration | Kubernetes 1.32+ + Helm 3 + ArgoCD | latest |
| Service Mesh | Istio 1.22+ | latest |
| Observability | OpenTelemetry + Jaeger + Prometheus + Grafana + Loki | latest |
| Messaging | Kafka (Confluent) | 3.7+ |
| AI | Claude Code, Cursor, MCP, Spring AI | latest |
| IaC | Terraform / Pulumi | latest |
| Vector DB | pgvector / Qdrant | latest |

---

## 🗺️ Tổng quan 17 Phases

### 🟢 Foundation (Days 1–60) — **Junior → Middle**

| Phase | Days | Theme | Output |
|---|---|---|---|
| 0. Setup | 1–3 | Dev env + AI tooling | Workstation ready |
| 1. Java Foundation | 4–10 | Java 25, Records, Virtual Threads | CLI app |
| 2. Spring Boot Core | 11–22 | REST + JPA + Security + Test | Production REST API |
| 3. Angular Foundation | 23–32 | Signals + Standalone + Forms | SPA cơ bản |
| 4. Angular Advanced | 33–40 | Signal Store + SSR + Test | Production Angular app |
| 5. Fullstack Integration | 41–50 | BE+FE, Docker, CI/CD, Cloud | Deployed fullstack app |
| 6. Agentic + Capstone | 51–60 | AI workflows + capstone (TaskFlow) | **🏆 Middle graduation** |

### 🟡 Microservices Track (Days 61–70) — **Middle+**

| Phase | Days | Theme | Output |
|---|---|---|---|
| 7. Microservices + K8s | 61–70 | μservices, Helm, ArgoCD, Istio | TaskFlow refactored to μservices |

### 🔴 Senior Track (Days 71–200) — **Senior path**

| Phase | Days | Theme | Output |
|---|---|---|---|
| 8. System Design & Architecture | 71–85 | Scalability, CQRS, ES, Hexagonal | System design doc cho 1M-user product |
| 9. Performance Engineering | 86–100 | JVM tuning, DB deep, CWV, profiling | Perf audit + 10x improvements |
| 10. Security Engineering | 101–115 | OWASP deep, threat modeling, crypto, supply chain | Security audit + hardened app |
| 11. SRE & Operations | 116–130 | SLO/SLI, chaos eng, IaC, DR, FinOps | Production-grade SRE practices |
| 12. Advanced Frontend | 131–145 | Micro-FE, a11y, real-time collab, PWA | Frontend feature-rich extension |
| 13. Data Engineering | 146–160 | SQL mastery, vector DB, CDC, OLAP | Analytics dashboard + RAG search |
| 14. AI Engineering for Products | 161–175 | LLM patterns, RAG, agents, MCP, evals | AI feature shipped to TaskFlow |
| 15. Engineering Leadership | 176–185 | Tech lead, RFC, mentoring, hiring | RFC for architecture change |
| 16. Senior Capstone & Career | 186–200 | Final capstone + portfolio + interview | **🏆 Senior graduation + job-ready** |

📂 Mỗi phase nằm trong 1 folder, mỗi ngày là 1 file `day-XX.md`.

---

## 🎓 3 Tiêu chí tốt nghiệp

### Middle (Day 60)
- ✅ Build production REST API (Spring Boot 4) + Angular 21 SPA độc lập
- ✅ JWT auth, CRUD đầy đủ, test coverage > 70%
- ✅ Dockerize + GitHub Actions CI/CD + deploy cloud
- ✅ Agentic workflow (CLAUDE.md, MCP, spec-driven)
- 📄 Chi tiết: `04-evaluation-rubric.md`

### Microservices-ready (Day 70)
- ✅ Tách monolith thành microservices đúng bounded context
- ✅ Kafka events, Resilience4j, distributed tracing
- ✅ K8s deploy with Helm + ArgoCD GitOps
- ✅ Istio mTLS + observability
- 📄 Chi tiết: `phase-7-microservices-k8s/README.md`

### **Senior (Day 200)**
- ✅ Design 1M+ user system end-to-end (caching, sharding, CQRS, search)
- ✅ Profile và tối ưu app 5–10x (JVM + DB + frontend)
- ✅ Threat model + fix OWASP issues + supply chain hardening
- ✅ Define SLO/SLI cho production, run chaos eng, on-call ready
- ✅ Ship AI feature production-ready với evals + observability
- ✅ Tech lead skills: write RFC, review code, mentor engineer
- ✅ Senior portfolio (GitHub + blog + tech talk recording)
- ✅ Pass mock Senior interview (system design + coding + behavioral)
- 📄 Chi tiết: `05-senior-graduation-criteria.md`

---

## 📖 Cách dùng path này

### Junior → Middle (10–13 tuần)
- Chạy thẳng Day 1 → 60.
- Tìm mentor weekly review.
- Đến Day 60: nếu pass rubric → tốt nghiệp Middle, ứng tuyển Middle role.

### Middle hiện tại → muốn lên Senior nhanh
- Skim Day 1–60 (skip phần đã biết).
- Bắt đầu nghiêm túc từ Day 61 (Phase 7).
- Hoàn thành Phase 8–16 trong 4–6 tháng.
- **Khuyến nghị**: làm song song với job thực tế, apply mỗi phase vào việc đang làm.

### Tech Lead / Staff aspiring
- Hoàn thành 200 ngày.
- Tiếp tục với "post-Phase 16 path" (Day 200+) — định hướng đề xuất trong `phase-16-senior-capstone/README.md`:
  - Platform Engineering, SRE deep, Security specialization, AI/ML production, Distributed Systems research

### Career switcher / refresher
- Skim Foundation, focus vào weak areas.
- Phase 6 (Agentic) là **mới nhất** — đáng học cho mọi level.

---

## 🛠️ Setup ban đầu

1. Đọc `STRUCTURE.md` để xem toàn bộ cây thư mục.
2. Đọc `00-prerequisites.md` để xác nhận đủ điều kiện.
3. Đọc `02-tools-and-setup.md` để cài đặt môi trường.
4. Đọc `03-ai-agentic-playbook.md` để hiểu philosophy AI-first.
5. Đọc `04-evaluation-rubric.md` (Middle) hoặc `05-senior-graduation-criteria.md` (Senior).
6. Bắt đầu Day 1.

---

## 📚 Resources tổng quát

📂 `references/` — books, courses, GitHub repos curated
📂 `templates/` — daily journal, CLAUDE.md, PR/code-review checklist
📂 `projects/` — mini-projects mỗi tuần + capstones (Middle + Senior)

---

## 🤝 Triết lý

> 1. **Building > Reading** — code chiếm 60–70% thời gian, không phải đọc.
> 2. **AI-augmented, not AI-dependent** — AI là công cụ, không phải crutch.
> 3. **Production mindset** — mỗi feature có test, observability, security từ đầu.
> 4. **Boring is beautiful** — chọn tech ổn định cho 80% case, sáng tạo cho 20% khó nhất.
> 5. **Ship > Perfect** — feedback từ user thật quan trọng hơn code đẹp.
> 6. **Senior = own outcomes, not just code** — biết quyết định gì và tại sao.

---

> 🚀 **Sẵn sàng?** Bắt đầu với `Day 1` — hoặc skim đến phase phù hợp.
