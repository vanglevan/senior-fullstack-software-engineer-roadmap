# Day 11 — Spring Core (IoC, DI, Beans)

> 🎯 **Mục tiêu**: Hiểu rõ Spring IoC container, Dependency Injection, lifecycle Beans. Đây là foundation cho tất cả Spring framework.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. IoC (Inversion of Control) — concept

**Traditional code** (control bình thường):
```java
public class OrderService {
    private final UserRepository repo = new UserRepository(); // OrderService quyết định
}
```

**IoC** (đảo ngược):
```java
public class OrderService {
    private final UserRepository repo;
    
    public OrderService(UserRepository repo) { // ai đó cung cấp
        this.repo = repo;
    }
}
```

→ **Kiểm soát bị đảo ngược**: framework (Spring) tạo và inject dependencies.

**Lợi ích**:
- Loose coupling
- Testable (inject mock)
- Configurable (swap impl không sửa code)

### 2. DI (Dependency Injection) — implementation của IoC

3 cách inject:

**Constructor injection** (✅ recommended):
```java
@Service
public class OrderService {
    private final UserRepository repo;
    
    public OrderService(UserRepository repo) {
        this.repo = repo;
    }
}
```

**Setter injection** (rare):
```java
@Service
public class OrderService {
    private UserRepository repo;
    
    @Autowired
    public void setRepo(UserRepository repo) { this.repo = repo; }
}
```

**Field injection** (❌ avoid):
```java
@Service
public class OrderService {
    @Autowired private UserRepository repo;  // hard to test
}
```

**Why constructor injection**:
- Final fields → immutable
- Can't construct without dependencies → fail fast
- Easy to test (no Spring needed)
- IDE-friendly (sees dependencies)

### 3. Spring container

```
┌────────────────────────────────────────┐
│   ApplicationContext (Spring container)│
│  ┌──────┐  ┌──────┐  ┌──────────┐    │
│  │ Bean │  │ Bean │  │ Bean     │ ...│
│  │  A   │  │  B   │  │  C       │    │
│  └──────┘  └──────┘  └──────────┘    │
└────────────────────────────────────────┘
       ↑                ↑
    Created by      Wired by
    Spring          Spring (DI)
```

Container responsibilities:
1. Scan classpath for beans (`@Component`, `@Service`, etc.)
2. Resolve dependencies graph
3. Instantiate beans in correct order
4. Inject dependencies
5. Manage lifecycle (init, destroy)

### 4. Bean stereotypes

```java
@Component   // generic — anything
@Service     // business logic
@Repository  // data access (also adds exception translation)
@Controller  // web layer
@RestController  // = @Controller + @ResponseBody
@Configuration   // bean definition class
```

Functionally **near-identical**, nhưng dùng đúng stereotype giúp:
- Tools/AI hiểu intent
- Spring có behavior khác (e.g., `@Repository` translate JDBC exceptions)
- Code reader hiểu role

### 5. Bean scopes

```java
@Component
@Scope("singleton")  // default — 1 instance per container
public class GlobalCache {}

@Component
@Scope("prototype")  // new instance each time
public class TempWorker {}

@Component
@Scope("request")  // per HTTP request (web only)
public class RequestContext {}

@Component
@Scope("session")  // per user session (web only)
public class UserSession {}
```

> 95% trường hợp dùng singleton.

### 6. Configuration với `@Configuration` + `@Bean`

Khi không control source class (e.g., third-party):
```java
@Configuration
public class AppConfig {
    
    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper()
            .registerModule(new JavaTimeModule())
            .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    }
    
    @Bean
    public RestClient restClient() {
        return RestClient.builder()
            .requestInterceptor(...)
            .build();
    }
    
    @Bean
    @ConditionalOnProperty("app.cache.enabled")
    public CacheManager cacheManager() {
        return new CaffeineCacheManager();
    }
}
```

### 7. `@Autowired`, `@Qualifier`, `@Primary`

**Multiple impls của 1 interface**:
```java
public interface NotificationSender {
    void send(String to, String msg);
}

@Service("email")
class EmailSender implements NotificationSender { ... }

@Service("sms")
class SmsSender implements NotificationSender { ... }
```

Spring sẽ confused. Solutions:

```java
// Method 1: @Qualifier
@Service
public class OrderNotifier {
    private final NotificationSender sender;
    
    public OrderNotifier(@Qualifier("email") NotificationSender sender) {
        this.sender = sender;
    }
}

// Method 2: @Primary
@Service
@Primary  // default if no qualifier
class EmailSender implements NotificationSender { ... }

// Method 3: Inject all
@Service
public class MultiNotifier {
    private final List<NotificationSender> senders;
    private final Map<String, NotificationSender> sendersByName;
    
    public MultiNotifier(
        List<NotificationSender> senders,
        Map<String, NotificationSender> sendersByName
    ) {
        this.senders = senders;
        this.sendersByName = sendersByName;
    }
}
```

### 8. Lifecycle hooks

```java
@Component
public class DatabaseInitializer {

    @PostConstruct
    void init() {
        // sau khi bean được wire xong
        log.info("Initializing DB connection...");
    }

    @PreDestroy
    void cleanup() {
        // trước khi container shutdown
        log.info("Closing DB connection...");
    }
}

// Hoặc implement interfaces
@Component
public class CacheBean implements InitializingBean, DisposableBean {
    @Override
    public void afterPropertiesSet() throws Exception { /* init */ }
    
    @Override
    public void destroy() throws Exception { /* cleanup */ }
}
```

### 9. Profiles

Beans active conditionally:
```java
@Service
@Profile("dev")
public class MockEmailSender implements EmailSender { ... }

@Service
@Profile("prod")
public class SesEmailSender implements EmailSender { ... }

@Service
@Profile("!test")  // not test
public class RealClient implements ExternalClient { ... }
```

Activate:
```yaml
spring:
  profiles:
    active: dev
```

Or via env:
```bash
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

### 10. `@ConditionalOn*` annotations

Spring Boot's auto-config dùng heavily:
```java
@Bean
@ConditionalOnProperty(name = "app.feature.x.enabled", havingValue = "true")
public XService xService() { ... }

@Bean
@ConditionalOnClass(name = "com.acme.Foo")  // only if class on classpath
public FooIntegration fooIntegration() { ... }

@Bean
@ConditionalOnMissingBean(NotificationSender.class)  // only if no other defined
public NotificationSender defaultNotificationSender() { ... }
```

---

## 🧪 Code-along (60 min)

### Setup project

```bash
mkdir ~/dev/playground/day11 && cd $_

curl -sG https://start.spring.io/starter.zip \
  -d type=maven-project -d language=java -d bootVersion=4.0.5 \
  -d baseDir=spring-core-demo \
  -d groupId=vn.mentoring -d artifactId=spring-core-demo \
  -d packageName=vn.mentoring.core \
  -d javaVersion=25 \
  -d dependencies=web \
  -o app.zip
unzip app.zip && cd spring-core-demo
```

### Demo 1: Constructor injection

```java
// src/main/java/vn/mentoring/core/UserRepository.java
package vn.mentoring.core;

import org.springframework.stereotype.Repository;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

@Repository
public class UserRepository {
    private final Map<String, String> users = new ConcurrentHashMap<>();

    public UserRepository() {
        users.put("1", "Alice");
        users.put("2", "Bob");
    }

    public Optional<String> findById(String id) {
        return Optional.ofNullable(users.get(id));
    }

    public Collection<String> findAll() {
        return users.values();
    }
}
```

```java
// src/main/java/vn/mentoring/core/UserService.java
package vn.mentoring.core;

import org.springframework.stereotype.Service;
import java.util.Collection;
import java.util.Optional;

@Service
public class UserService {
    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    public Optional<String> getUser(String id) {
        return repository.findById(id);
    }

    public Collection<String> getAllUsers() {
        return repository.findAll();
    }
}
```

```java
// Controller
@RestController
public class UserController {
    private final UserService service;

    public UserController(UserService service) {
        this.service = service;
    }

    @GetMapping("/users/{id}")
    public Map<String, Object> get(@PathVariable String id) {
        return service.getUser(id)
            .<Map<String, Object>>map(name -> Map.of("id", id, "name", name))
            .orElse(Map.of("error", "not found"));
    }
}
```

Run + test:
```bash
./mvnw spring-boot:run
curl http://localhost:8080/users/1
```

### Demo 2: Multiple impls với Qualifier

```java
public interface Greeter {
    String greet(String name);
}

@Component("english")
class EnglishGreeter implements Greeter {
    public String greet(String name) { return "Hello, " + name + "!"; }
}

@Component("vietnamese")
class VietnameseGreeter implements Greeter {
    public String greet(String name) { return "Xin chào, " + name + "!"; }
}

@RestController
public class GreetController {
    private final Greeter greeter;
    private final Map<String, Greeter> greetersByLanguage;

    public GreetController(
        @Qualifier("vietnamese") Greeter greeter,
        Map<String, Greeter> greetersByLanguage
    ) {
        this.greeter = greeter;
        this.greetersByLanguage = greetersByLanguage;
    }

    @GetMapping("/greet/{name}")
    public Map<String, String> greet(@PathVariable String name) {
        return Map.of("message", greeter.greet(name));
    }

    @GetMapping("/greet/{lang}/{name}")
    public Map<String, String> greetByLang(@PathVariable String lang, @PathVariable String name) {
        var g = greetersByLanguage.get(lang);
        if (g == null) return Map.of("error", "language not supported");
        return Map.of("message", g.greet(name));
    }

    @GetMapping("/greet/all/{name}")
    public Map<String, String> greetAll(@PathVariable String name) {
        return greetersByLanguage.entrySet().stream()
            .collect(Collectors.toMap(
                Map.Entry::getKey,
                e -> e.getValue().greet(name)
            ));
    }
}
```

### Demo 3: Lifecycle

```java
@Component
public class StartupLogger {
    private static final Logger log = LoggerFactory.getLogger(StartupLogger.class);

    public StartupLogger() {
        log.info("Constructor called");
    }

    @PostConstruct
    void init() {
        log.info("PostConstruct called - app ready");
    }

    @PreDestroy
    void cleanup() {
        log.info("PreDestroy called - shutting down");
    }
}
```

Run + Ctrl+C để xem log lifecycle.

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 11.1 — Tạo dependency chain

Implement:
- `MessageProvider` interface với `String getMessage()`
- `EnglishMessageProvider` returning "Hello"
- `MessageDecorator` interface với `String decorate(String)`
- `UpperCaseDecorator` impl
- `ExclamationDecorator` impl
- `MessageService` inject 1 provider + list of decorators
- Method `String fullMessage()` apply all decorators in order

Wire all với constructor injection. Test bằng `@SpringBootTest`.

### Bài 11.2 — Profile-based beans

Tạo:
- `EmailService` interface với `send(to, subject, body)`
- `MockEmailService` (@Profile("dev")) — chỉ log
- `RealEmailService` (@Profile("prod")) — throw "not implemented"
- Controller endpoint `/send-email` dùng service

Run với `--spring.profiles.active=dev` và `prod`. Verify khác biệt.

### Bài 11.3 — `@ConfigurationProperties`

Tạo:
```java
@ConfigurationProperties(prefix = "app")
public record AppConfig(
    String name,
    String version,
    Database database,
    List<String> admins
) {
    public record Database(String url, String username, int poolSize) {}
}
```

`application.yml`:
```yaml
app:
  name: My App
  version: 1.0.0
  database:
    url: jdbc:postgresql://localhost/mydb
    username: admin
    pool-size: 10
  admins:
    - alice@x.com
    - bob@x.com
```

Trong main class: `@ConfigurationPropertiesScan` hoặc `@EnableConfigurationProperties(AppConfig.class)`.

Inject vào controller, expose qua `/config` endpoint.

---

## 🟡 Bài tập trung bình (60 min)

### Bài 11.4 — Strategy pattern với DI

Implement payment processing với multiple methods:

```java
public sealed interface PaymentMethod permits CreditCard, BankTransfer, EWallet {
    String type();
}

public interface PaymentProcessor {
    boolean supports(PaymentMethod method);
    PaymentResult process(PaymentMethod method, BigDecimal amount);
}

public record PaymentResult(boolean success, String transactionId, String message) {}
```

Tạo:
- `CreditCardProcessor`, `BankTransferProcessor`, `EWalletProcessor` impl
- `PaymentService` inject `List<PaymentProcessor>`
- Method `process(method, amount)` find supporting processor và delegate
- Throw `UnsupportedPaymentException` if none supports

Test với mocks. Verify đúng processor được chọn cho mỗi method.

### Bài 11.5 — Conditional beans

Build feature flag system:
```java
@ConfigurationProperties(prefix = "feature")
public record FeatureFlags(boolean newCheckout, boolean recommendations, boolean darkMode) {}
```

Có 2 impl của `CheckoutService`:
- `LegacyCheckoutService` 
- `NewCheckoutService`

Sử dụng `@ConditionalOnProperty` để chọn impl based on `feature.new-checkout=true/false`.

Test cả 2 cases.

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 11.6 — Custom Spring extension

Implement custom `@RetryOnFailure` annotation:

```java
@Service
public class FlakeyService {
    @RetryOnFailure(times = 3, backoffMs = 100)
    public String callExternal() {
        // sometimes fail
    }
}
```

Implement bằng:
- AOP với `@Aspect`, `@Around` advice
- Hoặc custom `BeanPostProcessor` với dynamic proxy

Test:
- Method success first time → no retry
- Method fail twice, then success → 3 calls, return success
- Method always fail → throws after 3 attempts

> 📚 Hint: cần dependency `spring-boot-starter-aop`.

### Bài 11.7 — Application context inspection

Tạo endpoint `/admin/beans` show all beans trong context:
- Bean name
- Bean type (class name)
- Scope
- Created order

Inject `ApplicationContext` để introspect.

Output:
```json
[
  {"name": "userService", "type": "vn...UserService", "scope": "singleton"},
  ...
]
```

---

## 🤖 AI Pair Programming Task

**Task**: Convert legacy code có hardcoded dependencies sang IoC.

Cho code:
```java
public class ReportGenerator {
    private final UserDao dao = new UserDao(new MySQLConnection("..."));
    private final EmailSender email = new EmailSender("smtp.gmail.com", 587);
    private final ObjectMapper mapper = new ObjectMapper();
    
    public void generateAndSend(String reportType) {
        // ...
    }
}
```

Yêu cầu Claude Code:
```
> Refactor sang Spring-based IoC:
> 
> 1. Identify dependencies → make them injectable
> 2. Create interfaces nếu cần (testability)
> 3. Add proper @Service / @Repository
> 4. Externalize config (SMTP host/port, DB URL) → @ConfigurationProperties
> 5. Keep public API of ReportGenerator unchanged
> 
> Plan-first: list các thay đổi.
> Constraints: constructor injection only, no field injection.
```

Critique:
```
> Review:
> 1. Có testable không? Mockable dependencies?
> 2. Configuration có externalized fully?
> 3. Có over-engineered không?
> 4. Migration risk: nếu replace từng phần, có break không?
```

---

## ✅ Self-check

- [ ] Hiểu IoC vs DI
- [ ] Constructor injection vs setter vs field — biết tradeoffs
- [ ] Spring stereotypes (`@Service`, `@Repository`, etc.)
- [ ] `@Bean` trong `@Configuration` class
- [ ] Resolve multiple impls với `@Qualifier`, `@Primary`, inject List
- [ ] Bean scopes (singleton vs prototype)
- [ ] Lifecycle hooks (`@PostConstruct`, `@PreDestroy`)
- [ ] Profiles (`@Profile`)
- [ ] `@ConditionalOn*`
- [ ] `@ConfigurationProperties` với records

---

## 📎 References

- [Spring Framework Reference - Core](https://docs.spring.io/spring-framework/reference/core.html)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/reference/)
- [Why Constructor Injection (article)](https://reflectoring.io/constructor-injection/)
- Book: *"Spring in Action, 7th Edition"* — modern coverage

## 📝 Daily Journal
1. Field injection có gì xấu mà bạn không biết trước?
2. Khi nào dùng `@Qualifier` vs `@Primary`?
3. Profile-based beans giúp ích thế nào trong dev workflow?

---
**Tomorrow**: Day 12 — Spring Boot 4 fundamentals (auto-config, properties, profiles).
