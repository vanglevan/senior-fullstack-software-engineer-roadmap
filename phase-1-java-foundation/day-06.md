# Day 06 — Streams + Optional + Lambdas (Functional Java)

> 🎯 **Mục tiêu**: Master Stream API, Optional đúng cách, lambda + method references. Code Java functional tự nhiên.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Functional interfaces — foundation

**Functional interface**: Interface có **đúng 1 abstract method** (SAM — Single Abstract Method).

```java
@FunctionalInterface
interface Transformer<T, R> {
    R transform(T input);
}

// Implement bằng lambda
Transformer<String, Integer> length = s -> s.length();

// Hoặc method reference
Transformer<String, Integer> length2 = String::length;
```

**Built-in functional interfaces** (`java.util.function`):

| Interface | Method | Use case |
|---|---|---|
| `Function<T, R>` | `R apply(T t)` | Transform T → R |
| `BiFunction<T, U, R>` | `R apply(T, U)` | 2 inputs → 1 output |
| `Predicate<T>` | `boolean test(T)` | Filter / check |
| `Consumer<T>` | `void accept(T)` | Side effect |
| `Supplier<T>` | `T get()` | Provide value |
| `UnaryOperator<T>` | `T apply(T)` | T → T |
| `BinaryOperator<T>` | `T apply(T, T)` | (T, T) → T |

### 2. Lambda syntax

```java
// Full
Function<Integer, Integer> doubler = (Integer x) -> { return x * 2; };

// Type inferred
Function<Integer, Integer> doubler = (x) -> { return x * 2; };

// Single param: skip parens
Function<Integer, Integer> doubler = x -> { return x * 2; };

// Single expression: skip braces + return
Function<Integer, Integer> doubler = x -> x * 2;

// Multi statement: need braces
Function<Integer, Integer> doubler = x -> {
    log.info("Doubling {}", x);
    return x * 2;
};
```

### 3. Method references

| Type | Example | Equivalent lambda |
|---|---|---|
| Static | `Math::abs` | `x -> Math.abs(x)` |
| Bound instance | `System.out::println` | `s -> System.out.println(s)` |
| Unbound instance | `String::length` | `s -> s.length()` |
| Constructor | `User::new` | `(name, age) -> new User(name, age)` |

### 4. Stream API — pipeline

**Lifecycle**:
```
Source → [intermediate ops] → terminal op → result
```

**Source**:
```java
Stream<Integer> s1 = Stream.of(1, 2, 3);
Stream<Integer> s2 = list.stream();
IntStream s3 = IntStream.range(0, 100);
Stream<String> s4 = Files.lines(Path.of("file.txt"));
```

**Intermediate ops** (lazy, return Stream):
- `filter(Predicate)`
- `map(Function)`, `flatMap(Function)`
- `sorted()`, `sorted(Comparator)`
- `distinct()`
- `limit(n)`, `skip(n)`
- `peek(Consumer)` — debug

**Terminal ops** (eager, return result):
- `forEach(Consumer)`
- `collect(Collector)` ← phổ biến nhất
- `toList()` (Java 16+)
- `count()`, `min()`, `max()`, `sum()` (cho IntStream)
- `anyMatch`, `allMatch`, `noneMatch`
- `findFirst()`, `findAny()`
- `reduce(...)`

### 5. Examples — common patterns

```java
List<User> users = ...;

// Filter + map + collect
List<String> names = users.stream()
    .filter(u -> u.age() >= 18)
    .map(User::name)
    .toList();   // Java 16+, immutable

// Group by
Map<Integer, List<User>> byAge = users.stream()
    .collect(Collectors.groupingBy(User::age));

// Group by + count
Map<String, Long> countByCountry = users.stream()
    .collect(Collectors.groupingBy(User::country, Collectors.counting()));

// Group by + sum
Map<String, Integer> ageSum = users.stream()
    .collect(Collectors.groupingBy(
        User::country,
        Collectors.summingInt(User::age)
    ));

// Sort
List<User> sorted = users.stream()
    .sorted(Comparator.comparing(User::age).thenComparing(User::name))
    .toList();

// Joining
String csv = users.stream()
    .map(User::name)
    .collect(Collectors.joining(", "));

// To Map
Map<String, User> byEmail = users.stream()
    .collect(Collectors.toMap(User::email, u -> u));

// Statistics
IntSummaryStatistics stats = users.stream()
    .mapToInt(User::age)
    .summaryStatistics();
System.out.println(stats);  // count=N, sum=X, min=Y, avg=Z, max=W

// flatMap — flatten nested
List<String> tags = articles.stream()
    .flatMap(a -> a.tags().stream())
    .distinct()
    .toList();
```

### 6. Optional — đúng cách

**Mục đích**: Thay thế `null` cho **return values** (NOT fields, NOT parameters).

```java
// Create
Optional<User> empty = Optional.empty();
Optional<User> of = Optional.of(user);              // throws if user is null
Optional<User> ofNullable = Optional.ofNullable(user); // safe

// Common methods
opt.isPresent();
opt.isEmpty();
opt.get();                      // ⚠️ throws if empty - tránh dùng

opt.orElse(defaultValue);
opt.orElseGet(() -> compute());  // lazy
opt.orElseThrow();               // throws NoSuchElementException
opt.orElseThrow(() -> new MyException("Not found"));

opt.ifPresent(u -> log.info("Found: " + u));
opt.ifPresentOrElse(
    u -> log.info("Found"),
    () -> log.warn("Not found")
);

opt.map(User::name)              // Optional<String>
   .filter(name -> !name.isBlank())
   .orElse("anonymous");

opt.flatMap(u -> u.address())    // when address() returns Optional<Address>
   .map(Address::city)
   .orElse("unknown");

// Stream interop (Java 9+)
Stream<User> users = optionalList.stream()
    .flatMap(Optional::stream);   // skip empty
```

### 7. Optional — anti-patterns

❌ **Đừng dùng cho fields**:
```java
public class User {
    private Optional<String> email;  // BAD - serialization issues, memory waste
}
```

✅ Dùng nullable + Optional ở getter (nếu cần) hoặc ADT.

❌ **Đừng dùng cho parameters**:
```java
public void process(Optional<User> user) {} // BAD
```

✅ Dùng method overloading hoặc nullable parameter:
```java
public void process(@Nullable User user) {}
```

❌ **Đừng `.get()` trực tiếp**:
```java
Optional<User> opt = ...;
if (opt.isPresent()) {
    User u = opt.get();  // works but not idiomatic
}
```

✅ `ifPresent`, `orElse`, `orElseThrow`:
```java
opt.ifPresent(u -> use(u));
User u = opt.orElseThrow(() -> new NotFoundException());
```

❌ **Đừng dùng cho List/Collection**:
```java
public Optional<List<User>> getUsers() {}  // BAD
```

✅ Trả empty list:
```java
public List<User> getUsers() {
    return repository.findAll();  // có thể empty list, không null
}
```

### 8. Streams — anti-patterns

❌ **Side effects trong intermediate ops**:
```java
List<String> result = new ArrayList<>();
list.stream().map(s -> {
    result.add(s.toUpperCase());  // BAD - side effect
    return s;
}).count();
```

❌ **Reuse stream**:
```java
Stream<User> s = users.stream();
long count = s.count();
s.forEach(...);  // IllegalStateException — stream already consumed
```

❌ **Đừng dùng `.parallelStream()` mọi nơi**:
- Overhead lớn cho list nhỏ
- Race condition nếu collector không thread-safe
- Order-dependent ops bị ảnh hưởng

✅ Dùng khi: collection rất lớn (>10k), CPU-bound op, ordering không quan trọng.

❌ **`.collect(Collectors.toList())` thay vì `.toList()`** (Java 16+):
- `toList()` mới trả immutable List, ngắn hơn

---

## 🧪 Code-along (60 min)

### Setup

```bash
mkdir ~/dev/playground/day06 && cd $_
# tạo Spring Boot hoặc plain Java project
```

### Demo class

```java
package vn.mentoring.streams;

import java.util.*;
import java.util.stream.*;

public record Person(String name, int age, String city, double salary) {}

public class StreamsDemo {

    static List<Person> data = List.of(
        new Person("Alice", 30, "Saigon", 50000),
        new Person("Bob", 25, "Hanoi", 40000),
        new Person("Charlie", 35, "Saigon", 60000),
        new Person("David", 28, "Da Nang", 45000),
        new Person("Eve", 32, "Hanoi", 55000),
        new Person("Frank", 29, "Saigon", 48000)
    );

    public static void main(String[] args) {
        // 1. Basic filter + map + sort
        var topNames = data.stream()
            .filter(p -> p.salary() > 45000)
            .sorted(Comparator.comparing(Person::salary).reversed())
            .map(Person::name)
            .toList();
        System.out.println("Top earners: " + topNames);

        // 2. Group by city
        var byCity = data.stream()
            .collect(Collectors.groupingBy(Person::city));
        System.out.println("\nBy city:");
        byCity.forEach((city, people) ->
            System.out.println("  " + city + ": " + people.size()));

        // 3. Average salary by city
        var avgSalaryByCity = data.stream()
            .collect(Collectors.groupingBy(
                Person::city,
                Collectors.averagingDouble(Person::salary)
            ));
        System.out.println("\nAvg salary: " + avgSalaryByCity);

        // 4. Total salary
        var totalSalary = data.stream()
            .mapToDouble(Person::salary)
            .sum();
        System.out.println("\nTotal: " + totalSalary);

        // 5. Statistics
        var stats = data.stream()
            .mapToInt(Person::age)
            .summaryStatistics();
        System.out.println("\nAge stats: " + stats);

        // 6. Max by salary
        var richest = data.stream()
            .max(Comparator.comparing(Person::salary));
        richest.ifPresent(p -> System.out.println("\nRichest: " + p.name()));

        // 7. Partitioning
        var byAge = data.stream()
            .collect(Collectors.partitioningBy(p -> p.age() >= 30));
        System.out.println("\n30+: " + byAge.get(true).size() +
                           ", <30: " + byAge.get(false).size());

        // 8. Chained group + downstream
        var avgByCity = data.stream()
            .collect(Collectors.groupingBy(
                Person::city,
                Collectors.averagingDouble(Person::salary)
            ));
        System.out.println("\nAvg by city: " + avgByCity);
    }
}
```

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 6.1 — Stream basics
Cho `List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)`:

1. Lọc số chẵn → list
2. Bình phương từng số → list
3. Sum của các số > 5
4. Có số nào > 100 không?
5. Số đầu tiên > 5
6. Sort giảm dần, lấy 3 số đầu

### Bài 6.2 — Optional practice
Cho method `Optional<User> findByEmail(String email)`:

Viết các operations:
1. Get user, fallback "anonymous" name nếu không có
2. Throw exception nếu không có
3. Get user → get email domain → uppercase → orElse "UNKNOWN"
4. Convert `List<Optional<User>>` thành `List<User>` (skip empty)

### Bài 6.3 — Method references
Refactor sang method references:
```java
list.stream().map(s -> s.toUpperCase()).toList();
list.stream().filter(s -> s.isEmpty()).count();
list.forEach(s -> System.out.println(s));
list.sort((a, b) -> a.compareTo(b));
list.stream().mapToInt(s -> s.length()).sum();
```

---

## 🟡 Bài tập trung bình (90 min)

### Bài 6.4 — Real-world data analysis

Dataset (CSV-like):
```
id,name,department,salary,joinDate,active
1,Alice,Eng,80000,2020-01-15,true
2,Bob,Sales,60000,2019-03-10,false
3,Charlie,Eng,90000,2018-06-20,true
4,David,Marketing,70000,2021-11-05,true
5,Eve,Eng,85000,2020-08-22,true
6,Frank,Sales,55000,2022-02-14,true
7,Grace,Marketing,72000,2019-09-30,false
```

Implement với Stream API:

1. **Average salary by department** (only active employees)
2. **Top 3 highest paid** trong company
3. **Department with most employees**
4. **Total salary spend per year** (group by joinDate.year())
5. **Inactive employees count by department**
6. **Senior employees** (>= 5 years) names sorted alphabetically
7. **Salary range** (min/max) per department
8. **CSV export**: top earners → "name,department,salary" string

### Bài 6.5 — Word frequency analyzer

Input: 1 file text bất kỳ (e.g., 1 chương sách).

Output:
1. Top 20 từ xuất hiện nhiều nhất (skip stop words: "the", "a", "is", ...)
2. Average word length
3. Số câu (split by `.`, `?`, `!`)
4. Word count distribution: bao nhiêu từ xuất hiện 1 lần, 2 lần, 3+ lần

Constraints:
- Đọc file bằng `Files.lines()`
- All-stream, no for-loop
- Stop words list ở 1 file riêng

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 6.6 — Mini SQL-like query API

Build fluent API cho query collection of records:

```java
var result = Query.from(employees)
    .where(e -> e.department().equals("Eng"))
    .where(e -> e.salary() > 70000)
    .orderBy(Employee::salary, Order.DESC)
    .limit(5)
    .select(Employee::name)
    .toList();
```

Hint: Query class wrap Stream, mỗi method return new Query với updated stream.

### Bài 6.7 — Custom Collector

Implement custom collector tính median:
```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 6, 7);
Double median = nums.stream().collect(Collectors2.toMedian());
// 4.0
```

Bonus: implement `mode()` (giá trị xuất hiện nhiều nhất).

> 📚 Reference: `Collector.of(supplier, accumulator, combiner, finisher)`

---

## 🤖 AI Pair Programming Task

**Task**: Refactor imperative → functional với critical eye.

Cho code:
```java
public class StatsCalculator {
    public Map<String, Object> calculate(List<Order> orders) {
        Map<String, Object> result = new HashMap<>();
        
        double total = 0;
        int count = 0;
        Map<String, Integer> byStatus = new HashMap<>();
        Order maxOrder = null;
        
        for (Order order : orders) {
            if (order != null) {
                total += order.getAmount();
                count++;
                String status = order.getStatus();
                if (status != null) {
                    byStatus.merge(status, 1, Integer::sum);
                }
                if (maxOrder == null || order.getAmount() > maxOrder.getAmount()) {
                    maxOrder = order;
                }
            }
        }
        
        result.put("total", total);
        result.put("count", count);
        result.put("avg", count > 0 ? total / count : 0);
        result.put("byStatus", byStatus);
        result.put("max", maxOrder);
        return result;
    }
}
```

Yêu cầu Claude Code:
```
> Refactor StatsCalculator dùng Stream API.
> 
> Constraints:
> - Single pass nếu có thể (multi-pass OK nếu rõ ràng hơn)
> - Trả về record thay vì Map<String, Object> — type-safe hơn
> - Handle null orders gracefully
> - Java 25 idiomatic
> 
> Plan-first.
```

Critique:
```
> Review:
> 1. Stream pipeline có efficient không (số passes)?
> 2. Có race condition nếu parallelStream không?
> 3. Code có readable hơn version cũ không?
> 4. Test cover được edge cases gì?
```

---

## ✅ Self-check

- [ ] Lambda syntax (full → expression-only)
- [ ] Method references 4 loại
- [ ] Stream pipeline (filter, map, sort, collect)
- [ ] `groupingBy` với downstream collector
- [ ] Optional dùng đúng (no `.get()`, no field/param)
- [ ] flatMap usecase
- [ ] Custom collector / parallel stream awareness
- [ ] Anti-patterns biết tránh

---

## 📎 References
- [Stream API official docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html)
- [Optional best practices](https://dev.java/learn/api/utility-classes/optional/)
- [Functional Programming in Java (book)](https://pragprog.com/titles/vsjava8/functional-programming-in-java/) — kinh điển

## 📝 Daily Journal
1. Stream pattern nào surprise bạn nhất hôm nay?
2. Optional anti-pattern nào bạn nhận ra mình hay dùng?
3. Khi nào KHÔNG nên dùng Stream?

---
**Tomorrow**: Day 7 — Virtual Threads + Structured Concurrency.
