# Phase 7: Microservices & Kubernetes (Days 61–70)

> **Status**: 🎓 **Optional extension** — sau khi tốt nghiệp Middle Fullstack (60 ngày).
> **Target**: ai muốn push lên **Senior** path / làm việc trong môi trường **microservices + cloud-native**.

---

## Tại sao "optional"?

Hết 60 ngày, mentee đã là **Middle Fullstack Engineer** đủ năng lực ship feature trong **monolith** (cũng deploy cloud được).

**Microservices + Kubernetes** là kỹ năng **kiến trúc** + **infra** — quan trọng khi:
- Team có >= 20–30 engineer (cần boundary giữa team)
- Hệ thống scale cao (Black Friday, viral traffic)
- Yêu cầu independent deployment / polyglot tech stack
- Công ty đã chọn k8s làm platform

**Đừng làm phase này chỉ vì "trendy"**. Nhiều startup thành công với monolith trên Heroku/Fly.io.

> **Quote**: *"You must be this tall to use microservices."* — Martin Fowler

---

## Khi nào học phase này?

✅ **Học ngay** nếu:
- Job hiện tại / sắp tới đã dùng k8s + microservices.
- Muốn apply Senior role ở big tech / scale-up.
- Tò mò sâu về distributed systems.

🟡 **Hoãn 3–6 tháng** nếu:
- Capstone vừa xong, cần củng cố kiến thức Middle.
- Company hiện tại chỉ chạy monolith — học xong chưa apply được.

❌ **Skip** nếu:
- Mentee mục tiêu là **Frontend Senior** thuần — ít liên quan.
- Mentee là solo dev / freelancer — over-engineering.

---

## Tech stack Phase 7

| Layer | Tools |
|---|---|
| Containers | Docker, BuildKit |
| Orchestration | Kubernetes 1.32+, k3d (local), kubectl, k9s |
| Package | Helm 3 |
| GitOps | ArgoCD |
| Service mesh | Istio (intro) hoặc Linkerd |
| Messaging | Apache Kafka (Confluent), RabbitMQ |
| Resilience | Resilience4j, Spring Cloud Circuit Breaker |
| Observability | OpenTelemetry, Jaeger, Prometheus, Grafana, Loki |
| Service discovery | Kubernetes-native (Service + DNS) |
| Config | ConfigMap, Secret, Spring Cloud Config |
| API Gateway | Spring Cloud Gateway hoặc Kong |

---

## Roadmap (10 ngày)

### Tuần 1: Microservices (Days 61–65)

| Day | Topic | Output |
|---|---|---|
| 61 | Microservices fundamentals & decomposition | ADR: monolith vs microservices |
| 62 | DDD bounded contexts + service boundaries | Domain map cho TaskFlow |
| 63 | Inter-service: REST, gRPC, messaging (Kafka) | 3 services giao tiếp |
| 64 | Resilience patterns (Resilience4j) | Circuit breaker + retry demo |
| 65 | Distributed tracing (OpenTelemetry, Jaeger) | Trace 1 request qua 3 services |

### Tuần 2: Kubernetes (Days 66–70)

| Day | Topic | Output |
|---|---|---|
| 66 | Containers deep dive + production Dockerfile | Multi-stage, distroless, < 100MB |
| 67 | Kubernetes core: Pod, Service, Deployment | App chạy trên k3d local |
| 68 | Spring Boot on K8s: probes, config, secrets | Boot app k8s-ready |
| 69 | Helm + GitOps với ArgoCD | Helm chart + ArgoCD sync |
| 70 | Service Mesh (Istio) + Capstone refactor | Capstone thành microservices |

---

## Phase 7 Capstone (deliverable cuối Day 70)

**Refactor TaskFlow** (capstone monolith) thành **3 microservices**:

1. **auth-service** — JWT, OAuth2, user management
2. **task-service** — workspace, board, task, comment
3. **notification-service** — email, in-app notif, async qua Kafka

Deploy lên local k3d cluster, có:
- ✅ Helm chart cho mỗi service
- ✅ ArgoCD GitOps sync
- ✅ Resilience4j circuit breaker giữa task-service → notification-service
- ✅ OpenTelemetry → Jaeger tracing
- ✅ Prometheus + Grafana dashboard
- ✅ Service mesh (Istio) sidecar inject với mTLS

---

## Pre-requisites trước khi bắt đầu Phase 7

- [ ] Hoàn thành Day 1–60.
- [ ] Capstone TaskFlow đã deploy được trên cloud (Day 50).
- [ ] Hiểu Docker (multi-stage, networking, volume) — Day 47.
- [ ] Hiểu HTTP, REST, async messaging cơ bản.
- [ ] Có máy >= 16GB RAM (k3d + 3 services + observability stack tốn RAM).
- [ ] Đã đọc qua: *"Building Microservices"* (Sam Newman) — ít nhất 3 chương đầu.

---

## Risks & Trade-offs (đọc TRƯỚC khi quyết định microservices)

| Vấn đề | Microservices |
|---|---|
| Network latency | ❌ Mỗi call HTTP = 1–10ms overhead |
| Distributed transactions | ❌ 2-phase commit khó. Phải dùng saga, eventually consistent |
| Debugging | ❌ Phải xem logs / traces của 3+ services để hiểu 1 bug |
| Local dev | ❌ Chạy 5 services + DB + messaging tốn RAM, phức tạp setup |
| Deployment | ✅ Deploy độc lập từng service (không build full app) |
| Scaling | ✅ Scale service nào high load, không scale toàn bộ |
| Tech diversity | ✅ Service A Java, service B Go — mix được |
| Team autonomy | ✅ Team A own service A, không block team B |

> **Rule of thumb**: < 10 engineer = monolith. < 30 = modular monolith. > 30 và cần parallel deploy = microservices.

---

## How to use Phase 7

- Mỗi ngày 4–5h effective work (như Phase chính).
- Output mỗi ngày là **runnable code** + **diagram** (architecture decision visible).
- Cuối Phase 7: capstone refactor trở thành portfolio piece **xịn nhất** cho job interview senior.

---

## References (đọc song song)

📘 **Books**:
- *Building Microservices, 2nd Ed.* — Sam Newman
- *Microservices Patterns* — Chris Richardson
- *Kubernetes Up & Running, 3rd Ed.* — Brendan Burns et al.

📺 **Talks**:
- "Microservices" — Martin Fowler (2014, classic)
- "Kubernetes the Hard Way" — Kelsey Hightower (GitHub repo)

🌐 **Sites**:
- [microservices.io](https://microservices.io/) — pattern catalog
- [12factor.net](https://12factor.net/) — cloud-native principles
- [kubernetes.io/docs](https://kubernetes.io/docs/) — official

---

> 🚀 **Ready khi bạn đã ship được capstone monolith. Đừng skip foundation để làm "ngầu" sớm.**
