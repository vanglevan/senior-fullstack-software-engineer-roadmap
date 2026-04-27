# Day 54: AI Test Generation - Sinh test với AI một cách "đáng tin"

## 🎯 Mục tiêu hôm nay

- Hiểu vì sao "AI viết test" là dao 2 lưỡi (false coverage, test theo implementation)
- Biết các pattern viết prompt để AI sinh test có chất lượng
- Sinh được unit test, integration test, E2E test với AI mà vẫn "own" được test đó
- Đo được test quality bằng mutation testing chứ không chỉ line coverage

**Time budget**: 6 hours
- Lý thuyết: 75 min
- Code-along: 120 min
- Bài tập: 120 min
- AI pair task: 45 min

---

## 📚 Lý thuyết (75 min)

### 1. Tại sao "AI generates test" là cái bẫy?

**Naive workflow**:
```
1. Bạn viết function getUserById(id)
2. Bảo Claude: "Generate tests for this function"
3. Claude generate 5 tests
4. Bạn copy paste, chạy → all green
5. Coverage 100% → done!
```

**Vấn đề**:
- AI sinh test bằng cách **đọc implementation** → test reproduces implementation, không kiểm tra **specification**
- Nếu bug có trong implementation, AI cũng "test theo bug" → test pass nhưng code sai
- Coverage chỉ đo "line được chạy", không đo "behavior được verify"
- Tests trở thành **change detector**: refactor là tests fail, không phải vì bug mà vì test bám vào implementation details

**Ví dụ cụ thể**:
```java
// Implementation (CÓ BUG: dùng > thay vì >=)
public boolean isAdult(int age) {
    return age > 18;  // Bug: 18 tuổi phải là adult
}

// AI-generated test (đọc impl → test theo impl)
@Test
void testIsAdult() {
    assertTrue(isAdult(19));   // pass
    assertFalse(isAdult(17));  // pass
    assertFalse(isAdult(18));  // pass — nhưng đây là BUG được "lock in"!
}
```

→ Test này là **false confidence**. Coverage 100%, mutation score thấp.

### 2. Right way: Spec-driven test generation

**Nguyên tắc**: AI viết test từ **specification**, không phải từ **implementation**.

Workflow:
```
1. Define spec (acceptance criteria, ví dụ Given/When/Then)
2. Feed spec cho AI (KHÔNG kèm implementation)
3. AI generate test cases dựa trên spec
4. Bạn implement → run tests → fix
5. Tests = oracle, code phải fit spec
```

**Spec ví dụ**:
```markdown
## Function: isAdult(age)

**Spec**:
- Returns true if age >= 18
- Returns false if age < 18
- Throws IllegalArgumentException if age < 0
- Throws IllegalArgumentException if age > 150

**Edge cases**:
- age = 0 → false
- age = 17 → false
- age = 18 → true (boundary)
- age = 150 → true
- age = -1 → throws
- age = 151 → throws
- age = Integer.MAX_VALUE → throws (or true?) — clarify với PM
```

→ AI sinh test sẽ cover boundary values, exceptions, không bị bias bởi implementation.

### 3. Test Pyramid + AI sweet spots

```
        /\
       /E2\        ← Ít test, AI hỗ trợ HỎI scenarios
      /----\
     / Inte \      ← Vừa, AI giúp setup data + assertions
    /--------\
   /   Unit   \    ← Nhiều, AI generate boilerplate nhanh nhất
  /------------\
```

**Unit test**: AI cực mạnh — boilerplate (Mockito setup, parameterized tests)
**Integration test**: AI giúp 50/50 — setup data, assertions OK; nhưng business invariants cần human
**E2E test**: AI yếu — environment, timing, flakiness, AI dễ generate test "happy path" only

### 4. Mutation testing: thước đo thật

**Line coverage** = "code được chạy" → không có nghĩa là "behavior được verify"
**Mutation score** = "% mutations bị tests catch" → đo thực sự strength of tests

Mutation = thay đổi nhỏ trong code:
- `a + b` → `a - b`
- `>` → `>=`
- `return true` → `return false`
- Remove a line

Nếu test vẫn pass với mutation → test yếu, không catch được bug đó.

**Tools**:
- Java: **PIT** (https://pitest.org/)
- TypeScript/JS: **Stryker** (https://stryker-mutator.io/)

**Target**: mutation score > 70% cho business logic, > 50% cho infra glue.

### 5. Anti-patterns cụ thể khi AI generate tests

| Anti-pattern | Tại sao xấu | Fix |
|---|---|---|
| Test mocks everything | Không test thật, chỉ test "I called X" | Use real objects khi possible, mock chỉ external boundaries |
| Test implementation details | `verify(repo).save(any())` thay vì check state | Assert observable behavior |
| Generic test names: `test1`, `testCase` | Đọc tên không hiểu intent | Use Given/When/Then naming |
| Single happy path only | Miss edge cases | Force AI: "Include 5 edge cases" |
| Assertion-less tests | `assertNotNull(result)` only | Assert specific values, business invariants |
| Test depends on test order | Flaky | Each test độc lập, no shared state |
| Hardcoded timestamps | Flaky on different days | Use `Clock` injection, fixed instants |

---

## 🧪 Code-along: Generate quality tests for Spring Boot service (120 min)

### Setup

```java
// src/main/java/com/example/order/OrderService.java
@Service
public class OrderService {
    private final OrderRepository repo;
    private final InventoryClient inventory;
    private final Clock clock;

    public Order placeOrder(PlaceOrderCommand cmd) {
        if (cmd.items().isEmpty()) {
            throw new IllegalArgumentException("Order must have items");
        }
        if (!inventory.isAvailable(cmd.items())) {
            throw new OutOfStockException();
        }
        var total = cmd.items().stream()
            .map(i -> i.price().multiply(BigDecimal.valueOf(i.quantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        if (total.compareTo(BigDecimal.valueOf(10_000)) > 0) {
            throw new OrderTooLargeException();
        }
        var order = new Order(
            UUID.randomUUID(),
            cmd.customerId(),
            cmd.items(),
            total,
            OrderStatus.PENDING,
            clock.instant()
        );
        return repo.save(order);
    }
}
```

### Step 1: Write spec FIRST (in `OrderService-spec.md`)

```markdown
## OrderService.placeOrder

**Inputs**: PlaceOrderCommand { customerId, items: List<OrderItem> }
**Output**: Order (saved, with PENDING status)

**Behavior**:
1. items empty → IllegalArgumentException
2. items NOT available in inventory → OutOfStockException
3. total > 10,000 → OrderTooLargeException
4. valid → save Order với:
   - random UUID
   - customerId từ command
   - status = PENDING
   - createdAt = clock.instant()
   - total = sum(item.price * item.quantity)

**Boundary cases**:
- total = 10,000 (exactly at limit) → OK (not throw)
- total = 10,000.01 → throw
- 1 item OK, 100 items OK
- price with many decimals → use BigDecimal arithmetic correctly
```

### Step 2: Prompt AI to generate tests from spec (no impl!)

```
Tôi có spec sau cho OrderService.placeOrder (xem `OrderService-spec.md` đính kèm).

Generate JUnit 5 + Mockito tests:
- 1 test class với @ExtendWith(MockitoExtension.class)
- @Mock cho OrderRepository và InventoryClient
- Inject Clock fixed = 2026-01-15T10:00:00Z
- Test mỗi behavior trong spec
- Boundary cases (total = 10000 exactly)
- Use AssertJ for assertions
- Naming: `should_<expected>_when_<condition>`

KHÔNG đọc OrderService.java. Chỉ dùng spec.
```

### Step 3: Generated tests (paste from Claude)

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock OrderRepository repo;
    @Mock InventoryClient inventory;
    Clock clock = Clock.fixed(Instant.parse("2026-01-15T10:00:00Z"), ZoneOffset.UTC);
    OrderService service;

    @BeforeEach
    void setup() {
        service = new OrderService(repo, inventory, clock);
        when(repo.save(any(Order.class))).thenAnswer(inv -> inv.getArgument(0));
    }

    @Test
    void should_throw_when_items_empty() {
        var cmd = new PlaceOrderCommand(UUID.randomUUID(), List.of());
        assertThatThrownBy(() -> service.placeOrder(cmd))
            .isInstanceOf(IllegalArgumentException.class);
    }

    @Test
    void should_throw_OutOfStock_when_inventory_unavailable() {
        var items = List.of(new OrderItem("SKU1", 1, BigDecimal.TEN));
        var cmd = new PlaceOrderCommand(UUID.randomUUID(), items);
        when(inventory.isAvailable(items)).thenReturn(false);
        assertThatThrownBy(() -> service.placeOrder(cmd))
            .isInstanceOf(OutOfStockException.class);
    }

    @Test
    void should_throw_OrderTooLarge_when_total_above_10000() {
        var items = List.of(new OrderItem("SKU1", 1, BigDecimal.valueOf(10_001)));
        var cmd = new PlaceOrderCommand(UUID.randomUUID(), items);
        when(inventory.isAvailable(items)).thenReturn(true);
        assertThatThrownBy(() -> service.placeOrder(cmd))
            .isInstanceOf(OrderTooLargeException.class);
    }

    @Test
    void should_accept_when_total_exactly_10000() {
        var items = List.of(new OrderItem("SKU1", 1, BigDecimal.valueOf(10_000)));
        var cmd = new PlaceOrderCommand(UUID.randomUUID(), items);
        when(inventory.isAvailable(items)).thenReturn(true);
        var order = service.placeOrder(cmd);
        assertThat(order.total()).isEqualByComparingTo(BigDecimal.valueOf(10_000));
        assertThat(order.status()).isEqualTo(OrderStatus.PENDING);
    }

    @Test
    void should_set_createdAt_from_clock() {
        var items = List.of(new OrderItem("SKU1", 1, BigDecimal.TEN));
        var cmd = new PlaceOrderCommand(UUID.randomUUID(), items);
        when(inventory.isAvailable(items)).thenReturn(true);
        var order = service.placeOrder(cmd);
        assertThat(order.createdAt()).isEqualTo(Instant.parse("2026-01-15T10:00:00Z"));
    }

    @Test
    void should_compute_total_correctly_with_quantities() {
        var items = List.of(
            new OrderItem("SKU1", 3, BigDecimal.valueOf(100)),
            new OrderItem("SKU2", 2, BigDecimal.valueOf(50.5))
        );
        var cmd = new PlaceOrderCommand(UUID.randomUUID(), items);
        when(inventory.isAvailable(items)).thenReturn(true);
        var order = service.placeOrder(cmd);
        assertThat(order.total()).isEqualByComparingTo(BigDecimal.valueOf(401.0));
    }
}
```

### Step 4: Run mutation testing với PIT

`pom.xml`:
```xml
<plugin>
    <groupId>org.pitest</groupId>
    <artifactId>pitest-maven</artifactId>
    <version>1.17.0</version>
    <configuration>
        <targetClasses><param>com.example.order.*</param></targetClasses>
        <targetTests><param>com.example.order.*Test</param></targetTests>
        <mutators>
            <mutator>STRONGER</mutator>
        </mutators>
    </configuration>
</plugin>
```

```bash
mvn test-compile org.pitest:pitest-maven:mutationCoverage
open target/pit-reports/index.html
```

**Đọc report**:
- Line coverage: 100% (tốt nhưng không đủ)
- Mutation score: 78% (tốt!)
- Survived mutations: 5 mutations không bị catch

→ Mỗi survived mutation = 1 test missing. Add tests cho các mutations đó.

### Step 5: Iteratively strengthen

```
Tôi chạy PIT, có 5 survived mutations:
1. Line 12: `cmd.items().isEmpty()` → `cmd.items().size() == 1` (NEGATE_CONDITIONAL)
2. Line 18: `total.compareTo(...) > 0` → `>= 0`
3. Line 25: `OrderStatus.PENDING` → null
4. ...

Generate test cases để catch các mutations này. Spec không thay đổi.
```

→ AI generate thêm tests, mutation score tăng lên 92%.

---

## 🟢 Bài tập cơ bản (60 min)

### Exercise 1: Spec-first cho UserService.register

Function `register(email, password)` với spec:
- Email phải match RFC 5322 simplified regex
- Password >= 8 chars, có chữ + số
- Email duplicate → throw DuplicateEmailException
- Success → save User, send welcome email, return User

**Task**: Viết spec.md, prompt Claude generate tests, run với PIT.

### Exercise 2: Parameterized tests

Cho function `validateAge(int age)` (returns category: "minor", "adult", "senior"):
- 0-17: minor
- 18-64: adult
- 65+: senior
- < 0 hoặc > 150: throw

Prompt AI sinh `@ParameterizedTest` với `@CsvSource`, cover boundaries.

### Exercise 3: Refactor implementation-coupled tests

Cho file test này (đính kèm), refactor để:
- Bỏ `verify(repo, times(1)).save(any())` → assert state thay vì call
- Bỏ test names như `test1`, `testHappyPath`
- Add Given/When/Then comments

---

## 🟡 Bài tập trung bình (40 min)

### Exercise 4: Integration test với Testcontainers

Spec: `OrderRepository.findByCustomerId(UUID)` returns orders sorted by createdAt DESC.

Generate `@DataJpaTest` với Testcontainers PostgreSQL. Seed 10 orders với timestamps khác nhau, verify ordering. Edge: customer không có order → return empty list.

### Exercise 5: Property-based tests với jqwik

Function `reverseString(s)` — viết property tests:
- `reverse(reverse(s)) == s`
- `reverse(s).length() == s.length()`
- `reverse("") == ""`

Prompt: "Generate jqwik property tests for these properties. Include 1000 random samples per property."

---

## 🔴 Bài tập nâng cao (60 min)

### Exercise 6: Test generation pipeline

Build script `generate-tests.sh`:
1. Đọc file `src/main/java/com/example/X.java`
2. Extract public methods (use javaparser hoặc regex)
3. Cho mỗi method: prompt Claude generate spec template (markdown)
4. Human review spec, fix nếu cần
5. Prompt Claude generate tests từ spec
6. Run tests → run PIT → if mutation score < 70% → prompt Claude generate more tests
7. Loop until threshold

Document workflow và pitfalls. Khi nào automation pipeline này nên override human judgment? Khi nào không?

---

## 🤖 AI Pair Programming Task (mandatory)

**Test review trên codebase thật**:

1. Pick 1 service class trong project hiện tại (ít nhất 50 LOC, có business logic)
2. Run `mvn test` → note coverage
3. Run PIT → note mutation score
4. Bảo Claude: "Đọc spec sau (paste spec). Generate tests từ spec. Compare với tests hiện có — gaps là gì?"
5. Add tests gaps đó. Re-run PIT.
6. Document: mutation score before/after, thời gian bỏ ra, ROI.

---

## ✅ Self-check

- [ ] Hiểu khác biệt spec-driven vs impl-driven test generation
- [ ] Setup PIT/Stryker và đọc được mutation report
- [ ] Identify được khi AI test "fake confidence"
- [ ] Viết spec template clear đủ để AI generate tests đúng
- [ ] Property-based testing basic
- [ ] Test naming, structure đáp ứng team standards

## 📎 References

- [PIT Mutation Testing](https://pitest.org/)
- [Stryker Mutator](https://stryker-mutator.io/)
- [jqwik Property-Based Testing](https://jqwik.net/)
- Kent Beck — *Test-Driven Development: By Example*
- [Google Testing Blog — Code Coverage Best Practices](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html)

## 📝 Daily journal

> AI generate tests cho bạn lần nào "fake green" (pass nhưng miss bug)? Mutation score của project hiện tại là bao nhiêu? Test nào bạn xóa được vì redundant?
