# Day 42 — API Contract & OpenAPI Driven Development

## 🎯 Mục tiêu hôm nay

- Hiểu **contract-first** vs **code-first** API design
- Viết OpenAPI 3.1 spec đầy đủ cho TaskFlow MVP
- Generate types/clients tự động cho BE + FE
- Setup mock server từ spec để FE develop song song khi BE chưa xong
- Versioning chiến lược: URI vs header vs media-type

**Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### Code-first vs Contract-first

| Approach | Code-first (springdoc) | Contract-first (OpenAPI YAML) |
|---|---|---|
| Source of truth | Java code + annotations | `*.yaml` spec file |
| BE và FE phối hợp | FE chờ BE | Cả 2 song song từ ngày 1 |
| Drift risk | Thấp (code = doc) | Trung bình (cần CI verify) |
| Mock cho FE | Khó | Dễ (Prism, Mockoon) |
| Phù hợp khi | Team nhỏ, BE-led | Team lớn, hoặc public API |

**Khuyến nghị cho TaskFlow**: contract-first cho phần **public API** (auth, tasks, projects), code-first cho phần **internal/admin** (đơn giản hơn).

### OpenAPI 3.1 highlights

- **JSON Schema 2020-12 compatible** (chuẩn hoá kế thừa)
- `webhooks` first-class
- `null` là type độc lập (`type: [string, "null"]`), không cần `nullable: true`
- `examples` thay vì `example` (mảng nhiều ví dụ)

### Best practices

1. **Resource-oriented URLs**: `/tasks/{id}/comments` không phải `/getTaskComments`
2. **HTTP semantics**: GET (idempotent, no body), POST (create, body), PUT (replace), PATCH (partial), DELETE
3. **Status codes**: 200 OK, 201 Created (kèm Location header), 204 No Content (DELETE), 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable Entity
4. **Errors theo RFC 9457 / 7807** (Problem Details)
5. **Pagination**: query params `?page=0&size=20`, response chứa `totalElements`, `totalPages`
6. **Filtering**: `?status=TODO&priority=HIGH` (đơn giản) hoặc RSQL (`?filter=status==TODO`)
7. **Sorting**: `?sort=createdAt,desc`
8. **Versioning**: URI path `/v1/tasks` (đơn giản, dễ debug) là phổ biến nhất
9. **Idempotency keys**: header `Idempotency-Key` cho POST quan trọng

---

## 🧪 Code-along: TaskFlow OpenAPI spec (90 min)

```yaml
# shared/openapi/taskflow-api.yaml
openapi: 3.1.0
info:
  title: TaskFlow API
  version: 1.0.0
  description: Task management API
  contact:
    email: api@taskflow.io

servers:
  - url: https://api.taskflow.io/v1
    description: Production
  - url: http://localhost:8080/v1
    description: Local

security:
  - bearerAuth: []

tags:
  - name: auth
  - name: tasks
  - name: projects
  - name: users

paths:
  /auth/login:
    post:
      tags: [auth]
      operationId: login
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoginRequest'
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'

  /tasks:
    get:
      tags: [tasks]
      operationId: listTasks
      parameters:
        - $ref: '#/components/parameters/Page'
        - $ref: '#/components/parameters/Size'
        - $ref: '#/components/parameters/Sort'
        - name: status
          in: query
          schema:
            $ref: '#/components/schemas/TaskStatus'
        - name: projectId
          in: query
          schema: { type: string, format: uuid }
        - name: q
          in: query
          description: Full-text search on title/description
          schema: { type: string, minLength: 2 }
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/TaskPage'

    post:
      tags: [tasks]
      operationId: createTask
      parameters:
        - name: Idempotency-Key
          in: header
          required: false
          schema: { type: string, format: uuid }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TaskCreateRequest'
      responses:
        '201':
          description: Created
          headers:
            Location:
              schema: { type: string }
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '400':
          $ref: '#/components/responses/BadRequest'
        '422':
          $ref: '#/components/responses/UnprocessableEntity'

  /tasks/{id}:
    parameters:
      - name: id
        in: path
        required: true
        schema: { type: string, format: uuid }
    get:
      tags: [tasks]
      operationId: getTask
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '404':
          $ref: '#/components/responses/NotFound'
    patch:
      tags: [tasks]
      operationId: updateTask
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TaskUpdateRequest'
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
    delete:
      tags: [tasks]
      operationId: deleteTask
      responses:
        '204':
          description: No Content

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    Page:
      name: page
      in: query
      schema: { type: integer, minimum: 0, default: 0 }
    Size:
      name: size
      in: query
      schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
    Sort:
      name: sort
      in: query
      schema: { type: string, default: "createdAt,desc" }
      examples:
        byTitle: { value: "title,asc" }
        byCreated: { value: "createdAt,desc" }

  responses:
    BadRequest:
      description: Bad Request
      content:
        application/problem+json:
          schema: { $ref: '#/components/schemas/Problem' }
    Unauthorized:
      description: Unauthorized
      content:
        application/problem+json:
          schema: { $ref: '#/components/schemas/Problem' }
    NotFound:
      description: Not Found
      content:
        application/problem+json:
          schema: { $ref: '#/components/schemas/Problem' }
    UnprocessableEntity:
      description: Validation Failed
      content:
        application/problem+json:
          schema: { $ref: '#/components/schemas/ValidationProblem' }

  schemas:
    LoginRequest:
      type: object
      required: [email, password]
      properties:
        email: { type: string, format: email }
        password: { type: string, minLength: 8, format: password }

    AuthResponse:
      type: object
      required: [accessToken, refreshToken, expiresIn, user]
      properties:
        accessToken: { type: string }
        refreshToken: { type: string }
        expiresIn: { type: integer, description: "Seconds" }
        user: { $ref: '#/components/schemas/User' }

    User:
      type: object
      required: [id, email, displayName]
      properties:
        id: { type: string, format: uuid }
        email: { type: string, format: email }
        displayName: { type: string }
        avatarUrl: { type: [string, "null"], format: uri }

    TaskStatus:
      type: string
      enum: [TODO, IN_PROGRESS, DONE, CANCELLED]

    Priority:
      type: string
      enum: [LOW, MEDIUM, HIGH, URGENT]

    Task:
      type: object
      required: [id, title, status, priority, createdAt]
      properties:
        id: { type: string, format: uuid }
        title: { type: string, minLength: 1, maxLength: 200 }
        description: { type: [string, "null"], maxLength: 5000 }
        status: { $ref: '#/components/schemas/TaskStatus' }
        priority: { $ref: '#/components/schemas/Priority' }
        dueDate: { type: [string, "null"], format: date-time }
        projectId: { type: [string, "null"], format: uuid }
        assigneeId: { type: [string, "null"], format: uuid }
        tags:
          type: array
          items: { type: string }
          default: []
        createdAt: { type: string, format: date-time }
        updatedAt: { type: [string, "null"], format: date-time }

    TaskCreateRequest:
      type: object
      required: [title]
      properties:
        title: { type: string, minLength: 1, maxLength: 200 }
        description: { type: string, maxLength: 5000 }
        priority: { $ref: '#/components/schemas/Priority' }
        dueDate: { type: string, format: date-time }
        projectId: { type: string, format: uuid }
        tags:
          type: array
          items: { type: string }

    TaskUpdateRequest:
      type: object
      properties:
        title: { type: string, minLength: 1, maxLength: 200 }
        description: { type: [string, "null"] }
        status: { $ref: '#/components/schemas/TaskStatus' }
        priority: { $ref: '#/components/schemas/Priority' }
        dueDate: { type: [string, "null"], format: date-time }
        assigneeId: { type: [string, "null"], format: uuid }

    TaskPage:
      type: object
      required: [content, totalElements, totalPages, page, size]
      properties:
        content:
          type: array
          items: { $ref: '#/components/schemas/Task' }
        totalElements: { type: integer }
        totalPages: { type: integer }
        page: { type: integer }
        size: { type: integer }

    Problem:
      type: object
      required: [type, title, status]
      properties:
        type: { type: string, format: uri, default: "about:blank" }
        title: { type: string }
        status: { type: integer }
        detail: { type: string }
        instance: { type: string, format: uri }
        traceId: { type: string }

    ValidationProblem:
      allOf:
        - $ref: '#/components/schemas/Problem'
        - type: object
          properties:
            errors:
              type: array
              items:
                type: object
                required: [field, message]
                properties:
                  field: { type: string }
                  message: { type: string }
                  code: { type: string }
```

### Validate spec

```bash
# Cài Spectral
npm install -g @stoplight/spectral-cli

# Tạo .spectral.yaml
cat > .spectral.yaml <<'EOF'
extends: ["spectral:oas", "spectral:asyncapi"]
rules:
  operation-tag-defined: error
  operation-operationId: error
  operation-description: warn
EOF

spectral lint shared/openapi/taskflow-api.yaml
```

### Mock server với Prism

```bash
npm install -g @stoplight/prism-cli
prism mock shared/openapi/taskflow-api.yaml
# → Server tại http://127.0.0.1:4010

# FE dev đổi base URL → http://localhost:4010 → có response giả ngay
```

### Generate code

**TypeScript types** (FE):
```bash
cd frontend
pnpm add -D openapi-typescript openapi-fetch
pnpm exec openapi-typescript ../shared/openapi/taskflow-api.yaml -o libs/api-types/src/lib/schema.ts
```

Sử dụng `openapi-fetch`:
```ts
import createClient from 'openapi-fetch';
import type { paths } from '@taskflow/api-types';

const api = createClient<paths>({ baseUrl: 'http://localhost:8080/v1' });

const { data, error } = await api.GET('/tasks', {
  params: { query: { status: 'TODO', page: 0, size: 20 } },
});
// data và error đều type-safe theo schema
```

**Spring Boot interfaces** (BE) — đã setup ở Day 41 với openapi-generator-maven-plugin.
Service implement interface đã generate, Spring tự bind controller path.

```java
@RestController
public class TaskController implements TasksApi {  // generated interface
  @Override
  public ResponseEntity<TaskPage> listTasks(Integer page, Integer size, String sort, ...) {
    // implementation
  }
}
```

---

## 🟢 Bài tập cơ bản

### Ex 1: Validate spec với Spectral (30 min)
- Setup Spectral CI: workflow GitHub Actions chạy `spectral lint` trên mọi PR
- Cố ý tạo lỗi (bỏ `operationId`) → CI fail
- Đọc kết quả lint, fix tất cả warnings/errors

### Ex 2: Mock server + frontend (45 min)
- Khởi động Prism mock từ spec
- Trong Angular dev mode, set `environment.apiUrl = 'http://localhost:4010'`
- Implement task list page → hiển thị data từ mock
- Verify: refresh nhiều lần, data thay đổi (Prism dynamic mock)

### Ex 3: Cmd-line client với openapi-fetch (30 min)
- Viết script Node.js gọi tất cả 5 endpoints qua openapi-fetch
- Print response theo format đẹp
- Type-check bằng `tsc --noEmit` → 0 errors

---

## 🟡 Bài tập trung bình

### Ex 4: Versioning strategy (60 min)
- Thêm `/v2/tasks` với schema `Task` thay đổi: `priority` đổi thành `priorityScore: number` (1-100)
- Giữ `/v1/tasks` cũ
- Viết "deprecation policy": `/v1` deprecated 6 tháng sau ngày publish v2, thông báo qua header `Deprecation: true` và `Sunset: <date>`
- Document migration guide

### Ex 5: Pagination + sorting (60 min)
- BE: implement `listTasks` với Spring Data `Pageable`
- FE: tạo signal-based pagination component
- Test edge cases: page=0 size=0, page > totalPages, sort field không tồn tại

### Ex 6: Idempotency-Key (60 min)
- BE: middleware lưu key + response vào Redis với TTL 24h
- Khi nhận request lặp với cùng key → trả response cũ (không tạo task mới)
- Test: gọi POST 5 lần với cùng key → chỉ 1 task được tạo

---

## 🔴 Bài tập nâng cao

### Ex 7: Contract testing với Pact (90 min)
- Setup Pact consumer test ở FE: ghi expectations
- Publish pact file
- Setup Pact provider verification ở BE: verify provider thoả mãn contract
- CI: BE deploy chỉ khi pact verify pass

```ts
// FE consumer test
import { PactV3 } from '@pact-foundation/pact';

const provider = new PactV3({ consumer: 'web', provider: 'taskflow-api' });

it('lists tasks', () => {
  provider
    .given('user has 2 tasks')
    .uponReceiving('a request for tasks')
    .withRequest({ method: 'GET', path: '/v1/tasks', headers: { Authorization: 'Bearer token' } })
    .willRespondWith({ status: 200, body: { content: [...], totalElements: 2 } });

  return provider.executeTest(async (mockServer) => {
    // call API, assert
  });
});
```

---

## 🤖 AI Pair Programming Task (60 min)

**Prompt 1** (spec review):
> "Review file `taskflow-api.yaml`. Liệt kê 5 vấn đề: missing examples, inconsistent naming, schemas có thể tách reuse, security gaps. KHÔNG sửa, chỉ liệt kê."

**Prompt 2** (TDD prompt):
> "Generate 10 test case ý tưởng cho endpoint `POST /tasks`: valid input, validation failures, auth failures, idempotency, rate limit, edge cases. Format: Given/When/Then."

**Prompt 3** (codegen audit):
> "Đọc Java code generated từ spec. Có vấn đề gì với generated DTO không? (nullable handling, validation annotations, equals/hashCode). Đề xuất config thay đổi cho openapi-generator."

---

## ✅ Self-check

- [ ] OpenAPI spec pass Spectral lint không lỗi
- [ ] Prism mock server chạy được, FE gọi thành công
- [ ] BE generate được Java interfaces từ spec, build pass
- [ ] FE generate TS types, dùng openapi-fetch type-safe
- [ ] Tất cả error response dùng RFC 9457 Problem Details
- [ ] Pagination hoạt động đúng (page, size, sort)
- [ ] Có ít nhất 1 contract test (Pact hoặc test manual)

---

## 📎 References

- OpenAPI 3.1 spec: https://spec.openapis.org/oas/v3.1.0
- Spectral: https://stoplight.io/open-source/spectral
- Prism: https://stoplight.io/open-source/prism
- openapi-typescript: https://openapi-ts.dev/
- Pact: https://docs.pact.io/
- Zalando RESTful API Guidelines: https://opensource.zalando.com/restful-api-guidelines/

---

## 📝 Daily journal

1. Contract-first đem lại lợi ích gì cụ thể trong dự án của bạn?
2. Bạn xử lý "schema evolution" thế nào khi prod đã có client tiêu thụ API?
3. Mock server giúp tăng tốc dev FE bao nhiêu? Có rủi ro gì không?
