# Day 47 — Docker Multi-Stage Builds

## 🎯 Mục tiêu hôm nay

- Hiểu Docker layers, cache, image size optimization
- Multi-stage Dockerfile cho Spring Boot (JLink + AOT)
- Multi-stage Dockerfile cho Angular SSR
- Distroless / Alpine base images — trade-offs
- Security: non-root user, minimal attack surface
- Image scanning (Trivy)

**Time budget**: 4-5 giờ

---

## 📚 Lý thuyết (30 min)

### Image size matters

| Image | Size | Cold start | Security surface |
|---|---|---|---|
| `eclipse-temurin:25` | ~450MB | Slow | Big (full JDK) |
| `eclipse-temurin:25-jre` | ~250MB | Medium | Medium |
| Custom JRE (jlink) | ~80-120MB | Fast | Small |
| `gcr.io/distroless/java25` | ~180MB | Fast | Minimal |
| Native image (GraalVM) | ~80MB | < 100ms | Minimal |

**Rule**: production = JLink custom JRE OR distroless OR native image. Tránh full JDK.

### Layer caching strategy

Docker cache mỗi instruction. Đặt **stable** instructions trước, **volatile** sau:

```
GOOD                          BAD
─────────────────────────     ─────────────────────────
COPY pom.xml ./               COPY . ./        ← thay đổi 1 line code = redownload all deps
RUN mvn dependency:go-offline RUN mvn package
COPY src ./src
RUN mvn package
```

---

## 🧪 Code-along: Spring Boot Multi-stage Dockerfile (60 min)

### Strategy 1: Layered JAR (Spring Boot khuyến nghị)

```dockerfile
# syntax=docker/dockerfile:1.7

# ────── Stage 1: Build ──────
FROM eclipse-temurin:25-jdk-alpine AS build
WORKDIR /app

# Cache deps layer
COPY pom.xml ./
COPY .mvn .mvn
COPY mvnw ./
RUN --mount=type=cache,target=/root/.m2 \
    ./mvnw dependency:go-offline -B

# Build
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 \
    ./mvnw package -DskipTests -B

# Extract layers từ Spring Boot fat JAR
RUN java -Djarmode=tools -jar target/*.jar extract --layers --launcher

# ────── Stage 2: Runtime ──────
FROM eclipse-temurin:25-jre-alpine

# Security: non-root user
RUN addgroup -S app && adduser -S app -G app
USER app
WORKDIR /app

# Copy by layer (mỗi layer cache độc lập)
COPY --from=build --chown=app:app /app/target/*/dependencies/ ./
COPY --from=build --chown=app:app /app/target/*/spring-boot-loader/ ./
COPY --from=build --chown=app:app /app/target/*/snapshot-dependencies/ ./
COPY --from=build --chown=app:app /app/target/*/application/ ./

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s \
  CMD wget -q -O- http://localhost:8080/actuator/health || exit 1

ENV JAVA_OPTS="-XX:+UseG1GC -XX:MaxRAMPercentage=75"
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS org.springframework.boot.loader.launch.JarLauncher"]
```

**Tại sao 4 COPY riêng?**
- `dependencies/` ít đổi → cache lâu
- `application/` đổi mỗi build → invalidate cuối cùng
- Push image lên registry: chỉ upload layer thay đổi (vài MB thay vì 200MB)

### Strategy 2: JLink custom JRE (size tối ưu)

```dockerfile
FROM eclipse-temurin:25-jdk-alpine AS jlink

RUN $JAVA_HOME/bin/jlink \
    --module-path "$JAVA_HOME/jmods" \
    --add-modules java.base,java.logging,java.net.http,java.sql,java.naming,\
java.management,java.security.jgss,java.instrument,jdk.crypto.ec,jdk.unsupported \
    --strip-debug --no-man-pages --no-header-files --compress=2 \
    --output /custom-jre

FROM alpine:3.20
RUN apk add --no-cache libstdc++ \
    && addgroup -S app && adduser -S app -G app
COPY --from=jlink /custom-jre /opt/jre
ENV PATH="/opt/jre/bin:$PATH"
USER app
WORKDIR /app

COPY --from=build --chown=app:app /app/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

→ Image ~100MB.

### Strategy 3: Distroless

```dockerfile
FROM gcr.io/distroless/java25-debian12:nonroot
COPY --from=build /app/target/*.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

Distroless: **không có shell**, không có package manager. Tốt cho security, nhưng debug khó (không `kubectl exec`).

### Strategy 4: GraalVM Native Image

```dockerfile
FROM ghcr.io/graalvm/native-image-community:25 AS native
WORKDIR /app
COPY pom.xml mvnw ./
COPY .mvn .mvn
COPY src ./src
RUN ./mvnw -Pnative native:compile -DskipTests

FROM gcr.io/distroless/base-debian12
COPY --from=native /app/target/taskflow-api /app
ENTRYPOINT ["/app"]
```

→ Cold start ~50-100ms (vs 3-5s JVM), image ~80MB. Nhưng build chậm (~5 min) và một số lib không tương thích.

---

## 🧪 Code-along: Angular SSR Multi-stage (45 min)

```dockerfile
# syntax=docker/dockerfile:1.7

# ────── Stage 1: Build ──────
FROM node:22-alpine AS build
WORKDIR /app

RUN npm install -g pnpm@9
COPY package.json pnpm-lock.yaml ./
RUN --mount=type=cache,target=/root/.local/share/pnpm/store \
    pnpm install --frozen-lockfile

COPY . .
RUN pnpm run build

# ────── Stage 2: Runtime ──────
FROM node:22-alpine AS runtime
RUN addgroup -S app && adduser -S app -G app
USER app
WORKDIR /app

COPY --from=build --chown=app:app /app/dist ./dist
COPY --from=build --chown=app:app /app/package.json ./

# Chỉ install production deps
RUN npm install --omit=dev --no-package-lock

EXPOSE 4000
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -q -O- http://localhost:4000/health || exit 1

ENV NODE_ENV=production
CMD ["node", "dist/taskflow-web/server/server.mjs"]
```

### Static-only Angular (no SSR) → nginx

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
RUN corepack enable
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM nginx:1.27-alpine
COPY --from=build /app/dist/taskflow-web/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

`nginx.conf`:
```nginx
server {
  listen 80;
  root /usr/share/nginx/html;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;
  }

  # Cache static assets
  location ~* \.(js|css|png|jpg|svg|woff2)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
  }

  # Gzip
  gzip on;
  gzip_types text/css application/javascript application/json image/svg+xml;
}
```

---

## 🧪 .dockerignore — đừng quên (15 min)

```
# Build artifacts
target/
node_modules/
dist/
.gradle/
build/

# IDE
.idea/
.vscode/
*.iml

# OS
.DS_Store

# Git
.git/
.gitignore

# Env files (NEVER ship!)
.env
.env.*

# Logs
*.log
logs/

# Docker / compose
Dockerfile*
docker-compose*.yml
```

→ Build context giảm từ vài GB còn vài MB → build nhanh hơn, khỏi accidentally ship `.env`.

---

## 🟢 Bài tập cơ bản (45 min)

1. Build image với 3 strategies (layered JAR, JLink, distroless) → so sánh size + cold start.
2. Đo cache hit: change 1 line code → rebuild → đo lại từng layer (`docker history`).
3. `docker images` → xác nhận image < 200MB cho Spring Boot, < 100MB cho Angular static.

## 🟡 Bài tập trung bình (60 min)

**Image scanning với Trivy**:
```bash
trivy image taskflow-api:latest --severity HIGH,CRITICAL
trivy fs --scanners vuln,secret,config .
```

Fix các CVE high → upgrade base image hoặc deps. Document trong `SECURITY.md`.

## 🔴 Bài tập nâng cao (90 min)

**Build native image GraalVM cho TaskFlow API**:
- Setup `pom.xml` profile `native`
- Add reflection hints cho Jackson, Hibernate
- Build → đo cold start, RSS memory
- So sánh với JVM version (cold start, peak QPS, memory)
- Document trong `docs/native-image.md` khi nào dùng (Lambda, scale-to-zero) và khi nào không (lib dynamic, build time chậm)

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt diff-only**:
> "Đây là Dockerfile hiện tại của tôi (paste). Tối ưu nó để:
> 1. Image size giảm > 50%
> 2. Build cache hit > 80% khi chỉ change source code
> 3. Run as non-root
> 4. HEALTHCHECK đúng cú pháp
>
> Output: chỉ diff, không viết lại toàn bộ file. Giải thích từng change."

Sau đó áp dụng và verify benchmark.

---

## ✅ Self-check

- [ ] Hiểu vì sao multi-stage giảm image size đáng kể
- [ ] Order layers tối ưu cho cache (deps trước, code sau)
- [ ] Run as non-root user
- [ ] HEALTHCHECK present và work với orchestrator
- [ ] `.dockerignore` đầy đủ
- [ ] Image qua Trivy scan không có CRITICAL vulnerabilities

## 📎 References

- [Docker Best Practices for Java](https://docs.docker.com/language/java/build-images/)
- [Spring Boot Layered JAR Docs](https://docs.spring.io/spring-boot/reference/packaging/efficient.html)
- [Distroless Images](https://github.com/GoogleContainerTools/distroless)
- [Trivy Documentation](https://aquasecurity.github.io/trivy/)
- [Angular SSR Deployment](https://angular.dev/guide/ssr)

## 📝 Daily journal

> So sánh 4 image strategies (full JDK, JRE, JLink, distroless, native) trên 5 dimensions: size, cold start, memory, debug DX, lib compatibility. Strategy nào bạn chọn cho TaskFlow production và tại sao?
