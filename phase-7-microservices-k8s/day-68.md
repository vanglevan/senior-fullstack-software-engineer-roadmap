# Day 68 — Spring Boot on Kubernetes (k8s-ready apps)

## 🎯 Mục tiêu hôm nay

- Apply **12-Factor App** principles cho Spring Boot.
- Configure **probes** (liveness, readiness, startup) đúng cho Boot 4.
- **Graceful shutdown**, leader election, scheduled jobs.
- Inject **ConfigMap & Secret** đúng cách (refresh, hot reload).
- Implement **Spring Boot Actuator** k8s-friendly.

**Effective time**: 4–5h.

---

## 📚 1. Lý thuyết (75 min)

### 1.1. The Twelve-Factor App (recap)

| # | Factor | K8s mapping |
|---|---|---|
| 1 | Codebase | Git repo per service |
| 2 | Dependencies | Maven/Gradle, container image |
| 3 | **Config** | Env vars / ConfigMap / Secret |
| 4 | Backing services | Service URL via env |
| 5 | Build, release, run | CI/CD: build image → tag → deploy |
| 6 | Processes | Stateless (no local state) |
| 7 | Port binding | `EXPOSE`, Service |
| 8 | Concurrency | Replicas (HPA) |
| 9 | **Disposability** | Graceful shutdown, fast startup |
| 10 | Dev/prod parity | Same image, different config |
| 11 | Logs | stdout (collected by log driver) |
| 12 | Admin processes | Job (one-off) hoặc CronJob |

### 1.2. Probes done right

#### Liveness vs Readiness vs Startup

```
                 Pod start
                     │
                     ▼
         ┌───────────────────────┐
         │   Startup Probe       │ ← retry until success
         │   (slow boot tolerant)│
         └───────────┬───────────┘
                     │ success
        ┌────────────┴────────────┐
        ▼                         ▼
┌──────────────────┐    ┌──────────────────┐
│ Readiness Probe  │    │ Liveness Probe   │
│ (continuous)     │    │ (continuous)     │
│ Fail → no traffic│    │ Fail → restart   │
└──────────────────┘    └──────────────────┘
```

**Spring Boot Actuator** expose 3 probe endpoints:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true       # auto-on for Spring Boot 4
      group:
        liveness:
          include: livenessState
        readiness:
          include: readinessState, db, redis, kafka
```

→ `/actuator/health/liveness`, `/actuator/health/readiness`, `/actuator/health`.

#### Probe rules

- **Liveness**: chỉ check **app process còn responsive**. Đừng check DB/external.
- **Readiness**: check tất cả deps cần để serve traffic. DB down → readiness fail → pod removed from Service endpoints (nhưng không restart).
- **Startup**: dùng cho app boot chậm. Liveness/readiness chỉ chạy sau khi startup pass.

```yaml
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3            # 3 fails = restart

readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 2

startupProbe:
  httpGet: { path: /actuator/health, port: 8080 }
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 30           # 30 × 5s = 150s max boot time
```

### 1.3. Graceful shutdown

K8s gửi `SIGTERM` → pod có `terminationGracePeriodSeconds` (default 30s) để cleanup → sau đó `SIGKILL`.

Spring Boot 4 hỗ trợ graceful shutdown:

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s
```

Sequence khi shutdown:
1. Stop accept new HTTP requests
2. Wait current requests finish (up to 25s)
3. Close DB connections, Kafka, Redis
4. Exit

**preStop hook** trong K8s — sleep trước khi gửi SIGTERM, cho LB rút endpoint:

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 5"]   # let kube-proxy update before SIGTERM
```

**Total**: `terminationGracePeriodSeconds = preStop + shutdown timeout + buffer`.

### 1.4. Stateless principle

- ❌ Đừng store session state in-memory (mất khi pod restart, không share giữa replicas).
- ✅ Session → Redis (Spring Session Redis).
- ✅ File upload → S3 / blob storage, không local disk.
- ✅ Cache → Redis hoặc Caffeine + ngắn TTL.

**Sticky session** (load balancer luôn route 1 user về 1 pod) là **anti-pattern** — chống lại scale.

### 1.5. Config & Secret patterns

#### Pattern 1: env vars from ConfigMap/Secret (simple)

```yaml
envFrom:
  - configMapRef: { name: app-config }
  - secretRef: { name: app-secrets }
```

Spring picks up automatically (e.g., `SPRING_DATASOURCE_PASSWORD` → `spring.datasource.password`).

#### Pattern 2: file mount (refreshable)

```yaml
volumeMounts:
  - name: config
    mountPath: /workspace/config
volumes:
  - name: config
    configMap: { name: app-config }
```

Spring Boot reads `/workspace/config/application.yml`. **Reload**: cần Spring Cloud Kubernetes config-reload.

#### Pattern 3: Spring Cloud Kubernetes

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-kubernetes-client-config</artifactId>
</dependency>
```

Auto-load ConfigMap có name = `${spring.application.name}` từ namespace của pod.

```yaml
spring:
  cloud:
    kubernetes:
      reload:
        enabled: true
        mode: event           # watch ConfigMap changes
        strategy: refresh     # @RefreshScope beans reload
```

#### Pattern 4: External Secrets

ConfigMap/Secret in YAML không phù hợp với compliance.

**External Secrets Operator** sync từ vault → tạo k8s Secret tự động:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 5m
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials
  data:
    - secretKey: password
      remoteRef:
        key: prod/taskflow/db
        property: password
```

### 1.6. Scheduled jobs

#### Inside Spring Boot — `@Scheduled`

⚠️ Khi 3 replicas → job chạy 3 lần! Cần leader election.

**ShedLock** (popular):
```xml
<dependency>
  <groupId>net.javacrumbs.shedlock</groupId>
  <artifactId>shedlock-spring</artifactId>
</dependency>
```

```java
@SchedulerLock(name = "outboxPoller", lockAtMostFor = "5m")
@Scheduled(fixedDelay = 1000)
public void poll() { /* only 1 pod runs */ }
```

#### Outside — K8s CronJob

Tách job ra app riêng, deploy as `CronJob`:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-cleanup
spec:
  schedule: "0 2 * * *"            # 2am daily
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: cleanup
              image: ghcr.io/example/cleanup-job:1.0
              command: ["java", "-jar", "/app/cleanup.jar"]
          restartPolicy: OnFailure
```

✅ Pros: scaled separately, không cần leader election, observable as Job.

---

## 🧪 2. Code-along (90 min)

### Step 1: K8s-aware Spring Boot config

```yaml
# application.yml — base
spring:
  application:
    name: collaboration
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:default}

server:
  port: 8080
  shutdown: graceful
  forward-headers-strategy: framework

management:
  endpoints:
    web.exposure.include: health,info,metrics,prometheus,loggers
  endpoint:
    health:
      probes.enabled: true
      show-details: when-authorized
  metrics:
    tags:
      application: ${spring.application.name}
      pod: ${HOSTNAME:unknown}        # K8s sets HOSTNAME=pod name

logging:
  pattern:
    console: '{"@timestamp":"%d{yyyy-MM-dd''T''HH:mm:ss.SSSXXX}","level":"%p","service":"${spring.application.name}","trace":"%X{traceId:-}","span":"%X{spanId:-}","logger":"%logger","thread":"%t","msg":"%m"}%n'
```

### Step 2: Custom HealthIndicator

```java
@Component
@RequiredArgsConstructor
public class KafkaHealthIndicator implements HealthIndicator {
    private final KafkaAdmin admin;

    @Override
    public Health health() {
        try (var client = AdminClient.create(admin.getConfigurationProperties())) {
            client.listTopics().names().get(2, TimeUnit.SECONDS);
            return Health.up().build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

→ Tự động available tại `/actuator/health` và included nếu config `readiness` group.

### Step 3: Graceful shutdown smoke test

```java
@RestController
public class SlowEndpoint {
    @GetMapping("/slow")
    public String slow() throws InterruptedException {
        Thread.sleep(20_000);   // simulate long request
        return "done";
    }
}
```

Test:
```bash
# Terminal 1: long request
curl http://localhost:8080/slow

# Terminal 2: kill pod
kubectl delete pod <pod>

# Verify: terminal 1 vẫn nhận response "done", không bị abort
```

### Step 4: Spring Cloud K8s — config from ConfigMap

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-kubernetes-client-config</artifactId>
</dependency>
```

```yaml
# bootstrap.yml
spring:
  application.name: collaboration
  cloud:
    kubernetes:
      config:
        sources:
          - name: collaboration-config
            namespace: taskflow
      reload:
        enabled: true
        mode: polling
        period: 30000
```

ConfigMap với key = filename:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: collaboration-config
  namespace: taskflow
data:
  application.yaml: |
    feature.dark-mode: true
```

```java
@RefreshScope
@Service
public class FeatureService {
    @Value("${feature.dark-mode:false}")
    private boolean darkMode;
    // Reload when ConfigMap changes
}
```

### Step 5: ServiceAccount + RBAC

K8s API requires ServiceAccount permission khi app gọi API (e.g., Spring Cloud K8s):

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: collaboration
  namespace: taskflow
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: collaboration
  namespace: taskflow
rules:
  - apiGroups: [""]
    resources: [configmaps]
    verbs: [get, list, watch]
  - apiGroups: [""]
    resources: [secrets]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: collaboration
  namespace: taskflow
subjects:
  - kind: ServiceAccount
    name: collaboration
roleRef:
  kind: Role
  name: collaboration
  apiGroup: rbac.authorization.k8s.io
```

Update Deployment:
```yaml
spec:
  template:
    spec:
      serviceAccountName: collaboration
```

### Step 6: NetworkPolicy (zero-trust)

Default in k8s: mọi pod gọi được mọi pod. Production cần restrict.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: collaboration
  namespace: taskflow
spec:
  podSelector:
    matchLabels: { app: collaboration }
  policyTypes: [Ingress, Egress]
  ingress:
    # Only ingress controller can reach
    - from:
        - namespaceSelector:
            matchLabels: { name: ingress-nginx }
      ports:
        - port: 8080
          protocol: TCP
  egress:
    # Allow DNS
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels: { k8s-app: kube-dns }
      ports:
        - port: 53
          protocol: UDP
    # Allow postgres
    - to:
        - podSelector:
            matchLabels: { app: postgres }
      ports:
        - port: 5432
    # Allow identity service
    - to:
        - podSelector:
            matchLabels: { app: identity }
      ports:
        - port: 8080
```

> ⚠️ Cần CNI plugin support NetworkPolicy (Calico, Cilium). k3d default Flannel KHÔNG support — install Calico hoặc test trên Kind/cluster thật.

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Probe scenarios

Simulate 3 scenarios:

1. **App boot chậm 2 phút** → tune startup probe để không bị kill.
2. **DB tạm down** → readiness fail (no traffic) nhưng liveness vẫn pass (no restart).
3. **Memory leak deadlock** → liveness fail → restart.

Document trong `docs/probe-scenarios.md`.

### EX-2: ConfigMap hot reload

Change ConfigMap value → verify app pick up không cần restart. Measure thời gian propagation.

### EX-3: ShedLock test

Deploy 3 replicas. Add `@Scheduled` job log "running". Verify chỉ 1 pod log.

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: CronJob cho cleanup task

Tách "cleanup soft-deleted tasks > 30 days" thành CronJob app riêng.

Implement:
- New Maven module `cleanup-job`
- Runner đọc args, run Flyway-aware DB cleanup
- Dockerfile + manifest CronJob (chạy 2 AM)
- Idempotent + log + metric

### EX-5: Sidecar pattern cho log

Deploy 1 sidecar container (Fluent Bit) trong cùng pod với app, đọc log file `/var/log/app.log` → push lên Loki.

→ App không cần biết về log infrastructure.

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Zero-downtime DB migration

Scenario: deploy v1.1 đổi schema (rename column `name` → `full_name`).

Naive approach (BREAK): v1.1 deploy → run Flyway → app code đọc column mới → trong khi đó v1.0 vẫn đang chạy → 500 error.

**Expand-Contract pattern**:
1. Migration phase 1: ADD `full_name` column, copy data, KHÔNG drop `name`. (Backward compatible)
2. Deploy v1.1: write to BOTH `name` and `full_name`. Read `full_name` if not null else `name`.
3. Migration phase 2: backfill all `full_name` values.
4. Deploy v1.2: only use `full_name`.
5. Migration phase 3: DROP `name`.

Implement step-by-step trên k8s + verify zero downtime.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi có Spring Boot app deploy trên k8s. K8s manifests đính kèm.

Validate "production-ready" checklist:

1. Probes (liveness, readiness, startup): cấu hình đúng không?
2. Resource requests/limits: hợp lý cho Spring Boot không? (Cấu hình hiện tại làm gì? Có over/under không?)
3. Graceful shutdown: terminationGracePeriodSeconds + preStop có đủ?
4. Security: runAsNonRoot? readOnlyRootFilesystem? capabilities?
5. Observability: Actuator endpoints exposed đầy đủ?
6. RBAC + ServiceAccount: minimum permission?
7. NetworkPolicy: có không?
8. Secret handling: dùng plain k8s Secret hay External Secrets?

Output: scorecard 8 hạng mục (✅/⚠️/❌) + top 3 priority fixes.
```

---

## ✅ 7. Self-check

- [ ] Phân biệt được 3 probes + cấu hình đúng cho Spring Boot.
- [ ] Implement graceful shutdown end-to-end.
- [ ] Inject config qua ConfigMap + Secret + env var.
- [ ] Hot reload config với Spring Cloud K8s.
- [ ] ServiceAccount + RBAC tối thiểu.
- [ ] Schedule job: ShedLock (in-app) hoặc CronJob (out-of-app).

---

## 📎 References

- 📝 [Spring Boot — Cloud deployment](https://docs.spring.io/spring-boot/reference/deployment/cloud.html)
- 📝 [Spring Cloud Kubernetes](https://docs.spring.io/spring-cloud-kubernetes/reference/)
- 📝 [12factor.net](https://12factor.net/)
- 📝 [Kubernetes Probes Best Practices](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- 📝 [ShedLock](https://github.com/lukas-krecan/ShedLock)
- 📘 *Kubernetes Patterns* — Bilgin Ibryam (free PDF Red Hat)

---

## 📝 Daily journal prompt

> Service hiện tại có chạy được trên K8s với 5 replicas không bug nào không? Liệt kê 3 chỗ phải fix nếu chuyển sang K8s ngay.
