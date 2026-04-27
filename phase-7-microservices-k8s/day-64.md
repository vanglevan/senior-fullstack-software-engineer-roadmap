# Day 64 — Resilience Patterns: Circuit Breaker, Retry, Bulkhead, Rate Limit

## 🎯 Mục tiêu hôm nay

- Hiểu **failure modes** trong distributed system.
- Implement **5 patterns** với Resilience4j: Circuit Breaker, Retry, Timeout, Bulkhead, Rate Limiter.
- Áp dụng cho call collaboration → identity (REST sync).
- Implement **Transactional Outbox** pattern (từ Day 63).

**Effective time**: 5h.

---

## 📚 1. Lý thuyết (75 min)

### 1.1. The 8 fallacies of distributed computing

> Mỗi assumption sai → 1 bug production.

1. The network is reliable. ❌
2. Latency is zero. ❌
3. Bandwidth is infinite. ❌
4. The network is secure. ❌
5. Topology doesn't change. ❌
6. There is one administrator. ❌
7. Transport cost is zero. ❌
8. The network is homogeneous. ❌

→ Mọi network call **có thể fail**. Code phải prepare cho điều đó.

### 1.2. Failure modes

| Mode | Symptom | Impact |
|---|---|---|
| **Slow response** | Service A chờ B 30s | Thread pool A cạn → A cũng down |
| **Timeout** | A timeout B → B vẫn process | Wasted work + duplicate |
| **Cascade failure** | B chậm → A chậm → C chậm → toàn hệ thống chết | 🔥🔥🔥 |
| **Thundering herd** | B restart, 10000 client retry cùng lúc → B chết lại | DDoS từ chính mình |
| **Connection leak** | Pool A chỉ có 100 conn, không release → tất cả block | A treo |

### 1.3. Patterns to fight back

#### A. Timeout

> **Mọi network call PHẢI có timeout**.

```java
// ❌ Default RestClient — no timeout
RestClient.builder().baseUrl(url).build();

// ✅
ClientHttpRequestFactorySettings settings = ClientHttpRequestFactorySettings.DEFAULTS
    .withConnectTimeout(Duration.ofSeconds(2))
    .withReadTimeout(Duration.ofSeconds(5));
var factory = ClientHttpRequestFactories.get(settings);

RestClient.builder()
    .baseUrl(url)
    .requestFactory(factory)
    .build();
```

**Rule of thumb**: timeout < dependent SLA. Nếu API X p99 = 500ms, timeout = 1000ms (2x p99).

#### B. Retry (with exponential backoff)

> **Retry chỉ khi error tạm thời** (timeout, 503, 502).
> **Không retry**: 400, 401, 403, 404 — không bao giờ thành công với cùng input.

Backoff: 100ms → 200ms → 400ms → 800ms → … (exponential + jitter).

#### C. Circuit Breaker

> **Khi B down, dừng gọi B trong N giây**, trả fallback ngay.

States:
- **Closed** (normal): cho phép call
- **Open** (broken): reject call ngay, không gọi B
- **Half-Open** (testing): cho phép vài call để test B đã ổn chưa

```
                  fail rate > 50%
       ┌──────────────────────────┐
       ▼                          │
   ┌──────────┐               ┌────────┐
   │  CLOSED  │ ──────────►   │  OPEN  │
   └──────────┘               └────┬───┘
       ▲                           │ wait 30s
       │                           ▼
       │ all probes pass    ┌──────────────┐
       └──────────────────  │  HALF-OPEN   │
                            └──────────────┘
```

#### D. Bulkhead

> **Cô lập resource pool** — 1 dependency chậm không ăn hết thread của service.

```
Service A có 200 threads tổng.
Bulkhead chia:
- 50 threads cho call → Service B
- 50 threads cho call → Service C
- 100 threads cho local work

→ Nếu B chậm: chỉ 50 threads block. C vẫn chạy bình thường.
```

#### E. Rate Limiter

> **Giới hạn request rate** để tránh overload service downstream.

```
RateLimiter: 100 req/s.
Request 101 trong 1 giây → fail fast (429 Too Many Requests).
```

#### F. Fallback

> **Khi mọi thứ fail, return giá trị "tốt nhất có thể"**.

Examples:
- User profile không load được → show "Anonymous" + cached avatar.
- Recommendation engine down → show top trending items (static).
- Currency conversion API timeout → use yesterday's rate.

### 1.4. Combining patterns

Order matters:
```
Bulkhead → RateLimiter → CircuitBreaker → Retry → Timeout → call
```

Resilience4j cho phép chain qua decorator pattern hoặc annotation.

---

## 🧪 2. Code-along (90 min)

### Step 1: Add Resilience4j

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
    <version>2.2.0</version>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### Step 2: Configure trong `application.yml`

```yaml
resilience4j:
  circuitbreaker:
    instances:
      identity-service:
        registerHealthIndicator: true
        slidingWindowSize: 20
        minimumNumberOfCalls: 10
        permittedNumberOfCallsInHalfOpenState: 3
        failureRateThreshold: 50            # %
        slowCallRateThreshold: 50
        slowCallDurationThreshold: 2s
        waitDurationInOpenState: 30s
        automaticTransitionFromOpenToHalfOpenEnabled: true

  retry:
    instances:
      identity-service:
        maxAttempts: 3
        waitDuration: 200ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        retryExceptions:
          - java.net.SocketTimeoutException
          - org.springframework.web.client.ResourceAccessException
        ignoreExceptions:
          - com.taskflow.common.NotFoundException

  timelimiter:
    instances:
      identity-service:
        timeoutDuration: 3s
        cancelRunningFuture: true

  bulkhead:
    instances:
      identity-service:
        maxConcurrentCalls: 50
        maxWaitDuration: 100ms

  ratelimiter:
    instances:
      identity-service:
        limitForPeriod: 100
        limitRefreshPeriod: 1s
        timeoutDuration: 50ms

management:
  health:
    circuitbreakers.enabled: true
  endpoints.web.exposure.include: health,metrics,circuitbreakers,retries
```

### Step 3: Apply to client

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class IdentityClient {
    private final RestClient identityRestClient;

    @CircuitBreaker(name = "identity-service", fallbackMethod = "getUserFallback")
    @Retry(name = "identity-service")
    @TimeLimiter(name = "identity-service")
    @Bulkhead(name = "identity-service")
    public CompletableFuture<UserPublic> getUser(UUID id) {
        return CompletableFuture.supplyAsync(() ->
            identityRestClient.get()
                .uri("/api/users/{id}", id)
                .retrieve()
                .body(UserPublic.class)
        );
    }

    public CompletableFuture<UserPublic> getUserFallback(UUID id, Throwable ex) {
        log.warn("Fallback for getUser({}): {}", id, ex.getMessage());
        return CompletableFuture.completedFuture(
            new UserPublic(id, "Unknown User", "", null)
        );
    }
}
```

> **Note**: signature của fallback phải **match** original + `Throwable` ở cuối.

### Step 4: Test với chaos

```java
@SpringBootTest
class ResilienceTest {
    @Autowired IdentityClient client;
    @Autowired CircuitBreakerRegistry cbRegistry;

    @Test
    void shouldOpenCircuitAfter10Failures() throws Exception {
        // Stop identity service or point to wrong port
        for (int i = 0; i < 15; i++) {
            try { client.getUser(UUID.randomUUID()).get(); }
            catch (Exception ignored) {}
        }
        var cb = cbRegistry.circuitBreaker("identity-service");
        assertThat(cb.getState()).isEqualTo(CircuitBreaker.State.OPEN);
    }
}
```

Manually simulate slow service:

```java
// Add Toxiproxy in docker-compose
toxiproxy:
  image: ghcr.io/shopify/toxiproxy:2.9.0
  ports:
    - "8474:8474"
    - "8666:8666"
```

```bash
# Inject 5s latency on identity proxy
curl -X POST http://localhost:8474/proxies/identity \
  -d '{"name":"identity","listen":"0.0.0.0:8666","upstream":"identity:8081"}'

curl -X POST http://localhost:8474/proxies/identity/toxics \
  -d '{"type":"latency","attributes":{"latency":5000}}'
```

→ Watch circuit breaker open → close.

### Step 5: Transactional Outbox pattern

Vấn đề từ Day 63: dual write (DB + Kafka) không atomic.

**Outbox pattern**: lưu event vào table outbox **trong cùng transaction** với business data. Background poller đọc outbox, publish lên Kafka.

```sql
CREATE TABLE outbox (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT now(),
    published_at TIMESTAMP NULL
);
CREATE INDEX idx_outbox_unpublished ON outbox(created_at) WHERE published_at IS NULL;
```

```java
@Service
@RequiredArgsConstructor
public class TaskService {
    private final TaskRepository taskRepo;
    private final OutboxRepository outboxRepo;
    private final ObjectMapper json;

    @Transactional
    public Task assign(UUID taskId, UUID assigneeId, UUID currentUserId) {
        var task = taskRepo.findById(taskId).orElseThrow();
        task.setAssigneeId(assigneeId);
        taskRepo.save(task);

        // Save event to outbox in SAME transaction
        var event = TaskAssignedEvent.of(task, currentUserId);
        outboxRepo.save(new OutboxEntry(
            UUID.randomUUID(),
            "Task", task.getId().toString(),
            "TaskAssigned",
            json.writeValueAsString(event),
            Instant.now(), null
        ));
        return task;
    }
}

@Component
@RequiredArgsConstructor
@Slf4j
public class OutboxPoller {
    private final OutboxRepository repo;
    private final KafkaTemplate<String, Object> kafka;
    private final ObjectMapper json;

    @Scheduled(fixedDelay = 1000)        // every 1s
    @SchedulerLock(name = "outboxPoller")  // ShedLock — only 1 instance polls
    public void poll() {
        var batch = repo.findTop100UnpublishedOrderByCreatedAtAsc();
        for (var entry : batch) {
            try {
                var future = kafka.send("taskflow." + entry.getAggregateType().toLowerCase() + ".events",
                    entry.getAggregateId(), entry.getPayload());
                future.get(5, TimeUnit.SECONDS);
                entry.setPublishedAt(Instant.now());
                repo.save(entry);
            } catch (Exception e) {
                log.error("Failed to publish outbox entry {}", entry.getId(), e);
                // Stop batch — retry next tick
                break;
            }
        }
    }
}
```

> **Production note**: prefer **CDC (Change Data Capture)** với Debezium thay polling. Polling đơn giản hơn cho học.

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Add resilience cho Kafka producer

Khi Kafka broker down, không crash service. Wrap producer với CircuitBreaker + Retry.

### EX-2: Custom fallback strategies

Cho `getUser`, implement 2 fallback alternatives:
- Cached: lookup từ Redis cache (TTL 5 min)
- Stale-while-revalidate: trả cache cũ, async refresh

### EX-3: Monitor circuit breaker

Add metric publish:
```yaml
management:
  metrics:
    enable.resilience4j.circuitbreaker: true
```

Tạo Grafana dashboard show:
- CB state per instance
- Slow call rate
- Failure rate

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: Idempotent retry

Nếu retry POST `/api/payments`, tránh charge 2 lần.

Implement **idempotency key**:
- Client gửi header `Idempotency-Key: <uuid>`
- Server lưu vào table `idempotency_keys(key PK, response, created_at)`
- Cùng key → trả response cũ, không process lại

Apply cho 3 endpoints có side effect.

### EX-5: Bulkhead in practice

Service A gọi 3 dependencies: B (slow, 2s avg), C (fast, 50ms), D (fast, 80ms).

Configure 3 bulkheads riêng, mỗi bulkhead 50 concurrent.

Load test (k6) bằng cách inject 5s latency vào B → verify C, D vẫn p99 < 100ms.

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Saga pattern (orchestration style)

Workflow: tạo Workspace = (1) tạo workspace + (2) add owner as member + (3) send welcome email + (4) audit log.

Mỗi step ở 1 service khác. Nếu (3) fail, rollback (2), (1).

Implement Saga Orchestrator dùng **state machine** (Spring State Machine hoặc tự build).

State transitions:
```
START → workspace_created → owner_added → email_sent → audit_logged → DONE
                  │              │           │
                  │              │           └→ CANCELLING → owner_removed → workspace_deleted → FAILED
                  │              └→ CANCELLING → workspace_deleted → FAILED
                  └→ FAILED
```

→ Output: state machine diagram + working code + test 3 scenarios (happy, fail-step-3, fail-step-4).

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi có service A gọi service B. Hiện tại config Resilience4j như sau:

[paste application.yml]

Phân tích:

1. Config nào quá conservative (over-protect)?
2. Config nào quá lỏng (under-protect)?
3. Combination nào có thể conflict (e.g., retry × timeout = effective timeout = ?)
4. Đề xuất config tối ưu cho:
   - Use case: GET user info, p99 latency 200ms, error rate < 0.1%
   - SLA: < 500ms p99 cho service A endpoint

5. Chỉ ra 3 monitoring metrics quan trọng nhất cần track.

KHÔNG cần generate code mới. Chỉ phân tích.
```

---

## ✅ 7. Self-check

- [ ] Hiểu 5 patterns: Timeout, Retry, Circuit Breaker, Bulkhead, Rate Limiter.
- [ ] Implement được Resilience4j với annotations.
- [ ] Hiểu Transactional Outbox pattern.
- [ ] Phân biệt được khi retry vs khi không.
- [ ] Tự review config Resilience4j của 1 service.

---

## 📎 References

- 📝 [Resilience4j docs](https://resilience4j.readme.io/)
- 📘 *Release It! 2nd Ed.* — Michael Nygard (cuốn must-read về resilience)
- 📝 [Microservices.io — Circuit Breaker](https://microservices.io/patterns/reliability/circuit-breaker.html)
- 📝 [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- 📝 [AWS Architecture Blog — Timeouts, retries, backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- 🎥 ["Stop Rate Limiting!"](https://www.youtube.com/watch?v=m64SWl9bfvk) — Marc Brooker (AWS)

---

## 📝 Daily journal prompt

> Trong service hiện tại, có call ngoài nào KHÔNG có timeout, retry, hoặc circuit breaker? Liệt kê + plan để fix.
