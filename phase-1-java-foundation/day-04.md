# Day 04 — Java 25 Modern Syntax (var, text blocks, switch expressions)

> 🎯 **Mục tiêu**: Refresh Java fundamentals với "Java 25 lens". Code Java idiomatic 2026, không phải "Java 8 style".

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Java đã đi đâu từ Java 8?

Nếu mentee học Java 8 và "đứng ở đó", sẽ miss rất nhiều cải tiến:

| Version | Year | Key features |
|---|---|---|
| 8 | 2014 | Lambda, Streams, Optional, default methods |
| 11 (LTS) | 2018 | `var`, HTTP Client, single-file run |
| 17 (LTS) | 2021 | Records, sealed types, pattern matching (preview) |
| 21 (LTS) | 2023 | Virtual Threads, Pattern Matching for switch, Sequenced Collections |
| **25 (LTS)** | **2025** | Generational ZGC, Compact Object Headers, Module Imports, Pattern Matching cải tiến |

**Insight**: Java 25 idiomatic code khác Java 8 nhiều như C++17 khác C++03.

### 2. `var` — local variable type inference

```java
// Java 8 style
Map<String, List<Order>> ordersByUser = new HashMap<String, List<Order>>();

// Java 25 idiomatic
var ordersByUser = new HashMap<String, List<Order>>();
```

**Rules**:
- Chỉ dùng cho **local variables** (method body), không cho fields, parameters, return types
- Compiler infer từ initializer, **type vẫn strict**
- Không phải JavaScript `var` — vẫn là static typing

**Khi nào dùng**:
✅ Type rõ ràng từ context: `var users = userRepository.findAll();`
✅ Type dài: `var orders = new ConcurrentHashMap<String, List<OrderEvent>>();`

❌ Loss of clarity: `var x = process(input);` ← không biết x là gì

❌ Primitive types where intent matters: `var i = 0L;` (vs `long i = 0;` — clearer)

### 3. Text Blocks (multi-line strings)

```java
// Java 8 - ugly
String json = "{\n" +
              "  \"name\": \"Alice\",\n" +
              "  \"age\": 30\n" +
              "}";

// Java 25 - text block
String json = """
              {
                "name": "Alice",
                "age": 30
              }
              """;

// SQL example
String query = """
               SELECT u.id, u.name, COUNT(o.id) AS order_count
               FROM users u
                 LEFT JOIN orders o ON o.user_id = u.id
               WHERE u.active = true
               GROUP BY u.id, u.name
               ORDER BY order_count DESC
               """;
```

**Rules**:
- Bắt đầu bằng `"""` + newline
- Kết thúc bằng `"""`
- **Indent**: Java tự strip leading whitespace common
- Variables: dùng `.formatted()`:
  ```java
  String html = """
                <h1>Hello, %s!</h1>
                <p>You are %d years old</p>
                """.formatted(name, age);
  ```

### 4. Switch Expressions (Java 14+) + Pattern Matching (Java 21+)

#### Old switch
```java
String description;
switch (status) {
    case ACTIVE:
        description = "User is active";
        break;
    case INACTIVE:
    case BANNED:
        description = "User cannot login";
        break;
    default:
        description = "Unknown";
}
```

#### Java 25 switch expression
```java
String description = switch (status) {
    case ACTIVE -> "User is active";
    case INACTIVE, BANNED -> "User cannot login";
    case PENDING -> {
        notifyAdmin(user);
        yield "User pending approval";
    }
};
```

**Lợi ích**:
- **Expression** → return value
- **No fall-through** → no `break` cần thiết
- **Exhaustive** → compile error nếu thiếu case (cho enum/sealed)
- Multi-line block: dùng `{}` + `yield`

#### Pattern Matching for switch (siêu mạnh!)
```java
sealed interface Shape permits Circle, Rectangle, Triangle {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
record Triangle(double base, double height) implements Shape {}

double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.width() * r.height();
        case Triangle t -> 0.5 * t.base() * t.height();
    };
}

// Với guard:
String describe(Object obj) {
    return switch (obj) {
        case Integer i when i < 0 -> "negative integer";
        case Integer i when i == 0 -> "zero";
        case Integer i -> "positive integer";
        case String s when s.isEmpty() -> "empty string";
        case String s -> "string of length " + s.length();
        case null -> "null";
        default -> "something else";
    };
}
```

> 🔥 Pattern matching là **game changer** — code rõ hơn nhiều so với chain `instanceof` + cast.

### 5. Enhanced `instanceof` pattern

```java
// Old
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// Java 25
if (obj instanceof String s) {
    System.out.println(s.length());
}

// Combined with conditions
if (obj instanceof String s && !s.isEmpty()) {
    System.out.println("Got non-empty: " + s);
}
```

### 6. New utility methods (đáng nhớ)

```java
// String
"  hello  ".strip();           // trim Unicode-aware
"hello".repeat(3);              // "hellohellohello"
"line1\nline2".lines();         // Stream<String>

// Collections (Java 16+)
List.of(1, 2, 3);              // Immutable
Set.of("a", "b");
Map.of("k1", "v1", "k2", "v2");

// Stream
Stream.of(1,2,3).toList();      // Java 16+, immutable List
Map<String, Integer> m = Map.copyOf(otherMap);

// Sequenced Collections (Java 21+)
List<String> list = List.of("a", "b", "c");
list.getFirst();                // "a"
list.getLast();                 // "c"
list.reversed();                // SequencedCollection view

// Files (Java 11+)
String content = Files.readString(Path.of("/tmp/file.txt"));
Files.writeString(Path.of("/tmp/out.txt"), "hello");
```

---

## 🧪 Code-along (90 min)

### Setup project

```bash
mkdir ~/dev/playground/day04 && cd $_
curl -sG https://start.spring.io/starter.zip \
  -d type=maven-project -d language=java -d bootVersion=4.0.5 \
  -d baseDir=java25-playground \
  -d groupId=vn.mentoring -d artifactId=java25-playground \
  -d packageName=vn.mentoring.java25 \
  -d javaVersion=25 \
  -o app.zip
unzip app.zip && cd java25-playground
```

Tạo class playground để test các tính năng:

```java
// src/main/java/vn/mentoring/java25/Java25Playground.java
package vn.mentoring.java25;

import java.util.List;
import java.util.Map;

public class Java25Playground {

    public static void main(String[] args) {
        varDemo();
        textBlockDemo();
        switchExpressionDemo();
        patternMatchingDemo();
    }

    static void varDemo() {
        System.out.println("=== var demo ===");
        var name = "Alice";                      // String
        var age = 30;                            // int
        var users = List.of("Alice", "Bob");     // List<String>
        var map = new java.util.HashMap<String, Integer>();
        map.put("a", 1);

        System.out.println(name + ", " + age);
        System.out.println(users);
        System.out.println(map);
    }

    static void textBlockDemo() {
        System.out.println("=== text block demo ===");
        var json = """
                   {
                     "name": "%s",
                     "age": %d,
                     "active": true
                   }
                   """.formatted("Alice", 30);
        System.out.println(json);

        var query = """
                    SELECT u.name, COUNT(o.id) AS orders
                    FROM users u
                      LEFT JOIN orders o ON o.user_id = u.id
                    GROUP BY u.id, u.name
                    """;
        System.out.println(query);
    }

    static void switchExpressionDemo() {
        System.out.println("=== switch expression ===");
        var day = "MONDAY";
        var type = switch (day) {
            case "SATURDAY", "SUNDAY" -> "Weekend";
            case "MONDAY", "TUESDAY", "WEDNESDAY", "THURSDAY", "FRIDAY" -> "Weekday";
            default -> "Unknown";
        };
        System.out.println(day + " is " + type);
    }

    static void patternMatchingDemo() {
        System.out.println("=== pattern matching ===");
        Object[] items = {1, "hello", 3.14, List.of(1, 2), null, -5};
        for (var item : items) {
            System.out.println(describe(item));
        }
    }

    static String describe(Object obj) {
        return switch (obj) {
            case Integer i when i < 0 -> "negative int: " + i;
            case Integer i when i == 0 -> "zero";
            case Integer i -> "positive int: " + i;
            case String s when s.isEmpty() -> "empty string";
            case String s -> "string '" + s + "' (len=" + s.length() + ")";
            case List<?> l -> "list of " + l.size() + " items";
            case Double d -> "double: " + d;
            case null -> "null!";
            default -> "unknown type: " + obj.getClass().getSimpleName();
        };
    }
}
```

Chạy:
```bash
./mvnw compile exec:java -Dexec.mainClass="vn.mentoring.java25.Java25Playground"
```

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 4.1 — Refactor Java 8 sang Java 25
Code Java 8 cũ:
```java
public class OldStyle {
    public String classify(int age) {
        String result;
        if (age < 0) {
            result = "Invalid";
        } else if (age < 13) {
            result = "Child";
        } else if (age < 20) {
            result = "Teen";
        } else if (age < 65) {
            result = "Adult";
        } else {
            result = "Senior";
        }
        return result;
    }

    public static void main(String[] args) {
        OldStyle o = new OldStyle();
        int[] ages = {-1, 5, 15, 30, 70};
        for (int i = 0; i < ages.length; i++) {
            int a = ages[i];
            String r = o.classify(a);
            System.out.println(a + " -> " + r);
        }
    }
}
```

Refactor sang Java 25 idiomatic. Đáp án expected:
- `var` cho local variables
- Switch expression với guards
- Enhanced for loop hoặc Stream
- Text block nếu có format

### Bài 4.2 — Text block templates
Tạo class `EmailTemplate` với 3 methods:
- `welcomeEmail(String name)` → trả HTML email chào mừng
- `orderConfirmation(String name, List<String> items, double total)`
- `passwordReset(String name, String resetLink)`

Sử dụng text blocks. HTML có structure `<html><body>...</body></html>`.

### Bài 4.3 — Pattern matching exercise

Cho sealed hierarchy:
```java
sealed interface Notification permits Email, SMS, PushNotification {}
record Email(String to, String subject, String body) implements Notification {}
record SMS(String phone, String text) implements Notification {}
record PushNotification(String deviceId, String title, String body) implements Notification {}
```

Viết method `String formatForLog(Notification n)`:
- Email: `"[EMAIL] to={to}, subject={subject (max 30 chars)}"`
- SMS: `"[SMS] phone={phone}, text len={length}"`
- Push: `"[PUSH] device={deviceId}, title={title}"`

Dùng pattern matching switch.

---

## 🟡 Bài tập trung bình (60 min)

### Bài 4.4 — JSON formatter mini

Viết class `SimpleJsonFormatter` với method:
```java
public String toJson(Object obj)
```

Support:
- `null`
- `String` (với escape)
- `Number` (Integer, Long, Double)
- `Boolean`
- `Map<String, Object>` (object)
- `List<Object>` (array)

Dùng pattern matching cho dispatch logic. Output có indent đẹp.

Test:
```java
var data = Map.of(
    "name", "Alice",
    "age", 30,
    "active", true,
    "hobbies", List.of("reading", "coding"),
    "address", Map.of("city", "Saigon", "country", "VN")
);
System.out.println(formatter.toJson(data));
```

### Bài 4.5 — Configuration parser

Cho 1 config file `app.conf`:
```
# This is a comment
name = MyApp
version = 1.0
debug = true
port = 8080
servers = web1,web2,web3
```

Viết parser trả về `Map<String, Object>` với:
- Empty lines + comments → skip
- `key = value` → parse
- Auto-detect type: int, boolean, comma-separated → list, else string
- Trim whitespace

Dùng `Files.readAllLines`, `String.lines()`, switch expression cho type detection.

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 4.6 — Mini expression evaluator

Implement evaluator cho expression simple:
- Số: `42`, `-3.14`
- Phép toán: `+`, `-`, `*`, `/`
- Parentheses: `(1 + 2) * 3`

Sealed hierarchy:
```java
sealed interface Expr permits Num, BinOp {}
record Num(double value) implements Expr {}
record BinOp(Expr left, Op op, Expr right) implements Expr {}
enum Op { ADD, SUB, MUL, DIV }
```

Methods:
1. `Expr parse(String input)` — parse string thành tree
2. `double eval(Expr e)` — evaluate dùng pattern matching switch

Test:
```java
var expr = parse("(1 + 2) * 3 - 4 / 2");
System.out.println(eval(expr));  // 7.0
```

> 💡 Đây là intro recursion + ASTs. Sẽ dùng lại pattern này sau.

---

## 🤖 AI Pair Programming Task

**Task**: Migrate 1 file Java 8 sang Java 25 với constraints rõ ràng.

Tìm 1 file Java 8 trong open source (e.g., commons-lang utilities) hoặc dùng đoạn code dưới đây:

```java
// Old code
public class OrderProcessor {
    public List<String> processOrders(List<Order> orders) {
        List<String> results = new ArrayList<>();
        for (Order order : orders) {
            if (order != null) {
                String type;
                if (order.getStatus() == Status.PENDING) {
                    type = "Pending: " + order.getId();
                } else if (order.getStatus() == Status.COMPLETED) {
                    type = "Done: " + order.getId();
                } else {
                    type = "Other: " + order.getId();
                }
                results.add(type);
            }
        }
        return results;
    }
}
```

Yêu cầu Claude Code:
```
> Refactor OrderProcessor sang Java 25 idiomatic.
> 
> Constraints:
> - Pattern matching switch
> - Stream API (no for loop)
> - Defensive coding (null safety)
> - Method ngắn, single responsibility
> - Test với JUnit 5 covering: empty list, list with nulls, all statuses
> 
> Plan-first: list các thay đổi sẽ làm.
```

Critique loop sau khi xong:
```
> Review code:
> 1. Có còn null pointer risk không?
> 2. Stream pipeline có sử dụng resource hợp lý?
> 3. Test có meaningful không hay chỉ test happy path?
> 4. Có over-engineering không?
```

---

## ✅ Self-check

- [ ] Hiểu khi nào nên/không nên dùng `var`
- [ ] Dùng được text blocks cho SQL/JSON/HTML
- [ ] Switch expression thay được if-else chain
- [ ] Pattern matching switch với guards
- [ ] Enhanced instanceof
- [ ] Refactored 1 đoạn Java 8 sang 25 idiomatic
- [ ] Test viết được, chạy được

---

## 📎 References
- [Java 25 Language Updates](https://docs.oracle.com/en/java/javase/25/language/index.html)
- [JEP 286: var](https://openjdk.org/jeps/286)
- [JEP 378: Text Blocks](https://openjdk.org/jeps/378)
- [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441)
- [Modern Java in Action (book)](https://www.manning.com/books/modern-java-in-action) — classic

## 📝 Daily Journal
1. Feature Java 25 nào bạn nghĩ sẽ thay đổi cách bạn code nhiều nhất?
2. Trường hợp nào `var` làm code khó đọc hơn?
3. Pattern matching switch khác hẳn `instanceof` cũ ở điểm gì?

---
**Tomorrow**: Day 5 — Records + Sealed types deep dive.
