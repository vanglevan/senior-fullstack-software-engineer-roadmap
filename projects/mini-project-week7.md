# Mini-Project Week 7: DevOps - CI/CD Pipeline cho Recipe App

**Days**: 49-50 (cuối Phase 5)
**Effort**: ~6 hours
**Skill check**: GitHub Actions, Docker, deployment, monitoring

## 🎯 Mục tiêu

Lấy Recipe App tuần 6 (hoặc bất kỳ fullstack project nào) và setup production-grade CI/CD.

## 📋 Deliverables

1. **Multi-stage Dockerfiles** (api + ui)
2. **GitHub Actions** workflows
3. **Deploy to cloud** (Fly.io / Railway / DigitalOcean)
4. **Monitoring stack** (Prometheus + Grafana)
5. **Alerts** (1 channel Slack hoặc email)
6. **Runbook** cho top 3 alerts

## 🏗️ CI Pipeline (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  backend-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_PASSWORD: test
        ports: [5432:5432]
      redis:
        image: redis:7
        ports: [6379:6379]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 25
          cache: maven
      - name: Test
        run: cd api && mvn -B verify
      - name: Mutation test
        run: cd api && mvn -B org.pitest:pitest-maven:mutationCoverage
      - uses: actions/upload-artifact@v4
        with:
          name: pit-report
          path: api/target/pit-reports/

  frontend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: cd ui && pnpm install --frozen-lockfile
      - run: cd ui && pnpm lint
      - run: cd ui && pnpm test --coverage
      - run: cd ui && pnpm build
      - run: cd ui && npx playwright install --with-deps && pnpm test:e2e

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Trivy fs
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          severity: CRITICAL,HIGH
          exit-code: 1
      - name: gitleaks
        uses: gitleaks/gitleaks-action@v2

  build-push:
    needs: [backend-test, frontend-test, security]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build & push API
        uses: docker/build-push-action@v5
        with:
          context: ./api
          platforms: linux/amd64,linux/arm64
          push: true
          tags: |
            ghcr.io/${{ github.repository }}/api:latest
            ghcr.io/${{ github.repository }}/api:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
      - name: Build & push UI
        uses: docker/build-push-action@v5
        with:
          context: ./ui
          push: true
          tags: ghcr.io/${{ github.repository }}/ui:${{ github.sha }}

  deploy-staging:
    needs: build-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --image ghcr.io/${{ github.repository }}/api:${{ github.sha }} --config fly.staging.toml --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

## 🐳 Multi-stage Dockerfile API

```dockerfile
FROM eclipse-temurin:25-jdk-alpine AS builder
WORKDIR /build
COPY .mvn .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline -B
COPY src src
RUN ./mvnw -B package -DskipTests

FROM eclipse-temurin:25-jdk-alpine AS jre
RUN $JAVA_HOME/bin/jlink \
    --add-modules java.base,java.logging,java.sql,java.naming,java.management,java.net.http,java.security.jgss,jdk.unsupported,jdk.crypto.ec \
    --strip-debug --no-man-pages --no-header-files --compress=zip-9 \
    --output /custom-jre

FROM gcr.io/distroless/java-base-debian12:nonroot
COPY --from=jre /custom-jre /jre
COPY --from=builder /build/target/*.jar /app/app.jar
EXPOSE 8080
USER nonroot
ENTRYPOINT ["/jre/bin/java", "-XX:+UseZGC", "-jar", "/app/app.jar"]
```

## 📊 Monitoring stack (`docker-compose.monitoring.yml`)

```yaml
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./monitoring/alerts.yml:/etc/prometheus/alerts.yml
    ports: ["9090:9090"]

  grafana:
    image: grafana/grafana
    volumes:
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources
    ports: ["3001:3000"]
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin

  alertmanager:
    image: prom/alertmanager
    volumes:
      - ./monitoring/alertmanager.yml:/etc/alertmanager/alertmanager.yml
    ports: ["9093:9093"]

  loki:
    image: grafana/loki
    ports: ["3100:3100"]
```

## ✅ Acceptance criteria

- [ ] PR opens → CI runs full test suite < 10 min
- [ ] Push to main → auto-deploy staging < 15 min
- [ ] Production deploy = manual approval (workflow_dispatch hoặc environment protection rule)
- [ ] Failed deploy → automatic rollback (or manual but documented)
- [ ] Trivy scan integrated, fails on CRITICAL/HIGH
- [ ] Container images: < 200MB API, < 50MB UI
- [ ] Multi-arch (amd64 + arm64)
- [ ] Grafana dashboard imported, panels show data
- [ ] Alert fires for synthetic failure (test với chaos)
- [ ] Runbook 3 alerts written

## 🔴 Stretch

- [ ] Canary deploy (10% traffic 30min, then 100%)
- [ ] Database migration job runs separately, locks app deploy if fail
- [ ] Renovate bot enabled
- [ ] OpenTelemetry distributed tracing
- [ ] Synthetic monitoring (uptime checks)
- [ ] Cost dashboard (cloud provider API → Grafana)

## 🤖 AI Pair task

- AI generate Dockerfile từ Spring Boot project
- AI suggest Grafana dashboard JSON
- AI write Alertmanager routing config
- AI generate runbook templates from alerts

## 📤 Submission

- Public repo with workflows
- Public staging URL
- Grafana screenshot (public dashboard if anonymized)
- Demo: open PR → show CI → merge → see deploy
- 5-min screencast walkthrough
