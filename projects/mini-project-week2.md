# Mini-Project Week 2: Spring Boot 4 REST API - Library Management

**Days**: 13-15 (giữa Phase 2)
**Effort**: ~8 hours
**Skill check**: Spring Boot 4, REST, validation, JPA basics

## 🎯 Yêu cầu

REST API quản lý sách + mượn trả:
- CRUD Books (`/api/v1/books`)
- CRUD Members (`/api/v1/members`)
- Borrow/Return (`/api/v1/loans`)
- Search books by title/author

## 📋 Endpoints

```
GET    /api/v1/books              -- list, paginated, sortable
POST   /api/v1/books              -- create
GET    /api/v1/books/{id}         -- detail
PUT    /api/v1/books/{id}         -- update
DELETE /api/v1/books/{id}         -- soft delete
GET    /api/v1/books/search?q=    -- search title/author

GET    /api/v1/members            -- list
POST   /api/v1/members            -- register
GET    /api/v1/members/{id}/loans -- borrowed books

POST   /api/v1/loans              -- borrow {bookId, memberId}
PUT    /api/v1/loans/{id}/return  -- return book
GET    /api/v1/loans?overdue=true -- overdue list
```

## 📦 Tech requirements

- Spring Boot 4.0.x
- PostgreSQL 17 (Docker)
- Flyway migrations
- Bean Validation (jakarta.validation)
- Problem Details (RFC 7807) cho errors
- OpenAPI/Swagger
- Pagination Spring Data
- @ControllerAdvice global exception
- Logback structured JSON
- Actuator health/metrics

## 🏗️ Schema

```sql
-- V1__init.sql
CREATE TABLE books (
    id UUID PRIMARY KEY,
    isbn VARCHAR(13) UNIQUE NOT NULL,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(255) NOT NULL,
    total_copies INT NOT NULL CHECK (total_copies >= 0),
    available_copies INT NOT NULL CHECK (available_copies >= 0),
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE members (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    joined_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE loans (
    id UUID PRIMARY KEY,
    book_id UUID NOT NULL REFERENCES books(id),
    member_id UUID NOT NULL REFERENCES members(id),
    borrowed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    due_at TIMESTAMPTZ NOT NULL,
    returned_at TIMESTAMPTZ,
    INDEX idx_loans_member (member_id),
    INDEX idx_loans_overdue (due_at) WHERE returned_at IS NULL
);
```

## 🧪 Business rules

1. Member tối đa 5 loans active cùng lúc
2. Loan default = 14 ngày
3. Overdue = chưa return + due_at < now()
4. Không borrow nếu `available_copies = 0`
5. Return: `available_copies += 1`
6. Soft delete book chỉ được nếu không có active loans

## ✅ Acceptance criteria

- [ ] All endpoints work + return proper status codes
- [ ] Validation errors return RFC 7807 format
- [ ] OpenAPI accessible tại `/swagger-ui.html`
- [ ] Tests:
  - [ ] Unit tests services (Mockito)
  - [ ] Integration tests với Testcontainers PG
  - [ ] @WebMvcTest cho controllers
- [ ] Coverage ≥ 75% line, mutation ≥ 60%
- [ ] Flyway migrations idempotent
- [ ] Docker Compose up working: `docker compose up`
- [ ] Postman collection để test

## 🔴 Stretch

- [ ] Audit log table (who created/updated)
- [ ] @Async send email reminder cho overdue
- [ ] Export overdue list to PDF/CSV
- [ ] Caching cho search (Redis)
- [ ] Rate limit search endpoint

## 🤖 AI Pair task

1. Spec-driven: viết `API-SPEC.md` với example requests/responses trước
2. Generate Spring Boot project skeleton từ spec
3. Tests trước, impl sau (TDD)
4. AI generate Postman collection từ OpenAPI

## 📤 Submission

GitHub repo + README + RETRO.md + screencast 3-5 min.
