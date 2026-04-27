# Day 13 — REST API Basics + DTOs

> 🎯 **Mục tiêu**: Build idiomatic REST APIs với Spring MVC. Phân biệt entity vs DTO, version, document.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. REST principles (tóm tắt nhanh)

- **Resources** identified by URLs: `/users/123`
- **HTTP methods** = action: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
- **Stateless**: each request standalone (auth via token, not session)
- **Hypermedia** (HATEOAS) — optional, không phổ biến lắm
- **Status codes**: 2xx success, 4xx client error, 5xx server error

### 2. Resource naming conventions

✅ **Good**:
```
GET    /users              # list users
POST   /users              # create user
GET    /users/{id}         # get one
PUT    /users/{id}         # full update
PATCH  /users/{id}         # partial update
DELETE /users/{id}         # delete

GET    /users/{id}/orders  # nested resources
POST   /users/{id}/orders
```

❌ **Bad**:
```
POST /createUser           # verb in URL
GET  /getUser?id=123       # not RESTful
GET  /users/{id}/delete    # action in URL
```

### 3. HTTP status codes — đúng chuẩn

| Code | Use |
|---|---|
| 200 OK | Successful GET, PUT, PATCH (with body) |
| 201 Created | Successful POST creating resource |
| 202 Accepted | Async accepted, not yet completed |
| 204 No Content | Successful DELETE, PUT (without body) |
| 400 Bad Request | Validation error, malformed body |
| 401 Unauthorized | No/invalid auth |
| 403 Forbidden | Authenticated but not authorized |
| 404 Not Found | Resource not exist |
| 409 Conflict | Duplicate / state conflict |
| 422 Unprocessable Entity | Semantically invalid (alternative to 400) |
| 429 Too Many Requests | Rate limit |
| 500 Internal Server Error | Unexpected server error |
| 503 Service Unavailable | Maintenance, overloaded |

### 4. Spring MVC mapping

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    private final UserService service;
    
    public UserController(UserService service) {
        this.service = service;
    }
    
    @GetMapping
    public List<UserResponse> list() {
        return service.findAll();
    }
    
    @GetMapping("/{id}")
    public UserResponse get(@PathVariable UUID id) {
        return service.find(id);
    }
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public UserResponse create(@RequestBody @Valid CreateUserRequest req) {
        return service.create(req);
    }
    
    @PutMapping("/{id}")
    public UserResponse update(@PathVariable UUID id, @RequestBody @Valid UpdateUserRequest req) {
        return service.update(id, req);
    }
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable UUID id) {
        service.delete(id);
    }
}
```

### 5. Parameter binding

```java
// Path variable
@GetMapping("/{id}")
public X get(@PathVariable UUID id) { ... }

// Query parameter
@GetMapping
public X list(
    @RequestParam(required = false) String search,
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "20") int size,
    @RequestParam(defaultValue = "createdAt,DESC") String sort
) { ... }

// Pageable - Spring shortcut
@GetMapping
public Page<X> list(Pageable pageable) { ... }
// → ?page=0&size=20&sort=name,ASC

// Multiple values
@GetMapping
public X list(@RequestParam List<String> tags) { ... }
// → ?tags=a&tags=b&tags=c

// Header
@GetMapping
public X get(@RequestHeader("X-API-Key") String apiKey) { ... }

// Cookie
@GetMapping
public X get(@CookieValue(value = "tracker", required = false) String trackerId) { ... }

// Whole HttpServletRequest (rare)
@GetMapping
public X get(HttpServletRequest request) { ... }
```

### 6. Request body

```java
@PostMapping
public Response create(@RequestBody @Valid CreateRequest req) { ... }

// File upload
@PostMapping("/upload")
public Response upload(
    @RequestPart("metadata") @Valid Metadata metadata,
    @RequestPart("file") MultipartFile file
) { ... }
```

### 7. Response

```java
// Plain object → JSON via Jackson
@GetMapping("/{id}")
public UserResponse get(...) { ... }

// ResponseEntity for full control
@GetMapping("/{id}")
public ResponseEntity<UserResponse> get(@PathVariable UUID id) {
    return service.find(id)
        .map(ResponseEntity::ok)
        .orElse(ResponseEntity.notFound().build());
}

// Custom headers
@PostMapping
public ResponseEntity<UserResponse> create(...) {
    var user = service.create(...);
    return ResponseEntity
        .created(URI.create("/api/users/" + user.id()))
        .header("X-Created-By", "system")
        .body(user);
}
```

### 8. **DTO** vs Entity — quan trọng!

❌ **Anti-pattern**: expose entity trực tiếp:
```java
@GetMapping("/{id}")
public User get(@PathVariable UUID id) {  // BAD - leak everything
    return repository.findById(id).orElseThrow();
}
```

Vấn đề:
- **Leak internal structure** (lazy fields, audit fields, password hash...)
- **Coupling** API với DB schema
- **Versioning impossible** without breaking
- **Security**: client may set fields shouldn't be modifiable
- **Performance**: serialization của entire graph (Hibernate lazy loading hell)

✅ **DTO pattern**:
```java
// Entity
@Entity
@Table(name = "users")
public class User {
    @Id UUID id;
    String email;
    String passwordHash;
    String firstName;
    String lastName;
    Instant createdAt;
    Instant updatedAt;
    @Version int version;
    boolean active;
    Set<Role> roles;
    // ...
}

// Request DTOs
public record CreateUserRequest(
    @Email @NotBlank String email,
    @NotBlank @Size(min = 8) String password,
    @NotBlank String firstName,
    @NotBlank String lastName
) {}

public record UpdateUserRequest(
    String firstName,
    String lastName
) {}

// Response DTOs
public record UserResponse(
    UUID id,
    String email,
    String firstName,
    String lastName,
    Instant createdAt
    // KHÔNG expose passwordHash, version, internal fields
) {
    public static UserResponse from(User user) {
        return new UserResponse(
            user.getId(),
            user.getEmail(),
            user.getFirstName(),
            user.getLastName(),
            user.getCreatedAt()
        );
    }
}
```

### 9. Mapper strategies

**Manual** (record `from()` static method):
```java
public record UserResponse(...) {
    public static UserResponse from(User user) { ... }
}
```

**MapStruct** (annotation processor, generates code):
```java
@Mapper(componentModel = "spring")
public interface UserMapper {
    UserResponse toResponse(User entity);
    User toEntity(CreateUserRequest req);
    void update(@MappingTarget User target, UpdateUserRequest req);
}
```

**Manual mapper class**:
```java
@Component
public class UserMapper {
    public UserResponse toResponse(User user) { ... }
    public User toEntity(CreateUserRequest req) { ... }
}
```

> 🎯 Tradeoffs: MapStruct nhanh + ít code, nhưng lazy/complex mapping khó debug. Manual rõ ràng nhưng verbose. Plan này dùng manual hoặc record `from()`.

### 10. Pagination response

```java
public record PageResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean hasNext
) {
    public static <E, R> PageResponse<R> from(Page<E> page, Function<E, R> mapper) {
        return new PageResponse<>(
            page.getContent().stream().map(mapper).toList(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.hasNext()
        );
    }
}

@GetMapping
public PageResponse<UserResponse> list(Pageable pageable) {
    var page = service.findAll(pageable);
    return PageResponse.from(page, UserResponse::from);
}
```

### 11. API versioning strategies

| Strategy | Example | Pros/Cons |
|---|---|---|
| URL path | `/api/v1/users` | ✅ simple, visible<br>❌ hard to deprecate cleanly |
| Header | `Accept: application/vnd.app.v1+json` | ✅ clean URLs<br>❌ less visible |
| Query param | `/api/users?version=1` | ❌ not RESTful |
| Subdomain | `v1.api.example.com` | ✅ infra-level<br>❌ DNS overhead |

→ Plan này dùng URL path versioning.

### 12. Documentation với SpringDoc OpenAPI

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.6.0</version>
</dependency>
```

→ Tự động generate OpenAPI spec + Swagger UI.

```yaml
springdoc:
  swagger-ui:
    path: /swagger-ui
    operations-sorter: method
  api-docs:
    path: /v3/api-docs
```

Visit: `http://localhost:8080/swagger-ui`

Annotations enrich:
```java
@Tag(name = "Users", description = "User management API")
@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    @Operation(summary = "Create new user", description = "...")
    @ApiResponses({
        @ApiResponse(responseCode = "201", description = "Created"),
        @ApiResponse(responseCode = "400", description = "Validation failed"),
        @ApiResponse(responseCode = "409", description = "Email already exists")
    })
    @PostMapping
    public UserResponse create(@RequestBody @Valid CreateUserRequest req) { ... }
}
```

---

## 🧪 Code-along (60 min)

### Setup

```bash
mkdir ~/dev/playground/day13 && cd $_

curl -sG https://start.spring.io/starter.zip \
  -d type=maven-project -d language=java -d bootVersion=4.0.5 \
  -d baseDir=rest-api-demo \
  -d groupId=vn.mentoring -d artifactId=rest-api-demo \
  -d packageName=vn.mentoring.rest \
  -d javaVersion=25 \
  -d dependencies=web,validation,actuator \
  -o app.zip
unzip app.zip && cd rest-api-demo
```

Add SpringDoc to `pom.xml`:
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.6.0</version>
</dependency>
```

### Implement: Book CRUD API

```java
// domain/Book.java
package vn.mentoring.rest.domain;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

public class Book {
    private UUID id;
    private String title;
    private String author;
    private String isbn;
    private BigDecimal price;
    private int stock;
    private Instant createdAt;
    private Instant updatedAt;

    // constructors, getters, setters (or use Lombok)
    public Book() {}
    public Book(UUID id, String title, String author, String isbn,
                BigDecimal price, int stock, Instant createdAt, Instant updatedAt) {
        this.id = id; this.title = title; this.author = author; this.isbn = isbn;
        this.price = price; this.stock = stock;
        this.createdAt = createdAt; this.updatedAt = updatedAt;
    }
    // ... getters/setters
}
```

```java
// dto/CreateBookRequest.java
package vn.mentoring.rest.dto;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;

public record CreateBookRequest(
    @NotBlank @Size(max = 200) String title,
    @NotBlank @Size(max = 100) String author,
    @NotBlank @Pattern(regexp = "\\d{13}") String isbn,
    @NotNull @DecimalMin("0.0") BigDecimal price,
    @Min(0) int stock
) {}

// UpdateBookRequest.java — partial update
public record UpdateBookRequest(
    @Size(max = 200) String title,
    @Size(max = 100) String author,
    @DecimalMin("0.0") BigDecimal price,
    @Min(0) Integer stock  // Integer to allow null
) {}

// BookResponse.java
public record BookResponse(
    UUID id,
    String title,
    String author,
    String isbn,
    BigDecimal price,
    int stock,
    Instant createdAt
) {
    public static BookResponse from(Book book) {
        return new BookResponse(
            book.getId(), book.getTitle(), book.getAuthor(), book.getIsbn(),
            book.getPrice(), book.getStock(), book.getCreatedAt()
        );
    }
}
```

```java
// repository/BookRepository.java — in-memory for now
package vn.mentoring.rest.repository;

import org.springframework.stereotype.Repository;
import vn.mentoring.rest.domain.Book;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

@Repository
public class BookRepository {
    private final Map<UUID, Book> store = new ConcurrentHashMap<>();

    public List<Book> findAll() {
        return new ArrayList<>(store.values());
    }

    public Optional<Book> findById(UUID id) {
        return Optional.ofNullable(store.get(id));
    }

    public boolean existsByIsbn(String isbn) {
        return store.values().stream().anyMatch(b -> b.getIsbn().equals(isbn));
    }

    public Book save(Book book) {
        if (book.getId() == null) book.setId(UUID.randomUUID());
        store.put(book.getId(), book);
        return book;
    }

    public void deleteById(UUID id) {
        store.remove(id);
    }
}
```

```java
// service/BookService.java
package vn.mentoring.rest.service;

import org.springframework.stereotype.Service;
import vn.mentoring.rest.domain.Book;
import vn.mentoring.rest.dto.*;
import vn.mentoring.rest.repository.BookRepository;

import java.time.Instant;
import java.util.List;
import java.util.UUID;

@Service
public class BookService {
    private final BookRepository repository;

    public BookService(BookRepository repository) {
        this.repository = repository;
    }

    public List<BookResponse> findAll() {
        return repository.findAll().stream()
            .map(BookResponse::from)
            .toList();
    }

    public BookResponse find(UUID id) {
        return repository.findById(id)
            .map(BookResponse::from)
            .orElseThrow(() -> new BookNotFoundException(id));
    }

    public BookResponse create(CreateBookRequest req) {
        if (repository.existsByIsbn(req.isbn())) {
            throw new DuplicateIsbnException(req.isbn());
        }
        var now = Instant.now();
        var book = new Book(
            null, req.title(), req.author(), req.isbn(),
            req.price(), req.stock(), now, now
        );
        return BookResponse.from(repository.save(book));
    }

    public BookResponse update(UUID id, UpdateBookRequest req) {
        var book = repository.findById(id)
            .orElseThrow(() -> new BookNotFoundException(id));
        if (req.title() != null) book.setTitle(req.title());
        if (req.author() != null) book.setAuthor(req.author());
        if (req.price() != null) book.setPrice(req.price());
        if (req.stock() != null) book.setStock(req.stock());
        book.setUpdatedAt(Instant.now());
        return BookResponse.from(repository.save(book));
    }

    public void delete(UUID id) {
        if (repository.findById(id).isEmpty()) {
            throw new BookNotFoundException(id);
        }
        repository.deleteById(id);
    }
}

// Exceptions
class BookNotFoundException extends RuntimeException {
    public BookNotFoundException(UUID id) {
        super("Book not found: " + id);
    }
}
class DuplicateIsbnException extends RuntimeException {
    public DuplicateIsbnException(String isbn) {
        super("Duplicate ISBN: " + isbn);
    }
}
```

```java
// controller/BookController.java
package vn.mentoring.rest.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;
import java.util.List;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/books")
@Tag(name = "Books", description = "Book management API")
public class BookController {

    private final BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    @GetMapping
    @Operation(summary = "List all books")
    public List<BookResponse> list() {
        return service.findAll();
    }

    @GetMapping("/{id}")
    @Operation(summary = "Get book by ID")
    public BookResponse get(@PathVariable UUID id) {
        return service.find(id);
    }

    @PostMapping
    @Operation(summary = "Create a new book")
    public ResponseEntity<BookResponse> create(@RequestBody @Valid CreateBookRequest req) {
        var created = service.create(req);
        return ResponseEntity
            .created(URI.create("/api/v1/books/" + created.id()))
            .body(created);
    }

    @PatchMapping("/{id}")
    @Operation(summary = "Partial update")
    public BookResponse update(
        @PathVariable UUID id,
        @RequestBody @Valid UpdateBookRequest req
    ) {
        return service.update(id, req);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @Operation(summary = "Delete book")
    public void delete(@PathVariable UUID id) {
        service.delete(id);
    }
}
```

Run:
```bash
./mvnw spring-boot:run
```

Test với curl:
```bash
# Create
curl -X POST http://localhost:8080/api/v1/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Effective Java",
    "author": "Joshua Bloch",
    "isbn": "9780134685991",
    "price": 45.99,
    "stock": 10
  }'

# List
curl http://localhost:8080/api/v1/books | jq

# Get one
curl http://localhost:8080/api/v1/books/<id>

# Update
curl -X PATCH http://localhost:8080/api/v1/books/<id> \
  -H "Content-Type: application/json" \
  -d '{"price": 39.99}'

# Delete
curl -X DELETE -i http://localhost:8080/api/v1/books/<id>
```

Visit `http://localhost:8080/swagger-ui` để xem API docs.

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 13.1 — Add validation
Mở rộng `CreateBookRequest`:
- Title: 1-200 chars, không có ký tự đặc biệt `<>`
- Author: 1-100 chars
- ISBN: 13 digits hoặc 10 digits
- Price: 0-10000
- Publication year (mới thêm): 1900-current year

Test bad inputs return 400.

### Bài 13.2 — Pagination + sorting

Convert `GET /books` thành paginated:
```
GET /api/v1/books?page=0&size=10&sort=title,ASC
```

Implement pagination thủ công (chưa dùng JPA Pageable):
- Method `findAll(int page, int size, String sortField, String sortDir)`
- Return `PageResponse<BookResponse>`

### Bài 13.3 — Filter by query params

Add query params:
- `?author=Bloch` → filter by author (contains, case-insensitive)
- `?minPrice=10&maxPrice=50` → price range
- `?inStock=true` → only books with stock > 0

Combine with pagination.

---

## 🟡 Bài tập trung bình (60 min)

### Bài 13.4 — Nested resources

Thêm `Review`:
- `Book` có nhiều `Review`
- `Review` có `id`, `bookId`, `rating (1-5)`, `comment`, `author`, `createdAt`

Endpoints:
- `GET /api/v1/books/{bookId}/reviews` — list reviews of a book
- `POST /api/v1/books/{bookId}/reviews` — add review
- `DELETE /api/v1/books/{bookId}/reviews/{reviewId}` — delete review

DTOs:
- `ReviewResponse`, `CreateReviewRequest`
- `BookResponse` có `int reviewCount`, `double avgRating`

### Bài 13.5 — File upload

Endpoint `POST /api/v1/books/{id}/cover`:
- Multipart upload image (jpg, png; max 5MB)
- Save to disk hoặc in-memory
- Return URL: `GET /api/v1/books/{id}/cover` để fetch image

Validate:
- Content type
- File size
- Image extension

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 13.6 — API versioning

Implement v2 của books API:
- `GET /api/v2/books` — return `BookResponseV2` với additional fields (e.g., `coverUrl`, `tags`)
- Support cả v1 và v2 cùng lúc
- Document trong Swagger UI

Thử 2 strategies:
1. URL path versioning (folder `controller.v1`, `controller.v2`)
2. Header versioning (`Accept: application/vnd.app.v2+json`)

Compare DX của 2 cách.

### Bài 13.7 — HATEOAS (intro)

Add Spring HATEOAS:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

Modify `BookResponse` thành `EntityModel<BookResponse>` với links:
```json
{
  "id": "...",
  "title": "...",
  "_links": {
    "self": {"href": "/api/v1/books/{id}"},
    "reviews": {"href": "/api/v1/books/{id}/reviews"},
    "delete": {"href": "/api/v1/books/{id}", "type": "DELETE"}
  }
}
```

> 💡 HATEOAS rất ít công ty dùng full, nhưng concept đáng biết.

---

## 🤖 AI Pair Programming Task

**Task**: Design REST API từ user stories.

User stories:
> "App quản lý events:
> - User tạo event với title, description, start time, location, capacity
> - User invite people qua email
> - Invitee accept/decline
> - Owner có thể edit event hoặc cancel
> - Anyone với link có thể view (public read)
> - Filter events: my events, upcoming, past, by date range
> - Pagination, search by title"

Yêu cầu Claude Code:
```
> Design REST API:
> 1. List resources + URL patterns
> 2. Define DTOs (Request, Response) — dùng records
> 3. Map status codes cho mỗi endpoint
> 4. Identify validation rules
> 5. Plan versioning strategy
> 6. Output: spec.md với full table
> 
> KHÔNG implement code. Chỉ design + spec.
> Plan-first.
```

Critique:
```
> Review spec:
> 1. Resource model có RESTful không?
> 2. Có verb in URL không (anti-pattern)?
> 3. Status codes có phù hợp?
> 4. DTOs có over-fetch hoặc under-fetch?
> 5. Edge cases gì miss (cancel by non-owner, double-invite, etc.)?
```

---

## ✅ Self-check

- [ ] Hiểu REST principles + status codes
- [ ] `@RestController`, `@RequestMapping`, các HTTP method annotations
- [ ] Path/query/header/cookie parameters
- [ ] DTO pattern (request, response, separate from entity)
- [ ] Bean validation với JSR-303
- [ ] `ResponseEntity` cho full control
- [ ] Pagination response
- [ ] API versioning strategy
- [ ] OpenAPI / Swagger UI

---

## 📎 References
- [Spring Web MVC docs](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [REST API Tutorial](https://restfulapi.net/)
- [SpringDoc OpenAPI](https://springdoc.org/)
- [HTTP status codes guide](https://httpstatuses.com/)

## 📝 Daily Journal
1. Vì sao DTO quan trọng? Bạn từng leak entity ra ngoài chưa?
2. Pagination hay Page<T> Spring built-in vs custom — bạn prefer cái nào?
3. URL path vs header versioning — production của bạn dùng gì?

---
**Tomorrow**: Day 14 — Validation + Exception handling (RFC 7807).
