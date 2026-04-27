# Day 18 — Unit Testing với JUnit 5 + Mockito + AssertJ

> 🎯 **Mục tiêu**: Viết unit test có giá trị, biết khi nào dùng mock, đo coverage có ý nghĩa.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Test pyramid (Mike Cohn)

```
       /\
      /E2E\        — Few, slow, brittle (Playwright, Cypress)
     /------\
    / Inte-  \    — Some, real DB/HTTP (Testcontainers)
   /  gration \
  /------------\
 / Unit Tests   \ — Many, fast, isolated (mock dependencies)
/________________\
```

Mục tiêu: **80% unit, 15% integration, 5% E2E** (rough rule, tuỳ project).

### 2. Test naming patterns

```java
// Pattern 1: methodName_scenario_expected
@Test
void createUser_emailAlreadyExists_throwsDuplicateException() {}

// Pattern 2: should_expected_when_scenario
@Test
void should_throwDuplicateException_when_emailAlreadyExists() {}

// Pattern 3: Display name (BDD)
@Test
@DisplayName("Tạo user với email trùng → throw DuplicateEmailException")
void duplicateEmail() {}
```

Pick 1 pattern, stick to it. Quan trọng là **đọc test name biết bug thế nào**.

### 3. AAA / Given-When-Then

```java
@Test
void deactivateUser_userExists_setsActiveFalse() {
    // Given (Arrange)
    User user = User.builder().id(1L).active(true).build();
    when(userRepo.findById(1L)).thenReturn(Optional.of(user));

    // When (Act)
    userService.deactivate(1L);

    // Then (Assert)
    assertThat(user.isActive()).isFalse();
    verify(userRepo).save(user);
}
```

### 4. Mockito essentials

```java
// Stub
when(repo.findById(1L)).thenReturn(Optional.of(user));
when(repo.findById(anyLong())).thenAnswer(inv -> Optional.of(...));

// Throw
when(repo.findById(1L)).thenThrow(new RuntimeException("DB down"));

// Verify
verify(repo).save(any(User.class));
verify(repo, times(2)).findById(any());
verify(repo, never()).delete(any());
verifyNoMoreInteractions(repo);

// Argument captor
ArgumentCaptor<User> captor = ArgumentCaptor.forClass(User.class);
verify(repo).save(captor.capture());
assertThat(captor.getValue().getEmail()).isEqualTo("test@x.com");
```

### 5. AssertJ — fluent, readable

```java
// vs JUnit's assertEquals
assertThat(user.getEmail()).isEqualTo("a@b.com");
assertThat(list).hasSize(3).containsExactly(a, b, c);
assertThat(list).extracting(User::getEmail).containsExactlyInAnyOrder("a@b.com", "c@d.com");

// Exceptions
assertThatThrownBy(() -> service.create(invalid))
    .isInstanceOf(ValidationException.class)
    .hasMessageContaining("email");

// Soft assertions — collect tất cả failures
SoftAssertions.assertSoftly(softly -> {
    softly.assertThat(user.getEmail()).isEqualTo("a@b.com");
    softly.assertThat(user.getName()).isEqualTo("Alice");
    softly.assertThat(user.isActive()).isTrue();
});
```

---

## 🧪 Code-along (120 min)

### Step 1: Service unit test

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock UserRepository userRepo;
    @Mock PasswordEncoder encoder;
    @Mock EmailService emailService;

    @InjectMocks UserService userService;

    @Captor ArgumentCaptor<User> userCaptor;

    @Nested
    @DisplayName("registerUser")
    class RegisterUser {

        @Test
        void newEmail_savesUserAndSendsWelcome() {
            // Given
            var dto = new SignupDto("new@x.com", "Pass1234!");
            when(userRepo.existsByEmail("new@x.com")).thenReturn(false);
            when(encoder.encode("Pass1234!")).thenReturn("hashed");
            when(userRepo.save(any())).thenAnswer(inv -> {
                var u = inv.getArgument(0, User.class);
                u.setId(42L);
                return u;
            });

            // When
            User result = userService.register(dto);

            // Then
            assertThat(result.getId()).isEqualTo(42L);
            verify(userRepo).save(userCaptor.capture());
            assertThat(userCaptor.getValue())
                .satisfies(u -> {
                    assertThat(u.getEmail()).isEqualTo("new@x.com");
                    assertThat(u.getPasswordHash()).isEqualTo("hashed");
                    assertThat(u.isActive()).isTrue();
                });
            verify(emailService).sendWelcome("new@x.com");
        }

        @Test
        void existingEmail_throwsDuplicateException_doesNotCallEmail() {
            when(userRepo.existsByEmail("dup@x.com")).thenReturn(true);

            assertThatThrownBy(() -> userService.register(new SignupDto("dup@x.com", "X")))
                .isInstanceOf(DuplicateEmailException.class)
                .hasMessageContaining("dup@x.com");

            verify(userRepo, never()).save(any());
            verifyNoInteractions(emailService);
        }
    }
}
```

### Step 2: Parameterized tests

```java
@ParameterizedTest
@ValueSource(strings = {"", " ", "no-at-sign", "missing@", "@no-local"})
void invalidEmail_throwsValidation(String email) {
    assertThatThrownBy(() -> userService.register(new SignupDto(email, "Pass1234!")))
        .isInstanceOf(ValidationException.class);
}

@ParameterizedTest
@CsvSource({
    "100, 10, 110",
    "0,   0,  0",
    "-5,  5,  0"
})
void calculate(int a, int b, int expected) {
    assertThat(calculator.add(a, b)).isEqualTo(expected);
}

@ParameterizedTest
@MethodSource("provideUsers")
void test(User input, boolean expected) { ... }
static Stream<Arguments> provideUsers() {
    return Stream.of(
        Arguments.of(new User(...), true),
        Arguments.of(new User(...), false)
    );
}
```

### Step 3: Test data builders

```java
public class UserTestBuilder {
    private Long id;
    private String email = "test@x.com";
    private String password = "default";
    private boolean active = true;

    public static UserTestBuilder aUser() { return new UserTestBuilder(); }

    public UserTestBuilder withEmail(String e) { this.email = e; return this; }
    public UserTestBuilder inactive() { this.active = false; return this; }

    public User build() {
        return new User(id, email, password, active);
    }
}

// Usage:
User u = aUser().withEmail("alice@x.com").inactive().build();
```

→ Tests dễ đọc hơn, dễ maintain.

### Step 4: Tests cho exceptions

```java
@Test
void should_includeContext_in_exception() {
    assertThatThrownBy(() -> service.transfer(fromId, toId, amount))
        .isInstanceOf(InsufficientFundsException.class)
        .hasMessage("Account 1 has 50.00, requested 100.00")
        .extracting("accountId", "available", "requested")
        .containsExactly(1L, new BigDecimal("50.00"), new BigDecimal("100.00"));
}
```

### Step 5: Coverage không phải mục tiêu

```bash
./mvnw test jacoco:report
# Open target/site/jacoco/index.html
```

⚠️ **80% coverage không có nghĩa là code tốt**. Đo:
- **Branch coverage** > line coverage
- **Mutation testing** với PIT (chuẩn hơn): `./mvnw org.pitest:pitest-maven:mutationCoverage`
- **Đừng test getter/setter** — vô nghĩa

---

## 🟢 Bài tập cơ bản (45 min)

1. Tạo `Calculator` (`add`, `subtract`, `divide` ném exception khi div 0). Viết test 100% branch coverage.
2. **Builder pattern test data**: `OrderTestBuilder` với defaults + override methods.
3. **Parameterized**: `EmailValidator.isValid` với 10 test cases (5 valid, 5 invalid).

## 🟡 Bài tập trung bình (90 min)

**Service `OrderService.placeOrder(userId, items, paymentMethod)`** với deps:
- `UserRepository`, `ProductRepository`, `OrderRepository`
- `PaymentGateway` (interface)
- `InventoryService.reserveStock(...)`
- `EmailService.sendOrderConfirmation(...)`

Cases:
1. ✅ Happy path: user exists, products in stock, payment success → order saved, email sent
2. ❌ User not found → throw, no other interactions
3. ❌ Insufficient stock → reserve fails → no payment, no order
4. ❌ Payment fails → reservation rolled back, no order, error email sent
5. ❌ Email fails (transient) → order still saved, log warning

Tổng ≥10 tests. Verify interactions, dùng captor cho saved Order.

## 🔴 Bài tập nâng cao (90 min)

**Mutation testing**:
- Setup PIT: https://pitest.org/quickstart/maven/
- Run trên `OrderService` của bài trên
- Đạt mutation score ≥80%
- Document mutations sống sót & lý do (e.g., "infinite loop equivalent mutant", "dead code")

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Generate exhaustive unit tests for this service method. Required:
> - JUnit 5, Mockito, AssertJ
> - One @Nested class per scenario group
> - Cover: happy path, all exception branches, edge cases (null, empty, boundary), interaction verification
> - Use ArgumentCaptor where the saved object's state matters
> - Use @ParameterizedTest for input variation
> - DO NOT test private methods directly
> - Include @DisplayName for each
> - Aim for branch coverage 100%
>
> [paste service method with deps]"

Run tests, đo coverage thực tế, identify gaps. Hỏi AI: "What test cases did you skip and why?"

---

## ✅ Self-check

- [ ] AAA / Given-When-Then
- [ ] `@ExtendWith(MockitoExtension.class)` + `@Mock`/`@InjectMocks`
- [ ] AssertJ fluent assertions
- [ ] `assertThatThrownBy` cho exceptions
- [ ] `ArgumentCaptor` cho complex args
- [ ] `@ParameterizedTest` với `@CsvSource`/`@MethodSource`
- [ ] Test data builder
- [ ] Coverage report + branch coverage

## 📎 References

- JUnit 5 User Guide: https://junit.org/junit5/docs/current/user-guide/
- Mockito Reference: https://javadoc.io/doc/org.mockito/mockito-core/latest/index.html
- AssertJ Core: https://assertj.github.io/doc/
- "Effective Testing" — Mark Seemann
- PIT Mutation Testing: https://pitest.org/

## 📝 Journal prompt

"Test nào ở project cũ mình thấy 'có viết cho có'? (test getter, test mock-only không assertion thực) → list 3 cái. Plan rewrite thế nào để actually catch bugs?"
