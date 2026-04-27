# Day 67 — Kubernetes Core: Pod, Service, Deployment

## 🎯 Mục tiêu hôm nay

- Hiểu **kiến trúc Kubernetes** (control plane, nodes).
- Master 7 core resources: **Pod, Deployment, Service, ConfigMap, Secret, Namespace, Ingress**.
- Setup **k3d** local cluster.
- Deploy 1 Spring Boot service lên cluster + access từ browser.

**Effective time**: 5h.

---

## 📚 1. Lý thuyết (90 min)

### 1.1. K8s Architecture

```
┌─────────────────────── Control Plane ──────────────────────────┐
│  ┌──────────┐  ┌──────────────┐  ┌────────┐  ┌──────────────┐ │
│  │ kube-API │  │ kube-scheduler│  │  etcd  │  │ controller-  │ │
│  │  server  │  │              │  │  (KV)  │  │  manager     │ │
│  └────┬─────┘  └──────────────┘  └────────┘  └──────────────┘ │
│       │                                                         │
└───────┼─────────────────────────────────────────────────────────┘
        │ REST API (yaml manifests)
┌───────┼─────────────────────────────────────────────────────────┐
│       ▼                       Worker Node 1                     │
│  ┌──────────┐   ┌──────────┐  ┌──────────┐                     │
│  │ kubelet  │   │  kube-   │  │container │                     │
│  │          │   │  proxy   │  │ runtime  │  ◄── Pod, Pod, Pod  │
│  └──────────┘   └──────────┘  └──────────┘                     │
└─────────────────────────────────────────────────────────────────┘
```

| Component | Role |
|---|---|
| **kube-apiserver** | Single entry point. Mọi tool/CLI nói chuyện với API server. |
| **etcd** | Database (key-value) chứa state cluster |
| **kube-scheduler** | Quyết định pod nào chạy ở node nào |
| **kube-controller-manager** | Loop reconcile: desired state ≠ actual → fix |
| **kubelet** | Agent ở mỗi node, manage Pod |
| **kube-proxy** | Network rules cho Service abstraction |

### 1.2. Core Resources

#### Pod
- **Smallest deployable unit**. 1+ containers chia chung network + storage.
- 99% case: **1 container per pod** (sidecar pattern là exception).
- Pod **mortal** — bị xóa thì mất. Đừng tạo Pod trực tiếp; dùng Deployment.

#### Deployment
- Quản lý **ReplicaSet** (group of identical Pods).
- Rolling update, rollback.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: collaboration
spec:
  replicas: 3
  selector:
    matchLabels:
      app: collaboration
  template:
    metadata:
      labels:
        app: collaboration
    spec:
      containers:
        - name: app
          image: ghcr.io/example/collaboration:1.0
          ports:
            - containerPort: 8080
```

#### Service
- **Stable network endpoint** cho group of Pods.
- Pods come and go (IP đổi), Service IP & DNS name **stable**.
- 4 types: `ClusterIP` (default, internal), `NodePort` (port host), `LoadBalancer` (cloud LB), `ExternalName` (DNS alias).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: collaboration
spec:
  type: ClusterIP
  selector:
    app: collaboration       # match Deployment's label
  ports:
    - port: 80               # Service port
      targetPort: 8080       # Pod port
```

→ Inside cluster, gọi `http://collaboration:80` từ pod khác → routes đến random pod.

#### ConfigMap
- Plain config (non-sensitive).

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: collaboration-config
data:
  spring.profiles.active: "prod"
  log.level: "INFO"
```

Mount vào pod:
```yaml
envFrom:
  - configMapRef:
      name: collaboration-config
```

#### Secret
- Tương tự ConfigMap nhưng **base64 encoded** + RBAC stricter.
- Production: dùng **Sealed Secrets** / **External Secrets** (sync từ Vault, AWS Secrets Manager).

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: cG9zdGdyZXM=        # base64
  password: cGFzc3dvcmQ=
```

#### Namespace
- Logical isolation trong cùng cluster (dev/staging/prod).
- Resource scoped to namespace (`kubectl get pods -n production`).

#### Ingress
- HTTP routing: domain/path → Service.
- Cần Ingress Controller (NGINX, Traefik) cài trong cluster.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: taskflow
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  tls:
    - hosts: [api.taskflow.com]
      secretName: taskflow-tls
  rules:
    - host: api.taskflow.com
      http:
        paths:
          - path: /api/auth
            pathType: Prefix
            backend:
              service:
                name: identity
                port: { number: 80 }
          - path: /
            pathType: Prefix
            backend:
              service:
                name: collaboration
                port: { number: 80 }
```

### 1.3. Labels & Selectors — magic glue

Mọi resource có labels (key=value). Service select pods qua labels.

```yaml
metadata:
  labels:
    app: collaboration
    version: v1
    tier: backend
```

```yaml
selector:
  matchLabels:
    app: collaboration
    version: v1
```

→ Có thể chạy 2 versions cùng lúc (canary, blue/green) bằng cách đổi selector.

### 1.4. Lifecycle của Pod

```
Pending → Running → Succeeded / Failed
   │
   └── Container states: Waiting, Running, Terminated
```

**Probes**:
- **Liveness**: pod còn sống không? Fail → kubelet restart.
- **Readiness**: pod đã sẵn sàng nhận traffic chưa? Fail → remove khỏi Service endpoints.
- **Startup**: app boot chậm? Liveness/readiness chỉ start sau startup pass.

### 1.5. kubectl essentials

```bash
kubectl get pods                       # list
kubectl get pods -A                    # all namespaces
kubectl get pods -o wide               # detail
kubectl describe pod <name>            # full info + events
kubectl logs <pod>                     # logs
kubectl logs <pod> -f --tail=100       # follow
kubectl logs <pod> -c <container>      # specific container
kubectl exec -it <pod> -- /bin/sh      # shell in container

kubectl apply -f deployment.yaml       # create or update
kubectl delete -f deployment.yaml      # delete
kubectl rollout status deploy/coll     # watch rollout
kubectl rollout undo deploy/coll       # rollback

kubectl port-forward svc/coll 8080:80  # local 8080 → service:80

kubectl top pods                       # CPU/mem usage
kubectl get events --sort-by=.lastTimestamp
```

> 🛠️ **k9s** (`brew install k9s`) — TUI tuyệt vời để navigate cluster.

---

## 🧪 2. Code-along (90 min)

### Step 1: Setup k3d (lightweight K8s for local)

```bash
# Install
brew install k3d kubectl
# or: curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

# Create cluster (1 server + 2 agents)
k3d cluster create taskflow \
  --servers 1 --agents 2 \
  --port "8080:80@loadbalancer" \
  --port "8443:443@loadbalancer" \
  --registry-create taskflow-registry:0.0.0.0:5000

# Verify
kubectl cluster-info
kubectl get nodes
```

### Step 2: Deploy first service

```bash
# Push local image to k3d registry
docker tag taskflow/collaboration:1.0 localhost:5000/collaboration:1.0
docker push localhost:5000/collaboration:1.0
```

```yaml
# k8s/collaboration/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: collaboration
  namespace: taskflow
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: collaboration
  template:
    metadata:
      labels:
        app: collaboration
    spec:
      containers:
        - name: app
          image: k3d-taskflow-registry:5000/collaboration:1.0
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: prod
          resources:
            requests:
              cpu: 200m
              memory: 512Mi
            limits:
              cpu: 1000m
              memory: 1Gi
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8080 }
            initialDelaySeconds: 10
            periodSeconds: 5
          startupProbe:
            httpGet: { path: /actuator/health, port: 8080 }
            failureThreshold: 30
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: collaboration
  namespace: taskflow
spec:
  type: ClusterIP
  selector:
    app: collaboration
  ports:
    - port: 80
      targetPort: http
```

```bash
kubectl create namespace taskflow
kubectl apply -f k8s/collaboration/

kubectl get pods -n taskflow -w        # watch
kubectl logs -n taskflow -l app=collaboration -f
kubectl port-forward -n taskflow svc/collaboration 8080:80
# Open http://localhost:8080/actuator/health
```

### Step 3: Add Postgres (StatefulSet)

```yaml
# k8s/postgres/statefulset.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: taskflow
spec:
  clusterIP: None             # headless
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: taskflow
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:17
          env:
            - name: POSTGRES_DB
              value: taskflow
            - name: POSTGRES_USER
              value: app
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 5Gi
```

```bash
kubectl create secret generic db-credentials \
  --from-literal=password=changeme \
  -n taskflow

kubectl apply -f k8s/postgres/
kubectl get pvc -n taskflow                # check storage
```

### Step 4: ConfigMap + Secret cho service

```yaml
# k8s/collaboration/config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: collaboration-config
  namespace: taskflow
data:
  application.yaml: |
    spring:
      datasource:
        url: jdbc:postgresql://postgres:5432/taskflow
        username: app
      jpa:
        hibernate:
          ddl-auto: validate
    management:
      endpoint.health.probes.enabled: true
```

Update Deployment:
```yaml
spec:
  template:
    spec:
      containers:
        - name: app
          # ...
          env:
            - name: SPRING_CONFIG_LOCATION
              value: file:/config/application.yaml
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
          volumeMounts:
            - name: config
              mountPath: /config
      volumes:
        - name: config
          configMap:
            name: collaboration-config
```

### Step 5: Ingress (Traefik bundled với k3d)

```yaml
# k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: taskflow
  namespace: taskflow
spec:
  rules:
    - host: taskflow.localtest.me      # resolves to 127.0.0.1
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: collaboration
                port: { number: 80 }
```

```bash
kubectl apply -f k8s/ingress.yaml
curl http://taskflow.localtest.me:8080/actuator/health
```

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Scale & rolling update

```bash
# Scale to 5 replicas
kubectl scale deploy collaboration --replicas=5 -n taskflow

# New version
docker build -t localhost:5000/collaboration:1.1 .
docker push localhost:5000/collaboration:1.1

# Update image
kubectl set image deploy/collaboration app=k3d-taskflow-registry:5000/collaboration:1.1 -n taskflow
kubectl rollout status deploy/collaboration -n taskflow

# Watch pods rolling
kubectl get pods -n taskflow -w

# Rollback
kubectl rollout undo deploy/collaboration -n taskflow
```

### EX-2: Debug pod CrashLoopBackOff

Tạo pod có lỗi (sai image, sai env), sau đó dùng:
- `kubectl describe pod`
- `kubectl logs --previous`
- `kubectl get events`

→ Tìm root cause + fix.

### EX-3: Resource quota

Set quota cho namespace `taskflow`: max 4 CPU, 8Gi RAM.

Try create deployment vượt quota → quan sát error.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: taskflow-quota
  namespace: taskflow
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
```

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: Deploy 3 services (identity, collaboration, notification)

Apply Day 63's services lên k3d:
- 3 Deployments
- 3 Services (ClusterIP)
- 1 Postgres StatefulSet
- 1 Kafka StatefulSet (hoặc dùng helm chart bitnami/kafka — Day 69 sẽ deep dive)
- 1 Ingress route

Verify trace giữa services vẫn work qua Jaeger (đã setup Day 65).

### EX-5: HorizontalPodAutoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: collaboration
  namespace: taskflow
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: collaboration
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Cần `metrics-server`:
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Load test (k6) → quan sát HPA scale lên / xuống.

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Multi-zone deployment + PodDisruptionBudget

Simulate 3 zones (3 nodes trong k3d). Configure:

1. **PodAntiAffinity** — pods cùng app không nằm cùng node
2. **TopologySpreadConstraints** — pods spread đều across zones
3. **PodDisruptionBudget** — luôn có >= 2 pod healthy

Test: drain 1 node (`kubectl drain node-1`) → service vẫn lên, không downtime.

```yaml
# Đoạn quan trọng:
spec:
  template:
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels: { app: collaboration }
                topologyKey: kubernetes.io/hostname
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels: { app: collaboration }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: collaboration
spec:
  minAvailable: 2
  selector:
    matchLabels: { app: collaboration }
```

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi có deployment.yaml này:

[paste]

Review:

1. Resource requests/limits có hợp lý không cho Spring Boot service?
2. Probes (liveness/readiness/startup) cấu hình đúng chưa?
3. Security context có đầy đủ (runAsNonRoot, readOnlyRootFilesystem, drop caps)?
4. Có thiếu gì cho production: PDB, NetworkPolicy, ServiceMonitor, ...?
5. Anti-patterns nào? (e.g., latest tag, no labels, ...)

Output:
- Updated deployment.yaml
- Bullet list 5 thay đổi quan trọng nhất kèm reason

KHÔNG dùng Helm. Pure manifests.
```

---

## ✅ 7. Self-check

- [ ] Setup được k3d cluster local.
- [ ] Deploy Spring Boot service với Deployment + Service.
- [ ] Configure ConfigMap, Secret, mount vào pod.
- [ ] Setup Ingress, access từ browser.
- [ ] Hiểu lifecycle pod: probes, restart, terminations.
- [ ] Scale up/down + rolling update + rollback.
- [ ] Debug được pod failing với kubectl.

---

## 📎 References

- 📘 *Kubernetes Up & Running* (3rd Ed.) — Brendan Burns et al.
- 📝 [kubernetes.io/docs/concepts](https://kubernetes.io/docs/concepts/)
- 📝 [k3d docs](https://k3d.io/)
- 🎥 ["Kubernetes 101"](https://www.youtube.com/results?search_query=kubernetes+101)
- 🛠️ [k9s — TUI](https://k9scli.io/)
- 🛠️ [Lens — GUI](https://k8slens.dev/)

---

## 📝 Daily journal prompt

> Pod nào trong cluster của bạn đang chạy không cần thiết? Có service nào replicas = 1 không (single point of failure)?
