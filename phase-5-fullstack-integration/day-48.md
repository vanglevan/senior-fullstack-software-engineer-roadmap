# Day 48 — Docker Compose for Local Stack

## 🎯 Mục tiêu hôm nay

- Compose toàn bộ stack TaskFlow chạy `docker compose up`: Postgres, Redis, MinIO, API, Web, nginx, MailHog, prometheus, grafana
- Profiles, networks, volumes, healthchecks, depends_on conditions
- Override files (`docker-compose.override.yml`) cho dev / prod / test
- Compose Watch (mới ở Compose v2.22+) — hot reload trong container
- Dev experience: 1 command ramp up cho new dev

**Time budget**: 4-5 giờ

---

## 📚 Lý thuyết (30 min)

### File hierarchy

```
docker-compose.yml          ← base (commit)
docker-compose.override.yml  ← local dev tweaks (auto-loaded, có thể commit)
docker-compose.prod.yml      ← prod deployment
docker-compose.test.yml      ← integration test (Testcontainers thay thế)
.env                         ← secrets (NEVER commit)
.env.example                 ← template (commit)
```

Run: `docker compose -f base.yml -f prod.yml up`

### Healthcheck > depends_on

```yaml
api:
  depends_on:
    postgres:
      condition: service_healthy   # đợi healthcheck pass
    redis:
      condition: service_started   # chỉ đợi container start (default)
```

Without `condition`, `depends_on` chỉ đảm bảo **start order**, không đảm bảo service **ready**.

---

## 🧪 Code-along: Full TaskFlow stack (90 min)

### `docker-compose.yml` (base)

```yaml
# docker-compose.yml
name: taskflow

services:

  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: ${DB_USER:-taskflow}
      POSTGRES_PASSWORD: ${DB_PASSWORD:?required}
      POSTGRES_DB: ${DB_NAME:-taskflow}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks: [backend]
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD:?required} --appendonly yes
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks: [backend]
    restart: unless-stopped

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: ${MINIO_USER:-minioadmin}
      MINIO_ROOT_PASSWORD: ${MINIO_PASSWORD:?required}
    volumes:
      - minio_data:/data
    healthcheck:
      test: ["CMD", "mc", "ready", "local"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks: [backend]
    restart: unless-stopped

  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILE:-dev}
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: ${DB_NAME:-taskflow}
      DB_USER: ${DB_USER:-taskflow}
      DB_PASSWORD: ${DB_PASSWORD}
      REDIS_HOST: redis
      REDIS_PASSWORD: ${REDIS_PASSWORD}
      MINIO_ENDPOINT: http://minio:9000
      MINIO_ACCESS_KEY: ${MINIO_USER:-minioadmin}
      MINIO_SECRET_KEY: ${MINIO_PASSWORD}
      JWT_SECRET: ${JWT_SECRET:?required}
      MAIL_HOST: mailhog
      MAIL_PORT: 1025
    depends_on:
      postgres: { condition: service_healthy }
      redis:    { condition: service_healthy }
      minio:    { condition: service_healthy }
    healthcheck:
      test: ["CMD", "wget", "-q", "-O-", "http://localhost:8080/actuator/health"]
      interval: 10s
      start_period: 30s
      retries: 5
    networks: [backend, frontend]
    restart: unless-stopped

  web:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    environment:
      API_BASE_URL: http://api:8080
    depends_on:
      api: { condition: service_healthy }
    networks: [frontend]
    restart: unless-stopped

  nginx:
    image: nginx:1.27-alpine
    ports:
      - "${HTTP_PORT:-80}:80"
      - "${HTTPS_PORT:-443}:443"
    volumes:
      - ./docker/nginx/conf.d:/etc/nginx/conf.d:ro
      - ./docker/nginx/certs:/etc/nginx/certs:ro
    depends_on:
      - api
      - web
    networks: [frontend]
    restart: unless-stopped

  mailhog:
    image: mailhog/mailhog:latest
    profiles: [dev]    # chỉ start với --profile dev
    networks: [backend]

  prometheus:
    image: prom/prometheus:latest
    profiles: [observability]
    volumes:
      - ./docker/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    networks: [backend]

  grafana:
    image: grafana/grafana:latest
    profiles: [observability]
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:-admin}
    volumes:
      - grafana_data:/var/lib/grafana
      - ./docker/grafana/provisioning:/etc/grafana/provisioning:ro
    depends_on: [prometheus]
    networks: [backend]

volumes:
  postgres_data:
  redis_data:
  minio_data:
  prometheus_data:
  grafana_data:

networks:
  backend:
  frontend:
```

### `.env.example`

```bash
# Database
DB_USER=taskflow
DB_PASSWORD=changeme_strong_password
DB_NAME=taskflow

# Redis
REDIS_PASSWORD=changeme_redis_password

# MinIO
MINIO_USER=minioadmin
MINIO_PASSWORD=changeme_minio_password

# JWT
JWT_SECRET=changeme_at_least_32_chars_long_secret_key

# Profiles
SPRING_PROFILE=dev

# Ports
HTTP_PORT=80
HTTPS_PORT=443

# Grafana
GRAFANA_PASSWORD=admin
```

### `docker-compose.override.yml` (dev)

```yaml
services:
  api:
    ports:
      - "8080:8080"     # expose direct
      - "5005:5005"     # debug
    environment:
      JAVA_OPTS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
    volumes:
      - ./backend/src:/app/src:ro    # cần Compose Watch (xem dưới)
    develop:
      watch:
        - action: rebuild
          path: ./backend/src/main/java
        - action: sync
          path: ./backend/src/main/resources
          target: /app/BOOT-INF/classes

  web:
    ports:
      - "4200:4200"
    command: pnpm start --host 0.0.0.0
    volumes:
      - ./frontend/src:/app/src:ro
    develop:
      watch:
        - action: sync
          path: ./frontend/src
          target: /app/src

  postgres:
    ports:
      - "5432:5432"

  redis:
    ports:
      - "6379:6379"

  minio:
    ports:
      - "9000:9000"
      - "9001:9001"
```

### `docker-compose.prod.yml`

```yaml
services:
  api:
    image: ghcr.io/yourorg/taskflow-api:${TAG:-latest}
    deploy:
      resources:
        limits: { memory: 1G, cpus: '1.0' }
        reservations: { memory: 512M }
      restart_policy: { condition: on-failure, max_attempts: 3 }
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }
  web:
    image: ghcr.io/yourorg/taskflow-web:${TAG:-latest}
    deploy:
      resources:
        limits: { memory: 256M, cpus: '0.5' }
```

---

## 🧪 Compose Watch — hot reload (30 min)

```bash
# Compose v2.22+
docker compose up --watch
```

Khi `develop.watch` được set, Compose theo dõi file changes → tự động sync vào container hoặc rebuild. Thay thế cho `bind mount + nodemon` cũ.

**Sync** (instant):
```yaml
develop:
  watch:
    - action: sync
      path: ./src
      target: /app/src
```

**Rebuild** (lâu hơn nhưng cần khi dependencies đổi):
```yaml
- action: rebuild
  path: ./pom.xml      # khi pom đổi → rebuild image
```

---

## 🧪 nginx reverse proxy (30 min)

`docker/nginx/conf.d/default.conf`:

```nginx
upstream api { server api:8080; }
upstream web { server web:4000; }

server {
  listen 80;
  server_name localhost taskflow.local;

  # Frontend
  location / {
    proxy_pass http://web;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  # Backend API
  location /api/ {
    proxy_pass http://api;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_read_timeout 300s;
  }

  # WebSocket
  location /ws {
    proxy_pass http://api;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 86400s;
  }

  # MinIO console (dev only)
  location /minio/ {
    proxy_pass http://minio:9001/;
  }
}
```

---

## 🟢 Bài tập cơ bản (45 min)

1. `cp .env.example .env`, fill secrets, `docker compose up -d`. Verify all services healthy với `docker compose ps`.
2. `curl http://localhost/api/actuator/health` → 200, `curl http://localhost/` → Angular app loads.
3. `docker compose logs -f api` → đọc logs, gửi 1 request, thấy log xuất hiện.
4. `docker compose down -v` → cleanup volumes.

## 🟡 Bài tập trung bình (60 min)

**Multi-environment**:
- `docker compose --profile observability up` → khởi động cả Prometheus + Grafana
- Configure Prometheus scrape `/actuator/prometheus`
- Import Spring Boot Grafana dashboard ID `12900`
- Verify metrics flow: API → Micrometer → Prometheus → Grafana

## 🔴 Bài tập nâng cao (90 min)

**Smoke test script** chạy sau `docker compose up`:
- Bash script đợi `nginx` ready (curl /health)
- Run Postman collection (newman) qua nginx
- Run Playwright E2E suite từ host
- Output JUnit XML → CI có thể consume
- Tổng < 2 phút

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt plan-first**:
> "Tôi muốn convert TaskFlow stack từ docker-compose sang **Kubernetes manifests** (Deployment, Service, Ingress, ConfigMap, Secret, PVC). Trước khi viết YAML:
> 1. List ra mapping concepts (compose service → K8s Deployment, networks → Service, volumes → PVC, etc)
> 2. Identify gaps cần thêm (HPA, PDB, NetworkPolicy)
> 3. Đề xuất tools: kompose convert, Helm chart, Kustomize?
>
> KHÔNG viết YAML, chỉ plan."

Review plan, decide approach, then ask AI to generate manifests step by step.

---

## ✅ Self-check

- [ ] `docker compose up` từ clone → working stack < 5 phút
- [ ] Healthchecks đúng → service ready trước khi dependent service start
- [ ] `.env` không commit, `.env.example` commit
- [ ] Profiles tách dev-only services (mailhog, observability)
- [ ] Compose Watch hot reload work cho cả BE và FE
- [ ] nginx route đúng cho `/`, `/api/`, `/ws`

## 📎 References

- [Docker Compose File Reference](https://docs.docker.com/compose/compose-file/)
- [Compose Watch](https://docs.docker.com/compose/file-watch/)
- [Compose Profiles](https://docs.docker.com/compose/profiles/)
- [12-Factor App](https://12factor.net/)

## 📝 Daily journal

> Compose stack hôm nay có thể replicate được production không? List 3 thứ thiếu (TLS, secrets management, scaling, observability...) và giải pháp tương ứng (cert-manager, Vault, K8s, OpenTelemetry...).
