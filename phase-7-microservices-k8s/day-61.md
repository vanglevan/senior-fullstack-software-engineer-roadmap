# Day 61 — Microservices Fundamentals & Decomposition

## 🎯 Mục tiêu hôm nay

- Hiểu **microservices là gì**, không phải là gì, khi nào dùng.
- Biết các **patterns** cốt lõi: API Gateway, Service Discovery, Database per Service.
- Phân biệt **monolith vs modular monolith vs microservices**.
- Viết **ADR-001** cho TaskFlow: lý do (không) chọn microservices.

**Effective time**: 4–5h.

---

## 📚 1. Lý thuyết (90 min)

### 1.1. Định nghĩa

> **Microservice** = một service nhỏ, **độc lập deploy**, **own data**, **giao tiếp qua network** (REST/gRPC/messaging) với services khác. Mỗi service map với 1 **bounded context** trong domain.

**KEY**: không phải "service nhỏ là microservice". Mà là:
- ✅ Independent deployment (deploy A không cần redeploy B)
- ✅ Own data (mỗi service own DB schema/instance riêng)
- ✅ Loose coupling (đổi A không break B nếu giữ contract)
- ✅ Team alignment (1 team own 1–N services)

### 1.2. Microservices KHÔNG phải là…

❌ "Service nhỏ" — kích thước không phải tiêu chí. Một service 50K LOC có thể vẫn là 1 microservice nếu **bounded context** đúng.

❌ "REST API" — REST chỉ là 1 cách giao tiếp. Microservices có thể dùng gRPC, Kafka, …

❌ "Container" — chạy trong container ≠ microservice. Monolith cũng container hóa được.

❌ "Solution cho mọi vấn đề" — phần lớn startup nên bắt đầu monolith.

### 1.3. Khi nào dùng microservices?

✅ **Tín hiệu nên chuyển**:
- Codebase quá lớn, build/test chậm > 30 phút
- Team > 30, deploy block lẫn nhau
- Một feature scale khác hẳn rest (e.g., search load 10x → cần scale riêng)
- Cần polyglot (search bằng Go, ML pipeline bằng Python, …)
- Compliance / data isolation yêu cầu (PCI-DSS chỉ áp dụng 1 phần app)

❌ **Tín hiệu KHÔNG nên**:
- < 10 engineer
- Domain chưa rõ (chưa biết bounded context)
- Deploy 1 lần / tuần là OK với business
- Team chưa có DevOps mature

> **Modular Monolith** = compromise tốt nhất cho >90% công ty. Code chia module rõ ràng, nhưng vẫn deploy 1 unit. Khi cần, tách dần ra microservice.

### 1.4. Core Patterns

#### A. API Gateway

Single entry point cho client. Trách nhiệm:
- Routing (`/api/users` → user-service, `/api/orders` → order-service)
- Authentication (verify JWT 1 lần ở đây)
- Rate limiting
- Request/response transformation

**Tools**: Spring Cloud Gateway, Kong, Traefik, NGINX, AWS API Gateway.

```
Client ──► API Gateway ──┬──► user-service
                          ├──► order-service
                          └──► payment-service
```

#### B. Service Discovery

Services không hardcode URL của nhau. Dynamic register & lookup.

**Mechanisms**:
- **Client-side**: client query registry (Eureka, Consul) → call trực tiếp
- **Server-side**: load balancer / DNS (Kubernetes Service)

→ Kubernetes làm phần này built-in qua **Service + CoreDNS**. Day 67 sẽ deep dive.

#### C. Database per Service

Mỗi service own DB **riêng**. Service A không query DB service B trực tiếp.

**Why**: tránh schema coupling. Service A đổi schema không break service B.

**Cost**: data duplication, eventual consistency, distributed transactions phức tạp.

```
✅ Đúng:                    ❌ Sai:
user-service ── user-db    user-service ┐
order-service ── order-db                ├── shared-db
payment-service ── pay-db   order-service┘
```

#### D. Event-Driven Communication

Khi service A đổi state, **publish event** → service B/C subscribe.

```
order-service ─[OrderPlaced event]─► Kafka topic
                                       │
                                       ├──► inventory-service (decrement stock)
                                       ├──► email-service (send confirmation)
                                       └──► analytics-service (track)
```

**Benefit**: loose coupling, async, replay-able.
**Cost**: eventual consistency, debug khó hơn.

#### E. Saga Pattern (distributed transactions)

Không có 2-phase commit qua microservices. Dùng **saga**: chuỗi local transactions, mỗi step có **compensating action**.

**Example**: book trip = book flight → book hotel → charge card. Nếu charge fail → cancel hotel + cancel flight.

2 styles:
- **Choreography**: services tự listen events, tự decide
- **Orchestration**: 1 saga orchestrator điều phối (tools: Temporal, Camunda)

#### F. Circuit Breaker

Service B down → service A vẫn cố gọi → cascade fail.

**Solution**: A wrap call B trong circuit breaker. Sau N fail → "open circuit", trả fallback ngay không gọi B.

→ Day 64 sẽ implement với Resilience4j.

### 1.5. Communication Styles

| Style | Sync/Async | Pros | Cons |
|---|---|---|---|
| **REST/HTTP** | Sync | Universal, simple, debuggable | Coupling, slower |
| **gRPC** | Sync | Fast, typed (Protobuf), streaming | Less browser support |
| **GraphQL** | Sync | Single endpoint, flexible queries | Complexity, caching khó |
| **Message Queue** (RabbitMQ) | Async | Decoupled, retry built-in | Eventual consistency |
| **Event Stream** (Kafka) | Async | Replay-able, high throughput | Complex setup |

**Rule of thumb**: dùng **sync REST/gRPC** cho query (GET), **async events** cho command/notification (POST/PUT trigger workflow).

---

## 🧪 2. Code-along (60 min): Decompose TaskFlow

### Step 1: List "verbs" của TaskFlow

(Ý tưởng: business operations là gì?)

- Sign up / login / refresh token
- Create / list / update / delete workspace
- Invite member to workspace
- CRUD board, column, task
- Comment on task, mention user
- Send notification email
- Upload file
- Generate dashboard report

### Step 2: Group theo data ownership

| Group | Operations | Owns data |
|---|---|---|
| **Identity** | sign up, login, refresh, OAuth | users, sessions, refresh_tokens |
| **Collaboration** | workspace, member, board, task, comment | workspaces, members, boards, tasks, comments |
| **Notification** | email send, in-app notif, mention parsing | notifications, email_log |
| **Storage** | upload, list, delete files | files (metadata), S3 (binary) |
| **Analytics** | dashboard, reports | denormalized aggregates |

→ 5 services tiềm năng.

### Step 3: Áp dụng "Two-Pizza Team" rule

Một team 6–10 người own bao nhiêu service? **1–3** là sweet spot.

→ Nếu team chỉ có 5 người: làm **Modular Monolith** với 5 module, **đừng** tách microservices.

→ Nếu có 30 người chia 5 squad: **5 microservices** ăn khớp.

### Step 4: Decision matrix cho TaskFlow

| Tiêu chí | Modular Monolith | Microservices (3 services) | Microservices (5 services) |
|---|---|---|---|
| Team size | 5 | 15 | 30+ |
| Deploy frequency | 2x/tuần | 1x/ngày | 5x/ngày |
| Build time | 2 phút | 1 phút × 3 | 1 phút × 5 |
| Operational complexity | Low | Medium | High |
| Initial cost | $50/tháng | $200/tháng | $500/tháng |

→ Capstone TaskFlow của mentee thường ở mức **Modular Monolith** thực tế. Tách microservices ở Phase 7 chủ yếu để **học**.

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Phân biệt Monolith vs Modular Monolith vs Microservices

Tạo bảng so sánh 10 tiêu chí (build, deploy, data, team, network, ...). **Output**: file `docs/architecture-comparison.md`.

### EX-2: Vẽ diagram service-oriented decomposition cho TaskFlow

Dùng [excalidraw.com](https://excalidraw.com/) hoặc draw.io. Show:
- 5 services + DB của mỗi service
- API Gateway phía trước
- Mũi tên giao tiếp (sync REST = đường liền, async event = đường đứt)

Save thành PNG, lưu vào `docs/architecture/`.

### EX-3: Identify "shared kernel"

Trong domain TaskFlow, có khái niệm nào dùng ở **nhiều services** (User ID, Workspace ID, …)?

Liệt kê + đề xuất cách handle (duplicate? shared library? event-driven sync?).

---

## 🟡 4. Bài tập trung bình (75 min)

### EX-4: Viết ADR-001 cho capstone

Viết Architecture Decision Record với cấu trúc:

```markdown
# ADR-001: Architecture Style for TaskFlow

## Status
Accepted | 2026-XX-XX

## Context
- Team size: <X>
- Expected scale: <Y users>
- Deploy frequency target: <Z>
- Compliance: <none/PCI/GDPR/...>

## Decision
We chose: [ ] Monolith / [ ] Modular Monolith / [ ] Microservices

## Rationale
3-5 lý do cụ thể.

## Consequences
- Positive: ...
- Negative: ...
- Risks: ...

## Alternatives Considered
1. <Option B> — rejected because ...
2. <Option C> — rejected because ...
```

Lưu tại `docs/adr/001-architecture-style.md`.

### EX-5: "Strangler Fig" migration plan

Giả sử bạn đang có TaskFlow monolith ở prod. Sếp ép tách microservices.

Viết **migration plan 6 bước** sao cho:
- Không downtime
- Rollback được mỗi step
- Không big-bang rewrite

> **Hint**: search "Strangler Fig pattern" — Martin Fowler.

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Domain Storming session

Tự làm "Event Storming" cho TaskFlow (1 mình hoặc với mentor):

1. Liệt kê **domain events** (`UserSignedUp`, `TaskCreated`, `CommentPosted`, …) — viết mỗi event lên 1 sticky note.
2. Sắp xếp theo **timeline** (cái nào trước cái nào sau).
3. Group thành **bounded contexts**.
4. Identify **aggregate roots** trong mỗi context (entity nào quản state).
5. Vẽ ra service boundaries dựa trên bounded context.

→ So sánh với decomposition ở Step 2 ở mục Code-along — có khác không? Tại sao?

**Output**: 1 markdown file `docs/event-storming.md` + ảnh diagram.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi có domain "TaskFlow" — task management cho team.

Domain events tôi identify được:
[paste list từ EX-6]

Giúp tôi:
1. Group events thành 4–6 bounded contexts (đặt tên + define scope mỗi context)
2. Identify "shared concepts" giữa contexts (e.g., User ID xuất hiện ở context nào?)
3. Đề xuất API boundaries: contract giữa các context
4. List 5 risks khi decompose như vậy + cách mitigate

KHÔNG generate code. Chỉ analysis.
```

**Reflection**: AI suggest có giống bạn nghĩ không? Khác chỗ nào? Tại sao?

---

## ✅ 7. Self-check

- [ ] Phân biệt được monolith / modular monolith / microservices.
- [ ] Hiểu 6 patterns: API Gateway, Service Discovery, DB per Service, Event-Driven, Saga, Circuit Breaker.
- [ ] Decompose được 1 domain đơn giản theo bounded context.
- [ ] Viết được 1 ADR có giá trị review.
- [ ] Tự trả lời: "Khi nào KHÔNG nên dùng microservices?"

---

## 📎 References

- 📘 *Building Microservices* (2nd Ed., Sam Newman) — Ch. 1–3
- 📝 [Microservices.io patterns](https://microservices.io/patterns/index.html)
- 📝 [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- 📝 [Strangler Fig pattern](https://martinfowler.com/bliki/StranglerFigApplication.html)
- 🎥 ["Mastering Chaos: Microservices @ Netflix"](https://www.youtube.com/watch?v=CZ3wIuvmHeM)
- 📝 [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) — Fowler

---

## 📝 Daily journal prompt

> Tại sao team mình hiện tại **đang** / **không nên** dùng microservices? Liệt kê 3 lý do cụ thể, không phải "vì trendy".
