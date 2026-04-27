# Day 75 — Hexagonal Architecture (Ports & Adapters)

## 🎯 Mục tiêu hôm nay

- Hiểu **Hexagonal / Ports & Adapters / Clean Architecture** (cùng họ).
- Biết **khi nào cần** (không phải mọi service).
- Refactor 1 module TaskFlow theo Hexagonal.
- Demonstrate **swap adapter** mà không touch domain code.

**Effective time**: 5h.

---

## 📚 1. Lý thuyết (60 min)

### 1.1. Vấn đề Hexagonal giải quyết

**Anti-pattern phổ biến** ở Spring Boot Middle:

```java
// "Service" lẫn lộn: domain + Spring + JPA + HTTP
@Service
public class OrderService {
    @Autowired private OrderRepository orderRepo;     // JPA
    @Autowired private PaymentClient paymentClient;   // HTTP
    @Autowired private RestTemplate restTemplate;     // Spring
    @Autowired private KafkaTemplate kafka;           // Infrastructure

    @Transactional                                     // Spring annotation
    public OrderDto placeOrder(OrderRequest req) {     // DTO mixed with domain
        // Business logic + infra calls + DTO mapping all in 1 method
    }
}
```

**Vấn đề**:
- ❌ Test khó (cần Spring context, DB, mock 4 things)
- ❌ Đổi Postgres → Mongo? Phải sửa toàn bộ service
- ❌ Domain logic dính HTTP/Kafka/JPA — không reusable
- ❌ DTO ↔ Entity confusion

### 1.2. Giải pháp: Hexagonal Architecture

> **Domain core** ở giữa (pure Java, không Spring, không JPA). **Ports** (interfaces) là contract. **Adapters** ở rìa, implement ports.

```
                     ┌─────────────────────────────┐
                     │  REST Adapter (HTTP)        │
                     └──────────────┬──────────────┘
                                    │ calls
                     ┌──────────────▼──────────────┐
                     │  Application Service        │
                     │  (use case orchestration)   │
                     └──┬─────────────────────┬────┘
                        │ uses                │ uses
              ┌─────────▼─────┐    ┌──────────▼─────────┐
              │ Domain Model  │    │ Output Port        │
              │ (pure)        │    │ (interface)        │
              │ Order, Money  │    └──────────┬─────────┘
              │ rules, ...    │               │ implemented by
              └───────────────┘    ┌──────────▼─────────┐
                                    │ JPA Adapter        │
                                    │ (Postgres impl)    │
                                    └────────────────────┘
```

### 1.3. Layers

| Layer | Allowed dependencies | Example |
|---|---|---|
| **Domain** | Java stdlib only | `Order`, `Money`, `OrderPlaced` |
| **Application** | Domain + Output Ports | `PlaceOrderUseCase`, `CancelOrderUseCase` |
| **Adapters (in)** | Application + Frameworks | `OrderRestController`, `OrderConsumer` |
| **Adapters (out)** | Output Ports + Frameworks | `OrderJpaAdapter`, `KafkaPublisherAdapter` |

**Dependency rule**: arrows point **inward**. Domain doesn't know Spring exists.

### 1.4. Ports

**Driving ports** (input): API mà ngoài gọi vào use case.
- Usually = use case interface.

**Driven ports** (output): API mà use case gọi ra để get/save data.
- Repository, EventPublisher, ExternalServiceClient.

```java
// Driving port — what the app does
public interface PlaceOrderUseCase {
    OrderId placeOrder(PlaceOrderCommand cmd);
}

// Driven ports — what the app needs
public interface OrderRepository {
    Optional<Order> findById(OrderId id);
    void save(Order order);
}
public interface PaymentService {
    PaymentResult charge(Money amount, PaymentMethod method);
}
public interface OrderEventPublisher {
    void publish(OrderEvent event);
}
```

### 1.5. Khi nào dùng Hexagonal?

✅ **Đáng dùng**:
- Service có **logic phức tạp** (rule, calc, state machine)
- Lifetime > 2 năm, infra có thể đổi
- Team > 5 người, cần consistent structure
- Cần test domain **không chạm DB**

❌ **Over-engineering**:
- CRUD simple, 80% method = `repo.save(...)`
- Service ngắn (< 6 tháng lifecycle, throwaway)
- Solo dev, prototype

→ TaskFlow's `task-service` (collaboration logic phức tạp) phù hợp. `notification-service` đơn giản hơn — có thể vẫn flat.

---

## 🧪 2. Code-along — Refactor "Order" feature (120 min)

### Step 0: Maven module structure

```
order-service/
├── pom.xml                    (parent, packaging=pom)
├── domain/                    (no Spring, no JPA)
│   └── pom.xml
├── application/               (depends on domain)
│   └── pom.xml
├── adapter-in-rest/           (depends on application + Spring Web)
│   └── pom.xml
├── adapter-out-jpa/           (depends on application + Spring Data JPA)
│   └── pom.xml
├── adapter-out-kafka/         (depends on application + Spring Kafka)
│   └── pom.xml
└── bootstrap/                 (Spring Boot main, wires beans)
    └── pom.xml
```

### Step 1: Domain (pure Java)

```java
// domain/src/main/java/com/taskflow/order/domain/Order.java
package com.taskflow.order.domain;

import java.time.Instant;
import java.util.*;

public class Order {
    private final OrderId id;
    private final CustomerId customerId;
    private final List<OrderItem> items;
    private OrderStatus status;
    private final Instant createdAt;

    public Order(OrderId id, CustomerId customerId, List<OrderItem> items) {
        if (items == null || items.isEmpty()) {
            throw new IllegalArgumentException("Order must have at least 1 item");
        }
        this.id = id;
        this.customerId = customerId;
        this.items = List.copyOf(items);
        this.status = OrderStatus.PENDING;
        this.createdAt = Instant.now();
    }

    public Money total() {
        return items.stream()
            .map(OrderItem::lineTotal)
            .reduce(Money.zero(), Money::plus);
    }

    public void confirm() {
        if (status != OrderStatus.PENDING) {
            throw new IllegalStateException("Cannot confirm: " + status);
        }
        status = OrderStatus.CONFIRMED;
    }

    public void cancel(String reason) {
        if (status == OrderStatus.SHIPPED || status == OrderStatus.DELIVERED) {
            throw new IllegalStateException("Cannot cancel after shipping");
        }
        status = OrderStatus.CANCELLED;
    }

    // getters...
}

// Value Object — Money
public record Money(long amountCents, String currency) {
    public Money {
        if (amountCents < 0) throw new IllegalArgumentException("Negative");
        if (currency == null || currency.length() != 3) throw new IllegalArgumentException("Bad currency");
    }
    public static Money zero() { return new Money(0, "USD"); }
    public Money plus(Money other) {
        if (!currency.equals(other.currency)) throw new IllegalArgumentException("Currency mismatch");
        return new Money(amountCents + other.amountCents, currency);
    }
}
```

### Step 2: Application — ports + use cases

```java
// application/src/main/java/com/taskflow/order/application/port/in/PlaceOrderUseCase.java
public interface PlaceOrderUseCase {
    OrderId placeOrder(PlaceOrderCommand cmd);
}

public record PlaceOrderCommand(
    CustomerId customerId,
    List<OrderLineCommand> lines,
    PaymentMethod payment
) {}

// Output ports
public interface OrderRepository {
    void save(Order order);
    Optional<Order> findById(OrderId id);
}

public interface PaymentService {
    PaymentResult charge(Money total, CustomerId customer, PaymentMethod method);
}

public interface OrderEventPublisher {
    void publish(OrderEvent event);
}

// Use case implementation
public class PlaceOrderService implements PlaceOrderUseCase {
    private final OrderRepository repo;
    private final PaymentService payment;
    private final OrderEventPublisher events;

    public PlaceOrderService(OrderRepository repo, PaymentService payment, OrderEventPublisher events) {
        this.repo = repo;
        this.payment = payment;
        this.events = events;
    }

    @Override
    public OrderId placeOrder(PlaceOrderCommand cmd) {
        var items = cmd.lines().stream()
            .map(line -> new OrderItem(line.productId(), line.qty(), line.price()))
            .toList();
        var order = new Order(OrderId.newId(), cmd.customerId(), items);

        var result = payment.charge(order.total(), cmd.customerId(), cmd.payment());
        if (!result.success()) {
            throw new PaymentDeclinedException(result.reason());
        }
        order.confirm();
        repo.save(order);
        events.publish(new OrderPlaced(order.getId(), order.total()));
        return order.getId();
    }
}
```

### Step 3: Inbound adapter — REST

```java
// adapter-in-rest/.../OrderController.java
@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderController {
    private final PlaceOrderUseCase placeOrder;
    private final CancelOrderUseCase cancelOrder;

    @PostMapping
    public ResponseEntity<OrderResponse> place(@Valid @RequestBody PlaceOrderRequest req) {
        var cmd = OrderApiMapper.toCommand(req);
        var id = placeOrder.placeOrder(cmd);
        return ResponseEntity.created(URI.create("/api/orders/" + id))
            .body(new OrderResponse(id.value()));
    }
}

// Mapper: REST DTO ↔ Domain Command. Lives at boundary.
class OrderApiMapper {
    static PlaceOrderCommand toCommand(PlaceOrderRequest req) { /* ... */ }
}
```

### Step 4: Outbound adapter — JPA

```java
// adapter-out-jpa/.../OrderJpaAdapter.java
@Component
@RequiredArgsConstructor
public class OrderJpaAdapter implements OrderRepository {     // implements port
    private final OrderJpaRepository jpa;

    @Override
    public void save(Order order) {
        var entity = OrderJpaMapper.toEntity(order);
        jpa.save(entity);
    }

    @Override
    public Optional<Order> findById(OrderId id) {
        return jpa.findById(id.value()).map(OrderJpaMapper::toDomain);
    }
}

// JPA Entity (stays in adapter, NOT in domain)
@Entity
@Table(name = "orders")
class OrderJpaEntity {
    @Id UUID id;
    UUID customerId;
    String status;
    Instant createdAt;
    // ...
}
```

### Step 5: Outbound adapter — Kafka

```java
@Component
@RequiredArgsConstructor
public class KafkaOrderEventPublisher implements OrderEventPublisher {
    private final KafkaTemplate<String, Object> kafka;

    @Override
    public void publish(OrderEvent event) {
        var topic = "orders.events";
        kafka.send(topic, event.aggregateId().toString(), event);
    }
}
```

### Step 6: Bootstrap (Spring Boot)

```java
// bootstrap/.../OrderApplication.java
@SpringBootApplication
@ConfigurationPropertiesScan
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}

// Config to wire pure-domain service as bean
@Configuration
class UseCaseConfig {
    @Bean
    PlaceOrderUseCase placeOrderUseCase(OrderRepository repo,
                                         PaymentService payment,
                                         OrderEventPublisher events) {
        return new PlaceOrderService(repo, payment, events);
    }
}
```

### Step 7: Test pure domain (lightning fast, no Spring)

```java
class PlaceOrderServiceTest {
    @Test
    void shouldPlaceOrderAndPublishEvent() {
        // Fake adapters (in-memory)
        var repo = new InMemoryOrderRepo();
        var payment = (PaymentService) (total, customer, method) ->
            new PaymentResult(true, null);
        var events = new RecordingEventPublisher();

        var service = new PlaceOrderService(repo, payment, events);

        var cmd = new PlaceOrderCommand(
            new CustomerId(UUID.randomUUID()),
            List.of(new OrderLineCommand(...)),
            PaymentMethod.card()
        );

        var id = service.placeOrder(cmd);

        assertThat(repo.findById(id)).isPresent();
        assertThat(events.published()).hasSize(1)
            .first().isInstanceOf(OrderPlaced.class);
    }

    @Test
    void shouldThrowWhenPaymentFails() {
        var payment = (PaymentService) (total, customer, method) ->
            new PaymentResult(false, "insufficient_funds");
        var service = new PlaceOrderService(
            new InMemoryOrderRepo(), payment, new RecordingEventPublisher());

        assertThatThrownBy(() -> service.placeOrder(validCmd()))
            .isInstanceOf(PaymentDeclinedException.class);
    }
}
```

→ Test chạy < 50ms vì không có Spring, DB, Kafka.

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Identify hexagonal violations in TaskFlow

Đọc lại code TaskFlow hiện tại, list:
- Service nào có `@Autowired RestTemplate` → driven port
- Service nào dùng `@Entity` directly → domain pollution
- Method nào mix HTTP + business logic → boundary blur

→ Output: list 5+ violations.

### EX-2: Domain-only test

Pick 1 domain rule trong TaskFlow (e.g., "task can't be assigned to non-member").

Write 5 unit tests của rule đó **không khởi động Spring**, không mock framework.

### EX-3: Define ports

For TaskFlow `task-service`, list:
- 3 driving ports (use cases)
- 5 driven ports (repos, clients, publishers)

→ Output: file `docs/ports.md`.

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: Swap JPA → in-memory

Implement `InMemoryOrderRepository` (HashMap-backed).

Trong test/integration, switch profile `test-inmemory` → app dùng in-memory repo.

→ Demonstrates: **architecture cho phép swap**, không edit domain/use case.

### EX-5: Add second outbound adapter

Implement `RedisOrderRepository` (cache layer trên JPA).

Order: `RedisOrderRepository` decorate `OrderJpaAdapter`. Cache hit → no DB. Miss → DB → cache.

Use Spring's `@Qualifier` hoặc decorator pattern.

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Migrate full module

Take 1 entire module of TaskFlow (suggest: `Workspace`).

Restructure into Maven multi-module Hexagonal:
- domain
- application
- adapter-in-rest
- adapter-in-kafka
- adapter-out-jpa
- adapter-out-events
- bootstrap

Write architecture diagram (C4 model: Component level).

→ Output: working refactored module + diagram + ADR-002 explaining decision.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi đang refactor service này theo Hexagonal:

[paste current service code]

Plan migration:

1. Identify domain core: classes/concepts nào thuộc về domain (pure Java)?
2. Identify ports: driving ports (use cases) + driven ports (deps).
3. Identify adapters: classes nào sẽ trở thành adapter?
4. Đề xuất Maven module structure.
5. Order migration: bước nào trước, bước nào sau, để giữ build green mọi lúc?
6. Risks: 3 chỗ dễ break (e.g., transaction boundaries, lazy loading).

KHÔNG generate code đầy đủ. Chỉ plan + key snippets.
```

---

## ✅ 7. Self-check

- [ ] Phân biệt domain layer / application layer / adapter layer.
- [ ] Driving port vs driven port.
- [ ] Test domain logic không cần Spring.
- [ ] Refactor 1 service theo Hexagonal.
- [ ] Khi nào (không) nên dùng Hexagonal — quyết định có lý do.

---

## 📎 References

- 📘 *Get Your Hands Dirty on Clean Architecture* — Tom Hombergs (Spring-focused, must-read)
- 📘 *Clean Architecture* — Robert C. Martin
- 📝 [Alistair Cockburn — original Hexagonal paper](https://alistair.cockburn.us/hexagonal-architecture/)
- 📝 [Spring Boot + Hexagonal example](https://github.com/thombergs/buckpal)
- 🎥 [Hexagonal Architecture explained — Tom Hombergs](https://www.youtube.com/results?search_query=hexagonal+architecture+tom+hombergs)

---

## 📝 Daily journal prompt

> Service hiện tại của bạn dependency direction có đúng (rìa → core, không ngược)? Nếu phải đổi DB từ Postgres sang DynamoDB ngày mai, sẽ touch bao nhiêu file?
