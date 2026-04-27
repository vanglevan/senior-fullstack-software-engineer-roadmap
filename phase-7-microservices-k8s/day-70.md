# Day 70 — Service Mesh (Istio) + Phase 7 Capstone Refactor

## 🎯 Mục tiêu hôm nay

- Hiểu **Service Mesh** giải quyết gì.
- Cài **Istio** lên k3d cluster, inject sidecar.
- Configure **mTLS**, **traffic management**, **observability** qua Istio.
- **Capstone**: refactor TaskFlow monolith thành 3 microservices đầy đủ stack.

**Effective time**: 5–6h (capstone là full deliverable cuối Phase 7).

---

## 📚 1. Lý thuyết — Service Mesh (60 min)

### 1.1. Service Mesh là gì?

> **Service Mesh** = infra layer giữa services, handle: mTLS, traffic routing, retries, observability — **không cần code app**.

**Trước**: app code nhúng resilience4j, OTel SDK, mTLS handshake → mọi service đều phải làm.

**Sau (mesh)**: sidecar proxy (Envoy) cạnh mỗi pod. App chỉ gọi `http://identity:8080` plain. Sidecar lo phần còn lại.

```
┌─────────────────────────┐         ┌─────────────────────────┐
│  Pod (collaboration)    │         │  Pod (identity)         │
│  ┌──────┐    ┌────────┐ │  mTLS   │ ┌────────┐    ┌──────┐  │
│  │ app  │───►│ Envoy  │─┼────────►│ │ Envoy  │───►│ app  │  │
│  │      │◄───│sidecar │ │         │ │sidecar │◄───│      │  │
│  └──────┘    └────────┘ │         │ └────────┘    └──────┘  │
└─────────────────────────┘         └─────────────────────────┘
        │                                   │
        ▼                                   ▼
        ┌──────────────────────────────────────┐
        │  Control Plane (istiod)              │
        │  - Push config                       │
        │  - Issue mTLS certs                  │
        └──────────────────────────────────────┘
```

### 1.2. Tại sao (không) cần mesh?

✅ **Mesh có giá trị khi**:
- Microservices > 10
- Yêu cầu **mTLS** giữa mọi service (zero-trust, compliance)
- Cần **traffic shaping** phức tạp (canary 5%, A/B test, mirror)
- Cần observability **không touch code**
- Polyglot (services nhiều ngôn ngữ)

❌ **Mesh KHÔNG nên dùng**:
- < 5 services → over-engineering
- Team chưa có ops engineer mature
- Latency-critical (sidecar add ~1ms per hop)
- Resource-constrained (mỗi pod thêm sidecar 100MB RAM)

### 1.3. Istio components

| Component | Role |
|---|---|
| **istiod** | Control plane (config, certs, discovery) |
| **istio-proxy** (Envoy) | Data plane sidecar in each pod |
| **istio-ingressgateway** | Entry point (replace/wrap Ingress) |
| **istio-egressgateway** | Outbound proxy (optional) |

### 1.4. Core APIs (CRDs)

#### VirtualService — routing rules
```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: collaboration
spec:
  hosts: [collaboration]
  http:
    - match:
        - headers:
            x-canary: { exact: "true" }
      route:
        - destination: { host: collaboration, subset: v2 }
    - route:
        - destination: { host: collaboration, subset: v1 }
          weight: 90
        - destination: { host: collaboration, subset: v2 }
          weight: 10
      retries:
        attempts: 3
        perTryTimeout: 2s
      timeout: 5s
```

#### DestinationRule — connection policies + subsets
```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: collaboration
spec:
  host: collaboration
  trafficPolicy:
    connectionPool:
      http:
        http2MaxRequests: 1000
        maxRequestsPerConnection: 10
    outlierDetection:           # circuit breaker tại mesh layer
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 60s
  subsets:
    - name: v1
      labels: { version: v1 }
    - name: v2
      labels: { version: v2 }
```

#### PeerAuthentication — mTLS policy
```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: taskflow
spec:
  mtls:
    mode: STRICT     # require mTLS, reject plaintext
```

#### AuthorizationPolicy — fine-grained access
```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: identity-readers
  namespace: taskflow
spec:
  selector:
    matchLabels: { app: identity }
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/taskflow/sa/collaboration
              - cluster.local/ns/taskflow/sa/notification
      to:
        - operation:
            methods: [GET]
            paths: [/api/users/*]
```

### 1.5. So sánh: app-level vs mesh

| Concern | App-level (Resilience4j) | Mesh (Istio) |
|---|---|---|
| Circuit breaker | Java code | Envoy outlier detection |
| Retry | Annotation | VirtualService |
| Timeout | RestClient config | VirtualService |
| mTLS | Spring Security + cert mgmt | PeerAuthentication automatic |
| Tracing | OTel SDK | Envoy auto-inject (no code) |
| Rate limit | Bucket4j | EnvoyFilter |

> **Hybrid approach** thực tế: app-level cho **business logic** (idempotency, custom fallback), mesh cho **infrastructure cross-cutting** (mTLS, blue/green, tracing).

---

## 🧪 2. Code-along — Cài Istio (60 min)

### Step 1: Install Istio

```bash
# Download
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.22.0 sh -
cd istio-1.22.0
export PATH=$PWD/bin:$PATH

# Install (demo profile cho local)
istioctl install --set profile=demo -y

# Verify
kubectl get pods -n istio-system
# Should see: istiod, istio-ingressgateway, istio-egressgateway

# Label namespace for sidecar auto-inject
kubectl label namespace taskflow istio-injection=enabled
```

### Step 2: Re-deploy services (sidecar tự inject)

```bash
kubectl rollout restart deploy -n taskflow

# Verify each pod now has 2 containers (app + istio-proxy)
kubectl get pods -n taskflow
# READY column = 2/2
```

### Step 3: Enable strict mTLS

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: taskflow
spec:
  mtls:
    mode: STRICT
```

```bash
kubectl apply -f -

# Verify mTLS
istioctl x authz check <pod-name>.<namespace>
```

### Step 4: Cài Kiali (mesh observability UI)

```bash
kubectl apply -f samples/addons/kiali.yaml
kubectl apply -f samples/addons/jaeger.yaml
kubectl apply -f samples/addons/prometheus.yaml
kubectl apply -f samples/addons/grafana.yaml

istioctl dashboard kiali
# Open: shows service graph với traffic flow real-time
```

### Step 5: Canary deployment

```yaml
# Deploy v2 với label version=v2
apiVersion: apps/v1
kind: Deployment
metadata:
  name: collaboration-v2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: collaboration
      version: v2
  template:
    metadata:
      labels:
        app: collaboration
        version: v2
    spec:
      containers:
        - name: app
          image: ghcr.io/example/collaboration:1.1.0
          # ...
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: collaboration
spec:
  host: collaboration
  subsets:
    - name: v1
      labels: { version: v1 }
    - name: v2
      labels: { version: v2 }
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: collaboration
spec:
  hosts: [collaboration]
  http:
    - route:
        - destination: { host: collaboration, subset: v1 }
          weight: 90
        - destination: { host: collaboration, subset: v2 }
          weight: 10
```

→ 10% traffic vào v2. Theo dõi Kiali → nếu OK, tăng dần.

---

## 🔴 3. PHASE 7 CAPSTONE — Refactor TaskFlow thành Microservices (3–4h)

> **Đây là deliverable cuối cùng** của Phase 7. Có thể trải dài 2–3 ngày sau Day 70 — không cần xong trong 1 ngày.

### Yêu cầu

Refactor TaskFlow capstone (monolith) thành **3 microservices**:

| Service | Bounded context | Owns |
|---|---|---|
| **identity-service** | Identity | users, sessions, refresh_tokens |
| **task-service** | Collaboration | workspaces, members, boards, tasks, comments |
| **notification-service** | Notification | notifications, email_log |

### Stack bắt buộc

✅ Spring Boot 4 + Java 25 cho từng service
✅ Postgres riêng cho mỗi service
✅ Kafka cho async events
✅ Resilience4j circuit breaker (`task-service` → `identity-service` REST)
✅ Transactional Outbox cho events (`task-service` → Kafka)
✅ OpenTelemetry → Jaeger
✅ Prometheus metrics + Grafana dashboard
✅ Helm chart cho mỗi service
✅ ArgoCD GitOps deploy lên k3d
✅ Istio sidecar inject với mTLS STRICT
✅ NetworkPolicy + ServiceAccount + RBAC
✅ CI/CD GitHub Actions: build + scan + push image

### Kiến trúc target

```
                            ┌─────────────────┐
                            │  Istio Gateway   │
                            └────────┬─────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    ▼                ▼                ▼
             ┌────────────┐   ┌────────────┐   ┌─────────────┐
             │  identity  │◄──│   task     │   │ notification │
             │  service   │   │   service  │   │   service    │
             └─────┬──────┘   └─────┬──────┘   └──────┬───────┘
                   │                │                  │
                   ▼                ▼                  ▼
             ┌────────┐        ┌────────┐         ┌────────┐
             │identity│        │  task  │         │ notif  │
             │  DB    │        │   DB   │         │   DB   │
             └────────┘        └────────┘         └────────┘
                                    │                  ▲
                                    │     Kafka         │
                                    └──────────────────►┘
                                    (events: TaskAssigned,
                                     CommentPosted, etc.)
```

### Repo structure đề xuất

```
taskflow-microservices/
├── services/
│   ├── identity-service/
│   │   ├── src/main/java/com/taskflow/identity/...
│   │   ├── Dockerfile
│   │   └── pom.xml
│   ├── task-service/
│   └── notification-service/
├── helm/
│   ├── identity/
│   ├── task/
│   ├── notification/
│   └── taskflow-stack/      # umbrella chart
├── manifests/                # ArgoCD manifests repo (or split repo)
│   ├── argocd/
│   │   ├── root-app.yaml
│   │   └── apps/
│   ├── istio/
│   │   ├── peer-auth.yaml
│   │   ├── auth-policy.yaml
│   │   └── virtualservice.yaml
│   └── observability/
├── shared/
│   ├── events/               # AsyncAPI specs + shared event records
│   └── proto/                # gRPC contracts (nếu dùng)
├── docs/
│   ├── adr/                  # ADR-001 đến ADR-00n
│   ├── architecture.md
│   ├── runbook.md
│   ├── slos.md
│   └── diagrams/
├── .github/workflows/
│   ├── ci-identity.yaml
│   ├── ci-task.yaml
│   └── ci-notification.yaml
└── README.md
```

### Deliverable checklist

- [ ] **3 services** chạy độc lập với DB riêng
- [ ] **Istio sidecar** inject + mTLS STRICT verified
- [ ] **AuthorizationPolicy** restrict ai gọi được ai
- [ ] **NetworkPolicy** trong k8s (defense-in-depth)
- [ ] **Kafka events** flow: task-service publish → notification-service consume
- [ ] **Transactional Outbox** trong task-service
- [ ] **Resilience4j** circuit breaker với fallback
- [ ] **Distributed tracing**: 1 request `POST /api/tasks/{id}/assign` show full trace trên Jaeger
- [ ] **Prometheus metrics** + 1 Grafana dashboard tự build
- [ ] **Helm chart** mỗi service + multi-env values
- [ ] **ArgoCD App-of-apps** deploy toàn stack với 1 lệnh
- [ ] **Canary deployment** demo: shift 10% → 50% → 100% traffic giữa 2 versions
- [ ] **GitHub Actions CI** build + Trivy scan + push to ghcr.io
- [ ] **README + ADR + runbook + SLOs** đầy đủ

### Demo script (10–15 phút recording)

1. (1 min) Architecture diagram + ADR-001
2. (2 min) `argocd app list` — show 5+ apps, all Synced/Healthy
3. (2 min) `kubectl get pods -n taskflow` — show 2/2 sidecars
4. (2 min) `istioctl proxy-status` + Kiali graph — show mTLS lock icons
5. (2 min) Demo POST /api/tasks/{id}/assign → Jaeger show trace 3 services + Kafka span
6. (2 min) Grafana dashboard: traffic, error rate, p99
7. (2 min) Canary: shift weight v1→v2 với VirtualService, observe Kiali
8. (2 min) Chaos: `kubectl delete pod identity-x` → circuit breaker trip → fallback works → service recover

→ Upload video + repo lên LinkedIn / portfolio.

---

## 🤖 6. AI Pair Programming Task (capstone milestone)

**Prompt** (dùng khi xong capstone):
```
Tôi vừa hoàn thành Phase 7 capstone refactor TaskFlow thành 3 microservices.

Repo: [link GitHub]
Demo video: [link]

Đóng vai một Staff Engineer reviewing capstone này:

1. Architecture: có decision nào sai/quá phức tạp/thiếu?
2. Code quality: spot check 3 services, đánh giá consistency.
3. Operational maturity: production ready mức nào (1-10)?
4. Security: lỗ hổng / missing controls?
5. Observability: đủ để debug production incident?
6. Documentation: thiếu gì cho on-boarding engineer mới?
7. Top 5 improvements ưu tiên cho Senior interview portfolio.

Output: review report 1-2 trang.
```

---

## ✅ 7. Self-check — TỐT NGHIỆP PHASE 7 (Senior path)

- [ ] Hiểu khi nào cần (và không cần) Service Mesh.
- [ ] Cài + configure Istio cho cluster.
- [ ] Implement mTLS strict mode cho 1 namespace.
- [ ] Canary deployment với VirtualService.
- [ ] Hoàn thành Phase 7 capstone refactor đầy đủ checklist.
- [ ] Có demo video + repo public link.
- [ ] Tự confident giải thích kiến trúc microservices từ A → Z trong interview senior.

---

## 🎓 Phase 7 Graduation

Hoàn thành đến đây, mentee có:

✅ Hiểu **distributed systems fundamentals** (DDD, patterns, resilience)
✅ Code-level mastery: Spring Boot 4 microservices + Kafka + tracing
✅ Infra mastery: Docker, Kubernetes, Helm, ArgoCD, Istio
✅ **Portfolio piece** xịn: TaskFlow microservices end-to-end
✅ Interview-ready cho **Senior / Staff** roles ở scale-up / big tech

> 🚀 **Tiếp theo (post-Phase 7)**: Đào sâu 1 trong các hướng:
> - **Platform Engineering**: build internal platform (Backstage, Crossplane)
> - **SRE**: SLO-driven operations, chaos engineering (Litmus)
> - **Data Engineering**: streaming pipelines (Flink, Spark)
> - **Cloud-native security**: SPIFFE/SPIRE, OPA, Falco

---

## 📎 References

- 📘 *Istio in Action* — Christian Posta (Manning)
- 📝 [Istio docs](https://istio.io/latest/docs/)
- 📝 [Service Mesh Comparison](https://servicemesh.es/) — Istio vs Linkerd vs Consul
- 🎥 ["Service Mesh in 100s" — Fireship](https://www.youtube.com/results?search_query=service+mesh+fireship)
- 🛠️ [Kiali](https://kiali.io/) — mesh visualization
- 📘 *Cloud Native Patterns* — Cornelia Davis (Manning) — wrap-up reading
- 📝 [CNCF Landscape](https://landscape.cncf.io/) — toàn cảnh tooling

---

## 📝 Daily journal prompt — kết thúc 70 ngày 🎉

> Nhìn lại 70 ngày: **3 thứ** giá trị nhất bạn học được? **3 thứ** nếu được làm lại bạn sẽ làm khác? **Plan tiếp theo 90 ngày tới**: hướng đi nào, mục tiêu cụ thể nào?

---

> 🏆 **Chúc mừng!** Bạn đã hoàn thành 70-day Mentoring Plan: từ Junior → Senior fullstack engineer (Java + Angular + Cloud-native + Microservices). Đây là journey, không phải destination — keep building.
