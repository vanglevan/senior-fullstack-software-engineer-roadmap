# Day 09 — JUnit 5 + AssertJ + Mockito (Testing Fundamentals)

> 🎯 **Mục tiêu**: Master JUnit 5 (Jupiter), AssertJ fluent assertions, Mockito mock/stub. Viết test có giá trị (không trivial).

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Test pyramid (recap nhanh)

```
        /\
       /E2E\        ← few, expensive, slow, brittle
      /------\
     /Integr. \     ← some, moderate cost
    /----------\
   /   Unit    \    ← many, cheap, fast
  /______________\
```

Plan này tập trung **unit + integration** layer. E2E ở Phase 4-5.

### 2. JUnit 5 anatomy

```java
import org.junit.jupiter.api.*;
import static org.junit.jupiter.api.Assertions.*;
import static org.assertj.core.api.Assertions.assertThat;  // AssertJ

class CalculatorTest {

    private Calculator calc;

    @BeforeAll
    static void setupOnce() {
        // Run once before all tests in this class
    }

    @BeforeEach
    void setup() {
        calc = new Calculator();   // run before each test
    }

    @AfterEach
    void teardown() {
        // cleanup after each test
    }

    @AfterAll
    static void teardownAll() {
        // run once after all tests
    }

    @Test
    @DisplayName("Should add two positive numbers correctly")
    void shouldAddPositive() {
        var result = calc.add(2, 3);
        assertThat(result).isEqualTo(5);
    }

    @Test
    void shouldThrowWhenDivideByZero() {
        assertThatThrownBy(() -> calc.divide(10, 0))
            .isInstanceOf(ArithmeticException.class)
            .hasMessageContaining("zero");
    }
}
```

### 3. Annotations chính

| Annotation | Purpose |
|---|---|
| `@Test` | Mark a test method |
| `@DisplayName("...")` | Friendly test name (in reports) |
| `@BeforeEach` / `@AfterEach` | Run before/after each test |
| `@BeforeAll` / `@AfterAll` | Run once per class (must be static) |
| `@Disabled("reason")` | Skip test |
| `@Tag("slow")` | Group tests for selective running |
| `@Nested` | Nested test class for organization |
| `@RepeatedTest(5)` | Run test 5 times |
| `@ParameterizedTest` | Run with multiple inputs |
| `@Timeout(5)` | Fail if takes > 5s |

### 4. Parameterized tests

```java
@ParameterizedTest
@ValueSource(ints = {1, 2, 3, 4, 5})
void shouldBePositive(int n) {
    assertThat(n).isPositive();
}

@ParameterizedTest
@CsvSource({
    "Alice, 30, true",
    "Bob, -5, false",
    "Charlie, 0, false"
})
void shouldValidateAge(String name, int age, boolean expected) {
    assertThat(new User(name, age).isValid()).isEqualTo(expected);
}

@ParameterizedTest
@MethodSource("invalidEmails")
void shouldRejectInvalidEmail(String email) {
    assertThat(EmailValidator.isValid(email)).isFalse();
}

static Stream<String> invalidEmails() {
    return Stream.of("", "no-at", "@no-local", "no-domain@");
}

@ParameterizedTest
@EnumSource(OrderStatus.class)
void shouldHaveLabel(OrderStatus status) {
    assertThat(status.getLabel()).isNotEmpty();
}
```

### 5. Nested tests for organization

```java
class UserServiceTest {

    @Nested
    @DisplayName("when creating a user")
    class CreateUser {

        @Test
        void shouldRejectEmptyEmail() { ... }

        @Test
        void shouldRejectInvalidEmail() { ... }

        @Test
        void shouldAcceptValidUser() { ... }
    }

    @Nested
    @DisplayName("when finding a user")
    class FindUser {

        @Test
        void shouldReturnEmptyWhenNotFound() { ... }
    }
}
```

→ Test report đẹp + dễ navigate.

### 6. AssertJ — fluent assertions

```java
import static org.assertj.core.api.Assertions.*;

// Basic
assertThat(value).isEqualTo(expected);
assertThat(str).isEqualTo("hello").hasSize(5).startsWith("h");

// Numbers
assertThat(num).isPositive().isLessThan(100).isCloseTo(42.0, within(0.01));

// Collections
assertThat(list)
    .hasSize(3)
    .contains("a", "b")
    .doesNotContain("z")
    .containsExactly("a", "b", "c")  // exact order
    .containsExactlyInAnyOrder("c", "a", "b");

// Maps
assertThat(map)
    .containsEntry("key", "value")
    .containsKey("key")
    .hasSize(3);

// Optional
assertThat(opt)
    .isPresent()
    .hasValueSatisfying(v -> assertThat(v.getName()).isEqualTo("Alice"));

// Object
assertThat(user)
    .extracting(User::name, User::age)
    .containsExactly("Alice", 30);

// Exceptions
assertThatThrownBy(() -> service.doSomething())
    .isInstanceOf(IllegalStateException.class)
    .hasMessageContaining("invalid")
    .hasCauseInstanceOf(NullPointerException.class);

assertThatNoException()
    .isThrownBy(() -> service.doSomething());

// Chained on Result
assertThat(service.compute(5))
    .isNotNull()
    .satisfies(r -> {
        assertThat(r.code()).isZero();
        assertThat(r.message()).isNotBlank();
    });
```

### 7. Mockito basics

**Mục đích**: Replace dependency với mock object để test in isolation.

```java
import static org.mockito.Mockito.*;
import static org.mockito.ArgumentMatchers.*;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private UserRepository userRepository;

    @Mock
    private EmailService emailService;

    @InjectMocks
    private OrderService orderService;  // gets mocks injected

    @Test
    void shouldSendConfirmationEmail() {
        // Arrange
        var user = new User("alice", "alice@example.com");
        when(userRepository.findById("123")).thenReturn(Optional.of(user));

        // Act
        orderService.placeOrder("123", "product-x");

        // Assert
        verify(emailService).sendConfirmation("alice@example.com");
        verify(userRepository, times(1)).findById("123");
    }

    @Test
    void shouldThrowWhenUserNotFound() {
        when(userRepository.findById(anyString())).thenReturn(Optional.empty());

        assertThatThrownBy(() -> orderService.placeOrder("nope", "product-x"))
            .isInstanceOf(UserNotFoundException.class);

        verify(emailService, never()).sendConfirmation(any());
    }
}
```

### 8. Mockito patterns

```java
// Stubbing
when(mock.method(arg)).thenReturn(value);
when(mock.method(arg)).thenThrow(new RuntimeException());
when(mock.method(arg)).thenAnswer(invocation -> {
    String arg0 = invocation.getArgument(0);
    return arg0.toUpperCase();
});

// Multiple calls
when(mock.method()).thenReturn(1, 2, 3);  // first call: 1, second: 2, etc.
when(mock.method()).thenReturn(1).thenReturn(2);

// Argument matchers
when(mock.method(anyString(), eq(true))).thenReturn(value);
when(mock.method(argThat(arg -> arg.length() > 5))).thenReturn(value);

// Verify
verify(mock).method(arg);                    // exactly once
verify(mock, times(2)).method(arg);
verify(mock, never()).method(arg);
verify(mock, atLeastOnce()).method(arg);
verify(mock, atMost(3)).method(arg);

// Verify in order
InOrder order = inOrder(mock1, mock2);
order.verify(mock1).first();
order.verify(mock2).second();

// Capture arguments
var captor = ArgumentCaptor.forClass(String.class);
verify(mock).method(captor.capture());
assertThat(captor.getValue()).isEqualTo("expected");

// Spy (partial mock)
List<String> spy = spy(new ArrayList<>());
spy.add("real");                  // real method called
when(spy.size()).thenReturn(100); // stub specific method
```

### 9. Naming convention

**Style 1**: `methodName_should_doX_when_conditionY`
```java
void calculateTotal_shouldReturnZero_whenCartIsEmpty()
void calculateTotal_shouldApplyDiscount_whenCustomerIsPremium()
```

**Style 2**: BDD-style (descriptive)
```java
@Test @DisplayName("should return zero total when cart is empty")
void emptyCart_zeroTotal()
```

→ Pick một style và stick with it. Plan này dùng **Style 2** với `@DisplayName`.

### 10. What makes a good test?

Acronym **F.I.R.S.T**:
- **Fast** — milliseconds, không seconds
- **Independent** — không depend trên test khác hoặc external state
- **Repeatable** — cùng input → cùng output, mọi lúc
- **Self-validating** — pass/fail rõ ràng, không cần manual inspect
- **Timely** — viết cùng lúc với code (TDD lý tưởng)

**Anti-patterns**:
- Test only happy path
- Trivial test (`assertTrue(true)`, test getter/setter)
- Mock everything (lose integration confidence)
- Brittle test (break with refactor không liên quan)
- Test logic mocked (test that mock returns what you stubbed)
- Long test method (> 30 dòng)

---

## 🧪 Code-along (60 min)

### Setup project

```bash
mkdir ~/dev/playground/day09 && cd $_
```

`pom.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.1.0">
    <modelVersion>4.1.0</modelVersion>
    <groupId>vn.mentoring</groupId>
    <artifactId>testing-playground</artifactId>
    <version>0.1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>25</maven.compiler.source>
        <maven.compiler.target>25</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.11.0</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.assertj</groupId>
            <artifactId>assertj-core</artifactId>
            <version>3.26.0</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-core</artifactId>
            <version>5.14.0</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-junit-jupiter</artifactId>
            <version>5.14.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.0</version>
            </plugin>
        </plugins>
    </build>
</project>
```

### Demo classes

```java
// src/main/java/vn/mentoring/PriceCalculator.java
package vn.mentoring;

import java.math.BigDecimal;

public class PriceCalculator {
    public BigDecimal applyDiscount(BigDecimal price, int discountPercent) {
        if (price == null) throw new IllegalArgumentException("price required");
        if (discountPercent < 0 || discountPercent > 100) {
            throw new IllegalArgumentException("discount 0-100");
        }
        return price.multiply(BigDecimal.valueOf(100 - discountPercent))
                    .divide(BigDecimal.valueOf(100));
    }
}
```

```java
// src/test/java/vn/mentoring/PriceCalculatorTest.java
package vn.mentoring;

import org.junit.jupiter.api.*;
import org.junit.jupiter.params.*;
import org.junit.jupiter.params.provider.*;

import java.math.BigDecimal;

import static org.assertj.core.api.Assertions.*;

class PriceCalculatorTest {

    PriceCalculator calc = new PriceCalculator();

    @Nested
    @DisplayName("when price is valid")
    class ValidPrice {

        @Test
        @DisplayName("should return same price for 0% discount")
        void zeroDiscount() {
            assertThat(calc.applyDiscount(BigDecimal.valueOf(100), 0))
                .isEqualByComparingTo("100");
        }

        @ParameterizedTest
        @CsvSource({
            "100, 10, 90",
            "100, 50, 50",
            "200, 25, 150",
            "100, 100, 0"
        })
        @DisplayName("should apply discount correctly")
        void shouldApplyDiscount(BigDecimal price, int discount, BigDecimal expected) {
            assertThat(calc.applyDiscount(price, discount)).isEqualByComparingTo(expected);
        }
    }

    @Nested
    @DisplayName("when input is invalid")
    class InvalidInput {

        @Test
        void shouldThrowOnNullPrice() {
            assertThatThrownBy(() -> calc.applyDiscount(null, 10))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("price required");
        }

        @ParameterizedTest
        @ValueSource(ints = {-1, -50, 101, 200})
        void shouldRejectInvalidDiscount(int discount) {
            assertThatThrownBy(() -> calc.applyDiscount(BigDecimal.TEN, discount))
                .isInstanceOf(IllegalArgumentException.class);
        }
    }
}
```

Run: `mvn test`

### Demo with Mockito

```java
// src/main/java/vn/mentoring/UserService.java
public class UserService {
    private final UserRepository repository;
    private final EmailService emailService;

    public UserService(UserRepository repository, EmailService emailService) {
        this.repository = repository;
        this.emailService = emailService;
    }

    public User register(String name, String email) {
        if (repository.existsByEmail(email)) {
            throw new DuplicateEmailException(email);
        }
        var user = new User(UUID.randomUUID().toString(), name, email);
        repository.save(user);
        emailService.sendWelcome(email, name);
        return user;
    }
}
```

```java
// src/test/java/vn/mentoring/UserServiceTest.java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock UserRepository repository;
    @Mock EmailService emailService;
    @InjectMocks UserService service;

    @Captor ArgumentCaptor<User> userCaptor;

    @Test
    @DisplayName("should register new user and send welcome email")
    void registerHappyPath() {
        when(repository.existsByEmail("alice@x.com")).thenReturn(false);

        var user = service.register("Alice", "alice@x.com");

        assertThat(user.name()).isEqualTo("Alice");
        verify(repository).save(userCaptor.capture());
        assertThat(userCaptor.getValue().email()).isEqualTo("alice@x.com");
        verify(emailService).sendWelcome("alice@x.com", "Alice");
    }

    @Test
    void shouldRejectDuplicateEmail() {
        when(repository.existsByEmail("dup@x.com")).thenReturn(true);

        assertThatThrownBy(() -> service.register("Bob", "dup@x.com"))
            .isInstanceOf(DuplicateEmailException.class);

        verify(repository, never()).save(any());
        verify(emailService, never()).sendWelcome(any(), any());
    }
}
```

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 9.1 — Test pure functions
Viết test cho 5 utility methods:
1. `String reverse(String s)`
2. `boolean isPalindrome(String s)`
3. `int countWords(String s)`
4. `List<Integer> primesUpTo(int n)`
5. `String formatBytes(long bytes)` — "1024" → "1 KB", etc.

Mỗi function: ≥ 5 test cases (happy path + edge cases + invalid input).

### Bài 9.2 — Parameterized tests
Refactor `PriceCalculatorTest` (code-along) sang full parameterized với:
- `@CsvSource` cho normal cases
- `@MethodSource` cho complex cases
- `@ValueSource` cho invalid inputs

### Bài 9.3 — AssertJ chain
Cho:
```java
record User(String id, String name, List<String> roles, Address address) {}
record Address(String street, String city, String country) {}
```

Cho `User user = new User("u1", "Alice", List.of("USER", "ADMIN"), new Address("Main St", "Saigon", "VN"))`.

Viết assertions kiểm tra:
- name là Alice
- có exactly 2 roles
- có role ADMIN
- city là Saigon
- country trong list ["VN", "US", "JP"]

Dùng AssertJ chain, càng compact càng tốt.

---

## 🟡 Bài tập trung bình (60 min)

### Bài 9.4 — Service test với Mockito

Implement & test:
```java
public class OrderService {
    private final OrderRepository orderRepo;
    private final InventoryService inventory;
    private final PaymentGateway payment;
    private final NotificationService notif;

    public Order placeOrder(String userId, List<OrderItem> items) {
        // 1. Check stock
        // 2. Calculate total
        // 3. Charge payment
        // 4. Save order
        // 5. Reduce inventory
        // 6. Send notification
        // throws OutOfStockException, PaymentFailedException
    }
}
```

Viết test cases (≥ 6 tests):
- Happy path
- Out of stock for 1 item
- Payment fails
- Empty items list
- Verify call order: stock check before payment, payment before save
- Verify notification sent only when success

### Bài 9.5 — Test exception handling

Viết class `RateLimiter`:
```java
public class RateLimiter {
    public void check(String userId) {
        // throws TooManyRequestsException if user exceeded limit (10 req/min)
    }
}
```

Test với:
- 10 requests succeed
- 11th request fails
- After 1 minute, count resets (use Clock injection)
- Different users tracked independently
- Concurrent requests race condition

> 💡 Hint: Inject `Clock` parameter để test time-based logic.

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 9.6 — TDD: Build feature with test-first

Feature: **Currency Converter**
- Input: amount + from currency + to currency
- Output: converted amount

Constraints:
- Support USD, EUR, VND, JPY
- Rates fetched from `RateProvider` interface
- Cache rates (mỗi rate chỉ fetch 1 lần / cache TTL 5 min)
- Throw `UnsupportedCurrencyException` cho currency lạ
- Round to 2 decimals (4 cho JPY)

**Workflow**:
1. Write 1 failing test
2. Implement minimal code to pass
3. Refactor
4. Repeat

Khi xong: phải có ≥ 10 tests, code coverage > 90%.

### Bài 9.7 — Mutation testing intro

Add `pitest` plugin:
```xml
<plugin>
    <groupId>org.pitest</groupId>
    <artifactId>pitest-maven</artifactId>
    <version>1.16.3</version>
    <dependencies>
        <dependency>
            <groupId>org.pitest</groupId>
            <artifactId>pitest-junit5-plugin</artifactId>
            <version>1.2.1</version>
        </dependency>
    </dependencies>
</plugin>
```

Run:
```bash
mvn org.pitest:pitest-maven:mutationCoverage
# Open target/pit-reports/.../index.html
```

Mutation testing **mutate** code (e.g., `>` thành `>=`) và check test có catch được không. Coverage cao + mutation score thấp = test trivial.

Improve test cho project bài 9.6 → push mutation score lên > 80%.

---

## 🤖 AI Pair Programming Task

**Task**: Viết test cho legacy code không có test.

Chọn 1 file Java có sẵn (40+ dòng, > 3 methods) — có thể từ project petclinic, hoặc 1 utility class.

Yêu cầu Claude Code:
```
> File này không có test. Hãy:
> 
> 1. Read & analyze code, list các "test scenarios" (happy + edge + negative)
> 2. Identify các dependencies cần mock
> 3. List risks: code có testability issue (private state, static call, ...)
> 4. CHỜ confirm trước khi viết test
> 
> Sau confirm:
> - Implement test với JUnit 5 + AssertJ + Mockito
> - Min 80% line coverage
> - @DisplayName cho mỗi test
> - Use @Nested để organize
> - Parameterized cho similar cases
```

Critique:
```
> Review:
> 1. Test có meaningful không hay chỉ exercising code?
> 2. Cover được edge cases gì?
> 3. Có test trùng lắp không?
> 4. Mockito usage có over-mocking không?
> 5. Run mutation testing — kết quả?
```

---

## ✅ Self-check

- [ ] JUnit 5 lifecycle annotations (`@Before*`, `@After*`)
- [ ] Parameterized tests với 3 source types
- [ ] Nested test class
- [ ] AssertJ fluent chain
- [ ] Mock + stub + verify với Mockito
- [ ] ArgumentCaptor để capture call args
- [ ] Test naming convention chosen + applied
- [ ] Hiểu mutation testing concept

---

## 📎 References
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [AssertJ Documentation](https://assertj.github.io/doc/)
- [Mockito Documentation](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
- [Pitest mutation testing](https://pitest.org/)
- Book: *"Effective Software Testing" by Maurício Aniche*

## 📝 Daily Journal
1. Test "phong cách" nào (style 1 vs 2) bạn prefer? Tại sao?
2. Mock vs spy — khi nào dùng cái nào?
3. Mutation testing có làm bạn nghĩ khác về test "quality" không?

---
**Tomorrow**: Day 10 — Mini-project: CLI Todo Manager (Phase 1 capstone).
