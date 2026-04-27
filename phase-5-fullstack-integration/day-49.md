# Day 49 — GitHub Actions CI/CD Pipeline

## 🎯 Mục tiêu hôm nay

- Setup full pipeline cho TaskFlow: lint → test → build → scan → publish image → deploy
- Matrix builds (Java, Node)
- Cache strategies (Maven, pnpm, Docker layer)
- Reusable workflows + composite actions
- Secrets management (GH Secrets, OIDC để auth cloud)
- Branch protection + required checks

**Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (45 min)

### CI vs CD

```
CI  (Continuous Integration)   ← every PR/push: build + test + scan
CD  (Continuous Delivery)      ← every main merge: ready-to-deploy artifact (manual approval)
CD  (Continuous Deployment)    ← every main merge: auto-deploy to prod
```

TaskFlow approach: **CI mọi PR**, **CD auto** lên `dev` env, **manual approve** lên `staging` và `prod`.

### Workflow anatomy

```yaml
on:           # triggers
jobs:         # runs in parallel by default
  job1:
    runs-on:  # runner
    steps:    # sequential
      - name: ...
        uses: ...    # action từ marketplace
        with: ...
        run: ...     # shell command
```

---

## 🧪 Code-along: CI workflow (90 min)

### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read
  pull-requests: write
  checks: write

jobs:

  # ─────────── Backend ───────────
  backend-test:
    name: Backend — test & build
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17-alpine
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports: ['5432:5432']
        options: >-
          --health-cmd "pg_isready"
          --health-interval 5s
          --health-timeout 3s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4

      - name: Setup JDK 25
        uses: actions/setup-java@v4
        with:
          java-version: '25'
          distribution: temurin
          cache: maven

      - name: Verify Maven wrapper
        working-directory: backend
        run: ./mvnw --version

      - name: Lint (Checkstyle)
        working-directory: backend
        run: ./mvnw checkstyle:check

      - name: Test
        working-directory: backend
        env:
          SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/test
          SPRING_DATASOURCE_USERNAME: postgres
          SPRING_DATASOURCE_PASSWORD: test
        run: ./mvnw verify -B

      - name: Upload test report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: backend-surefire
          path: backend/target/surefire-reports/

      - name: Publish test results to PR
        if: always()
        uses: dorny/test-reporter@v1
        with:
          name: Backend Tests
          path: backend/target/surefire-reports/*.xml
          reporter: java-junit

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          files: backend/target/site/jacoco/jacoco.xml
          flags: backend

  # ─────────── Frontend ───────────
  frontend-test:
    name: Frontend — test & build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4
        with: { version: 9 }

      - name: Setup Node 22
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: pnpm
          cache-dependency-path: frontend/pnpm-lock.yaml

      - working-directory: frontend
        run: pnpm install --frozen-lockfile

      - name: Lint
        working-directory: frontend
        run: pnpm lint

      - name: Type check
        working-directory: frontend
        run: pnpm tsc --noEmit

      - name: Unit tests
        working-directory: frontend
        run: pnpm test --reporter=junit --reporter=default

      - name: Build production bundle
        working-directory: frontend
        run: pnpm build

      - name: Bundle size check
        working-directory: frontend
        run: |
          MAX_SIZE_KB=500
          MAIN_KB=$(du -k dist/taskflow-web/browser/main*.js | cut -f1)
          echo "main.js = ${MAIN_KB}KB (limit ${MAX_SIZE_KB}KB)"
          [ "$MAIN_KB" -le "$MAX_SIZE_KB" ] || exit 1

  # ─────────── E2E ───────────
  e2e:
    name: E2E (Playwright)
    needs: [backend-test, frontend-test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Start full stack
        run: |
          cp .env.example .env
          docker compose up -d --wait

      - uses: actions/setup-node@v4
        with: { node-version: '22' }

      - working-directory: e2e
        run: |
          npm install
          npx playwright install --with-deps chromium

      - working-directory: e2e
        run: npx playwright test --reporter=html,junit

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: e2e/playwright-report/

  # ─────────── Security ───────────
  security:
    name: Security scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Trivy filesystem scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          scan-ref: '.'
          severity: HIGH,CRITICAL
          exit-code: 1
          ignore-unfixed: true

      - name: Gitleaks (secret scanning)
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: SAST (Semgrep)
        uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/owasp-top-ten
            p/java
            p/typescript
```

---

## 🧪 Code-along: CD workflow (60 min)

### `.github/workflows/cd.yml`

```yaml
name: CD

on:
  push:
    branches: [main]
    tags: ['v*.*.*']

permissions:
  contents: read
  packages: write
  id-token: write       # for OIDC

env:
  REGISTRY: ghcr.io
  IMAGE_API: ${{ github.repository }}/api
  IMAGE_WEB: ${{ github.repository }}/web

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    outputs:
      api-image: ${{ steps.meta-api.outputs.tags }}
      web-image: ${{ steps.meta-web.outputs.tags }}
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Meta API
        id: meta-api
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_API }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,format=short

      - name: Build & push API
        uses: docker/build-push-action@v5
        with:
          context: backend
          push: true
          tags: ${{ steps.meta-api.outputs.tags }}
          labels: ${{ steps.meta-api.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64

      - name: Meta Web
        id: meta-web
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_WEB }}
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=sha,format=short

      - name: Build & push Web
        uses: docker/build-push-action@v5
        with:
          context: frontend
          push: true
          tags: ${{ steps.meta-web.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Sign images with cosign
        uses: sigstore/cosign-installer@v3
      - run: |
          cosign sign --yes ${{ steps.meta-api.outputs.tags }}
          cosign sign --yes ${{ steps.meta-web.outputs.tags }}

  deploy-dev:
    needs: build-and-push
    runs-on: ubuntu-latest
    environment:
      name: dev
      url: https://dev.taskflow.app
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gh-actions-deploy
          aws-region: ap-southeast-1

      - name: Update ECS service
        run: |
          aws ecs update-service \
            --cluster taskflow-dev \
            --service api \
            --force-new-deployment

  deploy-staging:
    needs: deploy-dev
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.taskflow.app
    steps:
      - run: echo "Deploying to staging (manual approval gate)"

  deploy-prod:
    needs: deploy-staging
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://taskflow.app
    steps:
      - run: echo "Deploying to production"
```

> 💡 GitHub **Environments** (Settings → Environments) cho phép set required reviewers, secrets riêng từng env, deployment branches.

---

## 🧪 Reusable workflow + composite action (30 min)

### Reusable: `.github/workflows/_test-backend.yml`

```yaml
on:
  workflow_call:
    inputs:
      java-version:
        type: string
        default: '25'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: ${{ inputs.java-version }}
          distribution: temurin
      - run: ./mvnw verify
```

Caller:
```yaml
jobs:
  matrix:
    strategy:
      matrix:
        java: ['25', '21']
    uses: ./.github/workflows/_test-backend.yml
    with:
      java-version: ${{ matrix.java }}
```

---

## 🟢 Bài tập cơ bản (45 min)

1. Tạo PR với failing test → verify check fails, không thể merge.
2. Fix test → verify check passes.
3. Tag `v0.1.0` → verify CD pipeline triggered, deploy to staging.

## 🟡 Bài tập trung bình (60 min)

**Branch protection rules** cho `main`:
- Require PR reviews (1 approver minimum)
- Require status checks: `backend-test`, `frontend-test`, `e2e`, `security`
- Dismiss stale approvals when new commits pushed
- Require linear history (no merge commits)
- Require signed commits

Test bằng cách push thẳng vào main → expect rejected.

## 🔴 Bài tập nâng cao (90 min)

**Multi-arch image với QEMU**:
- Build Docker image cho cả `linux/amd64` và `linux/arm64` (cho Raspberry Pi, Apple Silicon, AWS Graviton)
- Use `docker/setup-qemu-action`
- Verify: `docker manifest inspect ghcr.io/.../api:latest` thấy 2 platforms

**Bonus**: Add SBOM (Software Bill of Materials) generation:
```yaml
- name: Generate SBOM
  uses: anchore/sbom-action@v0
  with:
    image: ${{ steps.meta-api.outputs.tags }}
    format: spdx-json
    output-file: sbom.spdx.json
```

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt constraint-stacked**:
> "Tôi cần optimize CI workflow để giảm thời gian từ 12 min xuống dưới 5 min. Constraints:
> - Không skip tests
> - Vẫn run trên ubuntu-latest free tier
> - Cache size < 500MB
> - Coverage report vẫn đầy đủ
>
> Đề xuất 5 optimizations theo thứ tự impact giảm dần. Cho mỗi cái: change cụ thể, time saved estimate, risk."

Apply top 3 optimizations, đo lại thời gian, commit kết quả.

---

## ✅ Self-check

- [ ] PR check fail → block merge
- [ ] CI < 10 phút từ push tới green
- [ ] Cache hit rate Maven/pnpm > 80%
- [ ] Secrets không xuất hiện trong logs
- [ ] Image push lên GHCR với tag hợp lý (sha + branch + semver)
- [ ] Deploy dev tự động, staging/prod cần approval

## 📎 References

- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [Docker GitHub Actions](https://docs.docker.com/build/ci/github-actions/)
- [OIDC with Cloud Providers](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
- [Reusable Workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)

## 📝 Daily journal

> Pipeline lý tưởng: code commit → < 10 phút → ready to deploy. List bottlenecks hiện tại của bạn (test slow, build slow, image upload slow...) và 1 plan cải thiện cho mỗi cái.
