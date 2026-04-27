# 01 — Roadmap Overview: Lộ trình 200 ngày — Junior → Senior Fullstack

> File này cho bạn cái nhìn "bird's eye view" — biết mình đang ở đâu và sắp đi đâu.
>
> **Path 200 ngày** = 17 phases, 3 graduation checkpoints (Day 60 Middle, Day 70 Microservices-ready, Day 200 Senior).
> Phase 0-7 là **foundation** (chi tiết từng ngày); Phase 8-16 là **Senior extension** (README đầy đủ + day files trọng yếu).

---

## 🗺️ Bản đồ tổng (200 ngày)

```
═══════════════ MIDDLE PATH (Day 1-60) ═══════════════
[Day 1-3] → [Day 4-10] → [Day 11-22] → [Day 23-32] → [Day 33-40] → [Day 41-50] → [Day 51-60]
  Setup     Java         Spring Boot   Angular        Angular       Fullstack     Agentic
  & AI      Foundation   Core          Foundation     Advanced      Integration   + Capstone
                                                                                  ✓ MIDDLE

══════════════ MICROSERVICES BRIDGE (Day 61-70) ══════════════
[Day 61-70] Microservices + DDD + Kafka + K8s + Istio + Capstone
                                                              ✓ MICROSERVICES-READY

═════════════════════ SENIOR PATH (Day 71-200) ═════════════════════
[Day 71-85]   System Design & Architecture     (15d) — Phase 8
[Day 86-100]  Performance Engineering          (15d) — Phase 9
[Day 101-115] Security Engineering             (15d) — Phase 10
[Day 116-130] SRE & Operations                 (15d) — Phase 11
[Day 131-145] Advanced Frontend                (15d) — Phase 12
[Day 146-160] Data Engineering                 (15d) — Phase 13
[Day 161-175] AI Engineering for Products      (15d) — Phase 14
[Day 176-185] Engineering Leadership           (10d) — Phase 15
[Day 186-200] Senior Capstone & Career         (15d) — Phase 16
                                                              ✓ SENIOR
```

Mỗi mũi tên/phase là 1 mini-project hoặc capstone tổng hợp.

---

## 📊 Phân bổ thời gian theo skill

```
Backend (Java + Spring):  ████████████████████░░░░  ~22 ngày (37%)
Frontend (Angular):       ████████████████░░░░░░░░  ~18 ngày (30%)
Fullstack + DevOps:       ██████████░░░░░░░░░░░░░░  ~10 ngày (17%)
Agentic AI:               ██████░░░░░░░░░░░░░░░░░░   ~7 ngày (12%)
Setup + Capstone:         ███░░░░░░░░░░░░░░░░░░░░░   ~3 ngày (5%) + xen kẽ
```

> Lưu ý: Agentic AI **không phải chỉ 7 ngày tập trung** — nó được integrate vào MỌI ngày qua "🤖 AI Pair Programming Task".

---

## 📅 Phase 0 — Setup & AI Tooling (Days 1-3)

**Why first?** Trong 2026, AI tooling không phải "nice-to-have" mà là "must-have" để pace với industry. Setup đúng từ đầu = lợi thế lớn cho 57 ngày sau.

| Day | Topic | Deliverable |
|---|---|---|
| 1 | Dev environment (JDK 25, Node 22, IDE) | Máy chạy được "Hello World" Java + Angular |
| 2 | AI tooling sâu (Claude Code, MCP, Cursor) | Cài + dùng được Claude Code agent mode |
| 3 | Project workflow (CLAUDE.md, conventional commits, PR flow) | Repo template với CLAUDE.md đúng chuẩn |

📦 **End of phase**: Workstation ready, hiểu philosophy AI-augmented dev.

---

## ☕ Phase 1 — Modern Java Foundation (Days 4-10)

**Why?** Spring Boot 4 chạy trên Java 25 và tận dụng các features mới (Records, Virtual Threads, Pattern Matching). Nếu vẫn code "Java 8 style" → code Spring Boot sẽ rất verbose và miss best practices.

| Day | Topic | Key concepts |
|---|---|---|
| 4 | Java 25 syntax modern | `var`, text blocks, switch expressions |
| 5 | Records + Sealed types | Immutable data, exhaustive matching |
| 6 | Streams + Optional + Lambdas | Functional Java |
| 7 | Virtual Threads + Structured Concurrency | Loom era concurrency |
| 8 | Maven 4 deep dive | POM, lifecycle, multi-module |
| 9 | JUnit 5 + AssertJ + Mockito | Testing fundamentals |
| 10 | Mini-project: CLI todo manager | Tổng hợp Phase 1 |

📦 **End of phase**: CLI app sử dụng Records, Virtual Threads, có test coverage > 70%.

---

## 🌱 Phase 2 — Spring Boot Core (Days 11-22)

**Why this long?** Spring Boot là engine kiếm cơm. 12 ngày là minimum để cover REST + Data + Security + Test ở mức middle.

| Day | Topic | Key concepts |
|---|---|---|
| 11 | Spring Core (IoC, DI, Beans) | `@Component`, `@Autowired`, lifecycle |
| 12 | Spring Boot 4 fundamentals | Auto-config, profiles, properties |
| 13 | REST API basics | `@RestController`, DTOs, `ResponseEntity` |
| 14 | Validation + Exception handling | `@Valid`, `@ControllerAdvice`, RFC 7807 |
| 15 | Spring Data JPA — Entities | `@Entity`, relationships, lifecycle |
| 16 | Spring Data JPA — Queries | JPQL, Specifications, Projections |
| 17 | Flyway + Profiles + Config | Database migrations, env-based config |
| 18 | Unit testing (Mockito) | Service layer testing |
| 19 | Integration testing (Testcontainers) | Real DB tests |
| 20 | Spring Security 7 + JWT | Authentication |
| 21 | Authorization + OAuth2 | Method security, RBAC |
| 22 | Observability (Actuator, Micrometer, Logs) | Production-ready |

📦 **End of phase**: Production-grade REST API có Auth + Test coverage > 70% + Observability.

---

## 🅰️ Phase 3 — Angular 21 Foundation (Days 23-32)

**Why Angular 21 specifically?** Angular 21 đã hoàn thiện Signals-first architecture. Học theo signals-first ngay từ đầu = không phải "unlearn" sau này.

| Day | Topic | Key concepts |
|---|---|---|
| 23 | TypeScript essentials cho Angular | Generics, decorators, types |
| 24 | Angular 21 architecture | Standalone, NgModule legacy, bootstrap |
| 25 | Components + Templates | New control flow `@if/@for/@switch` |
| 26 | Signals deep-dive | `signal`, `computed`, `effect`, `linkedSignal` |
| 27 | Services + DI | `inject()`, providedIn, hierarchical injectors |
| 28 | Routing | Functional routes, guards, resolvers |
| 29 | Reactive Forms (classic) | FormGroup, FormControl, validators |
| 30 | Signal Forms (experimental) | New forms API |
| 31 | HttpClient + Interceptors | Functional interceptors, signal integration |
| 32 | RxJS basics (still relevant) | Observable, operators, when to use |

📦 **End of phase**: SPA có routing, forms, HTTP, signals đúng cách.

---

## ⚡ Phase 4 — Angular Advanced (Days 33-40)

**Why?** Đây là phần phân biệt junior với middle Angular dev.

| Day | Topic | Key concepts |
|---|---|---|
| 33 | NgRx Signal Store | Modern state management |
| 34 | Lazy loading + `@defer` | Code splitting |
| 35 | SSR + Hydration | Angular Universal modern |
| 36 | Component testing với Vitest | New testing stack |
| 37 | E2E testing với Playwright | Modern E2E |
| 38 | Performance optimization | OnPush, profiler, bundle analysis |
| 39 | i18n + Accessibility | Production basics |
| 40 | Mini-project: Dashboard SPA | Tổng hợp Phase 3-4 |

📦 **End of phase**: Angular app có state management, SSR, test, perf optimized.

---

## 🔗 Phase 5 — Fullstack Integration & DevOps (Days 41-50)

| Day | Topic | Key concepts |
|---|---|---|
| 41 | Project structure (mono vs poly repo) | Setup fullstack project |
| 42 | API contract + OpenAPI | Spec-first, codegen TS client |
| 43 | JWT auth flow end-to-end | Login → call API → refresh |
| 44 | File upload/download | Multipart, streaming |
| 45 | WebSocket / Server-Sent Events | Real-time |
| 46 | Caching (Redis) + Rate limiting | Performance |
| 47 | Docker multi-stage builds | Container images |
| 48 | docker-compose for local dev | Full stack local |
| 49 | GitHub Actions CI/CD | Automated pipeline |
| 50 | Deploy to cloud | VPS / k8s basic |

📦 **End of phase**: Fullstack app dockerized, có CI/CD, deployed to internet.

---

## 🤖 Phase 6 — Agentic Engineering & Capstone (Days 51-60)

**Why ở cuối?** Agentic mastery yêu cầu phải hiểu fundamentals trước. Bây giờ mentee đã có nền → áp dụng AI sâu hơn.

| Day | Topic | Key concepts |
|---|---|---|
| 51 | Agentic engineering deep dive | Agent vs assistant, modes, autonomy |
| 52 | Spec-driven development | Spec → Plan → Code → Test |
| 53 | AI code review patterns | AI as second reviewer |
| 54 | AI test generation | Test-first prompting |
| 55 | AI documentation | Auto-doc, ADRs, runbooks |
| 56 | AI-assisted migration | Spring Boot 3→4 demo |
| 57 | Build custom MCP server | Tool integration |
| 58 | Production checklist + observability | Going live |
| 59 | Capstone project work day | Build |
| 60 | Capstone demo + retro + roadmap forward | Tốt nghiệp! |

📦 **End of phase**: Capstone project hoàn chỉnh + AI mastery chứng minh được.

---

## 🎓 Phase 7 — Microservices & Kubernetes (Days 61-70) — **OPTIONAL** (Senior path)

> Sau khi đã tốt nghiệp Middle (Day 60). Chỉ học nếu muốn lên **Senior** hoặc job đã dùng k8s/microservices.

| Day | Topic | Output |
|---|---|---|
| 61 | Microservices fundamentals + decomposition | ADR: monolith vs microservices |
| 62 | DDD bounded contexts + service boundaries | OpenAPI cho 3 services |
| 63 | Inter-service communication: REST, gRPC, Kafka | 3 services giao tiếp end-to-end |
| 64 | Resilience patterns (Resilience4j) + Outbox | Circuit breaker + saga demo |
| 65 | Distributed tracing (OpenTelemetry, Jaeger) | Trace 1 request qua 3 services |
| 66 | Containers deep dive + production Dockerfile | Image < 250MB, scan clean |
| 67 | Kubernetes core (Pod, Deployment, Service, Ingress) | Deploy lên k3d local |
| 68 | Spring Boot on K8s (probes, config, RBAC) | Production-ready manifests |
| 69 | Helm + GitOps với ArgoCD | Helm chart + ArgoCD sync |
| 70 | Service Mesh (Istio) + Capstone refactor | TaskFlow → 3 microservices |

📦 **End of phase 7**: TaskFlow microservices full stack (Helm + ArgoCD + Istio + observability) — portfolio piece cho Senior interview.

> Đọc chi tiết: `phase-7-microservices-k8s/README.md` (có hướng dẫn quyết định khi nào nên học phase này).

---

## 🎯 Capstone Project Idea (làm xuyên suốt từ Day 41)

**Suggested**: **"TaskFlow"** — Task management app cho team nhỏ
- Auth (JWT + Google OAuth2)
- CRUD tasks với assignment, comments, attachments
- Real-time notification (WebSocket)
- Dashboard có chart (Chart.js)
- Search + filter + pagination
- Multi-tenancy basic
- Deploy lên cloud
- README + ADRs đầy đủ

> Chi tiết trong `projects/capstone-project.md`.

---

## 📈 Mức độ khó theo ngày (visual)

```
Difficulty (1-10)
10 │                                            ╭──────╮
 9 │                              ╭──────╮      │      │
 8 │                  ╭───╮   ╭───╯      ╰──╮  │      │
 7 │       ╭──╮  ╭───╯   ╰───╯              ╰──╯      │
 6 │   ╭───╯  ╰──╯                                     │
 5 │ ╭─╯                                               │
 4 │╯                                                  │
   └────────────────────────────────────────────────────
    1  5  10 15 20 25 30 35 40 45 50 55 60   day
```

**Đỉnh khó nhất**: Days 19-22 (Spring Security + Testing), Days 33-35 (NgRx + SSR), Days 47-50 (DevOps).

---

## ⚠️ Cờ đỏ — Khi nào cần điều chỉnh plan

🚨 **Slow down** (extend timeline) nếu:
- Sau Phase 1 (Day 10): chưa thoải mái với Records, Streams, Virtual Threads
- Sau Phase 2 (Day 22): chưa tự build được REST API có auth
- Sau Phase 3 (Day 32): chưa hiểu Signals khác Observable thế nào

🚨 **Speed up** (compress timeline) nếu:
- Đã pro Java/Spring rồi → có thể skim Phase 1, dành thời gian cho Phase 4-6
- Đã pro Angular rồi → tương tự
- Có background DevOps → Phase 5 có thể nhanh hơn

---

## 📝 Daily checklist (mỗi ngày)

```markdown
[ ] Đọc theory section
[ ] Code-along examples
[ ] 🟢 Bài tập cơ bản (3 bài)
[ ] 🟡 Bài tập trung bình (1-2 bài)
[ ] 🔴 Bài tập nâng cao (1 bài, nếu kịp)
[ ] 🤖 AI Pair Programming task
[ ] Self-check checklist
[ ] Update daily journal
[ ] Commit + push lên GitHub
```

---

## 🆘 Nếu bị burnout

60 ngày là chặng đường dài. Nếu thấy mệt:
- Cho phép 1 ngày off (skip, không bù), nhưng đừng quá 2 ngày off/tuần
- Reduce difficulty: chỉ làm 🟢 + 🟡, skip 🔴
- Đổi không khí: làm capstone project thay vì curriculum

> Quan trọng: **đừng giả vờ tiến bộ**. Skip 1 ngày tốt hơn nhiều so với "làm cho có".

---

**Tiếp theo**: `02-tools-and-setup.md` — chi tiết từng tool và cách cài.

---

# 🎓 SENIOR PATH EXTENSION (Day 71-200)

> Sau Day 70 bạn đã là **Microservices-ready Middle engineer**. Phần dưới đây nâng bạn lên **Senior Fullstack**: thiết kế hệ thống lớn, tối ưu performance, security mindset, vận hành production, lead team.
>
> Mỗi phase Senior có README chi tiết với day-by-day outline. Một số day files trọng yếu (foundation + capstone) đã viết đầy đủ; các day còn lại có outline rõ — bạn có thể expand bằng AI dùng template trong `templates/day-template.md`.

---

## 🏛️ Phase 8 — System Design & Architecture (Days 71-85)

**Why?** Senior phải design được hệ thống cho 1M-100M users, không chỉ code feature. Đây là kỹ năng phân biệt rõ nhất Middle vs Senior.

| Day | Topic | Key output |
|---|---|---|
| 71 | System design fundamentals + capacity estimation | Latency hierarchy, throughput math |
| 72 | Scalability patterns (vertical/horizontal, load balancing) | LB algorithms, sticky sessions |
| 73 | Caching strategies (CDN, app cache, Redis patterns) | Cache-aside vs write-through |
| 74 | Database scaling (replication, sharding, partitioning) | When to shard, shard keys |
| 75 | Hexagonal architecture + Clean Architecture | Refactor TaskFlow to ports/adapters |
| 76 | CQRS + Event Sourcing | When to apply, audit trail patterns |
| 77 | Multi-tenancy patterns | Schema-per-tenant vs row-level |
| 78 | API design (REST maturity, gRPC, GraphQL) | API style guide |
| 79 | Design Slack-like (1M users) | Whiteboard exercise |
| 80 | Design Twitter-like (100M users, fan-out) | Whiteboard exercise |
| 81 | Distributed coordination (consensus, leader election) | Raft basics, ZooKeeper/etcd |
| 82 | Eventual consistency + CRDTs | When to choose AP vs CP |
| 83 | Search at scale (Elasticsearch, OpenSearch) | Inverted index, relevance |
| 84 | ADR + RFC writing | Architecture Decision Records |
| 85 | **Capstone**: TaskFlow Architecture Doc | 14-section system design doc |

📦 **End of phase**: Bạn có thể đứng trước whiteboard 1 tiếng design hệ thống cho 10M users một cách tự tin.

---

## ⚡ Phase 9 — Performance Engineering (Days 86-100)

**Why?** Senior phải đo được, không guess. Performance issues ở production tốn nhiều tiền và uy tín hơn bug functional.

| Day | Topic | Key output |
|---|---|---|
| 86 | JVM internals + GC tuning (G1, ZGC, Generational ZGC) | JVM flags cheat sheet |
| 87 | JFR + async-profiler — flame graphs | Profile TaskFlow CPU/alloc |
| 88 | Heap analysis (Eclipse MAT, leak detection) | Find a leak |
| 89 | DB performance — explain plans, index design | Optimize 10 queries |
| 90 | DB performance — connection pooling, N+1 detection | HikariCP tuning |
| 91 | Caching deep dive (Caffeine, Redis benchmarks) | Cache hit ratio dashboard |
| 92 | Async + reactive (Project Reactor, Virtual Threads benchmarks) | When async pays off |
| 93 | HTTP/2, HTTP/3, compression | TLS handshake optimization |
| 94 | Frontend Core Web Vitals (LCP, INP, CLS) | Lighthouse audit |
| 95 | Bundle optimization (tree-shaking, code splitting) | Reduce TaskFlow bundle 50% |
| 96 | Image + asset optimization (AVIF, responsive images) | Asset pipeline |
| 97 | Load testing với k6 / Gatling | Realistic load test scenarios |
| 98 | Distributed tracing analysis (OTel + Jaeger) | Find latency in service mesh |
| 99 | Cost-aware engineering (right-sizing, autoscaling) | Cost dashboard |
| 100 | **Capstone**: TaskFlow Performance Audit Report | 8-12 page report, 5-10x improvement |

📦 **End of phase**: Bạn nói "P99 latency là X, root cause là Y, fix là Z" thay vì "có vẻ chậm".

---

## 🔒 Phase 10 — Security Engineering (Days 101-115)

**Why?** Senior phải có security mindset by default. Một security incident = công ty mất nhiều năm uy tín.

| Day | Topic | Key output |
|---|---|---|
| 101 | Threat modeling (STRIDE, DFD, attack trees) | TaskFlow threat model |
| 102 | OWASP Top 10 2025 deep dive | Mitigation checklist |
| 103 | Authentication patterns (OAuth2.1, OIDC, FAPI) | Modern auth flows |
| 104 | Authorization (RBAC, ABAC, ReBAC) | Policy engine với OPA |
| 105 | Session security, CSRF, SameSite cookies | Cookie security audit |
| 106 | Cryptography fundamentals (AES, RSA, hashing) | When to use what |
| 107 | Secrets management (Vault, sealed-secrets) | Zero plaintext secrets |
| 108 | Input validation, injection (SQL, command, LDAP, SSRF) | Input sanitization |
| 109 | XSS, CSP, HTML sanitization | Strict CSP rollout |
| 110 | API security (rate limiting, mTLS, JWT pitfalls) | API security gateway |
| 111 | Container & supply chain security (SBOM, Sigstore) | Signed images |
| 112 | Dependency scanning (Snyk, Trivy, Dependabot) | CI security gates |
| 113 | SAST + DAST (SonarQube, ZAP, Burp) | Pipeline integration |
| 114 | Incident response, forensics, post-mortems | IR playbook |
| 115 | **Capstone**: TaskFlow Security Audit | 6-layer audit report |

📦 **End of phase**: Bạn review PR và spot security issues mà người khác miss.

---

## 🛠️ Phase 11 — SRE & Operations (Days 116-130)

**Why?** Senior chịu on-call và phải giữ system reliable. SLO/error budget là ngôn ngữ chung với product.

| Day | Topic | Key output |
|---|---|---|
| 116 | SRE principles + error budgets (Google SRE book) | Error budget policy |
| 117 | SLI/SLO design — types, multi-window burn alerts | Sloth config |
| 118 | Observability — 3 pillars + structured logging | Logs + metrics + traces |
| 119 | Alerting design — symptom-based, runbook-driven | Reduce alert fatigue |
| 120 | Incident management — IC, comms, post-mortem | Blameless template |
| 121 | Chaos engineering (LitmusChaos, GameDay) | 3 chaos experiments |
| 122 | Disaster recovery — RTO/RPO, backup strategies | DR drill plan |
| 123 | Capacity planning — forecast, headroom | Capacity model |
| 124 | Autoscaling — HPA/VPA/KEDA, predictive | Multi-signal scaling |
| 125 | Deployment strategies — blue/green, canary, progressive delivery | Argo Rollouts |
| 126 | Feature flags + dark launches (LaunchDarkly, Unleash) | Flag governance |
| 127 | Infrastructure as Code — Terraform / Pulumi | TaskFlow infra in code |
| 128 | GitOps — ArgoCD app-of-apps, secrets sync | Multi-env GitOps |
| 129 | FinOps — cost attribution, right-sizing | Cost dashboard |
| 130 | **Capstone**: TaskFlow SRE Implementation | SLOs, runbooks, chaos, IaC |

📦 **End of phase**: Bạn handle on-call shift một mình tự tin, viết post-mortem chuẩn.

---

## 🎨 Phase 12 — Advanced Frontend (Days 131-145)

**Why?** Senior FE không chỉ "dùng Angular tốt", mà design hệ thống FE: micro-frontends, design system, accessibility, real-time.

| Day | Topic | Key output |
|---|---|---|
| 131 | Frontend architecture patterns (atomic, feature-sliced) | Folder structure rationale |
| 132 | State management deep (Signals, NgRx, Akita) | Choose right tool |
| 133 | Module Federation + micro-frontends | Multi-team FE |
| 134 | Design tokens + design systems (Storybook, Figma sync) | Token pipeline |
| 135 | Accessibility (WCAG 2.2, ARIA, screen readers) | A11y audit |
| 136 | Internationalization (Angular i18n, ICU MessageFormat) | i18n pipeline |
| 137 | Forms at scale — typed reactive forms, validation | Complex form patterns |
| 138 | Animation + motion design (Angular animations, GSAP) | Tasteful motion |
| 139 | Drag-drop, virtualized lists, complex interactions | Performance UX |
| 140 | PWA + offline-first + background sync | Installable TaskFlow |
| 141 | WebSocket + SSE patterns | Realtime UX |
| 142 | WebAssembly basics + use cases | When WASM helps |
| 143 | Testing pyramid — Storybook + Playwright + visual regression | Full test stack |
| 144 | Frontend perf budget + monitoring (RUM) | Web Vitals dashboard |
| 145 | **Capstone**: Real-time Collaborative Editor | Yjs + TipTap + multi-user |

📦 **End of phase**: Bạn build FE mà UX engineer + a11y advocate đều approve.

---

## 📊 Phase 13 — Data Engineering Essentials (Days 146-160)

**Why?** Senior fullstack đụng data: analytics, search, recommendations, AI features. Phải biết hơn "CRUD trong Postgres".

| Day | Topic | Key output |
|---|---|---|
| 146 | Advanced SQL — window functions, CTEs, JSON | Postgres power user |
| 147 | Postgres deep — indexes, partitioning, vacuum | Query optimization |
| 148 | pgvector — vector search basics | Semantic search demo |
| 149 | NoSQL choices — when MongoDB, Redis, Cassandra | Decision matrix |
| 150 | Data modeling — OLTP vs OLAP | Star vs snowflake schema |
| 151 | Data warehouses — ClickHouse / BigQuery basics | OLAP queries |
| 152 | dbt — analytics engineering | TaskFlow analytics models |
| 153 | Stream processing — Kafka Streams, Flink basics | Real-time aggregation |
| 154 | CDC với Debezium — Postgres → Kafka | Live replication |
| 155 | Data lake / lakehouse (Iceberg, Delta) basics | When lakehouse |
| 156 | Search relevance — BM25, hybrid search | Search tuning |
| 157 | Recommendation systems — collaborative + content-based | Recommender for TaskFlow |
| 158 | Data privacy — GDPR, data retention, anonymization | Privacy by design |
| 159 | Data quality — Great Expectations, monitoring | Data contracts |
| 160 | **Capstone**: TaskFlow Analytics Dashboard | Postgres→Debezium→Kafka→ClickHouse |

📦 **End of phase**: Bạn ngồi cùng data engineer mà không bị "thua" về thuật ngữ.

---

## 🤖 Phase 14 — AI Engineering for Products (Days 161-175)

**Why?** 2026 mọi product đều có AI feature. Senior phải build AI feature **production-grade**: cost, latency, quality, safety, observability.

| Day | Topic | Key output |
|---|---|---|
| 161 | LLM design patterns — prompt, RAG, agents, fine-tune | When to choose what |
| 162 | RAG architecture — full pipeline | TaskFlow RAG implementation |
| 163 | Embeddings + vector DBs — pgvector, Qdrant, Weaviate | Embedding model choice |
| 164 | Hybrid search + reranking (Cohere Rerank) | Search quality up 30% |
| 165 | LLM agents — tool calling, planning, ReAct | TaskFlow assistant agent |
| 166 | Model Context Protocol (MCP) — build server | MCP server cho TaskFlow |
| 167 | Spring AI deep dive — chat, RAG, tools | Spring AI in production |
| 168 | LLM evals — golden sets, LLM-as-judge, regression | Eval harness |
| 169 | LLM observability — Langfuse / Phoenix / OTel | Trace every LLM call |
| 170 | Cost & latency optimization — caching, routing, batching | 50% cost reduction |
| 171 | Prompt safety — injection defense, PII filtering | Safety layer |
| 172 | Streaming UX — SSE, partial rendering, cancellation | Smooth chat UI |
| 173 | Local LLMs (Ollama, llama.cpp) — when on-prem | On-prem decision |
| 174 | Fine-tuning vs RAG — decision framework | When fine-tune pays off |
| 175 | **Capstone**: AI Feature for TaskFlow | 7 production controls |

📦 **End of phase**: Bạn ship AI feature mà CFO không sợ về cost và CISO không sợ về safety.

---

## 👥 Phase 15 — Engineering Leadership (Days 176-185)

**Why?** Senior không chỉ là "code giỏi hơn". Phải lead technically, mentor, communicate.

| Day | Topic | Key output |
|---|---|---|
| 176 | Tech lead role — what changes vs IC | Role expectations |
| 177 | Code review at scale — culture + tactics | PR review checklist |
| 178 | Mentoring junior — feedback, growth plans | Mentoring playbook |
| 179 | RFC + ADR writing — convince through writing | Sample RFC |
| 180 | Hiring — interview design, calibration | Interview rubric |
| 181 | Working with PM + design — prioritization, tradeoffs | PRD critique |
| 182 | Estimation + roadmapping | Story sizing methods |
| 183 | Engineering culture — psychological safety, blameless | Team rituals |
| 184 | Stakeholder communication — exec updates, async docs | Weekly update template |
| 185 | **Capstone**: Senior interview prep | Mock loop + CV/LinkedIn polish |

📦 **End of phase**: Bạn pass technical interview vòng senior + có CV / LinkedIn / GitHub presentable.

---

## 🚀 Phase 16 — Senior Capstone & Career (Days 186-200)

**Why?** Tổng hợp tất cả. Build 1 project chứng minh Senior level + chuẩn bị career trajectory.

| Day | Topic | Key output |
|---|---|---|
| 186-195 | **Senior Capstone Project** (10 ngày) | Production-grade fullstack project |
| 196 | Tech writing — viết blog post technical | 1 publishable post |
| 197 | Tech talk — chuẩn bị slide + speak | Talk 20-30 phút |
| 198 | Open source contribution | 1 meaningful PR merged |
| 199 | Personal brand — GitHub, LinkedIn, portfolio | Senior-positioning profile |
| 200 | **1-year plan** sau Senior path | Staff Eng / EM / Platform / SRE / Security / AI |

📦 **End of phase**: Bạn có 1 capstone showcase được, profile nhất quán Senior, kế hoạch 1-2 năm tới.

---

## 🎯 Graduation Checkpoints

| Checkpoint | Day | Yêu cầu chính |
|---|---|---|
| ✅ **Middle Fullstack** | 60 | TaskFlow CRUD + auth + tests + deploy + AI agent |
| ✅ **Microservices-ready** | 70 | TaskFlow microservices trên K8s + Istio + observability |
| ✅ **Senior Fullstack** | 200 | Tất cả tiêu chí trong `05-senior-graduation-criteria.md` |

> **Modular**: Bạn có thể dừng ở Day 60 (Middle), Day 70 (Microservices), hoặc đi tiếp tới Day 200 (Senior). Không bắt buộc nhảy thẳng.
