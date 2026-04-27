# Day 63 — Inter-Service Communication: REST, gRPC, Kafka

## 🎯 Mục tiêu hôm nay

- Implement **3 services** giao tiếp: identity, collaboration, notification.
- REST sync (collaboration → identity), Kafka async (collaboration → notification).
- Hiểu **gRPC**, biết khi nào dùng (vs REST).
- Setup **Kafka** local (Docker Compose) + Spring Kafka.

**Effective time**: 5h.

---

## 📚 1. Lý thuyết (60 min)

### 1.1. Sync vs Async — quyết định khi nào dùng cái nào

| Scenario | Sync (REST/gRPC) | Async (Kafka/RabbitMQ) |
|---|---|---|
| Get user info để render UI | ✅ | ❌ |
| Trigger email khi task assign | ❌ (block UI) | ✅ |
| Validate input cross-service | ✅ | ❌ |
| Audit log | ❌ | ✅ |
| Real-time leaderboard update | ❌ | ✅ |
| Payment authorization | ✅ | ❌ |
| ETL / batch processing | ❌ | ✅ |

> **Rule**: cần **ngay lập tức + answer**? → Sync. Cần **eventually + side effect**? → Async.

### 1.2. REST — pros & cons

✅ Pros:
- Universal, mọi ngôn ngữ/tool support
- HTTP semantics (cache, status code, …)
- Debug dễ (curl, Postman, browser DevTools)

❌ Cons:
- Verbose (JSON over HTTP)
- Slower than binary (gRPC nhanh 5–10x)
- Schema "loose" (OpenAPI optional)

### 1.3. gRPC — khi nào dùng

✅ Use cases:
- Service-to-service nội bộ (không expose ra browser)
- High throughput, low latency yêu cầu
- Streaming (server-side, client-side, bidirectional)
- Polyglot (.proto file là source of truth, generate stub mọi ngôn ngữ)

❌ Tránh:
- API public cho web/mobile (dùng REST/GraphQL)
- Khi team chưa quen Protobuf

**gRPC stack**:
- Schema: `.proto` file (Protobuf)
- Transport: HTTP/2
- Codec: binary (protobuf wire format)

```protobuf
// user.proto
syntax = "proto3";
package taskflow.identity;

option java_package = "com.taskflow.identity.grpc";

service UserService {
  rpc GetUser (GetUserRequest) returns (UserPublic);
  rpc StreamUserUpdates (StreamRequest) returns (stream UserPublic);
}

message GetUserRequest { string id = 1; }
message UserPublic {
  string id = 1;
  string name = 2;
  string avatar_url = 3;
}
message StreamRequest { repeated string user_ids = 1; }
```

### 1.4. Messaging — Kafka vs RabbitMQ

| | Kafka | RabbitMQ |
|---|---|---|
| Model | Distributed commit log | Message broker |
| Throughput | Very high (millions/sec) | High (tens of thousands/sec) |
| Persistence | Always (disk-backed) | Optional |
| Replay | ✅ (consumer offset) | ❌ once consumed, gone |
| Routing | Topic + partition | Exchange (direct/topic/fanout) |
| Use case | Event streaming, analytics | Task queue, RPC-like |

**TaskFlow choice**: Kafka — vì cần **event streaming** + **replay** (debug, late-joiner).

### 1.5. Event vs Message vs Command

| | Event | Command | Document Message |
|---|---|---|---|
| Tense | Past (`OrderPlaced`) | Imperative (`PlaceOrder`) | N/A |
| Owner | Producer | Consumer | Either |
| Consumers | Many | 1 | Either |
| Pattern | Pub/sub | Command bus | Queue |

**Rule**: prefer **events** (declarative, decoupled) over **commands** (imperative, coupled).

---

## 🧪 2. Code-along (120 min)

### Step 1: Spin up Kafka local

```yaml
# docker-compose.yml
version: '3.8'
services:
  kafka:
    image: bitnami/kafka:3.7
    ports:
      - "9092:9092"
    environment:
      KAFKA_CFG_NODE_ID: 0
      KAFKA_CFG_PROCESS_ROLES: controller,broker
      KAFKA_CFG_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_CFG_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CFG_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CFG_CONTROLLER_QUORUM_VOTERS: 0@kafka:9093
      KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      ALLOW_PLAINTEXT_LISTENER: "yes"

  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    ports:
      - "8090:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    depends_on:
      - kafka
```

```bash
docker compose up -d kafka kafka-ui
# UI: http://localhost:8090
```

### Step 2: Collaboration service publishes event

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

```yaml
# application.yml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      properties:
        spring.json.add.type.headers: false
    consumer:
      group-id: ${spring.application.name}
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.taskflow.events"
```

```java
// Event (shared schema, in package com.taskflow.events)
public record TaskAssignedEvent(
    UUID eventId,
    Instant occurredAt,
    UUID taskId,
    UUID assigneeId,
    UUID assignerId,
    String taskTitle
) {
    public static TaskAssignedEvent of(Task task, UUID assignerId) {
        return new TaskAssignedEvent(
            UUID.randomUUID(), Instant.now(),
            task.getId(), task.getAssigneeId(), assignerId, task.getTitle()
        );
    }
}
```

```java
// Publisher in collaboration-service
@Service
@RequiredArgsConstructor
@Slf4j
public class TaskEventPublisher {
    private final KafkaTemplate<String, Object> kafka;
    private static final String TOPIC = "taskflow.collaboration.events";

    public void publishTaskAssigned(Task task, UUID assignerId) {
        var event = TaskAssignedEvent.of(task, assignerId);
        kafka.send(TOPIC, task.getId().toString(), event)
             .whenComplete((res, err) -> {
                 if (err != null) log.error("Failed to publish", err);
                 else log.info("Published TaskAssigned eventId={}", event.eventId());
             });
    }
}
```

```java
// In TaskService, after assigning:
@Transactional
public Task assign(UUID taskId, UUID assigneeId, UUID currentUserId) {
    var task = repo.findById(taskId).orElseThrow();
    task.setAssigneeId(assigneeId);
    repo.save(task);

    // Publish event AFTER commit (transactional outbox preferred — Day 64)
    eventPublisher.publishTaskAssigned(task, currentUserId);
    return task;
}
```

> ⚠️ **Pitfall**: publish trong cùng `@Transactional` block — nếu DB commit fail nhưng Kafka đã send → inconsistency. **Fix**: dùng **Transactional Outbox** pattern. Xem Day 64.

### Step 3: Notification service consumes event

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class TaskEventListener {
    private final NotificationService notificationService;
    private final IdentityClient identityClient;   // REST client to identity-service

    @KafkaListener(topics = "taskflow.collaboration.events", groupId = "notification-service")
    public void onTaskAssigned(TaskAssignedEvent event,
                                @Header(KafkaHeaders.RECEIVED_PARTITION) int partition) {
        log.info("Received event {} on partition {}", event.eventId(), partition);

        // Sync REST call to fetch user details for email
        var assignee = identityClient.getUser(event.assigneeId());

        notificationService.createNotification(
            event.assigneeId(),
            "TASK_ASSIGNED",
            "You were assigned: " + event.taskTitle(),
            Map.of("taskId", event.taskId().toString())
        );

        notificationService.sendEmail(
            assignee.email(),
            "New task assigned",
            "Hi " + assignee.name() + ", you have a new task: " + event.taskTitle()
        );
    }
}
```

### Step 4: REST client — collaboration → identity

```java
// In collaboration-service & notification-service
@Configuration
public class RestClientConfig {
    @Bean
    public RestClient identityRestClient(@Value("${identity.url}") String baseUrl) {
        return RestClient.builder()
            .baseUrl(baseUrl)
            .defaultStatusHandler(HttpStatusCode::isError, (req, res) -> {
                throw new IdentityServiceException(res.getStatusCode(), res.getStatusText());
            })
            .build();
    }
}

@Component
@RequiredArgsConstructor
public class IdentityClient {
    private final RestClient identityRestClient;

    public UserPublic getUser(UUID id) {
        return identityRestClient.get()
            .uri("/api/users/{id}", id)
            .retrieve()
            .body(UserPublic.class);
    }
}

public record UserPublic(UUID id, String name, String email, String avatarUrl) {}
```

### Step 5: Run end-to-end

```bash
# Terminal 1: Identity service
cd services/identity && ./mvnw spring-boot:run    # port 8081

# Terminal 2: Collaboration service
cd services/collaboration && ./mvnw spring-boot:run   # port 8082

# Terminal 3: Notification service
cd services/notification && ./mvnw spring-boot:run    # port 8083

# Terminal 4: trigger event
curl -X PATCH http://localhost:8082/api/tasks/{id}/assign \
  -H "Content-Type: application/json" \
  -d '{"assigneeId":"uuid"}'

# Verify:
# - Kafka UI shows event in topic taskflow.collaboration.events
# - Notification service logs received event
# - Notification stored in notification DB
```

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Add 2 new events

Implement publish + consume cho:
- `TaskCommentPosted` (collaboration → notification)
- `WorkspaceMemberInvited` (collaboration → notification cho email mời)

### EX-2: Test consumer with embedded Kafka

```java
@SpringBootTest
@EmbeddedKafka(partitions = 1, topics = {"taskflow.collaboration.events"})
class TaskEventListenerTest {
    @Autowired KafkaTemplate<String, Object> kafka;
    @MockBean NotificationService notificationService;

    @Test
    void shouldCreateNotificationOnTaskAssigned() throws InterruptedException {
        var event = new TaskAssignedEvent(...);
        kafka.send("taskflow.collaboration.events", event);

        Thread.sleep(2000);   // hack — replace with Awaitility

        verify(notificationService).createNotification(...);
    }
}
```

### EX-3: Add correlation ID to events

Add `correlationId` header để trace 1 user request qua tất cả services.

```java
// Producer
ProducerRecord<String, Object> record = new ProducerRecord<>(TOPIC, key, event);
record.headers().add("correlationId", correlationId.getBytes());

// Consumer
@KafkaListener(...)
public void on(... @Header("correlationId") String correlationId) {
    MDC.put("correlationId", correlationId);
    try { /* ... */ } finally { MDC.clear(); }
}
```

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: gRPC version of getUser

Generate gRPC client/server cho Identity service:

1. Define `.proto` file (xem ví dụ ở section 1.3).
2. Add Maven plugin `protobuf-maven-plugin` + `grpc-spring-boot-starter`.
3. Implement `UserGrpcService extends UserServiceImplBase`.
4. Trong collaboration-service: add gRPC client, gọi thử.
5. Benchmark REST vs gRPC: 10000 calls, đo p50/p95 latency.

### EX-5: Idempotent consumer

Consumer phải xử lý duplicate event (Kafka guarantee at-least-once).

Implement:
- Table `processed_events(event_id PK, processed_at)`.
- Trong consumer: check exists trước khi process.
- Insert vào table sau khi process xong.

→ Idempotent, an toàn nếu Kafka redeliver.

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Schema Registry + Avro

JSON serialization mất type safety + verbose. Production thường dùng **Avro + Schema Registry**.

1. Setup [Confluent Schema Registry](https://docs.confluent.io/platform/current/schema-registry/index.html) trong docker-compose.
2. Define Avro schema cho `TaskAssignedEvent`.
3. Configure producer/consumer dùng `KafkaAvroSerializer/Deserializer`.
4. Test scenario: producer evolve schema (thêm field), consumer cũ vẫn đọc được? (backward compatible)

→ Output: blog-style writeup giải thích **schema evolution** rules.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi đang publish event `TaskAssignedEvent` trong cùng @Transactional block với DB save:

[paste TaskService.assign code]

Vấn đề:
- Nếu DB commit OK nhưng Kafka send fail → event mất
- Nếu Kafka send OK nhưng DB rollback → event "ma" gửi đi rồi

Giải pháp: Transactional Outbox pattern.

1. Giải thích pattern này hoạt động ra sao (3-5 dòng).
2. Outline implementation:
   - DB schema cho outbox table
   - Service code thay đổi gì
   - Background poller / CDC
3. List 3 trade-offs.
4. Compare với alternative: 2-phase commit, event sourcing.

KHÔNG generate code đầy đủ. Chỉ outline + key snippets.
```

---

## ✅ 7. Self-check

- [ ] Biết khi nào dùng REST vs gRPC vs Kafka.
- [ ] Setup Kafka local + Spring Kafka.
- [ ] Publish + consume event.
- [ ] Hiểu event vs command vs message.
- [ ] Aware of pitfalls: dual write, duplicate, ordering.

---

## 📎 References

- 📝 [Spring for Apache Kafka docs](https://docs.spring.io/spring-kafka/reference/)
- 📘 *Designing Event-Driven Systems* — Ben Stopford (free O'Reilly book)
- 📝 [Confluent — Idempotent consumers](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/)
- 📝 [Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)
- 🎥 ["Kafka in 100 Seconds" — Fireship](https://www.youtube.com/watch?v=uvb00oaa3k8)

---

## 📝 Daily journal prompt

> Trong project hiện tại, có chỗ nào sync nhưng nên async không? (Tip: chỗ nào response chậm vì block trên external call?)
