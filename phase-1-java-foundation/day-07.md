# Day 07 — Virtual Threads + Structured Concurrency

> 🎯 **Mục tiêu**: Hiểu Project Loom, viết concurrent code đơn giản, scalable. Áp dụng được vào real workload.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Background — concurrency trước Loom

**Platform threads** (OS threads):
- 1 platform thread = 1 OS thread
- Mỗi thread tốn ~1MB stack
- Limit ~thousands threads/JVM
- Context switch tốn (kernel-level)

**Hệ quả**: Cho server xử lý 10k concurrent requests, không thể `1 thread/request`. Phải dùng:
- **Thread pool**: Reuse threads (Tomcat, Jetty default)
- **Reactive/async**: `CompletableFuture`, RxJava, Reactor
- **Callbacks**: NIO, Netty

→ **Code phức tạp** (callback hell, Mono/Flux), khó debug.

### 2. Virtual Threads (Java 21+ stable)

**Virtual thread**: thread quản lý bởi **JVM**, không phải OS.
- Stack ~few KB (variable size)
- Có thể tạo **millions** virtual threads
- Khi block (I/O), JVM tự "park" và schedule thread khác lên carrier (OS thread)
- API tương thích `Thread` cũ

**Tóm lại**: code "synchronous style" nhưng scale như async.

### 3. Tạo virtual thread

```java
// Classic Thread API
Thread vthread = Thread.ofVirtual().start(() -> {
    System.out.println("Hello from " + Thread.currentThread());
});

// Or factory
ThreadFactory vfactory = Thread.ofVirtual().factory();

// ExecutorService - khuyến nghị
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    // Submit 10000 tasks - mỗi task 1 virtual thread
    IntStream.range(0, 10000).forEach(i ->
        executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1));
            return i;
        })
    );
}  // auto-close, đợi tất cả tasks done
```

### 4. Khi nào dùng Virtual Thread?

✅ **I/O-bound** (DB query, HTTP call, file I/O):
- Mỗi request có thể có 1 virtual thread riêng
- Block tự nhiên → JVM tự handle scheduling

❌ **CPU-bound** (heavy computation):
- Không lợi ích (vẫn cần CPU cores)
- Dùng `ForkJoinPool` / parallelism truyền thống

✅ **Spring Boot 4 services**: REST endpoints thường I/O-heavy → bật virtual threads default scale tốt hơn.

### 5. Bật virtual threads trong Spring Boot 4

```yaml
# application.yml
spring:
  threads:
    virtual:
      enabled: true
```

→ Tomcat dùng virtual thread per request. Async tasks dùng virtual thread.

### 6. Pitfalls — khi nào virtual thread không help

#### Pitfall 1: Synchronized blocks pin thread

Khi virtual thread vào `synchronized`, nó **pin** carrier thread → mất lợi ích.

```java
// BAD
synchronized (lock) {
    httpClient.send(request);  // pin carrier thread
}
```

✅ Dùng `ReentrantLock`:
```java
lock.lock();
try {
    httpClient.send(request);  // can unmount
} finally {
    lock.unlock();
}
```

#### Pitfall 2: Native code / JNI

Native methods cũng pin. Không tránh được.

#### Pitfall 3: Pool pattern là anti-pattern với VT

```java
// BAD - pool of virtual threads (?)
ExecutorService pool = Executors.newFixedThreadPool(100, Thread.ofVirtual().factory());
```

✅ Just per-task:
```java
Executors.newVirtualThreadPerTaskExecutor();
```

#### Pitfall 4: ThreadLocal memory

VT có thể có nhiều, mỗi VT có ThreadLocal map riêng → memory ăn nhanh.
- Tránh ThreadLocal nếu không cần
- Hoặc dùng `ScopedValue` (Java 21+)

### 7. Structured Concurrency (Java 21 preview, target stable Java 25+)

**Vấn đề**: Khi 1 task spawn nhiều subtasks, làm sao quản lý lifecycle (cancel, error propagation)?

```java
// Old way - manual
ExecutorService executor = Executors.newFixedThreadPool(10);
Future<User> userFuture = executor.submit(() -> fetchUser(id));
Future<List<Order>> ordersFuture = executor.submit(() -> fetchOrders(id));
try {
    User user = userFuture.get(5, SECONDS);
    List<Order> orders = ordersFuture.get(5, SECONDS);
    return new UserData(user, orders);
} catch (Exception e) {
    userFuture.cancel(true);
    ordersFuture.cancel(true);
    throw e;
} finally {
    executor.shutdown();
}
```

**Structured concurrency**:
```java
import java.util.concurrent.StructuredTaskScope;

try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<User> userTask = scope.fork(() -> fetchUser(id));
    Subtask<List<Order>> ordersTask = scope.fork(() -> fetchOrders(id));

    scope.join();              // wait for all
    scope.throwIfFailed();     // propagate any exception

    return new UserData(userTask.get(), ordersTask.get());
}
```

**Lợi ích**:
- Tasks have **clear scope** (try-with-resources)
- 1 fail → other auto-cancel (`ShutdownOnFailure`)
- Lifecycle linked to enclosing block
- Stack trace hiển thị parent-child clear

**Variants**:
- `ShutdownOnFailure`: stop on first error
- `ShutdownOnSuccess`: stop on first success (e.g., race fastest)

> ⚠️ Java 25: API có thể có `final` form khác preview. Check release notes.

---

## 🧪 Code-along (90 min)

### Setup

```bash
mkdir ~/dev/playground/day07 && cd $_
# Project mới hoặc dùng existing
```

### Demo 1 — Tạo nhiều VT

```java
package vn.mentoring.vt;

import java.time.Duration;
import java.util.concurrent.Executors;
import java.util.stream.IntStream;

public class VirtualThreadDemo {
    public static void main(String[] args) throws InterruptedException {
        var start = System.currentTimeMillis();

        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            IntStream.range(0, 10_000).forEach(i ->
                executor.submit(() -> {
                    Thread.sleep(Duration.ofSeconds(1));
                    if (i % 1000 == 0) {
                        System.out.println("Task " + i + " on " + Thread.currentThread());
                    }
                    return i;
                })
            );
        }  // auto-shutdown, đợi tasks done

        var elapsed = System.currentTimeMillis() - start;
        System.out.println("Total: " + elapsed + "ms");
    }
}
```

Run:
```bash
javac VirtualThreadDemo.java
java VirtualThreadDemo
```

→ 10000 tasks, mỗi task sleep 1s, total ~1s+ (vì chạy concurrent gần như tất cả).

### Demo 2 — So sánh platform vs virtual thread

```java
public class ThreadComparison {

    public static void main(String[] args) throws Exception {
        int taskCount = 5000;

        long platformTime = run(taskCount, Executors.newFixedThreadPool(200));
        System.out.println("Platform (200): " + platformTime + "ms");

        long virtualTime = run(taskCount, Executors.newVirtualThreadPerTaskExecutor());
        System.out.println("Virtual: " + virtualTime + "ms");
    }

    static long run(int n, ExecutorService executor) throws Exception {
        long start = System.currentTimeMillis();
        try (executor) {
            for (int i = 0; i < n; i++) {
                executor.submit(() -> {
                    Thread.sleep(Duration.ofMillis(100));  // simulate I/O
                    return null;
                });
            }
        }
        return System.currentTimeMillis() - start;
    }
}
```

→ Virtual thread thường nhanh gấp ~5-10x cho I/O-bound workload.

### Demo 3 — Structured concurrency

```java
import java.util.concurrent.StructuredTaskScope;

public class StructuredDemo {

    record UserData(User user, List<Order> orders, List<Address> addresses) {}

    public static UserData fetchUserData(String userId) throws Exception {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            var userTask = scope.fork(() -> fetchUser(userId));
            var ordersTask = scope.fork(() -> fetchOrders(userId));
            var addressesTask = scope.fork(() -> fetchAddresses(userId));

            scope.join();
            scope.throwIfFailed();

            return new UserData(
                userTask.get(),
                ordersTask.get(),
                addressesTask.get()
            );
        }
    }

    static User fetchUser(String id) throws InterruptedException {
        Thread.sleep(500);
        return new User(id, "Alice", "alice@email.com");
    }

    static List<Order> fetchOrders(String id) throws InterruptedException {
        Thread.sleep(800);
        return List.of(/* mock */);
    }

    static List<Address> fetchAddresses(String id) throws InterruptedException {
        Thread.sleep(300);
        return List.of(/* mock */);
    }

    public static void main(String[] args) throws Exception {
        long start = System.currentTimeMillis();
        var data = fetchUserData("user-123");
        long elapsed = System.currentTimeMillis() - start;
        // ~800ms (max of 3) instead of ~1600ms (sequential)
        System.out.println("Fetched in " + elapsed + "ms: " + data);
    }
}
```

> 💡 Lưu ý: `StructuredTaskScope` cần JDK 25+ với `--enable-preview` hoặc đã stable.

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 7.1 — Convert tasks sang virtual threads

Cho code:
```java
public List<String> fetchAll(List<String> urls) {
    List<String> results = new ArrayList<>();
    for (String url : urls) {
        results.add(fetch(url));  // synchronous, slow
    }
    return results;
}
```

Refactor 2 cách:
1. Dùng `Executors.newVirtualThreadPerTaskExecutor()`
2. Dùng `StructuredTaskScope.ShutdownOnFailure`

So sánh thời gian thực thi với 100 URLs.

### Bài 7.2 — Concurrency primitives recap

Implement với `ReentrantLock` (không dùng `synchronized`):
```java
class Counter {
    private int value = 0;
    public void increment() { /* thread-safe */ }
    public int get() { /* thread-safe */ }
}
```

Test với 1000 virtual threads each calling `increment()` 100 lần. Verify `get() == 100000`.

### Bài 7.3 — VT in Spring Boot

Trong project Spring Boot, bật virtual threads:
```yaml
spring:
  threads:
    virtual:
      enabled: true
```

Tạo controller:
```java
@RestController
public class ThreadInfoController {
    @GetMapping("/thread-info")
    public Map<String, Object> info() {
        return Map.of(
            "threadName", Thread.currentThread().getName(),
            "isVirtual", Thread.currentThread().isVirtual()
        );
    }
}
```

Verify: gọi endpoint → thấy `isVirtual: true`.

---

## 🟡 Bài tập trung bình (90 min)

### Bài 7.4 — Concurrent web crawler

Implement 1 simple crawler:
- Input: URL gốc, max depth
- Output: List<String> URLs đã visit

Yêu cầu:
- Mỗi URL fetch trên 1 virtual thread
- Concurrent fetching nhưng tránh visit URL đã visit (dùng `ConcurrentHashMap.newKeySet()` cho visited set)
- Limit depth
- Timeout per request 5s
- Aggregate URLs từ HTML response

Hint: dùng `HttpClient` (Java 11+) với `HttpResponse.BodyHandlers.ofString()`.

### Bài 7.5 — Race the API endpoints

Có 3 mirror servers cho 1 API. Để giảm latency, gọi cả 3 song song, lấy response đầu tiên về:

```java
public Response queryFastest(String query) {
    try (var scope = new StructuredTaskScope.ShutdownOnSuccess<Response>()) {
        scope.fork(() -> queryServer1(query));
        scope.fork(() -> queryServer2(query));
        scope.fork(() -> queryServer3(query));
        scope.join();
        return scope.result();
    }
}
```

Implement + test với mock servers (Thread.sleep với time khác nhau).

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 7.6 — Build a "fan-out/gather" service

Scenario: API endpoint `/dashboard/{userId}` cần aggregate data từ 5 microservices:
- `/users/{id}` — user profile
- `/orders/{id}` — recent orders
- `/recommendations/{id}` — recommended items
- `/notifications/{id}` — unread notifications
- `/payments/{id}` — payment methods

Yêu cầu:
1. Spring Boot endpoint, virtual threads enabled
2. Sử dụng `StructuredTaskScope.ShutdownOnFailure`
3. Mỗi sub-call có timeout 2s
4. Nếu 1 fail → toàn bộ fail với HTTP 500
5. Total response time ≈ slowest call (không phải sum)

Mock các services bằng cách: tạo class `MockService` với method `Thread.sleep(random)` rồi return data.

Test:
- Happy path: mọi service ok → 200 OK với aggregated JSON
- 1 service throw → 500 Internal Server Error
- 1 service timeout > 2s → 500 với timeout message

### Bài 7.7 — Resilience patterns

Mở rộng bài 7.6:
- **Fallback**: Nếu `/recommendations` fail, return empty list (không fail toàn bộ)
- **Retry**: Mỗi sub-call retry 2 lần với exponential backoff
- **Circuit breaker** (advanced): Sau 5 consecutive failures, skip service trong 30s

> 💡 Có thể dùng Resilience4J library, hoặc tự implement đơn giản.

---

## 🤖 AI Pair Programming Task

**Task**: Implement parallel data processing pipeline.

Specs (paste vào Claude Code):
```
> Tôi cần 1 service xử lý batch image upload:
> 
> Input: List<File> images (100-1000 files)
> 
> Pipeline (mỗi file qua 4 stages):
> 1. Validate (size <= 5MB, type=jpg/png)
> 2. Resize to 1024x1024
> 3. Upload to S3 (mock với Thread.sleep)
> 4. Store metadata to DB (mock)
> 
> Yêu cầu:
> - Process song song với virtual threads
> - Mỗi file independent (1 file fail không cản files khác)
> - Return Result<UploadResult, Error> per file
> - Log progress mỗi 10 files
> - Có timeout overall 30s
> 
> Plan-first: design service interface + flow diagram (text).
```

Sau khi AI plan:
- Verify thread model có đúng VT không
- Verify error isolation
- Approve và implement
- Test với fake 100 files

Critique:
```
> Review:
> 1. Có pinning issue (synchronized, native call)?
> 2. ThreadLocal có leak không?
> 3. Có handle ExecutorService close đúng cách không?
> 4. Memory footprint với 1000 files?
```

---

## ✅ Self-check

- [ ] Hiểu khi nào VT giúp (I/O), khi nào không (CPU-bound)
- [ ] Tạo VT bằng `Thread.ofVirtual()`, `Executors.newVirtualThreadPerTaskExecutor()`
- [ ] Bật virtual threads trong Spring Boot 4
- [ ] Avoid pinning (no synchronized với I/O bên trong)
- [ ] Structured concurrency với `ShutdownOnFailure` / `ShutdownOnSuccess`
- [ ] Implement fan-out/gather pattern

---

## 📎 References
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 453: Structured Concurrency](https://openjdk.org/jeps/453)
- [Spring Boot 4 + Virtual Threads guide](https://spring.io/blog/2023/02/27/web-applications-and-project-loom)
- [Java 21+ Virtual Threads — Inside Java](https://inside.java/2023/09/19/sip087/)

## 📝 Daily Journal
1. Use case nào trong project gần nhất của bạn có thể replace bằng VT?
2. Sự khác biệt structured concurrency vs CompletableFuture là gì?
3. Pinning issue có nguy hiểm với REST API service không?

---
**Tomorrow**: Day 8 — Maven 4 deep dive.
