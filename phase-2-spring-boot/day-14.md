# Day 14 — Validation + Exception Handling (RFC 7807)

> 🎯 **Mục tiêu**: Validate input đúng cách, return error response chuẩn `application/problem+json` (RFC 7807).

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Bean Validation (Jakarta Validation 3.1)

Annotations phổ biến:
- `@NotNull`, `@NotBlank` (string: not null + not empty + not whitespace), `@NotEmpty` (collection: not null + not empty)
- `@Size(min, max)` cho String/Collection
- `@Min`, `@Max`, `@Positive`, `@Negative`
- `@Email`, `@Pattern(regexp = "...")`
- `@Past`, `@Future`, `@PastOrPresent`, `@FutureOrPresent`
- `@Valid` để cascade validate nested object

### 2. Validation groups

Khi cùng 1 DTO dùng cho create/update với rule khác nhau:

```java
public interface OnCreate {}
public interface OnUpdate {}

public record UserDto(
    @Null(groups = OnCreate.class)
    @NotNull(groups = OnUpdate.class)
    Long id,
    @NotBlank String name
) {}

@PostMapping
public UserDto create(@Validated(OnCreate.class) @RequestBody UserDto dto) { ... }
```

### 3. RFC 7807 — Problem Details

Chuẩn IETF cho HTTP API errors. Spring Boot 3+ hỗ trợ native qua `ProblemDetail`.

```json
{
  "type": "https://example.com/errors/validation",
  "title": "Validation failed",
  "status": 400,
  "detail": "name must not be blank",
  "instance": "/users",
  "errors": [
    {"field": "name", "message": "must not be blank"}
  ]
}
```

Bật trong `application.yml`:
```yaml
spring:
  mvc:
    problemdetails:
      enabled: true
```

### 4. `@ControllerAdvice` vs `@RestControllerAdvice`

- `@ControllerAdvice`: applies to all `@Controller`
- `@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody` (return JSON)
- Có thể giới hạn scope: `@RestControllerAdvice(basePackages = "...")`

---

## 🧪 Code-along (90 min)

### Step 1: Custom validator

```java
@Target({FIELD, PARAMETER})
@Retention(RUNTIME)
@Constraint(validatedBy = StrongPasswordValidator.class)
public @interface StrongPassword {
    String message() default "Password must be ≥8 chars, contain uppercase, lowercase, digit, special char";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class StrongPasswordValidator implements ConstraintValidator<StrongPassword, String> {
    private static final Pattern PATTERN = Pattern.compile(
        "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&]).{8,}$"
    );
    @Override
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value != null && PATTERN.matcher(value).matches();
    }
}
```

Use:
```java
public record SignupDto(
    @Email String email,
    @StrongPassword String password
) {}
```

### Step 2: Global exception handler với ProblemDetail

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        pd.setType(URI.create("https://api.example.com/errors/validation"));
        pd.setTitle("Validation failed");

        var errors = ex.getBindingResult().getFieldErrors().stream()
            .map(fe -> Map.of("field", fe.getField(), "message", fe.getDefaultMessage()))
            .toList();
        pd.setProperty("errors", errors);
        pd.setProperty("timestamp", Instant.now());
        return pd;
    }

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setType(URI.create("https://api.example.com/errors/not-found"));
        pd.setTitle("Resource not found");
        return pd;
    }

    @ExceptionHandler(BusinessException.class)
    public ProblemDetail handleBusiness(BusinessException ex) {
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
        pd.setProperty("errorCode", ex.getCode());
        return pd;
    }

    // Fallback - đừng leak stack trace ra production
    @ExceptionHandler(Exception.class)
    public ProblemDetail handleUnexpected(Exception ex) {
        log.error("Unexpected error", ex);
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR,
            "An unexpected error occurred. Please contact support.");
    }
}
```

### Step 3: Domain exception base class

```java
public abstract class BusinessException extends RuntimeException {
    private final String code;
    protected BusinessException(String code, String message) {
        super(message);
        this.code = code;
    }
    public String getCode() { return code; }
}

public class ResourceNotFoundException extends BusinessException {
    public ResourceNotFoundException(String resource, Object id) {
        super("NOT_FOUND", "%s with id %s not found".formatted(resource, id));
    }
}
```

### Step 4: Method-level validation

```java
@RestController
@Validated // bật validation cho @PathVariable, @RequestParam
public class ProductController {

    @GetMapping("/products/{id}")
    public Product getOne(@PathVariable @Min(1) Long id) { ... }

    @GetMapping("/products")
    public List<Product> search(
        @RequestParam @Size(min = 2, max = 50) String q,
        @RequestParam(defaultValue = "0") @Min(0) int page
    ) { ... }
}
```

`ConstraintViolationException` cần handler riêng:
```java
@ExceptionHandler(ConstraintViolationException.class)
public ProblemDetail handleConstraintViolation(ConstraintViolationException ex) {
    var pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Invalid request parameters");
    var errors = ex.getConstraintViolations().stream()
        .map(v -> Map.of("path", v.getPropertyPath().toString(), "message", v.getMessage()))
        .toList();
    pd.setProperty("errors", errors);
    return pd;
}
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **Custom annotation `@VietnamPhone`** validate format 10 số bắt đầu `0`.
2. **DateRange validator**: nested constraint trên DTO `{startDate, endDate}` đảm bảo `startDate < endDate`. Dùng class-level `@Constraint`.
3. **i18n messages**: thay vì hardcode message, dùng `messages.properties` + `LocaleResolver` để hỗ trợ tiếng Anh + tiếng Việt.

## 🟡 Bài tập trung bình (60 min)

**E-commerce checkout validation**:
- DTO `CheckoutDto { addressId, items: List<ItemDto>, paymentMethod }`
- Items: ≥1, mỗi item `quantity ∈ [1,99]`
- `@Valid` cascade validate
- Error response: liệt kê **TẤT CẢ** field errors trong 1 response (không stop ở field đầu)
- Thêm field `errors[].rejectedValue` vào ProblemDetail để client dễ debug.

## 🔴 Bài tập nâng cao (90 min)

**Conditional validation**:
Nếu `paymentMethod == "CARD"` thì `cardNumber`, `cvv`, `expiryDate` bắt buộc. Nếu `paymentMethod == "COD"` thì không cần. Implement bằng:
- Option A: class-level `@Constraint` + custom validator
- Option B: validation groups + dynamic group selection trong controller

Compare 2 approaches, write README giải thích trade-offs.

---

## 🤖 AI Pair Programming Task

> **Prompt**: "I have an exception hierarchy: `BusinessException` (abstract) → `ResourceNotFoundException`, `DuplicateResourceException`, `InvalidStateException`, `UnauthorizedActionException`. Generate a `GlobalExceptionHandler` with one `@ExceptionHandler` per type, returning RFC 7807 ProblemDetail with appropriate HTTP status. Map: NotFound=404, Duplicate=409, InvalidState=422, UnauthorizedAction=403. Include `errorCode` and `timestamp` properties. Add JavaDoc."

Sau khi AI generate:
1. Verify mapping status có chuẩn không (e.g., 409 cho duplicate có đúng không?)
2. Hỏi AI: "What's the difference between 401 and 403, and why did you pick 403 for UnauthorizedAction?"
3. Yêu cầu AI viết test cho từng handler dùng `MockMvc`.

Document trong journal: AI có hiểu RFC 7807 không? Có hallucinate property names không?

---

## ✅ Self-check

- [ ] Phân biệt `@NotNull` vs `@NotBlank` vs `@NotEmpty`
- [ ] Hiểu cascade validation với `@Valid`
- [ ] Implement custom annotation + validator
- [ ] Setup `@RestControllerAdvice` với ≥3 handlers
- [ ] Trả về RFC 7807 ProblemDetail
- [ ] Phân biệt `MethodArgumentNotValidException` (body) vs `ConstraintViolationException` (params)

---

## 📎 References

- Jakarta Validation 3.1 spec: https://jakarta.ee/specifications/bean-validation/3.1/
- RFC 7807: https://datatracker.ietf.org/doc/html/rfc7807
- Spring Framework `ProblemDetail`: https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html
- Baeldung — Validation Groups: https://www.baeldung.com/javax-validation-groups

## 📝 Journal prompt

"Hôm nay mình learn được pattern nào về error handling? Project cũ mình đang dùng cách nào (custom error response vs ProblemDetail)? Nếu migrate sang ProblemDetail thì breaking change ảnh hưởng client thế nào?"
