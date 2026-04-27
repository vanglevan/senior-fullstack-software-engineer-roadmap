# Day 62 — DDD Bounded Contexts & Service Boundaries

## 🎯 Mục tiêu hôm nay

- Hiểu **DDD strategic patterns**: Bounded Context, Ubiquitous Language, Context Map.
- Áp dụng để định nghĩa **service boundaries** chính xác.
- Viết **OpenAPI contracts** cho 3 services TaskFlow đầu tiên.
- Hiểu **anti-corruption layer** và khi nào cần.

**Effective time**: 4–5h.

---

## 📚 1. Lý thuyết (75 min)

### 1.1. Domain-Driven Design — strategic patterns

DDD có 2 phần:
- **Tactical**: Entity, Value Object, Aggregate, Repository (Day 15 đã touch)
- **Strategic**: Bounded Context, Ubiquitous Language, Context Map ← **focus hôm nay**

### 1.2. Ubiquitous Language

> Một **ngôn ngữ thống nhất** giữa business + tech, dùng trong code + DB + UI + tài liệu.

**Anti-pattern**: business gọi "Customer", code gọi "User", DB gọi "Account" → bug nghiệp vụ + giao tiếp lặp lại.

**Practice**: trong mỗi feature, có **glossary** trong CLAUDE.md với domain terms tiếng Anh chuẩn.

### 1.3. Bounded Context

> **Boundary** trong đó 1 model có ý nghĩa **nhất quán**.

**Key insight**: 1 từ có thể có **2 nghĩa khác nhau** ở 2 context khác nhau — đó là dấu hiệu **2 bounded contexts**.

**Ví dụ TaskFlow**:
- Trong **Identity context**: `User` = email, password hash, role, last_login
- Trong **Collaboration context**: `User` = name, avatar, workspace memberships
- Trong **Notification context**: `User` = user_id, email, notification_preferences

→ 3 bounded contexts có 3 **representation khác nhau** của "User". Đừng cố nhồi vào 1 entity!

### 1.4. Context Map

Diagram hiển thị **mối quan hệ giữa các bounded context**:

```
┌─────────────┐      ┌─────────────────┐
│  Identity   │ ◄──► │  Collaboration  │
│  Context    │      │  Context        │
└─────────────┘      └────────┬────────┘
                              │
                              ▼
                     ┌─────────────────┐
                     │  Notification   │
                     │  Context        │
                     └─────────────────┘
```

**Relationship types**:

| Type | Symbol | Mô tả |
|---|---|---|
| **Partnership** | `<──>` | 2 team cùng evolve, share schedule |
| **Shared Kernel** | shared box | Share 1 phần code/schema (rủi ro!) |
| **Customer/Supplier** | `D ◄── U` | Upstream supplier, downstream customer |
| **Conformist** | `── conform ──►` | Downstream chấp nhận model upstream |
| **Anticorruption Layer (ACL)** | `── ACL ──►` | Translate model upstream → model riêng |
| **Open Host Service** | `── OHS ──►` | Upstream cung cấp protocol chuẩn cho mọi consumer |
| **Published Language** | `── PL ──►` | OHS + chuẩn (e.g., OpenAPI spec) |

### 1.5. Anti-Corruption Layer (ACL)

Khi service A consume service B, nhưng model B "khó dùng" (legacy, không sạch):

```
┌─────────┐    ┌──────────────────┐    ┌──────────┐
│ Service │───►│ ACL              │───►│ Service  │
│ A       │    │ (translate model)│    │ B (legacy)│
└─────────┘    └──────────────────┘    └──────────┘
```

ACL = adapter trong A, biến model B → model A clean. **A không bị "lây nhiễm" model B**.

**Use case**: tích hợp với 3rd-party API có schema xấu, hoặc legacy service.

### 1.6. Sub-domain types

| Type | Đặc điểm | Strategy |
|---|---|---|
| **Core domain** | Lợi thế cạnh tranh, unique | Đầu tư mạnh, build in-house |
| **Supporting** | Cần thiết nhưng không unique | Build đơn giản, có thể outsource |
| **Generic** | Common (auth, email) | Mua / dùng SaaS |

**TaskFlow**:
- Core: collaboration features (drag-drop, real-time)
- Supporting: workspace management, file storage
- Generic: auth (có thể dùng Auth0/Clerk), email (Resend), payment (Stripe)

> 💡 **Insight**: Generic subdomain → ưu tiên dùng SaaS. Đừng tự build login system phức tạp khi Auth0/Clerk làm tốt hơn.

### 1.7. Strategic vs Tactical decision

**Strategic decisions** (Day 61–62):
- Có nên microservice không?
- Bounded context như nào?
- Service nào upstream/downstream?

**Tactical decisions** (đã học Phase 2):
- Entity vs Value Object?
- Aggregate root nào?
- Repository pattern?

→ **Strategic SAI** thì tactical đúng cũng vô dụng.

---

## 🧪 2. Code-along (75 min): Define contracts cho 3 services

### Step 1: Identity Service contract

```yaml
# specs/identity-service.openapi.yaml
openapi: 3.1.0
info:
  title: Identity Service
  version: 1.0.0
  description: |
    Manages users, authentication, sessions.
    Bounded context: Identity.

paths:
  /api/auth/register:
    post:
      summary: Register new user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegisterRequest'
      responses:
        '201':
          description: Created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        '422':
          $ref: '#/components/responses/ValidationError'

  /api/auth/login:
    post:
      summary: Login with email/password
      # ...

  /api/users/{id}:
    get:
      summary: Get user public info (used by other services)
      parameters:
        - in: path
          name: id
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserPublic'

components:
  schemas:
    RegisterRequest:
      type: object
      required: [email, password, name]
      properties:
        email: { type: string, format: email }
        password: { type: string, minLength: 8 }
        name: { type: string, maxLength: 100 }

    UserPublic:
      type: object
      properties:
        id: { type: string, format: uuid }
        name: { type: string }
        avatarUrl: { type: string, format: uri, nullable: true }
      # KHÔNG expose email, role, lastLogin — chỉ Identity context cần
```

> **Quan trọng**: `UserPublic` ≠ `User` trong Identity context. Chỉ expose **những field service khác cần**.

### Step 2: Collaboration Service contract

```yaml
# specs/collaboration-service.openapi.yaml
openapi: 3.1.0
info:
  title: Collaboration Service
  version: 1.0.0

paths:
  /api/workspaces:
    get:
      summary: List user's workspaces
      security: [{ bearerAuth: [] }]
      # ...
    post:
      summary: Create workspace
      # ...

  /api/workspaces/{wsId}/boards:
    # ...

  /api/boards/{boardId}/tasks:
    # ...

components:
  schemas:
    Task:
      type: object
      properties:
        id: { type: string, format: uuid }
        title: { type: string }
        # ...
        assigneeId: { type: string, format: uuid }   # FK to User in Identity
        # KHÔNG embed full User object — chỉ ID
```

> **Pattern**: chỉ store `assigneeId` (foreign reference), không duplicate user data. Khi UI cần render → call Identity service `/api/users/{id}` (hoặc cache).

### Step 3: Notification Service contract (event-driven)

Notification service không expose nhiều REST. Nó **subscribe events**:

```yaml
# specs/notification-service.events.yaml
events:
  consumed:
    - name: TaskAssigned
      source: collaboration-service
      schema:
        type: object
        properties:
          taskId: { type: string, format: uuid }
          assigneeId: { type: string, format: uuid }
          assignerId: { type: string, format: uuid }
          taskTitle: { type: string }
          occurredAt: { type: string, format: date-time }

    - name: UserMentionedInComment
      source: collaboration-service
      schema:
        type: object
        properties:
          mentionedUserId: { type: string, format: uuid }
          commentId: { type: string, format: uuid }
          # ...

  published: []   # notification service không emit event nào public

paths:
  /api/notifications:
    get:
      summary: List my notifications
      security: [{ bearerAuth: [] }]
```

### Step 4: Context Map

```
┌──────────────────┐
│  Identity        │
│  (Open Host       │
│   Service: REST)  │
└────────┬─────────┘
         │ /api/users/{id}
         │ (Conformist)
         ▼
┌──────────────────┐                ┌──────────────────┐
│  Collaboration   │── events ────► │  Notification    │
│                  │ (Kafka topic)  │                  │
│  Publishes:      │                │  Subscribes:     │
│  - TaskAssigned  │                │  - TaskAssigned  │
│  - CommentPosted │                │  - CommentPosted │
└──────────────────┘                └──────────────────┘
```

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Vẽ Context Map cho TaskFlow

Bao gồm 5 contexts (Identity, Collaboration, Notification, Storage, Analytics).

Đánh dấu **relationship type** giữa từng cặp (Customer/Supplier? Conformist? OHS?).

**Output**: PNG diagram + giải thích bằng text.

### EX-2: Liệt kê Ubiquitous Language

Đọc lại description TaskFlow (capstone), liệt kê **20 thuật ngữ domain** quan trọng.

Với mỗi term: 1 dòng định nghĩa tiếng Anh + ghi rõ thuộc bounded context nào.

Ví dụ:

```
Workspace      [Collaboration]   A top-level container owned by an Owner, containing Boards.
Board          [Collaboration]   A Kanban-style container of Columns within a Workspace.
Member         [Collaboration]   A User with a role within a specific Workspace.
User           [Identity]        A registered account, identified by email.
Notification   [Notification]    An in-app or email message triggered by a domain event.
```

### EX-3: Identify shared kernel

Có thuật ngữ nào xuất hiện trong **2+ contexts** với **nghĩa khác nhau**? List ra.

Ví dụ: "User" trong Identity (full data) vs Collaboration (chỉ ID + name + avatar) → cần pattern xử lý.

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: Viết OpenAPI cho Notification Service

Service này có endpoint:
- `GET /api/notifications` — list (with pagination, filter unread)
- `PATCH /api/notifications/{id}/read`
- `PATCH /api/notifications/read-all`
- `GET /api/notifications/preferences`
- `PUT /api/notifications/preferences`

Define schemas đầy đủ + error responses (RFC 7807).

Validate file với:
```bash
npx @redocly/cli lint specs/notification-service.openapi.yaml
```

### EX-5: Define event schemas (AsyncAPI)

[AsyncAPI](https://www.asyncapi.com/) là OpenAPI cho async events.

Define **AsyncAPI 3.0 spec** cho 3 events:
- `TaskAssigned`
- `TaskCommentPosted`
- `WorkspaceMemberInvited`

Mỗi event: name, channel (Kafka topic), payload schema, headers (correlationId, sourceService).

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Migration plan với Anti-Corruption Layer

Scenario: TaskFlow đang **monolith**. Bạn muốn tách `notification-service` ra **trước**.

Vấn đề: monolith hiện có 50 chỗ gọi `notificationService.send(...)` trực tiếp.

**Task**: thiết kế migration plan có ACL:

1. Bước 1: Define contract REST/event của notification-service mới.
2. Bước 2: Implement notification-service riêng (vẫn dùng cùng DB tạm thời).
3. Bước 3: Tạo **NotificationServiceClient** (HTTP/gRPC) trong monolith — đây là ACL.
4. Bước 4: Migrate 50 call site từng cái một, behind feature flag.
5. Bước 5: Khi 100% migrated, tách DB ra.
6. Bước 6: Remove old code.

Vẽ diagram trước/sau + viết step-by-step plan.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi có 3 OpenAPI specs cho 3 services: identity, collaboration, notification.

Đính kèm cả 3 specs.

Phân tích:

1. Có "leaky abstraction" nào không? (e.g., service A expose internal entity ra)
2. Naming có nhất quán không? (Resource cùng nghĩa có khác tên?)
3. Error response format có chuẩn RFC 7807 không?
4. Versioning strategy: hiện tại không có. Đề xuất 2 approach.
5. Có 3 endpoint nào BREAKING change rủi ro nhất khi evolve? Tại sao?

Output: review report dạng markdown, không sửa file.
```

---

## ✅ 7. Self-check

- [ ] Định nghĩa được Bounded Context, Ubiquitous Language, Context Map.
- [ ] Phân biệt Customer/Supplier vs Conformist vs ACL.
- [ ] Vẽ được context map cho 1 domain.
- [ ] Viết được OpenAPI spec cho 1 service.
- [ ] Hiểu khi nào cần Anti-Corruption Layer.

---

## 📎 References

- 📘 *Domain-Driven Design Distilled* — Vaughn Vernon (~150 trang, dễ đọc)
- 📘 *Implementing DDD* — Vaughn Vernon (sâu hơn)
- 📝 [Bounded Context — Martin Fowler](https://martinfowler.com/bliki/BoundedContext.html)
- 📝 [Context Mapping — DDD Crew](https://github.com/ddd-crew/context-mapping)
- 🎥 ["Modeling DDD Bounded Contexts" — Eric Evans](https://www.youtube.com/watch?v=am-HXycfalo)
- 🌐 [AsyncAPI 3.0 docs](https://www.asyncapi.com/docs)

---

## 📝 Daily journal prompt

> Trong project hiện tại của bạn, có "leaky abstraction" nào không? Có entity nào "biết quá nhiều" về context không thuộc về nó? Nếu sửa 1 chỗ, sửa chỗ nào trước?
