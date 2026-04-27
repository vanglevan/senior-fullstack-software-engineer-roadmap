# 🎯 Modern Java 25 Cheatsheet

> Quick reference cho Java 25 LTS. Dùng làm tra cứu nhanh trong 60 ngày.

---

## 1. Local variable type inference — `var`

```java
var list = new ArrayList<String>();        // ArrayList<String>
var map  = Map.of("a", 1, "b", 2);          // Map<String,Integer>
var i    = 42;                              // int

// Khi nào KHÔNG dùng var?
// - Khi type không rõ ngay: var x = service.foo();  // foo() trả gì?
// - Khi dùng diamond <> mà không có element type
// var bad = new ArrayList<>();             // ArrayList<Object> ❌
```

> **Rule of thumb**: dùng `var` khi RHS đã rõ type, tránh khi reader phải IDE-hover mới hiểu.

---

## 2. Text blocks (multi-line strings)

```java
String json = """
    {
      "name": "Alice",
      "age": 30
    }
    """;

// Indentation: stripped relative to LEAST indented line
// Trailing whitespace: stripped
// Use \s for explicit space, \ at end-of-line for line continuation

String html = """
    <html>
        <body>
            <p>Hello, %s!</p>
        </body>
    </html>
    """.formatted(name);
```

---

## 3. Switch expressions + pattern matching

```java
// Old (statement)
String result;
switch (day) {
    case MONDAY: result = "Start"; break;
    default:     result = "Other";
}

// New (expression)
String result = switch (day) {
    case MONDAY, TUESDAY -> "Early week";
    case WEDNESDAY       -> "Mid";
    case THURSDAY, FRIDAY -> "Late week";
    default              -> "Weekend";
};

// Pattern matching
sealed interface Shape permits Circle, Square, Triangle {}
record Circle(double r) implements Shape {}
record Square(double side) implements Shape {}
record Triangle(double base, double height) implements Shape {}

double area = switch (shape) {
    case Circle c   -> Math.PI * c.r() * c.r();
    case Square s   -> s.side() * s.side();
    case Triangle t -> 0.5 * t.base() * t.height();
};

// Guards
String describe = switch (n) {
    case Integer i when i < 0  -> "negative";
    case Integer i when i == 0 -> "zero";
    case Integer i             -> "positive";
};
```

---

## 4. Records

```java
// Immutable data class — auto-generated: equals, hashCode, toString, accessors
public record User(String name, int age) {}

var u = new User("Alice", 30);
u.name();   // "Alice"
u.age();    // 30

// Compact constructor — validation
public record Email(String value) {
    public Email {
        if (!value.contains("@"))
            throw new IllegalArgumentException("Invalid email");
        value = value.toLowerCase();   // can normalize
    }
}

// Static factory
public record Money(BigDecimal amount, Currency currency) {
    public static Money of(double amount, String code) {
        return new Money(BigDecimal.valueOf(amount), Currency.getInstance(code));
    }
}

// Records can implement interfaces
public record Point(int x, int y) implements Comparable<Point> {
    @Override public int compareTo(Point o) { return Integer.compare(x, o.x); }
}
```

---

## 5. Sealed types

```java
public sealed interface Result<T> permits Success, Failure {}
public record Success<T>(T value) implements Result<T> {}
public record Failure<T>(String error) implements Result<T> {}

// Exhaustive switch — compiler enforces all cases
String render = switch (result) {
    case Success<String> s -> "OK: " + s.value();
    case Failure<String> f -> "ERR: " + f.error();
};   // No default needed!

// sealed class allows: final, sealed, or non-sealed subclasses
public sealed class Animal permits Dog, Cat {}
public final class Dog extends Animal {}
public final class Cat extends Animal {}
```

---

## 6. Streams

```java
// Filter / map / collect
var names = users.stream()
    .filter(u -> u.age() >= 18)
    .map(User::name)
    .sorted()
    .toList();                          // Java 16+: shorter than collect(toList())

// Group by
Map<Department, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department));

// Count by
Map<Department, Long> count = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, Collectors.counting()));

// Reduce
int sum = nums.stream().reduce(0, Integer::sum);
int max = nums.stream().mapToInt(Integer::intValue).max().orElseThrow();

// Stream.toList() vs Collectors.toList()
// .toList()   → unmodifiable, null-tolerant
// .collect(toList())  → modifiable, null-tolerant

// Don't do: parallel stream cho task IO-bound (use virtual threads instead)
```

---

## 7. Optional — đúng cách

```java
// Tạo
Optional<User> opt = repo.findById(id);
Optional<String> empty = Optional.empty();
Optional<String> of = Optional.of("x");          // throws if null
Optional<String> ofNullable = Optional.ofNullable(maybeNull);

// Sử dụng
opt.ifPresent(u -> log.info("Found: {}", u));

String name = opt.map(User::name).orElse("Unknown");
String name = opt.map(User::name).orElseGet(() -> compute());     // lazy default
User user   = opt.orElseThrow(() -> new NotFoundException(id));

// Chain
opt.flatMap(u -> u.address())                    // Optional<Address>
   .map(Address::city)                            // Optional<String>
   .ifPresent(System.out::println);

// ❌ Đừng làm
// - opt.get() không check
// - Optional làm field của entity (chỉ dùng làm return type)
// - Optional làm parameter (dùng overload hoặc null check)
```

---

## 8. Lambdas & method references

```java
// Lambda forms
Runnable r        = () -> System.out.println("hi");
Consumer<String> c = s -> System.out.println(s);
BiFunction<Integer,Integer,Integer> add = (a,b) -> a + b;

// Method references — 4 forms
list.forEach(System.out::println);                // static / instance of class
list.stream().map(String::toUpperCase);            // instance method of arg type
list.sort(Comparator.comparing(User::name));       // bound to specific instance
Supplier<List<String>> s = ArrayList::new;         // constructor

// Functional interfaces (java.util.function)
// Function<T,R>      — T -> R
// BiFunction<T,U,R>  — (T,U) -> R
// Consumer<T>        — T -> void
// Supplier<T>        — () -> T
// Predicate<T>       — T -> boolean
// UnaryOperator<T>   — T -> T
```

---

## 9. Virtual threads (Java 21+)

```java
// Tạo virtual thread
Thread.startVirtualThread(() -> doWork());

// ExecutorService với virtual threads
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    var futures = ids.stream()
        .map(id -> exec.submit(() -> fetchUser(id)))
        .toList();
    for (var f : futures) {
        var user = f.get();
    }
}

// Spring Boot 4 — bật virtual threads
// application.yml:
// spring.threads.virtual.enabled: true

// ✅ Tốt cho: IO-bound (HTTP call, DB query, file)
// ❌ Không lợi: CPU-bound (vẫn dùng platform thread / ForkJoinPool)
// ⚠️ Pin: synchronized block + IO inside → bottleneck. Replace bằng ReentrantLock.
```

---

## 10. Structured Concurrency (preview → stable in 25)

```java
import java.util.concurrent.StructuredTaskScope;

try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var userF  = scope.fork(() -> fetchUser(id));
    var orderF = scope.fork(() -> fetchOrders(id));

    scope.join();             // wait all
    scope.throwIfFailed();    // re-throw nếu task nào fail

    return new UserView(userF.get(), orderF.get());
}
// Cancel propagation tự động — task con tự stop khi scope close
```

---

## 11. Collection factory methods

```java
List<Integer> list = List.of(1, 2, 3);                   // immutable
Set<String>   set  = Set.of("a", "b", "c");              // immutable
Map<String,Integer> map = Map.of("a", 1, "b", 2);        // immutable, max 10 pairs

Map<String,Integer> bigMap = Map.ofEntries(
    Map.entry("a", 1),
    Map.entry("b", 2),
    /* ... */
);

// Copy
var copy = List.copyOf(otherList);                       // immutable copy
```

---

## 12. NIO.2 — File operations

```java
import java.nio.file.*;

// Đọc file
String content = Files.readString(Path.of("data.txt"));
List<String> lines = Files.readAllLines(Path.of("data.txt"));

// Stream lines (large file)
try (var stream = Files.lines(Path.of("big.log"))) {
    long errs = stream.filter(l -> l.contains("ERROR")).count();
}

// Ghi file
Files.writeString(Path.of("out.txt"), "hello");
Files.write(Path.of("out.txt"), List.of("line1", "line2"));

// Walk directory
try (var paths = Files.walk(Path.of("/var/log"))) {
    paths.filter(Files::isRegularFile)
         .filter(p -> p.toString().endsWith(".log"))
         .forEach(System.out::println);
}
```

---

## 13. java.time API

```java
import java.time.*;
import java.time.format.DateTimeFormatter;

Instant       now    = Instant.now();                 // UTC, machine time
LocalDate     today  = LocalDate.now();               // 2026-04-27
LocalDateTime ldt    = LocalDateTime.now();           // no timezone
ZonedDateTime zdt    = ZonedDateTime.now();           // with TZ
OffsetDateTime odt   = OffsetDateTime.now();          // with offset (good for API)

// Format
String s = now.toString();                            // ISO-8601
String s2 = ldt.format(DateTimeFormatter.ISO_LOCAL_DATE_TIME);

// Parse
LocalDate d = LocalDate.parse("2026-04-27");
Instant i = Instant.parse("2026-04-27T10:00:00Z");

// Math
LocalDate next = today.plusDays(7);
Duration d2 = Duration.between(t1, t2);
Period p = Period.between(date1, date2);

// Convert
Instant fromLDT = ldt.atZone(ZoneId.of("Asia/Ho_Chi_Minh")).toInstant();
```

---

## 14. CompletableFuture

```java
CompletableFuture<String> f = CompletableFuture
    .supplyAsync(() -> fetchUser(id))
    .thenApply(User::name)
    .thenCompose(name -> CompletableFuture.supplyAsync(() -> enrich(name)))
    .exceptionally(ex -> "fallback");

// Wait all
CompletableFuture.allOf(f1, f2, f3).join();

// First to complete
CompletableFuture.anyOf(f1, f2).thenApply(...);
```

> **2026 tip**: với virtual threads + structured concurrency, CompletableFuture ít cần hơn cho server code. Vẫn hữu ích cho async chains.

---

## 15. Maven 4 essentials

```bash
mvn clean                  # delete target/
mvn compile                # compile main sources
mvn test                   # run unit tests
mvn package                # create jar
mvn verify                 # unit + integration
mvn install                # install to ~/.m2 local
mvn dependency:tree        # show dependency tree
mvn dependency:analyze     # find unused / missing
mvn versions:display-dependency-updates    # check for updates

# Skip tests (rare!)
mvn package -DskipTests

# Run single test
mvn test -Dtest=UserServiceTest
mvn test -Dtest=UserServiceTest#shouldFindByEmail
```

---

## 16. Common patterns

```java
// Builder (with record + method chaining via wither)
public record Pizza(String size, List<String> toppings, boolean glutenFree) {
    public Pizza withSize(String size) { return new Pizza(size, toppings, glutenFree); }
}

// Try-with-resources
try (var conn = ds.getConnection();
     var stmt = conn.prepareStatement(sql)) {
    // auto-close
}

// Defensive copy in record
public record Team(String name, List<Player> players) {
    public Team {
        players = List.copyOf(players);   // immutable copy
    }
}
```

---

## 17. Performance tips

- ✅ `String.format` chậm — dùng `+` cho 2–3 strings, `StringBuilder` cho loop, `formatted()` cho readability.
- ✅ `List.of()`, `Map.of()` — immutable, faster than `Collections.unmodifiableXxx`.
- ✅ Virtual threads cho IO-bound; platform thread / ForkJoinPool cho CPU-bound.
- ✅ Avoid autoboxing in hot path — dùng `IntStream`, `int[]` thay `List<Integer>`.
- ❌ Đừng `parallelStream` blindly — overhead lớn nếu pipeline ngắn.

---

## 18. Common pitfalls

```java
// 1. Mutable collection trong record
public record Bad(List<String> items) {}      // caller có thể mutate!
public record Good(List<String> items) {
    public Good { items = List.copyOf(items); }
}

// 2. Stream chỉ dùng được 1 lần
var s = list.stream().filter(...);
s.count(); s.toList();   // IllegalStateException!

// 3. Optional làm field
public class User {
    private Optional<String> middleName;   // ❌ Don't!
    private String middleName;             // ✅ Nullable field
}

// 4. equals trên double
if (a == b) ...                            // ❌ NaN, precision
if (Math.abs(a - b) < 1e-9) ...            // ✅
```

---

## 19. Useful libraries (2026)

| Library | Dùng cho |
|---|---|
| `slf4j` + `logback` | Logging |
| `Jackson` | JSON |
| `Hibernate Validator` | Bean validation |
| `Lombok` (with care) | Boilerplate |
| `MapStruct` | Entity ↔ DTO |
| `Resilience4j` | Circuit breaker, retry |
| `Caffeine` | In-memory cache |
| `Guava` | Utilities |
| `AssertJ` | Test assertions |
| `Awaitility` | Test async |
| `Testcontainers` | Real DB in tests |

---

> 📚 **Đọc thêm**: [Modern Java in Action 3rd ed](https://www.manning.com/books/modern-java-in-action) (R. Urma et al.)
