# Day 41 — Project Structure: Monorepo vs Polyrepo

## 🎯 Mục tiêu hôm nay

- Hiểu trade-off giữa **monorepo** (Nx) và **polyrepo** cho fullstack project
- Setup Nx workspace chứa Angular 21 + Spring Boot 4 (hybrid approach)
- Áp dụng **shared types** giữa BE và FE qua OpenAPI codegen
- Build dependency graph rõ ràng, có thể CI parallel

**Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Polyrepo

**Cấu trúc**: `frontend-app` repo + `backend-api` repo riêng biệt.

**Pros:**
- Đơn giản, mỗi team độc lập
- CI nhanh (chỉ build phần thay đổi)
- Tách quyền truy cập dễ
- Tooling không phức tạp

**Cons:**
- **Type drift**: BE đổi DTO, FE không biết → bug runtime
- Khó coordinate breaking changes
- Setup môi trường dev mới: clone 2 repo, sync version
- Code chia sẻ phải tách package (npm publish, version bump…)

### 2. Monorepo (Nx, Turborepo, Bazel)

**Cấu trúc**: 1 repo, nhiều "projects" bên trong.

**Pros:**
- **Atomic commits**: 1 PR đổi cả BE + FE cùng lúc
- Shared code (types, utils) import trực tiếp
- Refactor cross-project an toàn (rename theo IDE)
- Single source of truth cho config (ESLint, Prettier, TypeScript)
- Tooling như Nx có **affected** command: chỉ build/test cái bị ảnh hưởng

**Cons:**
- Repo lớn, clone chậm (giải pháp: shallow clone, sparse checkout)
- CI cần config cẩn thận để không build hết
- Tooling phức tạp hơn ban đầu
- Permission khó tách giữa các team (Nx có Owners file giúp)

### 3. Hybrid: 1 repo nhưng 2 hệ build

Phổ biến nhất khi BE = JVM, FE = JS:
```
my-product/
├── backend/        # Maven multi-module (Spring Boot 4)
├── frontend/       # Nx workspace (Angular 21)
├── shared/
│   ├── openapi/    # OpenAPI 3.1 spec
│   └── proto/      # nếu có gRPC
├── infra/          # Terraform / Pulumi
├── docker-compose.yml
├── .github/workflows/
└── README.md
```

→ Đây là cấu trúc ta sẽ dùng cho **Capstone (TaskFlow)**.

### 4. Khi nào chọn cái nào?

| Scenario | Đề xuất |
|---|---|
| 1 dev hoặc team nhỏ <5, fullstack | **Monorepo hybrid** |
| 2 team riêng (FE + BE), >10 dev mỗi bên | Polyrepo + OpenAPI contract |
| Microservices >5 services | Polyrepo, hoặc Nx monorepo có boundary rules |
| Open source library | Polyrepo |
| Mobile + Web + BE share logic | Monorepo Nx (cross-platform) |

---

## 🧪 Code-along: setup TaskFlow workspace (90 min)

### Step 1: Tạo cấu trúc

```bash
mkdir taskflow && cd taskflow
git init
mkdir backend frontend shared infra .github

# .gitignore root
cat > .gitignore <<'EOF'
node_modules/
target/
dist/
.env
.env.local
*.log
.DS_Store
.idea/
.vscode/
EOF
```

### Step 2: Setup backend (Spring Boot 4 multi-module)

```bash
cd backend
# Tạo POM gốc
cat > pom.xml <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>io.taskflow</groupId>
  <artifactId>taskflow-parent</artifactId>
  <version>0.1.0-SNAPSHOT</version>
  <packaging>pom</packaging>

  <modules>
    <module>api</module>
    <module>domain</module>
    <module>persistence</module>
    <module>web</module>
  </modules>

  <properties>
    <maven.compiler.release>25</maven.compiler.release>
    <spring-boot.version>4.0.5</spring-boot.version>
  </properties>

  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-dependencies</artifactId>
        <version>${spring-boot.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
</project>
EOF
```

**Module breakdown**:
- `api`: DTO, OpenAPI annotations, public contract
- `domain`: business logic thuần (POJO, services), không phụ thuộc Spring
- `persistence`: JPA entities, repositories
- `web`: controllers, security, main application class

### Step 3: Setup frontend (Nx Angular)

```bash
cd ../frontend
npx create-nx-workspace@latest . \
  --preset=angular-monorepo \
  --appName=web \
  --style=scss \
  --ssr=true \
  --packageManager=pnpm \
  --nxCloud=skip
```

Cấu trúc Nx tạo ra:
```
frontend/
├── apps/
│   └── web/                 # Angular app
├── libs/                    # shared libs
├── nx.json
├── tsconfig.base.json
└── package.json
```

Tạo thêm libs:
```bash
nx g @nx/angular:lib feature-tasks --directory=libs/feature-tasks
nx g @nx/angular:lib data-access --directory=libs/data-access
nx g @nx/angular:lib ui --directory=libs/ui
nx g @nx/js:lib api-types --directory=libs/api-types
```

### Step 4: Shared OpenAPI spec

```bash
cd ../shared/openapi
cat > taskflow-api.yaml <<'EOF'
openapi: 3.1.0
info:
  title: TaskFlow API
  version: 0.1.0
servers:
  - url: http://localhost:8080
paths:
  /api/tasks:
    get:
      operationId: listTasks
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Task'
components:
  schemas:
    Task:
      type: object
      required: [id, title, status]
      properties:
        id: { type: string, format: uuid }
        title: { type: string }
        description: { type: string }
        status:
          type: string
          enum: [TODO, IN_PROGRESS, DONE]
        dueDate:
          type: string
          format: date-time
EOF
```

### Step 5: Generate TS types từ OpenAPI

```bash
cd ../../frontend
pnpm add -D openapi-typescript

# Thêm script vào package.json
# "gen:api": "openapi-typescript ../../shared/openapi/taskflow-api.yaml -o libs/api-types/src/lib/schema.ts"

pnpm gen:api
```

→ Bây giờ FE import `Task` type từ `@taskflow/api-types`, đồng bộ với BE 100%.

### Step 6: Generate Java DTO từ OpenAPI

Trong `backend/api/pom.xml`:

```xml
<plugin>
  <groupId>org.openapitools</groupId>
  <artifactId>openapi-generator-maven-plugin</artifactId>
  <version>7.10.0</version>
  <executions>
    <execution>
      <goals><goal>generate</goal></goals>
      <configuration>
        <inputSpec>${project.basedir}/../../shared/openapi/taskflow-api.yaml</inputSpec>
        <generatorName>spring</generatorName>
        <apiPackage>io.taskflow.api</apiPackage>
        <modelPackage>io.taskflow.api.model</modelPackage>
        <configOptions>
          <interfaceOnly>true</interfaceOnly>
          <useSpringBoot3>true</useSpringBoot3>
          <useJakartaEe>true</useJakartaEe>
          <useTags>true</useTags>
        </configOptions>
      </configuration>
    </execution>
  </executions>
</plugin>
```

→ Khi đổi `taskflow-api.yaml`, cả 2 phía tự động cập nhật type khi rebuild.

### Step 7: docker-compose dev

```yaml
# docker-compose.yml ở root
services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: taskflow
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: taskflow
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
  
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

volumes:
  pgdata:
```

### Step 8: Root README + dev scripts

```bash
# Makefile root
cat > Makefile <<'EOF'
.PHONY: dev be fe stop test

dev:
	docker compose up -d
	@echo "Postgres + Redis up. Run 'make be' và 'make fe' ở 2 terminals."

be:
	cd backend && ./mvnw spring-boot:run -pl web

fe:
	cd frontend && pnpm nx serve web

stop:
	docker compose down

test:
	cd backend && ./mvnw test
	cd frontend && pnpm nx run-many --target=test --all
EOF
```

---

## 🟢 Bài tập cơ bản

### Ex 1: Verify cấu trúc (30 min)
- Clone empty repo, follow steps trên để dựng workspace
- Chạy `make dev` → postgres, redis up
- `cd backend && ./mvnw clean install` → build pass
- `cd frontend && pnpm nx graph` → mở dependency graph viewer

### Ex 2: Thêm 1 endpoint vào OpenAPI (45 min)
- Thêm `POST /api/tasks` (create task) vào `taskflow-api.yaml`
- Re-generate cả TS và Java types
- Verify: `Task` schema có trong `libs/api-types/src/lib/schema.ts` và `io.taskflow.api.model.Task`
- Commit: 1 PR duy nhất chứa cả contract change

### Ex 3: Nx affected command (30 min)
- Trên branch mới, sửa 1 file trong `libs/ui/`
- Chạy `pnpm nx affected:test` → chỉ test các project depend vào `ui`
- Chạy `pnpm nx affected:build` để hiểu performance gain

---

## 🟡 Bài tập trung bình

### Ex 4: Module boundary rules (Nx) (60 min)
- Cấu hình `.eslintrc.json` ở root frontend với `@nx/enforce-module-boundaries`
- Quy tắc:
  - `apps/web` có thể import từ bất kỳ lib nào
  - `libs/feature-*` không được import nhau (tránh feature ↔ feature coupling)
  - `libs/ui` chỉ được import bởi feature, không import feature
  - `libs/data-access` không được import `feature-*`
- Verify: tạo violation cố ý → ESLint báo lỗi

### Ex 5: Workspace versioning (45 min)
- Setup `pnpm` workspace ở root để link backend tooling + frontend
- `.tool-versions` cho asdf hoặc `.nvmrc` để pin Node 22
- File `.sdkmanrc` để pin JDK 25
- Đảm bảo dev mới clone repo + `asdf install` là dùng được

### Ex 6: Pre-commit hooks (45 min)
- Setup `husky` + `lint-staged` cho FE
- Setup `pre-commit` framework cho BE (spotless, checkstyle)
- Hook chạy:
  - Format code đã staged
  - Validate OpenAPI spec
  - Type-check changed TS files
- Test: stage 1 file lỗi format → commit fail

---

## 🔴 Bài tập nâng cao

### Ex 7: CI matrix với affected detection (90 min)

Viết `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  pull_request:
  push: { branches: [main] }

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      backend: ${{ steps.changes.outputs.backend }}
      frontend: ${{ steps.changes.outputs.frontend }}
      openapi: ${{ steps.changes.outputs.openapi }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: changes
        with:
          filters: |
            backend: ['backend/**']
            frontend: ['frontend/**']
            openapi: ['shared/openapi/**']

  backend-build:
    needs: detect-changes
    if: needs.detect-changes.outputs.backend == 'true' || needs.detect-changes.outputs.openapi == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '25' }
      - run: cd backend && ./mvnw -B verify

  frontend-build:
    needs: detect-changes
    if: needs.detect-changes.outputs.frontend == 'true' || needs.detect-changes.outputs.openapi == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: cd frontend && pnpm install --frozen-lockfile
      - run: cd frontend && pnpm nx affected --target=lint,test,build --base=origin/main
```

Yêu cầu:
- Push PR đổi chỉ FE → backend job skip
- Push PR đổi OpenAPI → cả 2 jobs chạy
- CI total time < 8 phút cho thay đổi nhỏ

---

## 🤖 AI Pair Programming Task (60 min)

**Prompt 1** (architecture review):
> "Đọc cấu trúc folder taskflow ở `tree -L 3`. Đánh giá theo 4 tiêu chí: separation of concerns, dependency direction, build performance, dev experience. Liệt kê 3 điểm tốt + 3 điểm có thể cải thiện."

**Prompt 2** (boundary check):
> "Tôi muốn thêm feature `notifications` (FE component + BE service). Đề xuất nên đặt ở module/lib nào, dependency với module nào. Vẽ ASCII diagram."

**Prompt 3** (OpenAPI evolution):
> "Cho schema `Task` hiện tại, làm sao thêm field `tags: string[]` mà KHÔNG break clients hiện hành? Liệt kê 3 strategy với trade-off."

---

## ✅ Self-check

- [ ] Repo clone về xong, `make dev` chạy được, BE + FE start được
- [ ] OpenAPI spec generate cả TS types và Java DTO
- [ ] Đổi 1 schema trong OpenAPI → cả 2 phía rebuild thấy type mới
- [ ] Nx graph visualize được, không có circular dependency
- [ ] Module boundary rules enforce, vi phạm thì lint fail
- [ ] CI affected pipeline xanh, thời gian build < 10 phút

---

## 📎 References

- Nx: https://nx.dev/getting-started/intro
- OpenAPI Generator: https://openapi-generator.tech/docs/generators/spring
- openapi-typescript: https://github.com/openapi-ts/openapi-typescript
- Monorepo.tools: https://monorepo.tools/

---

## 📝 Daily journal

1. Tại sao chọn hybrid (1 repo, 2 build system) thay vì 1 trong 2 cực?
2. Lần đầu tiên bạn cảm thấy "OpenAPI làm source of truth" có giá trị, là khi nào?
3. Nếu team lên 20 người, cấu trúc này cần thay đổi gì?
