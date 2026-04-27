# Day 69 — Helm Charts + GitOps với ArgoCD

## 🎯 Mục tiêu hôm nay

- Hiểu **Helm 3** & viết Helm chart cho 1 service.
- **Templating** đa môi trường (dev/staging/prod).
- Cài **ArgoCD**, deploy app theo **GitOps** workflow.
- Hiểu **App-of-apps** pattern.

**Effective time**: 5h.

---

## 📚 1. Lý thuyết (60 min)

### 1.1. Tại sao Helm?

K8s manifests = nhiều YAML lặp đi lặp lại. Mỗi env cần override 1 ít.

```
k8s/
├── dev/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.yaml
├── staging/
│   ├── deployment.yaml      ← 95% giống dev
│   └── ...
└── prod/
    └── ...                   ← lặp lại lần nữa
```

→ **Helm** = templating + package manager:
- Template (Go templates) — render YAML từ values
- Package — chart = bundle (templates + defaults)
- Release — installed instance của chart
- Repository — share chart

### 1.2. Helm vs Kustomize

| | Helm | Kustomize |
|---|---|---|
| Approach | Template (Go templates + values) | Patch/overlay (strategic merge) |
| Learning curve | Steeper | Gentler |
| Reusability | High (publish chart) | Lower |
| Complexity | Hide behind values.yaml | Visible (patch files) |
| Built-in | No | `kubectl apply -k` |

**2026 trend**: Helm dominant trong industry, Kustomize cho project nhỏ. Cả 2 đều OK.

### 1.3. Helm chart structure

```
my-chart/
├── Chart.yaml              # Metadata
├── values.yaml             # Default values
├── values-dev.yaml         # Dev overrides
├── values-prod.yaml        # Prod overrides
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl        # Reusable template snippets
│   └── NOTES.txt           # Post-install message
└── charts/                  # Sub-charts (dependencies)
```

### 1.4. Template syntax cơ bản

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
  labels:
    {{- include "myapp.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "myapp.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "myapp.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          {{- with .Values.resources }}
          resources:
            {{- toYaml . | nindent 12 }}
          {{- end }}
          {{- if .Values.env }}
          env:
            {{- range $key, $value := .Values.env }}
            - name: {{ $key }}
              value: {{ $value | quote }}
            {{- end }}
          {{- end }}
```

**Key directives**:
- `.Values.x` — value từ `values.yaml`
- `.Chart.x` — metadata chart
- `.Release.x` — info về deployment (`Name`, `Namespace`)
- `include` — include partial template
- `range` — loop
- `if/with` — conditional
- `nindent` — indent với newline trước

### 1.5. GitOps — declarative continuous deployment

> **GitOps** = Git là **single source of truth** cho infrastructure & app desired state.

**Workflow**:
1. Developer push code → CI build image → push to registry.
2. Developer **OR** automation update **manifest repo** (set new image tag).
3. **GitOps agent** (ArgoCD, Flux) phát hiện thay đổi → sync vào cluster.

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Code repo   │ ──►  │   CI build   │ ──►  │  Image       │
│  (App)       │      │  & test      │      │  registry    │
└──────────────┘      └──────────────┘      └──────────────┘
                                                    │
                              ┌─────────────────────┘
                              ▼
                      ┌──────────────┐
                      │  Manifest    │
                      │  repo (Git)  │
                      └──────┬───────┘
                              │ ArgoCD watches
                              ▼
                      ┌──────────────┐
                      │  K8s cluster │
                      └──────────────┘
```

**Benefits**:
- ✅ Audit log: mọi thay đổi infrastructure trong git history
- ✅ Rollback = git revert
- ✅ No "drift" — cluster luôn match git
- ✅ Multi-cluster: 1 git repo deploy n cluster

### 1.6. ArgoCD vs Flux

| | ArgoCD | Flux |
|---|---|---|
| UI | ✅ Đẹp, dùng được luôn | ❌ Cần dùng CLI / 3rd party UI |
| Multi-tenancy | Strong | OK |
| Maturity | Higher adoption | Smaller community |
| GitHub | argoproj/argo-cd | fluxcd/flux2 |

→ **ArgoCD** là default choice 2026.

### 1.7. App of Apps pattern

ArgoCD application có thể quản lý **N applications khác** → 1 app deploy toàn bộ stack.

```
root-app (ArgoCD Application)
├── argocd Application: postgres
├── argocd Application: redis
├── argocd Application: kafka
├── argocd Application: identity
├── argocd Application: collaboration
└── argocd Application: notification
```

→ Bootstrap toàn cluster bằng 1 lệnh `kubectl apply -f root-app.yaml`.

---

## 🧪 2. Code-along (120 min)

### Step 1: Tạo Helm chart cho collaboration service

```bash
helm create collaboration
cd collaboration
```

Edit `Chart.yaml`:
```yaml
apiVersion: v2
name: collaboration
description: TaskFlow collaboration service
type: application
version: 0.1.0
appVersion: "1.0.0"
keywords: [taskflow, microservice]
maintainers:
  - name: TaskFlow Team
```

Edit `values.yaml`:
```yaml
replicaCount: 2

image:
  repository: ghcr.io/example/collaboration
  pullPolicy: IfNotPresent
  tag: ""                    # default to chart appVersion

imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""

serviceAccount:
  create: true
  annotations: {}
  name: ""

podAnnotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "8080"
  prometheus.io/path: "/actuator/prometheus"

podSecurityContext:
  fsGroup: 1001
  runAsNonRoot: true
  runAsUser: 1001

securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop: [ALL]
  readOnlyRootFilesystem: true

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

ingress:
  enabled: false
  className: traefik
  hosts:
    - host: collaboration.localtest.me
      paths:
        - path: /
          pathType: Prefix
  tls: []

resources:
  requests:
    cpu: 200m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi

probes:
  liveness:
    path: /actuator/health/liveness
    initialDelaySeconds: 30
    periodSeconds: 10
  readiness:
    path: /actuator/health/readiness
    initialDelaySeconds: 10
    periodSeconds: 5
  startup:
    path: /actuator/health
    failureThreshold: 30
    periodSeconds: 5

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

env:
  SPRING_PROFILES_ACTIVE: prod

externalSecrets:
  enabled: false
  secretStoreRef: aws-secrets-manager
  data: []

postgresql:
  enabled: false              # use external Postgres

kafka:
  enabled: false

config:
  application.yaml: |
    spring:
      datasource:
        url: jdbc:postgresql://postgres:5432/taskflow
```

Templates (`templates/_helpers.tpl`):
```yaml
{{- define "collaboration.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{- define "collaboration.fullname" -}}
{{- if .Values.fullnameOverride -}}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- printf "%s-%s" .Release.Name (include "collaboration.name" .) | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- end -}}

{{- define "collaboration.labels" -}}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version }}
{{ include "collaboration.selectorLabels" . }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end -}}

{{- define "collaboration.selectorLabels" -}}
app.kubernetes.io/name: {{ include "collaboration.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end -}}
```

### Step 2: Test chart

```bash
# Render template (dry-run)
helm template my-coll . -f values.yaml

# Lint
helm lint .

# Install local
helm install collaboration . -n taskflow --create-namespace

# Upgrade
helm upgrade collaboration . -n taskflow

# History
helm history collaboration -n taskflow

# Rollback
helm rollback collaboration 1 -n taskflow

# Uninstall
helm uninstall collaboration -n taskflow
```

### Step 3: Multi-environment values

```yaml
# values-dev.yaml
replicaCount: 1
image.tag: latest
resources.requests:
  cpu: 100m
  memory: 256Mi
ingress.enabled: true
ingress.hosts[0].host: dev.taskflow.local

# values-prod.yaml
replicaCount: 5
image.tag: 1.2.3
resources.requests:
  cpu: 500m
  memory: 1Gi
autoscaling.enabled: true
autoscaling.maxReplicas: 20
ingress.enabled: true
ingress.tls[0].secretName: taskflow-tls
```

```bash
helm install coll . -f values.yaml -f values-prod.yaml -n taskflow-prod
```

### Step 4: Cài ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Port-forward UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Open https://localhost:8080

# Get initial password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

```bash
# CLI
brew install argocd
argocd login localhost:8080 --insecure --username admin --password <password>
```

### Step 5: GitOps repo structure

```
manifests-repo/
├── apps/
│   ├── identity/
│   │   ├── values-dev.yaml
│   │   └── values-prod.yaml
│   ├── collaboration/
│   └── notification/
├── infra/
│   ├── postgres/
│   ├── kafka/
│   └── observability/
└── argocd/
    ├── root-app.yaml
    └── apps/
        ├── identity-dev.yaml
        ├── collaboration-dev.yaml
        └── ...
```

### Step 6: ArgoCD Application

```yaml
# argocd/apps/collaboration-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: collaboration-dev
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default

  source:
    repoURL: https://github.com/example/manifests-repo
    targetRevision: main
    path: apps/collaboration
    helm:
      valueFiles:
        - values-dev.yaml
      parameters:
        - name: image.tag
          value: "1.0.0"

  destination:
    server: https://kubernetes.default.svc
    namespace: taskflow-dev

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

```bash
kubectl apply -f argocd/apps/collaboration-dev.yaml
```

→ ArgoCD UI thấy app, tự sync. Update git → tự deploy lại.

### Step 7: App of Apps

```yaml
# argocd/root-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example/manifests-repo
    targetRevision: main
    path: argocd/apps        # tất cả Application yaml ở đây
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```bash
kubectl apply -f argocd/root-app.yaml
```

→ Apply 1 file, ArgoCD scan folder, deploy n applications.

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Helm chart cho 3 services

Convert manifests Day 67 cho identity, collaboration, notification thành 3 charts riêng.

Common templates → tách ra **library chart** trong `charts/common`.

### EX-2: Helm chart with sub-charts

Tạo `taskflow-stack` chart có dependencies:
- collaboration (local chart)
- bitnami/postgresql
- bitnami/kafka

```yaml
# Chart.yaml
dependencies:
  - name: collaboration
    version: 0.1.0
    repository: file://../collaboration
  - name: postgresql
    version: 14.x.x
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
```

```bash
helm dependency update
helm install taskflow . -n taskflow
```

### EX-3: ArgoCD ApplicationSet (multi-env)

Dùng ApplicationSet để generate Application cho 3 envs (dev/staging/prod) tự động:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: collaboration
spec:
  generators:
    - list:
        elements:
          - env: dev
            replicaCount: "1"
          - env: staging
            replicaCount: "2"
          - env: prod
            replicaCount: "5"
  template:
    metadata:
      name: 'collaboration-{{env}}'
    spec:
      source:
        repoURL: https://github.com/example/manifests
        path: apps/collaboration
        helm:
          valueFiles:
            - 'values-{{env}}.yaml'
          parameters:
            - name: replicaCount
              value: '{{replicaCount}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'taskflow-{{env}}'
```

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: Image updater automation

Setup [argocd-image-updater](https://argocd-image-updater.readthedocs.io/) để **tự động** bump image tag khi có image mới trong registry.

Workflow mới:
1. CI build image, push tag `1.2.3`.
2. Image updater detect tag mới (theo regex).
3. Tự commit thay đổi vào manifest repo (`image.tag: 1.2.3`).
4. ArgoCD sync.

### EX-5: PR-based GitOps + sync waves

Setup workflow:
- Mọi thay đổi manifest → PR → review → merge.
- Sync waves: deploy DB trước app trước Ingress.

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "1"   # smaller = earlier
```

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Progressive delivery với Argo Rollouts

Replace `Deployment` bằng `Rollout` (Argo Rollouts) → canary deployment.

Workflow:
1. Deploy v1.1 → 10% traffic
2. Wait 5 min, check metrics (error rate < 1%, p99 < 500ms)
3. Auto-promote → 30% → 50% → 100%
4. Hoặc auto-rollback nếu metrics fail

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
spec:
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - setWeight: 30
        - pause: { duration: 5m }
        - setWeight: 50
        - pause: { duration: 5m }
        - setWeight: 100
      analysis:
        templates:
          - templateName: success-rate
        startingStep: 1
        args:
          - name: service-name
            value: collaboration
```

→ Document trong `docs/progressive-delivery.md`.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi đang viết Helm chart cho service. Đính kèm Chart.yaml + values.yaml + templates/.

Review:

1. Chart structure: có thiếu file nào không (NOTES.txt, _helpers.tpl, schema)?
2. values.yaml: có hardcode gì nên parameterize không?
3. Templates: có lỗi indentation, missing | nindent, etc?
4. Naming: dùng include "x.fullname" nhất quán?
5. Validation: có values.schema.json không? Nếu không, generate cho tôi.
6. Anti-patterns: gì sai best practice?

Output:
- Top 5 issues + fix
- Generate values.schema.json
```

---

## ✅ 7. Self-check

- [ ] Tạo được Helm chart từ đầu (Chart.yaml, values.yaml, templates).
- [ ] Multi-env override với values-{env}.yaml.
- [ ] Helm install/upgrade/rollback.
- [ ] Cài + dùng ArgoCD UI và CLI.
- [ ] Hiểu GitOps workflow + commit thay đổi → auto sync.
- [ ] Implement App-of-apps pattern.

---

## 📎 References

- 📝 [Helm docs](https://helm.sh/docs/)
- 📝 [ArgoCD docs](https://argo-cd.readthedocs.io/)
- 📝 [Argo Rollouts](https://argoproj.github.io/argo-rollouts/)
- 📝 [GitOps principles — OpenGitOps](https://opengitops.dev/)
- 📘 *GitOps and Kubernetes* — Manning
- 🎥 ["GitOps with ArgoCD"](https://www.youtube.com/results?search_query=gitops+argocd)

---

## 📝 Daily journal prompt

> Trong workflow hiện tại, deploy 1 service mới mất bao lâu? GitOps có rút ngắn không, ở bước nào?
