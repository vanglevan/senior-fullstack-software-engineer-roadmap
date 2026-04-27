# Day 66 — Containers Deep Dive & Production Dockerfile

## 🎯 Mục tiêu hôm nay

- Hiểu **container internals** (namespaces, cgroups, layers).
- Build **production-grade** Dockerfile: multi-stage, distroless, < 100 MB.
- Apply best practices: caching, security scanning, SBOM.
- Test image với **Dive** + **Trivy**.

**Effective time**: 4–5h.

---

## 📚 1. Lý thuyết (60 min)

### 1.1. Container vs VM

| | VM | Container |
|---|---|---|
| Isolation | Hardware (hypervisor) | OS (namespaces + cgroups) |
| Boot time | Minutes | Milliseconds |
| Size | GBs | MBs |
| Density | 10s/host | 100s/host |
| Use | Strong isolation | Lightweight, microservices |

### 1.2. Container internals

Container = **process** với 5 namespace + cgroups + filesystem layer:

| Mechanism | What it isolates |
|---|---|
| **PID namespace** | Process IDs (PID 1 inside ≠ host PID) |
| **NET namespace** | Network interfaces, ports |
| **MNT namespace** | Mount points, filesystem |
| **UTS namespace** | Hostname |
| **IPC namespace** | Shared memory, semaphores |
| **USER namespace** | User & group IDs |
| **cgroups** | CPU, memory, IO limits |

### 1.3. Image layers

Mỗi line `RUN`, `COPY`, `ADD` tạo 1 **layer** (immutable, cached).

```dockerfile
FROM ubuntu:24.04                                  # base layer
RUN apt update && apt install -y curl              # +120MB layer
COPY app.jar /app/                                 # +50MB layer
RUN useradd appuser                                 # +1KB layer
```

**Key insight**: layer thay đổi → mọi layer **bên dưới** rebuild. → Order matters!

### 1.4. Multi-stage build

> Build trong stage có toolchain (Maven, Node), copy artifact sang stage runtime nhỏ gọn.

```dockerfile
# Stage 1: Build
FROM maven:3.9.6-eclipse-temurin-25 AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn dependency:go-offline -B               # cache deps
COPY src ./src
RUN mvn package -DskipTests -B

# Stage 2: Runtime (much smaller)
FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=builder /build/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Result: builder stage 1.2GB, runtime stage 250MB.

### 1.5. Distroless / Alpine — đi xa hơn

| Base | Size (Java app) | Pros | Cons |
|---|---|---|---|
| `eclipse-temurin:25` (full) | ~450MB | Mọi thứ available | Lớn, attack surface |
| `eclipse-temurin:25-jre` | ~250MB | Chỉ JRE | Vẫn có shell |
| `eclipse-temurin:25-jre-alpine` | ~180MB | Alpine tiny | musl libc compatibility |
| `gcr.io/distroless/java25-debian12` | ~210MB | No shell, no apt | Debug khó |
| Native image (GraalVM) | ~80MB | Tiny, fast start | Build time chậm, restrictions |

**Khuyến nghị 2026**:
- Spring Boot truyền thống → `eclipse-temurin:25-jre`
- High-density / serverless → distroless
- Sub-second cold start → GraalVM native

### 1.6. Build best practices checklist

- [ ] Multi-stage build
- [ ] `.dockerignore` (exclude `.git`, `target/`, `node_modules`, ...)
- [ ] Pin base image (no `latest`)
- [ ] Order layers from least → most changing
- [ ] Run as **non-root** user
- [ ] Use `EXPOSE` (documentation, no real effect)
- [ ] Set `WORKDIR` (absolute path)
- [ ] Use `COPY` not `ADD` (unless extracting tar)
- [ ] No secrets in image (env vars at runtime)
- [ ] Health check: `HEALTHCHECK` or via orchestrator
- [ ] Minimal layers (combine `RUN` with `&&`)

---

## 🧪 2. Code-along (90 min): Production Spring Boot Dockerfile

### Step 1: Naive version (bad)

```dockerfile
FROM eclipse-temurin:25
WORKDIR /app
COPY . .
RUN ./mvnw package
EXPOSE 8080
CMD ["java", "-jar", "target/app.jar"]
```

❌ Problems: image > 1GB, every code change rebuild deps, runs as root, slow.

### Step 2: Multi-stage with cache

```dockerfile
# syntax=docker/dockerfile:1.7

# ============ Stage 1: Dependencies (rarely changes) ============
FROM maven:3.9.6-eclipse-temurin-25 AS deps
WORKDIR /build
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 \
    mvn dependency:go-offline -B

# ============ Stage 2: Build ============
FROM deps AS build
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 \
    mvn package -DskipTests -B && \
    java -Djarmode=layertools -jar target/*.jar extract --destination target/extracted

# ============ Stage 3: Runtime ============
FROM eclipse-temurin:25-jre AS runtime

# Create non-root user
RUN groupadd --system --gid 1001 spring && \
    useradd --system --uid 1001 --gid spring spring

WORKDIR /app

# Copy layers separately (Spring Boot layered jar)
COPY --from=build --chown=spring:spring /build/target/extracted/dependencies/ ./
COPY --from=build --chown=spring:spring /build/target/extracted/spring-boot-loader/ ./
COPY --from=build --chown=spring:spring /build/target/extracted/snapshot-dependencies/ ./
COPY --from=build --chown=spring:spring /build/target/extracted/application/ ./

USER spring
EXPOSE 8080

# JVM tuning for containers (Java 17+ auto-detect cgroups)
ENV JAVA_TOOL_OPTIONS="\
    -XX:MaxRAMPercentage=75.0 \
    -XX:+UseG1GC \
    -XX:+ExitOnOutOfMemoryError \
    -Djava.security.egd=file:/dev/./urandom"

HEALTHCHECK --interval=30s --timeout=3s --start-period=40s \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

### Step 3: `.dockerignore`

```
.git/
.gitignore
.idea/
.vscode/
target/
*.iml
*.log
.env
docker-compose*.yml
README.md
docs/
node_modules/
```

### Step 4: Build with BuildKit

```bash
# Enable BuildKit (default Docker 23+)
DOCKER_BUILDKIT=1 docker build -t taskflow/collaboration:1.0.0 .

# With multi-arch
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t taskflow/collaboration:1.0.0 \
  --push .

# Test
docker run --rm -p 8080:8080 taskflow/collaboration:1.0.0
```

### Step 5: Image analysis với Dive

```bash
# Install: https://github.com/wagoodman/dive
brew install dive

dive taskflow/collaboration:1.0.0
```

→ Thấy mỗi layer wasted bytes ở đâu, file nào nặng nhất.

### Step 6: Vulnerability scan với Trivy

```bash
# Install
brew install trivy

# Scan image
trivy image taskflow/collaboration:1.0.0 --severity HIGH,CRITICAL

# Generate SBOM (Software Bill of Materials)
trivy image --format cyclonedx --output sbom.json taskflow/collaboration:1.0.0
```

→ Trivy list CVEs với fix version. Update base image / dependency theo recommend.

### Step 7: GitHub Actions integration

```yaml
# .github/workflows/docker.yml
name: Docker build & scan
on:
  push:
    branches: [main]
    tags: [v*]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}/collaboration
          tags: |
            type=sha
            type=ref,event=branch
            type=semver,pattern={{version}}

      - uses: docker/build-push-action@v5
        with:
          context: ./services/collaboration
          push: true
          platforms: linux/amd64,linux/arm64
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Trivy scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ghcr.io/${{ github.repository }}/collaboration:${{ github.sha }}
          format: sarif
          output: trivy-results.sarif
          severity: CRITICAL,HIGH

      - uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: trivy-results.sarif
```

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Reduce image size

Take naive Dockerfile (Step 1), refactor xuống < 250MB. Document từng thay đổi và bytes saved.

### EX-2: Run as non-root + read-only filesystem

Setup container chạy:
- User non-root
- Filesystem read-only (`docker run --read-only`)
- Tmpfs cho `/tmp`

Verify app vẫn chạy được. Fix issue nếu có (e.g., Spring tạo `/tmp/tomcat`).

### EX-3: Distroless variant

Tạo variant `Dockerfile.distroless` dùng `gcr.io/distroless/java25-debian12`. Compare size + cold start time.

---

## 🟡 4. Bài tập trung bình (75 min)

### EX-4: GraalVM Native Image

Build native image cho 1 service (chọn service nhỏ nhất):

```bash
# Add native profile vào pom.xml
./mvnw -Pnative native:compile

# Build container
docker build -f Dockerfile.native -t taskflow/identity:native .
```

Compare:
- Image size
- Memory footprint (RSS) khi chạy
- Cold start time
- Throughput (k6 1 phút)

→ Document trade-offs trong `docs/native-vs-jvm.md`.

### EX-5: Multi-arch + manifest

Build images cho `amd64` + `arm64` (Apple Silicon, AWS Graviton):

```bash
docker buildx create --use --name multi-builder
docker buildx build --platform linux/amd64,linux/arm64 \
  -t myreg/myapp:1.0 --push .
```

Verify với `docker manifest inspect`.

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Container security hardening

Apply **all** following security controls cho 1 service:

1. **No root** — `USER 1001:1001`
2. **Read-only rootfs** — `--read-only`
3. **Drop capabilities** — `--cap-drop=ALL`
4. **No new privileges** — `--security-opt=no-new-privileges`
5. **Seccomp profile** — `--security-opt seccomp=default.json`
6. **AppArmor** profile (Linux)
7. **Memory limit** — `--memory=512m`
8. **CPU limit** — `--cpus=1.0`
9. **Health check** in Dockerfile
10. **Signed image** với cosign

```bash
# Sign
cosign generate-key-pair
cosign sign --key cosign.key ghcr.io/myrepo/myimage:1.0

# Verify
cosign verify --key cosign.pub ghcr.io/myrepo/myimage:1.0
```

→ Document trong `docs/container-security.md`.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Đính kèm Dockerfile hiện tại của tôi:

[paste]

Review về:

1. Caching: layer order có optimal không? Đổi 1 file source có rebuild deps không?
2. Security: chạy root? secrets? không cần thiết package nào trong image?
3. Size: có thể giảm bao nhiêu? Cụ thể bằng cách nào?
4. Performance: JVM options có tối ưu cho container không? Healthcheck?
5. Reproducibility: pin version đầy đủ chưa?

Output: rewrite Dockerfile + giải thích từng thay đổi (không quá 100 dòng tổng).
```

---

## ✅ 7. Self-check

- [ ] Hiểu container internals (namespaces, cgroups, layers).
- [ ] Build được multi-stage Dockerfile cho Spring Boot.
- [ ] Image < 300MB cho Spring Boot service.
- [ ] Run as non-root + read-only.
- [ ] Trivy scan + fix critical CVEs.
- [ ] CI build & push image với GitHub Actions.

---

## 📎 References

- 📘 *Docker in Action* (2nd Ed.) — Jeff Nickoloff
- 📝 [Spring Boot — Container images](https://docs.spring.io/spring-boot/reference/packaging/container-images/index.html)
- 📝 [Distroless images](https://github.com/GoogleContainerTools/distroless)
- 📝 [OWASP Docker Security cheatsheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- 📝 [Trivy docs](https://aquasecurity.github.io/trivy/)
- 🎥 ["Container Security Checklist"](https://www.youtube.com/results?search_query=container+security+checklist)

---

## 📝 Daily journal prompt

> Image hiện tại trong project đang bao nhiêu MB? Bao nhiêu CVE? Plan reduce 50% size + 100% CVE high/critical?
