# Day 65 — Distributed Tracing & Observability

## 🎯 Mục tiêu hôm nay

- Hiểu **3 pillars**: Logs, Metrics, Traces.
- Setup **OpenTelemetry** trong Spring Boot 4.
- Trace 1 request đi qua 3 services → Jaeger.
- Aggregate logs với **Loki** + Grafana.
- Define **SLI / SLO / SLA**.

**Effective time**: 5h.

---

## 📚 1. Lý thuyết (75 min)

### 1.1. Three Pillars of Observability

| Pillar | What it tells you | Tools |
|---|---|---|
| **Logs** | What happened (events) | Loki, ELK, CloudWatch |
| **Metrics** | How much / how fast (numbers) | Prometheus, Datadog |
| **Traces** | How did it flow (causality across services) | Jaeger, Tempo, Zipkin |

Modern stack: **OpenTelemetry** = vendor-neutral instrumentation cho cả 3.

### 1.2. Distributed tracing concepts

**Trace** = 1 request đi qua N services. Có **trace ID** unique.

**Span** = 1 đoạn work trong 1 service. Có **span ID**, **parent span ID**.

```
Trace abc-123 ────────────────────────────►
│
├── Span [API Gateway] /api/tasks/1
│   ├── Span [Collaboration] getTask(1)
│   │   ├── Span [Postgres] SELECT * FROM tasks
│   │   └── Span [Identity] getUser(uuid)
│   │       └── Span [Postgres] SELECT * FROM users
│   └── Span [Cache] HIT user:uuid
└── Done
```

**W3C Trace Context** standard headers (replaces older Zipkin B3):
```
traceparent: 00-{traceId}-{spanId}-{flags}
tracestate: vendor1=val1,vendor2=val2
```

### 1.3. OpenTelemetry architecture

```
┌─────────────┐   OTLP    ┌──────────────┐
│ App         │──────────►│ OTel Collector│
│ + OTel SDK  │           │ (router)      │
└─────────────┘           └──────┬───────┘
                                  │
              ┌───────────────────┼───────────────────┐
              ▼                   ▼                   ▼
        ┌──────────┐        ┌──────────┐         ┌──────────┐
        │ Jaeger   │        │Prometheus│         │ Loki     │
        │ (traces) │        │(metrics) │         │ (logs)   │
        └──────────┘        └──────────┘         └──────────┘
                                  ▼
                            ┌──────────┐
                            │ Grafana  │
                            │ (UI)     │
                            └──────────┘
```

### 1.4. SLI / SLO / SLA

| Term | Definition | Example |
|---|---|---|
| **SLI** (Indicator) | Metric đo được | p99 latency của `/api/tasks` |
| **SLO** (Objective) | Target mong muốn | p99 < 200ms cho 99% requests |
| **SLA** (Agreement) | Cam kết với customer (có penalty) | 99.9% uptime tháng |

**Error budget** = 1 − SLO.
- SLO 99.9% uptime → error budget 0.1% = 43.2 phút downtime/tháng.
- Hết budget → **freeze deploy** focus reliability.

### 1.5. RED method (microservices)

Mỗi service expose 3 metrics:
- **R**ate — requests/sec
- **E**rrors — % failed
- **D**uration — latency distribution (p50, p95, p99)

USE method (resource): Utilization, Saturation, Errors. Dùng cho infrastructure.

### 1.6. Logging best practices

✅ Structured (JSON):
```json
{
  "timestamp": "2026-04-27T10:00:00Z",
  "level": "INFO",
  "service": "collaboration",
  "trace_id": "abc-123",
  "user_id": "uuid",
  "message": "Task assigned",
  "task_id": "uuid"
}
```

✅ **Correlation ID** trong mọi log của 1 request.
✅ **Log level** đúng: ERROR (broken), WARN (degraded), INFO (key event), DEBUG (detail).
✅ **Sensitive data** mask (email, token).

❌ Đừng `log.info("user " + email)` — dùng `log.info("User logged in: userId={}", userId)` (không log email).

---

## 🧪 2. Code-along (120 min)

### Step 1: docker-compose stack quan sát

```yaml
services:
  # OpenTelemetry Collector
  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.99.0
    command: ["--config=/etc/otel-config.yaml"]
    volumes:
      - ./otel-config.yaml:/etc/otel-config.yaml
    ports:
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP

  jaeger:
    image: jaegertracing/all-in-one:1.55
    ports:
      - "16686:16686"   # UI
      - "14250:14250"   # gRPC
    environment:
      COLLECTOR_OTLP_ENABLED: "true"

  prometheus:
    image: prom/prometheus:v2.51.0
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"

  grafana:
    image: grafana/grafana:10.4.0
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - ./grafana-datasources.yaml:/etc/grafana/provisioning/datasources/datasources.yaml
```

```yaml
# otel-config.yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }

processors:
  batch: {}
  resource:
    attributes:
      - key: deployment.environment
        value: dev
        action: upsert

exporters:
  otlp/jaeger:
    endpoint: jaeger:4317
    tls: { insecure: true }
  prometheus:
    endpoint: 0.0.0.0:8889
  loki:
    endpoint: http://loki:3100/loki/api/v1/push

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlp/jaeger]
    metrics:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [prometheus]
    logs:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [loki]
```

```bash
docker compose up -d
# Jaeger UI: http://localhost:16686
# Grafana:   http://localhost:3000  (admin/admin)
```

### Step 2: Add OpenTelemetry vào Spring Boot 4

```xml
<!-- pom.xml — Spring Boot 4 đã có Micrometer Tracing built-in -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>
    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-registry-prometheus</artifactId>
    </dependency>
</dependencies>
```

```yaml
# application.yml
spring:
  application:
    name: collaboration-service

management:
  endpoints.web.exposure.include: health,metrics,prometheus
  metrics:
    tags:
      service: ${spring.application.name}
  tracing:
    sampling:
      probability: 1.0           # 100% in dev, 0.1 (10%) in prod
  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces

logging:
  pattern:
    level: "%5p [${spring.application.name},%X{traceId:-},%X{spanId:-}]"
```

### Step 3: Auto-instrumentation

Spring Boot 4 + Micrometer Tracing **auto-instrument**:
- HTTP server requests (Spring MVC)
- HTTP client (RestClient, WebClient)
- JDBC queries
- Kafka producer/consumer
- Redis (Lettuce)

→ Restart 3 services, gửi request, mở Jaeger UI: thấy trace đi qua 3 services!

### Step 4: Manual span (custom logic)

```java
@Service
@RequiredArgsConstructor
public class TaskService {
    private final ObservationRegistry observationRegistry;

    public Task complexAssignment(UUID taskId, UUID userId) {
        return Observation.createNotStarted("task.assignment", observationRegistry)
            .lowCardinalityKeyValue("operation", "assign")
            .highCardinalityKeyValue("taskId", taskId.toString())
            .observe(() -> doAssign(taskId, userId));
    }

    private Task doAssign(UUID taskId, UUID userId) {
        // ... business logic
    }
}
```

### Step 5: Custom metrics

```java
@Component
public class TaskMetrics {
    private final Counter assignedCounter;
    private final Timer assignDuration;
    private final DistributionSummary commentLength;

    public TaskMetrics(MeterRegistry registry) {
        this.assignedCounter = Counter.builder("tasks.assigned")
            .description("Total tasks assigned")
            .tag("service", "collaboration")
            .register(registry);

        this.assignDuration = Timer.builder("tasks.assignment.duration")
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(registry);

        this.commentLength = DistributionSummary.builder("comments.length.chars")
            .baseUnit("characters")
            .register(registry);
    }

    public void recordAssignment(Duration d) {
        assignedCounter.increment();
        assignDuration.record(d);
    }
}
```

### Step 6: Structured logging với MDC

```java
// Log appender configured to JSON
// logback-spring.xml — use logstash-logback-encoder
<configuration>
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <includeMdcKeyName>traceId</includeMdcKeyName>
            <includeMdcKeyName>spanId</includeMdcKeyName>
            <includeMdcKeyName>userId</includeMdcKeyName>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="JSON"/>
    </root>
</configuration>
```

```java
// In filter or interceptor
@Component
public class UserContextFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(...) {
        var auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth != null) MDC.put("userId", auth.getName());
        try { chain.doFilter(...); } finally { MDC.clear(); }
    }
}
```

→ Mọi log line trong request đó tự động có `userId`, `traceId`, `spanId`.

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Tạo Grafana dashboard "Service Health"

Panels:
- Request rate (requests/sec) per service
- Error rate (%) per endpoint
- p50/p95/p99 latency per endpoint
- JVM memory + threads per service
- DB connection pool utilization

Save dashboard JSON vào repo (`observability/dashboards/`).

### EX-2: Add custom span cho 1 business operation

Method `WorkspaceService.createWorkspace` có 4 steps:
1. Validate input
2. Create workspace
3. Add owner as member
4. Send welcome notification

Wrap mỗi step thành 1 span con để Jaeger show timeline.

### EX-3: Define SLOs cho TaskFlow

Viết file `docs/slos.md` với:
- 3 SLIs quan trọng nhất
- SLO target cho mỗi
- Error budget tính ra số phút/tháng
- Action khi 50% / 80% / 100% budget consumed

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: Trace-based test

Khi test `POST /api/tasks/{id}/assign`, **assert** trace structure:
- Có ít nhất 4 spans
- Span "identity-service.getUser" là child của "task.assignment"
- Total trace duration < 500ms

Dùng Jaeger HTTP API để query trace by `traceId`.

### EX-5: Log query với Loki

Trong Grafana, dùng LogQL:
```
{service="collaboration"} |= "ERROR" | json | line_format "{{.message}}"
```

Tạo 5 saved queries hữu ích:
- All errors trong 1 giờ qua
- Logs cho specific user
- Logs cho specific traceId
- Slow query log (duration > 500ms)
- Login failures

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Implement custom OTel processor

Viết OTel collector processor (YAML config) để:
- Drop spans với `http.status_code = 200` AND `http.target = /actuator/*` (giảm noise)
- Add tag `tenant_id` từ HTTP header `X-Tenant`
- Sample 10% successful requests, 100% failed requests (tail-based sampling)

→ Test với load 1000 req/s, verify Jaeger chỉ chứa interesting traces.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Tôi đang debug 1 issue: API endpoint /api/tasks/{id} có p99 latency 2s, target 200ms.

Đính kèm: Jaeger trace screenshot + code endpoint.

[paste]

Phân tích:

1. Critical path nào tốn thời gian nhất? (>50% total)
2. Có spans nào CHẠY TUẦN TỰ mà có thể parallel không?
3. Có N+1 query không?
4. Có serialization / network overhead không cần thiết?

Đề xuất top 3 optimizations, ước tính improvement (%) cho mỗi.

KHÔNG sửa code. Chỉ phân tích + plan.
```

---

## ✅ 7. Self-check

- [ ] Setup được OpenTelemetry trong Spring Boot.
- [ ] Trace 1 request qua 3 services, view trên Jaeger.
- [ ] Hiểu trace, span, trace context propagation.
- [ ] Define được SLI/SLO cho 1 endpoint.
- [ ] Query log với LogQL.
- [ ] Đọc được Jaeger trace để identify bottleneck.

---

## 📎 References

- 📘 *Distributed Tracing in Practice* — Austin Parker et al. (O'Reilly)
- 📘 *Site Reliability Engineering* — Google (free online): https://sre.google/sre-book/
- 📝 [OpenTelemetry docs](https://opentelemetry.io/docs/)
- 📝 [Spring Boot Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
- 🎥 ["What's the difference between OpenTelemetry, Jaeger, Prometheus?"](https://www.youtube.com/results?search_query=opentelemetry+jaeger+prometheus)

---

## 📝 Daily journal prompt

> Service hiện tại của bạn có đủ observability để **debug 1 production bug** mà không cần SSH vào server? Nếu chưa, thiếu gì?
