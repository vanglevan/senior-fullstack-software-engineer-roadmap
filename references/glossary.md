# 📖 Glossary — Thuật ngữ trong 60 ngày

> Các thuật ngữ tiếng Anh quan trọng kèm giải thích tiếng Việt + ví dụ ngắn.
> Sắp xếp theo chủ đề + alphabet.

---

## A. AI / Agentic Engineering

### Agentic Coding
**Định nghĩa**: phong cách lập trình mà developer giao việc cho **AI agent** thực hiện end-to-end (đọc context, lên kế hoạch, viết code, chạy test, sửa lỗi), không chỉ "auto-complete".
**Ví dụ**: Claude Code chạy `/plan` → `/implement` → `/test` cho 1 feature.

### Context Engineering
**Định nghĩa**: nghệ thuật **chuẩn bị context** (system prompt, file đính kèm, conventions) để AI hiểu task và sinh code đúng phong cách.
**Tại sao quan trọng**: 80% chất lượng output đến từ context, 20% từ model.

### Hallucination
**Định nghĩa**: khi AI "bịa" thông tin (API không tồn tại, version sai, dependency không có).
**Phòng tránh**: yêu cầu AI list file/import; verify bằng compile/test.

### MCP (Model Context Protocol)
**Định nghĩa**: protocol chuẩn của Anthropic cho phép AI agent kết nối với **external tools / data sources** (filesystem, DB, GitHub, custom server).
**Ví dụ**: MCP server expose Postgres → Claude query DB trực tiếp khi debug.

### Prompt Engineering
**Định nghĩa**: thiết kế prompt để được output mong muốn — clarity, constraints, examples, format.

### RAG (Retrieval Augmented Generation)
**Định nghĩa**: kỹ thuật cho AI trả lời dựa trên **tài liệu được retrieve** từ vector DB, không chỉ training data.

### Spec-Driven Development (SDD)
**Định nghĩa**: viết **spec rõ ràng** (markdown) trước, AI dùng spec đó để generate code, test, doc.
**Workflow**: `/spec` → review → `/plan` → review → `/implement`.

### Tool Use / Function Calling
**Định nghĩa**: AI gọi function/API (đọc file, search web, run code) như một phần của response.

---

## B. Java / Spring

### Bean
**Định nghĩa**: object được Spring **quản lý vòng đời** trong IoC container.
**Ví dụ**: `@Service`, `@Component`, `@Repository`, `@Bean` method.

### Dependency Injection (DI)
**Định nghĩa**: thay vì class tự `new` dependency, container **inject** vào (qua constructor).
**Lợi ích**: testable, swappable, decoupled.

### IoC (Inversion of Control)
**Định nghĩa**: principle — control flow đảo ngược: không phải code app gọi framework, mà framework gọi code app.
**DI là 1 form của IoC**.

### JPA (Jakarta Persistence API)
**Định nghĩa**: spec ORM của Java. **Hibernate** là implementation phổ biến nhất.

### N+1 Query Problem
**Định nghĩa**: khi load list 100 user, Hibernate chạy 1 query lấy users + 100 queries lấy orders mỗi user → tổng 101 queries.
**Fix**: `@EntityGraph`, fetch join, hoặc DTO query.

### ORM (Object-Relational Mapping)
**Định nghĩa**: map class Java ↔ table DB. Hibernate = ORM phổ biến nhất.

### POJO (Plain Old Java Object)
**Định nghĩa**: class Java đơn giản, không extend framework class.

### Record
**Định nghĩa**: Java 16+, immutable class với equals/hashCode/toString tự động.
**Ví dụ**: `record User(String name, int age) {}`.

### Spring Profile
**Định nghĩa**: cơ chế kích hoạt **bean / config khác nhau** theo môi trường (dev, prod, test).

### Transactional Boundary
**Định nghĩa**: phạm vi code chạy trong **1 transaction DB**. Bắt đầu khi `@Transactional` method được gọi, kết thúc khi method return.

### Virtual Thread
**Định nghĩa**: Java 21+, lightweight thread quản lý bởi JVM (không phải OS).
**Lợi ích**: hàng triệu virtual thread khả thi → IO-bound app scale tốt.

---

## C. Angular / Frontend

### Change Detection
**Định nghĩa**: cơ chế Angular check khi nào re-render component.
**OnPush** = chỉ re-render khi `@Input` thay đổi reference hoặc signal trigger → nhanh hơn.

### Computed Signal
**Định nghĩa**: signal **derived** từ signal khác, lazy + cached.
**Ví dụ**: `doubled = computed(() => count() * 2)`.

### CSR (Client-Side Rendering)
**Định nghĩa**: HTML render ở browser bằng JS. SPA truyền thống.
**Đối lập**: SSR.

### Effect (Angular)
**Định nghĩa**: function chạy khi signal nó dùng thay đổi. Dùng cho **side effects** (log, save to localStorage), KHÔNG cho derive state.

### Hydration
**Định nghĩa**: quá trình Angular "kích hoạt" HTML đã render từ server (SSR), gắn event listener, không re-render lại.

### Lazy Loading
**Định nghĩa**: chỉ load module/component khi cần (vào route đó), giảm bundle size ban đầu.

### NgRx
**Định nghĩa**: thư viện state management (kiểu Redux) cho Angular. **Signal Store** là API mới (2024+) đơn giản hơn.

### Observable / RxJS
**Định nghĩa**: stream của events theo thời gian. Dùng cho async data, debounce, cancel, retry.

### OnPush Change Detection
**Định nghĩa**: strategy Angular chỉ re-render khi input reference đổi, signal trigger, hoặc event handler trong template.

### Resource API
**Định nghĩa**: Angular 19+, declarative async API (auto-handle loading/error/refresh) thay subscribe thủ công.

### Signal
**Định nghĩa**: Angular 17+, reactive primitive — `signal(0)`, set/update giá trị, components dùng nó tự re-render.

### SSR (Server-Side Rendering)
**Định nghĩa**: HTML render ở server, gửi xuống browser → first paint nhanh, SEO tốt.

### Standalone Component
**Định nghĩa**: Angular 14+, component không cần `NgModule`, tự khai báo `imports`.

### Tree Shaking
**Định nghĩa**: build tool loại bỏ code không dùng → bundle nhỏ hơn.

### Two-Way Binding
**Định nghĩa**: data flow 2 chiều giữa component & template. `[(ngModel)]` hoặc `[(value)]` với `model()`.

### Zone.js / Zoneless
**Định nghĩa**: Zone.js patch async API để Angular biết khi nào re-render. Angular 21+ có **zoneless mode** experimental — dùng signals thay zone.

---

## D. Backend / API

### CORS (Cross-Origin Resource Sharing)
**Định nghĩa**: cơ chế browser cho phép frontend ở domain A gọi API ở domain B.
**Ví dụ**: frontend `app.com` → API `api.com` cần CORS config.

### CSRF (Cross-Site Request Forgery)
**Định nghĩa**: attack ép user submit request không chủ ý từ site khác.
**Phòng tránh**: CSRF token, SameSite cookie, hoặc dùng JWT trong header (no cookie).

### DTO (Data Transfer Object)
**Định nghĩa**: object chỉ để transfer data qua API/layer, không có business logic.

### Idempotent
**Định nghĩa**: operation chạy nhiều lần kết quả giống nhau.
**Ví dụ**: `PUT /users/1` idempotent, `POST /users` không.

### JWT (JSON Web Token)
**Định nghĩa**: token format chứa claim, signed → verify được mà không cần query DB.

### OAuth2
**Định nghĩa**: protocol cho phép user login bằng tài khoản bên thứ 3 (Google, GitHub) mà không share password.

### Rate Limiting
**Định nghĩa**: giới hạn số request / khoảng thời gian (e.g., 100/min/IP) → chống DoS, abuse.

### REST (Representational State Transfer)
**Định nghĩa**: kiến trúc API dựa trên HTTP verbs (GET/POST/PUT/DELETE) + resources (URL).

### RFC 7807 (Problem Details)
**Định nghĩa**: spec format chuẩn cho error response JSON (`type`, `title`, `status`, `detail`, `instance`).

### WebSocket
**Định nghĩa**: protocol giữ connection 2 chiều persistent giữa client & server. Dùng cho real-time (chat, notification).

---

## E. Database

### ACID
**Định nghĩa**: 4 properties của transaction: **A**tomicity, **C**onsistency, **I**solation, **D**urability.

### Connection Pool
**Định nghĩa**: pool of pre-opened DB connections, reuse thay open mới mỗi request.
**Spring**: HikariCP default.

### Flyway
**Định nghĩa**: tool migration DB schema (versioned SQL files).
**File name**: `V1__create_users.sql`, `V2__add_email_index.sql`.

### Index
**Định nghĩa**: data structure giúp DB tìm row nhanh hơn.
**Trade-off**: write chậm hơn, tốn space.

### Migration
**Định nghĩa**: file SQL apply 1 thay đổi schema (add table, alter column, …) version-controlled.

### N+1 (xem JPA section)

### Optimistic Locking
**Định nghĩa**: check version field khi update; nếu khác → throw conflict. Tốt cho ít contention.

### Pessimistic Locking
**Định nghĩa**: lock row khi đọc, không ai sửa được cho đến khi unlock.

---

## F. DevOps

### CI/CD (Continuous Integration / Delivery / Deployment)
**Định nghĩa**: pipeline tự động build → test → deploy mỗi lần push code.

### Container
**Định nghĩa**: package isolated chứa app + dependencies. **Docker** là implementation phổ biến.

### Docker Image
**Định nghĩa**: snapshot read-only chứa app + dependencies. Run image → tạo container.

### Docker Compose
**Định nghĩa**: tool định nghĩa multi-container app trong 1 file YAML (`docker-compose.yml`).

### Health Check
**Định nghĩa**: endpoint (`/actuator/health`) để load balancer / orchestrator check app sống không.

### Multi-stage Build
**Định nghĩa**: Dockerfile có nhiều `FROM` stages — build trong stage 1, copy artifact sang stage 2 → image nhỏ.

### Observability
**Định nghĩa**: ability hiểu state hệ thống qua **logs + metrics + traces**.

### Prometheus
**Định nghĩa**: time-series DB + metrics collection. Spring Boot expose `/actuator/prometheus`.

### Reverse Proxy
**Định nghĩa**: server đứng trước app server, route request → app, terminate TLS, cache, ... (Nginx, Caddy).

### Service Mesh
**Định nghĩa**: infrastructure layer cho service-to-service communication (Istio, Linkerd). Microservices.

---

## G. Testing

### AAA (Arrange-Act-Assert)
**Định nghĩa**: pattern cấu trúc test: setup data → execute action → verify result.

### Coverage
**Định nghĩa**: % code được test cover.
**Line coverage**: % dòng được execute. **Branch coverage**: % nhánh if/else được test.

### E2E (End-to-End) Test
**Định nghĩa**: test chạy thật toàn flow: browser → API → DB. Slowest, most realistic.
**Tool**: Playwright, Cypress.

### Fixture
**Định nghĩa**: data setup cho test (user mẫu, order mẫu).

### Integration Test
**Định nghĩa**: test nhiều layer interact (controller + service + DB), chạy real DB qua Testcontainers.

### Mock
**Định nghĩa**: object giả thay dependency thật, control behavior để test logic.
**Ví dụ**: `when(repo.findById(1)).thenReturn(Optional.of(user))`.

### Snapshot Test
**Định nghĩa**: test compare output với snapshot lưu sẵn (HTML, JSON, ...).

### Spy
**Định nghĩa**: object real nhưng record method calls để verify.

### Stub
**Định nghĩa**: object trả response cố định, đơn giản hơn mock (không record).

### Testcontainers
**Định nghĩa**: thư viện Java run real Docker container (Postgres, Redis) trong test, cleanup sau test xong.

### Unit Test
**Định nghĩa**: test 1 unit (class/function) cô lập, mock dependency. Fastest.

---

## H. Security

### BCrypt
**Định nghĩa**: hash function chậm có cost factor → chống brute force. Standard cho password.

### CSP (Content Security Policy)
**Định nghĩa**: HTTP header định nghĩa nguồn JS/CSS/image được load → chống XSS.

### IDOR (Insecure Direct Object Reference)
**Định nghĩa**: bug — user A có thể access resource của user B bằng cách đổi ID trong URL.
**Fix**: check ownership ở backend, không trust frontend.

### OWASP Top 10
**Định nghĩa**: list 10 vulnerability phổ biến nhất web app, update mỗi vài năm.

### SQL Injection
**Định nghĩa**: attack inject SQL qua user input (e.g., `' OR 1=1 --`).
**Fix**: prepared statement, JPA params.

### SSO (Single Sign-On)
**Định nghĩa**: login 1 lần, access nhiều app. Thường qua OAuth2/SAML.

### XSS (Cross-Site Scripting)
**Định nghĩa**: attack inject script vào trang web → run trên browser nạn nhân.
**Fix**: escape output, CSP, Angular default sanitize.

---

## I. Software Engineering

### ADR (Architecture Decision Record)
**Định nghĩa**: document ngắn ghi lại 1 quyết định kiến trúc + lý do.
**Sections**: Context, Decision, Consequences.

### Conventional Commits
**Định nghĩa**: standard format commit message: `<type>(<scope>): <description>`.
**Types**: feat, fix, chore, docs, refactor, test, perf, build.

### DDD (Domain-Driven Design)
**Định nghĩa**: approach tách system theo **domain model** + ubiquitous language với business.

### DRY (Don't Repeat Yourself)
**Định nghĩa**: principle — tránh duplicate code/logic. Extract chung.

### KISS (Keep It Simple, Stupid)
**Định nghĩa**: principle — chọn simplest solution work được.

### Refactoring
**Định nghĩa**: cải thiện structure code mà **không đổi behavior**.

### SOLID
**Định nghĩa**: 5 principles OO design:
- **S**ingle Responsibility
- **O**pen/Closed
- **L**iskov Substitution
- **I**nterface Segregation
- **D**ependency Inversion

### Tech Debt
**Định nghĩa**: cost của shortcut hôm nay → phải trả sau (refactor, bug, performance).

### YAGNI (You Aren't Gonna Need It)
**Định nghĩa**: principle — không build feature/abstraction "phòng hờ" tương lai.

---

## J. Tools / Build

### Maven
**Định nghĩa**: build tool Java, dùng `pom.xml`. Standard for Spring Boot.

### npm / pnpm / yarn
**Định nghĩa**: package manager Node.js. **pnpm** = nhanh nhất, tiết kiệm disk.

### TypeScript Strict Mode
**Định nghĩa**: enable nhiều check chặt chẽ (no implicit any, strict null check, ...).

### Vitest
**Định nghĩa**: test runner cho frontend, fast, Jest-compatible API. Recommended for Angular 21+.

---

## K. Frontend Performance

### CLS (Cumulative Layout Shift)
**Định nghĩa**: Core Web Vital — đo content "nhảy" trên trang khi load. Target < 0.1.

### FCP (First Contentful Paint)
**Định nghĩa**: thời gian đến content đầu tiên hiển thị. Target < 1.8s.

### LCP (Largest Contentful Paint)
**Định nghĩa**: Core Web Vital — thời gian đến element lớn nhất render. Target < 2.5s.

### TTI (Time to Interactive)
**Định nghĩa**: thời gian đến app react được với user input.

---

> 📝 Bổ sung thuật ngữ mới khi gặp trong 60 ngày → file này thành **personal glossary** sau khi xong.
