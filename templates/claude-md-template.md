# CLAUDE.md — Project Context for AI Agents

> File này được Claude Code (và các AI agent khác) đọc TỰ ĐỘNG khi bạn làm việc trong repo. Giữ nó **ngắn, cụ thể, cập nhật**.

---

## 1. Project Overview

**Name**: <!-- e.g., TaskFlow -->
**One-liner**: <!-- "Task management & collaboration for small teams" -->
**Status**: <!-- MVP / Beta / Prod -->
**Owner / Tech Lead**: <!-- @username -->

**Why this project exists**:
<!-- 2–3 dòng. Giúp AI hiểu context để gợi ý phù hợp. -->

---

## 2. Tech Stack

### Backend
- **Language**: Java 25 (LTS)
- **Framework**: Spring Boot 4.0.x (Spring Framework 7, Spring Security 7)
- **Database**: PostgreSQL 17 + Flyway migrations
- **Cache / pub-sub**: Redis 7
- **Build**: Maven 4
- **Test**: JUnit 5 + Mockito + AssertJ + Testcontainers

### Frontend
- **Framework**: Angular 21 (standalone, signals, new control flow)
- **State**: NgRx Signal Store
- **Forms**: Signal Forms (preferred) / Reactive Forms (fallback)
- **UI lib**: Angular Material
- **Test**: Vitest + Playwright

### Infra
- Docker (multi-stage), docker-compose for local
- GitHub Actions CI
- Deploy: Fly.io

---

## 3. Folder Structure

```
.
├── backend/               # Spring Boot app
│   ├── src/main/java/com/example/taskflow/
│   │   ├── config/        # Spring config (security, web, jpa)
│   │   ├── domain/        # JPA entities + domain logic
│   │   ├── repository/    # Spring Data repos
│   │   ├── service/       # Business logic
│   │   ├── api/           # REST controllers + DTO
│   │   ├── infra/         # External integrations (email, S3, …)
│   │   └── TaskFlowApplication.java
│   └── src/test/java/...  # Mirror structure
├── frontend/              # Angular app
│   ├── src/app/
│   │   ├── core/          # Singleton services, guards, interceptors
│   │   ├── shared/        # Shared components, pipes, directives
│   │   ├── features/      # Feature modules (lazy)
│   │   └── app.config.ts
├── docs/
│   ├── adr/               # Architecture Decision Records
│   └── api/               # OpenAPI specs
├── .github/workflows/     # CI pipelines
└── docker-compose.yml
```

---

## 4. Coding Conventions

### Java / Spring Boot
- ✅ Records cho **DTO** (immutable). Lombok cho **entity** (with care).
- ✅ Constructor injection only. **Không dùng `@Autowired` field**.
- ✅ Mỗi service public method → có Javadoc tiếng Anh ngắn.
- ✅ Exception handling: tạo custom exception, dùng `@ControllerAdvice` với RFC 7807.
- ✅ Validation: `@Valid` + `jakarta.validation` ở controller.
- ✅ Entity → DTO mapping: dùng **MapStruct**, không tự tay set field.
- ❌ Không dùng `@Transactional` ở controller. Đặt ở service.
- ❌ Không expose entity ra API. Always DTO.

### TypeScript / Angular
- ✅ **Standalone components only** (no `NgModule`).
- ✅ **Signals first** for component state. RxJS chỉ khi event-stream / async cần thiết.
- ✅ `inject()` thay vì constructor injection.
- ✅ New control flow: `@if / @for / @switch` (no `*ngIf`, `*ngFor`).
- ✅ `OnPush` change detection mặc định.
- ✅ Strict mode TS, không dùng `any` (dùng `unknown` + type guard).
- ❌ Không subscribe trong component (trừ khi cần — dùng `takeUntilDestroyed()`).
- ❌ Không dùng `NgClass`/`NgStyle` directive object — dùng `[class.x]="signal()"` thay vì.

### Naming
- **Backend**: package `com.example.taskflow.<feature>`. Class PascalCase, method camelCase.
- **Frontend**: file `kebab-case.ts`, class `PascalCase`, signal/function `camelCase`. Selector prefix `tf-`.

### Commit
- **Conventional Commits**: `feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`.
- Scope optional: `feat(auth): add refresh token rotation`.

---

## 5. Domain Glossary (quan trọng cho AI hiểu đúng)

<!-- Liệt kê các khái niệm domain tiếng Anh, định nghĩa ngắn -->
- **Workspace**: top-level container. Một user có nhiều workspace.
- **Board**: nằm trong workspace, chứa columns + tasks (Kanban-style).
- **Task / Card**: đơn vị work, có assignee, due date, status.
- **Column**: trạng thái (To Do / In Progress / Done).
- **Activity**: log entry — ghi lại thay đổi trên task.

---

## 6. Important Files (đừng đụng nếu không hiểu)

- `backend/src/main/resources/db/migration/` — Flyway migrations. **Không sửa file đã apply**, tạo file mới.
- `backend/src/main/java/.../config/SecurityConfig.java` — JWT + CORS. Mỗi thay đổi cần security review.
- `frontend/src/app/core/interceptors/auth.interceptor.ts` — gắn token. Hỏi trước khi sửa.
- `.github/workflows/ci.yml` — pipeline CI. Test trên branch trước khi push lên main.

---

## 7. Common Tasks

### Run locally
```bash
# Backend
cd backend && ./mvnw spring-boot:run

# Frontend
cd frontend && pnpm start

# Full stack
docker-compose up
```

### Run tests
```bash
# Backend
./mvnw test                          # unit
./mvnw verify                        # unit + integration
./mvnw verify -Pcoverage             # with JaCoCo report

# Frontend
pnpm test                            # Vitest watch
pnpm test:ci                         # Vitest run + coverage
pnpm e2e                             # Playwright
```

### Add a Flyway migration
```bash
# Tên file: V<timestamp>__<snake_case_description>.sql
touch backend/src/main/resources/db/migration/V20260427_120000__add_task_priority.sql
```

### Add a new Angular feature module
```bash
cd frontend
ng g component features/my-feature/my-feature --standalone --change-detection=OnPush
```

---

## 8. AI Agent Guidelines

### When asked to add a feature
1. **Plan first** — viết spec ngắn (`docs/specs/<feature>.md`), wait for review.
2. **Test first** — viết test failing trước, rồi implement.
3. **Vertical slice** — DB migration → entity → repo → service → controller → DTO → UI.
4. **Run tests** sau mỗi commit.

### When debugging
1. Tạo **hypothesis** (giả thuyết nguyên nhân) trước khi đổi code.
2. Reproduce với **minimal test case** trong unit test.
3. Đừng "thử thử" — mỗi fix phải có lý do giải thích được.

### Don't do
- ❌ Đừng tự thêm dependency mới mà không hỏi.
- ❌ Đừng commit secrets, API keys, `.env` files.
- ❌ Đừng `git push --force` lên `main` / `develop`.
- ❌ Đừng skip tests vì "đang vội".
- ❌ Đừng đổi public API contract mà không update OpenAPI spec.

### Code review self-check (trước khi tạo PR)
- [ ] Tests xanh local
- [ ] `./mvnw verify` xanh
- [ ] `pnpm lint && pnpm test` xanh
- [ ] Coverage không giảm > 1%
- [ ] OpenAPI spec updated nếu có API changes
- [ ] Migration file (nếu có) chạy được trên DB sạch
- [ ] No `console.log`, `System.out.println`, `TODO` chưa có ticket

---

## 9. External Services / Secrets

| Service | Used for | Where |
|---|---|---|
| Resend / Mailtrap | Email | `MAIL_API_KEY` env |
| MinIO / S3 | File upload | `S3_*` env |
| GitHub OAuth | Login | `OAUTH2_CLIENT_*` env |

> **Tất cả secret → GitHub Secrets cho CI, `.env` (gitignored) cho local.**

---

## 10. Known Issues / Tech Debt

<!-- Update file này khi phát hiện. Giúp AI tránh "fix lặp lại". -->
- [ ] (#42) `UserRepository.findByEmailIgnoreCase` chưa có index → cần migration.
- [ ] Frontend bundle vẫn import full `lodash` ở 1 chỗ → check Day 38.

---

## 11. References

- Spring Boot 4 docs: https://docs.spring.io/spring-boot/
- Angular 21 docs: https://angular.dev/
- Project ADRs: `docs/adr/`
- API docs (live): http://localhost:8080/swagger-ui.html

---

> **Last updated**: <!-- YYYY-MM-DD by @username -->
> **Update khi**: thêm dependency, đổi convention, thêm folder mới, hoặc fix tech debt lớn.
