# Day 22 — Observability: Actuator, Micrometer, Logs, Tracing

> 🎯 **Mục tiêu**: Make app observable. Health checks, metrics, distributed tracing, structured logs. SRE essentials.

⏱️ **Time budget**: 5 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Three pillars of observability

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Logs    │  │ Metrics  │  │  Traces  │
│ (events) │  │(numbers) │  │ (requests│
│          │  │ + dims)  │  │  paths)  │
└──────────┘  └──────────┘  └──────────┘
```

- **Logs**: discrete events with context (use **JSON structured logs**)
- **Metrics**: aggregates over time (counters, gauges, histograms)
- **Traces**: causality across services (spans linked by trace ID)

### 2. Spring Boot Actuator endpoints

```
/actuator/health        ← liveness/readiness
/actuator/info          ← build info
/actuator/metrics       ← Micrometer metrics
/actuator/prometheus    ← scrape format
/actuator/loggers       ← change log level runtime
/actuator/env           ← environment (sensitive!)
/actuator/threaddump
/actuator/heapdump
/actuator/httpexchanges ← recent HTTP requests
```

⚠️ **Production**: chỉ expose `health`, `info`, `prometheus` ra ngoài. Còn lại internal/auth-only.

### 3. Liveness vs Readiness (Kubernetes patterns)

- **Liveness**: app "alive"? (still running) → restart container if fail
- **Readiness**: app "ready" to serve traffic? (deps healthy) → route traffic away

Spring Boot built-in: `/actuator/health/liveness`, `/actuator/health/readiness`.

### 4. Micrometer — metrics facade

```
Your code → Micrometer API → Backend (Prometheus, DataDog, NewRelic, ...)
```

Built-in metrics: HTTP requests, JVM, system, datasource, Hibernate, Tomcat...

Custom:
```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final MeterRegistry registry;
    private final Counter ordersPlaced;
    private final Timer paymentTimer;

    @PostConstruct
    void init() {
        ordersPlaced = Counter.builder("orders.placed")
            .tag("region", "vn")
            .description("Total orders placed")
            .register(registry);
    }

    public Order place(...) {
        ordersPlaced.increment();
        return paymentTimer.record(() -> processPayment());
    }
}
```

### 5. Structured logging — JSON

```
Plain log:
2026-04-27 10:00:00 INFO  Order created id=123 user=42

JSON log:
{"timestamp":"2026-04-27T10:00:00Z","level":"INFO","logger":"OrderService","message":"Order created","orderId":123,"userId":42,"traceId":"abc123","spanId":"def456"}
```

JSON dễ parse cho log aggregator (ELK, Loki, Datadog).

### 6. Distributed tracing — OpenTelemetry

Spring Boot 3+ tích hợp **Micrometer Tracing** (OpenTelemetry compatible).

```
[gateway] traceId=abc spanId=001 ──HTTP──▶ [user-svc] traceId=abc spanId=002 ──DB──▶ [postgres]
                                                          │
                                                          └──HTTP──▶ [email-svc] traceId=abc spanId=003
```

`traceId` propagate qua headers (`traceparent`, `b3`) → Jaeger/Zipkin reconstruct full request path.

---

## 🧪 Code-along (120 min)

### Step 1: Actuator setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus, metrics, loggers
      base-path: /actuator
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true
    prometheus:
      access: read_only
  metrics:
    tags:
      application: ${spring.application.name}
      env: ${spring.profiles.active}
  observations:
    key-values:
      app.region: vn
  tracing:
    sampling:
      probability: 1.0  # 100% in dev, 10% in prod
  prometheus:
    metrics:
      export:
        enabled: true

info:
  app:
    name: ${spring.application.name}
    version: @project.version@
    java: ${java.version}
```

### Step 2: Custom health indicator

```java
@Component
@RequiredArgsConstructor
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGatewayClient client;

    @Override
    public Health health() {
        try {
            var response = client.ping(Duration.ofSeconds(2));
            if (response.isHealthy()) {
                return Health.up()
                    .withDetail("latencyMs", response.latencyMs())
                    .withDetail("version", response.version())
                    .build();
            }
            return Health.down().withDetail("status", response.status()).build();
        } catch (Exception ex) {
            return Health.down(ex).build();
        }
    }
}
```

`/actuator/health` → aggregates all indicators.

### Step 3: Custom metrics

```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final MeterRegistry registry;
    private final UserRepository repo;

    public User register(SignupDto dto) {
        Counter.builder("users.registered")
            .tag("source", dto.source())
            .register(registry)
            .increment();

        return Timer.builder("user.registration.duration")
            .register(registry)
            .record(() -> doRegister(dto));
    }

    @Scheduled(fixedRate = 60_000)
    public void publishGauges() {
        Gauge.builder("users.active.total", repo, r -> r.countByActiveTrue())
            .register(registry);
    }
}
```

Endpoint annotation:
```java
@Timed(value = "api.posts.create", percentiles = {0.5, 0.95, 0.99})
@PostMapping
public PostDto create(...) { ... }
```

### Step 4: Structured logging với Logback

`logback-spring.xml`:
```xml
<configuration>
    <springProfile name="dev">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level [%X{traceId:-},%X{spanId:-}] %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
    </springProfile>

    <springProfile name="prod">
        <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <includeMdcKeyName>traceId</includeMdcKeyName>
                <includeMdcKeyName>spanId</includeMdcKeyName>
                <includeMdcKeyName>userId</includeMdcKeyName>
                <customFields>{"app":"my-app","env":"prod"}</customFields>
            </encoder>
        </appender>
    </springProfile>

    <root level="INFO">
        <appender-ref ref="JSON"/>
    </root>
</configuration>
```

`pom.xml`:
```xml
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
```

### Step 5: MDC (Mapped Diagnostic Context)

```java
@Component
public class CorrelationIdFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        try {
            String corrId = req.getHeader("X-Correlation-Id");
            if (corrId == null) corrId = UUID.randomUUID().toString();
            MDC.put("correlationId", corrId);
            res.setHeader("X-Correlation-Id", corrId);
            chain.doFilter(req, res);
        } finally {
            MDC.clear();
        }
    }
}
```

Mọi log trong request đó tự động có `correlationId` field.

### Step 6: Distributed tracing

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling.probability: 1.0
  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
```

Run Jaeger:
```bash
docker run -d --name jaeger \
  -p 16686:16686 -p 4318:4318 \
  jaegertracing/all-in-one:latest
```

UI: http://localhost:16686

Custom span:
```java
@Service
@RequiredArgsConstructor
public class ReportService {
    private final Tracer tracer;

    public Report generate() {
        var span = tracer.nextSpan().name("generate-report").start();
        try (var ws = tracer.withSpan(span)) {
            span.tag("type", "monthly");
            // ... heavy work
            return result;
        } finally {
            span.end();
        }
    }
}
```

### Step 7: Prometheus + Grafana setup

`docker-compose.yml`:
```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    ports:
      - "3000:3000"
```

`prometheus.yml`:
```yaml
scrape_configs:
  - job_name: 'spring-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
```

Open Grafana → add Prometheus data source → import dashboard ID `4701` (JVM Micrometer).

---

## 🟢 Bài tập cơ bản (45 min)

1. Setup Actuator + Prometheus endpoint. Verify `curl /actuator/prometheus` thấy metrics.
2. Custom `HealthIndicator` cho 1 external service (mock với boolean flag).
3. Add `@Timed` cho 3 controller methods, verify metrics tăng.

## 🟡 Bài tập trung bình (75 min)

**Full observability stack**:
- Run docker-compose: Postgres + App + Prometheus + Grafana + Jaeger
- App expose metrics + traces
- Generate traffic bằng `hey` hoặc `k6` (1000 requests)
- Grafana dashboard: P50/P95/P99 latency, error rate, RPS
- Jaeger UI: trace 1 request từ controller → service → DB
- Screenshots vào journal

## 🔴 Bài tập nâng cao (90 min)

**SLI/SLO setup**:
- Define SLI (Service Level Indicators):
  - Availability: % requests with 2xx/3xx
  - Latency: P95 < 500ms
  - Error rate: < 0.1%
- Implement Prometheus alert rules:
  ```yaml
  - alert: HighErrorRate
    expr: rate(http_server_requests_seconds_count{status=~"5.."}[5m]) > 0.01
    for: 2m
    labels:
      severity: critical
  ```
- Setup Alertmanager → Slack/email
- Document SLO trong runbook.md

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Generate a Grafana dashboard JSON for a Spring Boot Micrometer application. Panels needed:
> 1. Request rate (req/sec) split by URI
> 2. P50/P95/P99 latency
> 3. Error rate % (5xx / total)
> 4. JVM heap usage
> 5. DB connection pool (active/idle/waiting)
> 6. Top 5 slow endpoints
>
> Use PromQL queries. Include alerting rules thresholds. Provide as importable JSON for Grafana 11+."

Import JSON, verify panels render đúng metrics.

---

## ✅ Self-check

- [ ] Setup Actuator + chỉ expose endpoints cần thiết
- [ ] Liveness/Readiness probes
- [ ] Custom `HealthIndicator`
- [ ] Custom metrics (Counter, Gauge, Timer)
- [ ] `@Timed` annotation
- [ ] JSON structured logging
- [ ] MDC propagation (correlation ID)
- [ ] Distributed tracing với Micrometer + OTel + Jaeger
- [ ] Prometheus scrape + Grafana dashboard

## 📎 References

- Actuator Reference: https://docs.spring.io/spring-boot/reference/actuator/index.html
- Micrometer Concepts: https://docs.micrometer.io/micrometer/reference/concepts.html
- "SRE Workbook" Google — Chapter on SLOs
- OpenTelemetry Java: https://opentelemetry.io/docs/instrumentation/java/

## 📝 Journal prompt

"Project hiện tại có observability gì? Khi production có incident, debug bằng cách nào? Plan add: 1) JSON logs, 2) Prometheus metrics, 3) Tracing — priority order & estimated effort?"

---

🎉 **End of Phase 2!** Bạn đã build được full Spring Boot 4 backend với security, persistence, testing, observability. Tomorrow we start Angular.
