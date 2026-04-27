# Day 05 — Records + Sealed Types Deep Dive

> 🎯 **Mục tiêu**: Master records (immutable data) và sealed types (closed type hierarchies). Áp dụng vào DTO, value objects, domain modeling.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Records — tại sao cần?

**Vấn đề Java 8**: Để có 1 simple data class, phải viết:
```java
public class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) { this.x = x; this.y = y; }
    public int getX() { return x; }
    public int getY() { return y; }

    @Override public boolean equals(Object o) { /* boilerplate */ }
    @Override public int hashCode() { /* boilerplate */ }
    @Override public String toString() { /* boilerplate */ }
}
```

**Lombok era**: `@Value` giảm bớt nhưng phải add deps + processor.

**Java 25 records**:
```java
public record Point(int x, int y) {}
```

Compiler tự generate:
- Constructor `Point(int x, int y)`
- Accessors `x()`, `y()` (no `get` prefix!)
- `equals()`, `hashCode()`, `toString()`
- All fields are `private final`
- Class itself is `final` (cannot extend)

### 2. Records — features nâng cao

#### Compact constructor
```java
public record Point(int x, int y) {
    // Compact constructor — runs BEFORE fields are assigned
    public Point {
        if (x < 0 || y < 0) {
            throw new IllegalArgumentException("Coordinates must be non-negative");
        }
    }
}
```

#### Static factory + custom methods
```java
public record Money(BigDecimal amount, String currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        if (amount.signum() < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
    }

    // Static factory
    public static Money of(double amount, String currency) {
        return new Money(BigDecimal.valueOf(amount), currency);
    }

    public static Money zero(String currency) {
        return new Money(BigDecimal.ZERO, currency);
    }

    // Custom methods (no setters allowed)
    public Money add(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("Cannot add different currencies");
        }
        return new Money(amount.add(other.amount), currency);
    }

    public Money multiply(int times) {
        return new Money(amount.multiply(BigDecimal.valueOf(times)), currency);
    }
}
```

#### Implements interface
```java
public interface Identifiable {
    String getId();
}

public record User(String id, String name, String email) implements Identifiable {
    @Override
    public String getId() {
        return id;
    }
}
```

#### Generic records
```java
public record Pair<A, B>(A first, B second) {
    public <C> Pair<A, C> withSecond(C newSecond) {
        return new Pair<>(first, newSecond);
    }
}

var pair = new Pair<>("hello", 42);
var newPair = pair.withSecond("world");
```

#### Nested records
```java
public record Order(
    String id,
    Customer customer,
    List<LineItem> items,
    Money total
) {
    public record Customer(String id, String email) {}
    public record LineItem(String productId, int quantity, Money unitPrice) {
        public Money subtotal() {
            return unitPrice.multiply(quantity);
        }
    }
}
```

### 3. Records — best practices

✅ **Dùng records cho**:
- DTOs (request/response)
- Value objects (Money, Address, Email...)
- Tuples (Pair, Triple)
- Configuration POJOs (`@ConfigurationProperties`)
- Test data

❌ **Không dùng records cho**:
- JPA entities (cần default constructor + setters → conflict với immutability)
- Mutable state (records inherently immutable)
- Polymorphic data hierarchies (records are final)

### 4. Sealed Types — closed hierarchies

**Vấn đề**: Trước Java 17, không thể hạn chế ai có thể extend class.
```java
public abstract class Shape {} // anyone can extend
```

**Sealed**:
```java
public sealed interface Shape permits Circle, Rectangle, Triangle {}

public final class Circle implements Shape { ... }
public final class Rectangle implements Shape { ... }
public final class Triangle implements Shape { ... }
```

**Rules**:
- `sealed` class/interface phải declare `permits`
- Subclasses phải `final`, `sealed`, hoặc `non-sealed`
- Subclasses phải nằm cùng module/package

**Lợi ích lớn**: **Exhaustive pattern matching!**

```java
double area(Shape shape) {
    return switch (shape) {     // No 'default' needed!
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.width() * r.height();
        case Triangle t -> 0.5 * t.base() * t.height();
    };
}
```

→ Compiler verify đã handle ALL cases. Thêm `Square` mới → compile error chỉ chỗ thiếu.

### 5. Sealed types vs enum vs class hierarchy

| Use case | Best fit |
|---|---|
| Fixed set of constants với simple data | enum |
| Fixed set of types với complex data | sealed + records |
| Open hierarchy (plugins, extensions) | abstract class / interface |

### 6. Algebraic Data Types (ADT) pattern

Sealed + records = ADT, kiểu Haskell/Rust trong Java.

```java
public sealed interface Result<T, E> permits Result.Ok, Result.Err {
    record Ok<T, E>(T value) implements Result<T, E> {}
    record Err<T, E>(E error) implements Result<T, E> {}

    static <T, E> Result<T, E> ok(T value) { return new Ok<>(value); }
    static <T, E> Result<T, E> err(E error) { return new Err<>(error); }
}

// Usage
public Result<User, String> findUser(String id) {
    if (id == null || id.isBlank()) {
        return Result.err("Invalid id");
    }
    var user = repository.find(id);
    return user != null
        ? Result.ok(user)
        : Result.err("User not found");
}

// Caller
var result = findUser("123");
String message = switch (result) {
    case Result.Ok<User, String>(User u) -> "Found: " + u.name();
    case Result.Err<User, String>(String err) -> "Error: " + err;
};
```

> 💡 ADT giúp avoid `null` và `Optional` quá nhiều — explicit error type.

---

## 🧪 Code-along (60 min)

### Setup

Tạo project mới hoặc dùng `java25-playground` Day 4.

### Domain modeling exercise

Modeling: **online bookstore**

```java
package vn.mentoring.bookstore;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.List;
import java.util.UUID;

// Value objects
public record ISBN(String value) {
    public ISBN {
        if (value == null || !value.matches("\\d{13}")) {
            throw new IllegalArgumentException("ISBN must be 13 digits");
        }
    }
}

public record Money(BigDecimal amount, String currency) {
    public Money {
        if (amount == null || amount.signum() < 0) {
            throw new IllegalArgumentException("Invalid amount");
        }
    }
    public Money add(Money other) {
        if (!currency.equals(other.currency)) throw new IllegalStateException();
        return new Money(amount.add(other.amount), currency);
    }
    public static Money usd(double amount) { return new Money(BigDecimal.valueOf(amount), "USD"); }
    public static Money zero(String currency) { return new Money(BigDecimal.ZERO, currency); }
}

// Sealed: payment method
public sealed interface PaymentMethod permits CreditCard, BankTransfer, EWallet {}
public record CreditCard(String maskedNumber, String holderName) implements PaymentMethod {}
public record BankTransfer(String bankName, String accountLast4) implements PaymentMethod {}
public record EWallet(String provider, String walletId) implements PaymentMethod {}

// Sealed: order state
public sealed interface OrderState permits Draft, Submitted, Paid, Shipped, Delivered, Cancelled {}
public record Draft() implements OrderState {}
public record Submitted(Instant submittedAt) implements OrderState {}
public record Paid(Instant paidAt, PaymentMethod method) implements OrderState {}
public record Shipped(Instant shippedAt, String trackingNumber) implements OrderState {}
public record Delivered(Instant deliveredAt) implements OrderState {}
public record Cancelled(Instant cancelledAt, String reason) implements OrderState {}

// Order with line items
public record Book(ISBN isbn, String title, String author, Money price) {}
public record OrderLine(Book book, int quantity) {
    public Money subtotal() { return book.price().multiply(quantity); }
}

public record Order(UUID id, List<OrderLine> lines, OrderState state) {
    public Money total() {
        return lines.stream()
            .map(OrderLine::subtotal)
            .reduce(Money.zero("USD"), Money::add);
    }

    public boolean canCancel() {
        return switch (state) {
            case Draft d -> true;
            case Submitted s -> true;
            case Paid p -> true;
            case Shipped s, Delivered d, Cancelled c -> false;
        };
    }
}

// Helper extension on Money
record MoneyExt() {
    static Money multiply(Money m, int times) {
        return new Money(m.amount().multiply(BigDecimal.valueOf(times)), m.currency());
    }
}
```

> 💡 Notice: code rất ngắn nhưng modeling đầy đủ business rules. Đây là power của records + sealed.

### Test
```java
public class BookstoreDemo {
    public static void main(String[] args) {
        var book = new Book(
            new ISBN("9781492040768"),
            "Effective Java",
            "Joshua Bloch",
            Money.usd(40.0)
        );
        var line = new OrderLine(book, 2);
        var order = new Order(
            UUID.randomUUID(),
            List.of(line),
            new Submitted(Instant.now())
        );

        System.out.println("Total: " + order.total());
        System.out.println("Can cancel: " + order.canCancel());

        var processed = describe(order.state());
        System.out.println(processed);
    }

    static String describe(OrderState state) {
        return switch (state) {
            case Draft d -> "Order in draft";
            case Submitted(var time) -> "Submitted at " + time;
            case Paid(var time, CreditCard cc) -> "Paid by card " + cc.maskedNumber();
            case Paid(var time, BankTransfer bt) -> "Paid by " + bt.bankName();
            case Paid(var time, EWallet w) -> "Paid via " + w.provider();
            case Shipped(var time, String trk) -> "Shipped: tracking " + trk;
            case Delivered(var time) -> "Delivered at " + time;
            case Cancelled(var time, String reason) -> "Cancelled: " + reason;
        };
    }
}
```

> 🔥 Notice **record deconstruction patterns** trong switch: `case Submitted(var time) ->`. Cực mạnh.

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 5.1 — Email value object
Tạo record `Email(String address)`:
- Validate format: chứa `@`, có domain
- Static factory: `Email.of(String)`, `Email.tryParse(String)` → Optional
- Method: `String localPart()`, `String domain()`

### Bài 5.2 — Sealed `Animal` hierarchy
```java
sealed interface Animal permits Dog, Cat, Bird, Fish {}
record Dog(String name, String breed) implements Animal {}
record Cat(String name, boolean indoor) implements Animal {}
record Bird(String name, double wingspan) implements Animal {}
record Fish(String name, String habitat) implements Animal {}
```

Viết method:
- `String sound(Animal a)` — dùng pattern matching
- `boolean canFly(Animal a)` — pattern matching with guards
- `int legCount(Animal a)`

### Bài 5.3 — Convert Java class to record

Có class:
```java
public class Address {
    private final String street;
    private final String city;
    private final String country;
    private final String postalCode;
    
    public Address(String street, String city, String country, String postalCode) {
        // ... validation
        this.street = street;
        // ...
    }
    
    // getters, equals, hashCode, toString
    
    public String fullAddress() {
        return street + ", " + city + ", " + country + " " + postalCode;
    }
}
```

Convert sang record. Giữ behavior identical.

---

## 🟡 Bài tập trung bình (60 min)

### Bài 5.4 — State machine với sealed types

Modeling: **Subscription state machine**
```
TRIAL → ACTIVE (after payment)
TRIAL → EXPIRED (after 14 days, no payment)
ACTIVE → SUSPENDED (payment fail)
ACTIVE → CANCELLED (user cancel)
SUSPENDED → ACTIVE (payment retry success)
SUSPENDED → CANCELLED (auto after 7 days)
```

Implement:
1. Sealed interface `SubscriptionState` với records cho mỗi state (kèm timestamp + relevant data)
2. Record `Subscription(UUID id, SubscriptionState state)`
3. Method `Subscription transition(SubscriptionEvent event)` returns new Subscription (immutable!) — dùng pattern matching nested switch
4. Throw `IllegalStateException` cho invalid transition

Events (sealed interface): `PaymentSucceeded`, `PaymentFailed`, `UserCancelled`, `TrialExpired`, `RetryGracePeriodExpired`

### Bài 5.5 — Result type usage

Implement Result<T, E> như mô tả trong lý thuyết. Sử dụng cho:

1. `Result<User, ValidationError> validateUser(UserCreateRequest req)`
   - Errors: `EmptyName`, `InvalidEmail`, `AgeOutOfRange`
2. `Result<User, ValidationError> findUser(String id)`
   - Errors: `EmptyId`, `UserNotFound`
3. Test với JUnit, dùng pattern matching để check error type

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 5.6 — Mini DSL for HTTP responses

Modeling HTTP response như sealed type:
```java
sealed interface HttpResponse<T> permits Success, ClientError, ServerError, Redirect {}
record Success<T>(int statusCode, T body, Map<String, String> headers) implements HttpResponse<T> {}
record ClientError<T>(int statusCode, String message, Map<String, Object> details) implements HttpResponse<T> {}
record ServerError<T>(int statusCode, String message, Throwable cause) implements HttpResponse<T> {}
record Redirect<T>(int statusCode, String location) implements HttpResponse<T> {}
```

Implement:
1. Static factories: `ok()`, `created()`, `badRequest()`, `notFound()`, `serverError()`
2. Method `<R> HttpResponse<R> map(Function<T, R> mapper)` — chỉ map nếu Success
3. Method `<R> HttpResponse<R> flatMap(Function<T, HttpResponse<R>> mapper)`
4. Method `T orElse(T defaultValue)` — return body nếu Success, else default
5. Test thoroughly

> 💡 Đây là **functional style** — concept ảnh hưởng từ Rust `Result` và Haskell `Either`. Bạn sẽ thấy pattern này trong Spring WebFlux, Vavr, Arrow.

---

## 🤖 AI Pair Programming Task

**Task**: Domain modeling từ business requirements.

Cho requirements:
> "Tôi cần modeling cho hệ thống Library:
> - Sách có ISBN, title, authors (multiple), copies (số bản)
> - Member có id, name, email, status (active/suspended/expired)
> - Loan: 1 member borrow 1 copy, có dueDate, returnedDate optional
> - Loan có states: Active, Overdue, Returned, Lost
> - Reservation: member đặt sách trước, có states: Pending, Ready, Expired, Fulfilled
> 
> Modeling với records + sealed types. Tạo file `LibraryDomain.java`."

Yêu cầu Claude Code:
```
> [paste yêu cầu trên]
> 
> Plan-first:
> 1. List các value objects cần (ISBN, MemberId, ...)
> 2. List các sealed hierarchies (LoanState, ReservationState, MemberStatus)
> 3. Aggregate roots (Book, Member, Loan, Reservation)
> 4. Identify potential issues (e.g., shared state? mutability?)
> CHỜ confirm.
```

Sau khi AI plan:
- Review plan: thiếu gì? thừa gì?
- Approve hoặc adjust
- Yêu cầu implement
- Critique loop sau khi xong

**Acceptance**: Code compile, có test cases minimal cho mỗi state transition.

---

## ✅ Self-check

- [ ] Tạo được record với compact constructor + validation
- [ ] Hiểu khi nào KHÔNG dùng record (vd: JPA entity)
- [ ] Sealed interface với multiple records hierarchy
- [ ] Pattern matching switch exhaustive (no default cần)
- [ ] Record deconstruction trong switch: `case Foo(var x, var y) ->`
- [ ] Implement Result<T, E> ADT
- [ ] State machine bằng sealed types

---

## 📎 References
- [JEP 395: Records](https://openjdk.org/jeps/395)
- [JEP 409: Sealed Classes](https://openjdk.org/jeps/409)
- [Records and Sealed Classes — official tutorial](https://dev.java/learn/records/)
- [Algebraic Data Types in Java](https://www.baeldung.com/java-algebraic-data-types)

## 📝 Daily Journal
1. Nếu re-design 1 codebase cũ của bạn dùng records, đoạn nào sẽ ngắn lại đáng kể?
2. Sealed types giúp gì so với enum?
3. ADT pattern với Result thay đổi cách bạn nghĩ về error handling như thế nào?

---
**Tomorrow**: Day 6 — Streams + Optional + Lambdas (functional Java).
