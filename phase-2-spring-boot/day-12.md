# Day 12 — Spring Boot 4 Fundamentals (Auto-config, Properties, Profiles)

> 🎯 **Mục tiêu**: Hiểu Spring Boot's "magic" — auto-configuration, externalized configuration, profiles, starters.

⏱️ **Time budget**: 5 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Spring Boot vs plain Spring

Spring Framework: bare metal, configure mọi thứ.
Spring Boot: opinionated, "convention over configuration".

| Feature | Plain Spring | Spring Boot |
|---|---|---|
| Embedded server | ❌ Phải deploy WAR | ✅ Embedded Tomcat/Jetty |
| Auto-config | ❌ Manual XML/Java config | ✅ Smart auto-config |
| Starter deps | ❌ Cherry-pick libs | ✅ `spring-boot-starter-*` BOM |
| Production-ready | ❌ DIY | ✅ Actuator, metrics, health |
| Externalized config | Limited | YAML, profiles, env, ENV |

### 2. `@SpringBootApplication`

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

`@SpringBootApplication` = combine of:
- `@Configuration` — bean definition class
- `@EnableAutoConfiguration` — magic auto-config
- `@ComponentScan` — scan package + sub-packages

### 3. Auto-configuration

**How it works**:
1. Spring Boot scans `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` files
2. Each entry là 1 `@AutoConfiguration` class
3. `@ConditionalOn*` decide có activate hay không

**Example**: Có Tomcat trên classpath → auto-create `TomcatServletWebServerFactory` bean.

```java
@AutoConfiguration
@ConditionalOnClass(Tomcat.class)
@ConditionalOnMissingBean(ServletWebServerFactory.class)
public class TomcatServletWebServerFactoryAutoConfiguration {
    @Bean
    public TomcatServletWebServerFactory tomcatServletWebServerFactory() { ... }
}
```

→ Bạn add `spring-boot-starter-web` (kéo Tomcat) → Spring Boot tự config web server.

**Debug auto-config**:
```bash
java -jar app.jar --debug
# hoặc
logging.level.org.springframework.boot.autoconfigure=DEBUG
```

→ Log show "Conditions Evaluation Report": positive/negative matches.

### 4. Externalized configuration

**Property sources** (priority cao xuống thấp):
1. CLI args: `--server.port=8080`
2. `application-{profile}.yml` (active profile)
3. `application.yml` (default)
4. ENV vars: `SERVER_PORT=8080`
5. Hardcoded `@Value` defaults

**Locations** Spring Boot search:
- `./config/application.yml` (current dir)
- `./application.yml`
- `classpath:/config/`
- `classpath:/`

### 5. application.yml structure

```yaml
spring:
  application:
    name: my-app
  profiles:
    active: dev
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost/mydb}
    username: ${DB_USER:postgres}
    password: ${DB_PASS:postgres}
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: true

server:
  port: ${PORT:8080}
  shutdown: graceful

logging:
  level:
    root: INFO
    vn.mentoring: DEBUG
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"

app:
  feature-flags:
    new-checkout: true
    recommendations: false
```

`${DB_URL:jdbc:postgresql://localhost/mydb}` — ENV var với default fallback.

### 6. `@Value` vs `@ConfigurationProperties`

```java
// @Value — quick, simple
@Service
public class FooService {
    @Value("${app.api-key}")
    private String apiKey;
    
    @Value("${app.timeout:5000}")
    private int timeout;  // default 5000
}
```

```java
// @ConfigurationProperties — structured, type-safe (RECOMMENDED)
@ConfigurationProperties(prefix = "app")
public record AppConfig(
    String apiKey,
    int timeout,
    Database database,
    List<String> admins
) {
    public record Database(String url, int maxPool) {}
}

@Configuration
@EnableConfigurationProperties(AppConfig.class)
public class ConfigConfig {}

// Or scan
@ConfigurationPropertiesScan
@SpringBootApplication
public class Application { ... }
```

**Benefits của `@ConfigurationProperties`**:
- Type-safe (compile error nếu rename)
- IDE autocomplete (với spring-boot-configuration-processor)
- Validation (`@Validated`, JSR-303)
- Group related props
- Records work great

### 7. Profiles

**Define**:
```yaml
# application.yml — common
app:
  name: My App

---
spring:
  config:
    activate:
      on-profile: dev
app:
  api-url: http://localhost:8081

---
spring:
  config:
    activate:
      on-profile: prod
app:
  api-url: https://api.production.com
```

Hoặc files separate:
- `application.yml` (common)
- `application-dev.yml` (dev-specific)
- `application-prod.yml`
- `application-test.yml`

**Activate**:
```bash
java -jar app.jar --spring.profiles.active=dev,debug
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

```yaml
spring:
  profiles:
    active: dev
    include: 
      - logging
      - metrics
```

### 8. Profile-aware beans

```java
@Service
@Profile("dev")
public class MockEmailSender implements EmailSender {}

@Service
@Profile("prod")
public class SesEmailSender implements EmailSender {}

@Service
@Profile("!prod")  // not prod
public class DevTooling {}

@Service
@Profile({"dev", "staging"})  // either
public class TestDataLoader {}
```

### 9. Starters — what they do

`spring-boot-starter-web` = aggregate dependency:
- spring-web
- spring-webmvc
- spring-boot-starter-tomcat
- spring-boot-starter-json
- jackson, hibernate-validator, etc.

Common starters:
- `web` — REST API, MVC
- `webflux` — reactive web
- `data-jpa` — JPA + Hibernate
- `data-redis` — Redis
- `security` — Spring Security
- `actuator` — production monitoring
- `validation` — Bean Validation
- `mail` — JavaMail
- `quartz` — scheduling
- `oauth2-resource-server` / `oauth2-client`

### 10. Spring Boot 4 specifics

Mới so với Spring Boot 3:
- **Java 25 baseline** (Spring Boot 3.x: Java 17+)
- **Spring Framework 7** baseline
- **Jakarta EE 11** (was 10)
- **Hibernate 7** baseline
- **Virtual Threads** stable + default for async
- Cải tiến bean override rules — strict mặc định
- Property `spring.threads.virtual.enabled=true` work cả ở Tomcat embedded
- Banner removed by default (set `spring.main.banner-mode=console`)

---

## 🧪 Code-along (60 min)

### Setup project mới với nhiều starters

```bash
mkdir ~/dev/playground/day12 && cd $_

curl -sG https://start.spring.io/starter.zip \
  -d type=maven-project -d language=java -d bootVersion=4.0.5 \
  -d baseDir=spring-boot-fundamentals \
  -d groupId=vn.mentoring -d artifactId=spring-boot-fundamentals \
  -d packageName=vn.mentoring.fundamentals \
  -d javaVersion=25 \
  -d dependencies=web,actuator,validation,configuration-processor \
  -o app.zip
unzip app.zip && cd spring-boot-fundamentals
```

### Demo 1: ConfigurationProperties

```java
// src/main/java/vn/mentoring/fundamentals/config/AppProperties.java
package vn.mentoring.fundamentals.config;

import jakarta.validation.constraints.*;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

import java.util.List;

@ConfigurationProperties(prefix = "app")
@Validated
public record AppProperties(
    @NotBlank String name,
    @NotBlank String version,
    @NotNull Server server,
    @Size(min = 1) List<String> admins,
    FeatureFlags features
) {
    public record Server(
        @NotBlank String url,
        @Min(1) int timeout
    ) {}

    public record FeatureFlags(
        boolean newCheckout,
        boolean recommendations
    ) {}
}
```

```java
// Application.java
@SpringBootApplication
@ConfigurationPropertiesScan
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

```yaml
# src/main/resources/application.yml
spring:
  application:
    name: spring-boot-fundamentals
  profiles:
    active: dev

app:
  name: My App
  version: 1.0.0
  server:
    url: http://localhost:8080
    timeout: 5000
  admins:
    - alice@x.com
    - bob@x.com
  features:
    new-checkout: true
    recommendations: false

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,beans,configprops
```

```java
// Controller to expose
@RestController
@RequestMapping("/config")
public class ConfigController {
    private final AppProperties props;
    
    public ConfigController(AppProperties props) {
        this.props = props;
    }
    
    @GetMapping
    public AppProperties getConfig() {
        return props;
    }
}
```

Test:
```bash
./mvnw spring-boot:run
curl http://localhost:8080/config | jq
curl http://localhost:8080/actuator/configprops | jq
```

### Demo 2: Profiles

Tạo 3 files:

`application.yml` (common):
```yaml
app:
  name: My App
  version: 1.0.0
```

`application-dev.yml`:
```yaml
app:
  server:
    url: http://localhost:8080
logging:
  level:
    vn.mentoring: DEBUG
```

`application-prod.yml`:
```yaml
app:
  server:
    url: https://api.example.com
logging:
  level:
    vn.mentoring: INFO
    org.springframework: WARN
```

Profile-specific service:
```java
public interface FeatureService {
    String describeEnvironment();
}

@Service
@Profile("dev")
class DevFeatureService implements FeatureService {
    public String describeEnvironment() { return "Running in DEV mode 🔧"; }
}

@Service
@Profile("prod")
class ProdFeatureService implements FeatureService {
    public String describeEnvironment() { return "Running in PROD mode 🚀"; }
}
```

Test:
```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
./mvnw spring-boot:run -Dspring-boot.run.profiles=prod
```

### Demo 3: Auto-config inspection

```bash
./mvnw spring-boot:run --debug 2>&1 | head -200
# Hoặc xem báo cáo tại http://localhost:8080/actuator/conditions
curl http://localhost:8080/actuator/conditions | jq
```

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 12.1 — Multi-environment configuration

Tạo project với:
- `application.yml` — common
- `application-local.yml` — local dev (H2 in-memory)
- `application-staging.yml` — staging (PostgreSQL)
- `application-prod.yml` — production (PostgreSQL with read replicas)

Properties bao gồm:
- DB connection (URL, user, password)
- Logging level
- Cache TTL
- Feature flags

Verify mỗi profile load đúng. Use `${...}` placeholder + ENV defaults.

### Bài 12.2 — `@ConfigurationProperties` validation

Implement:
```java
@ConfigurationProperties(prefix = "mailer")
@Validated
public record MailerProps(
    @NotBlank @Pattern(regexp = "smtp.*") String host,
    @Min(1) @Max(65535) int port,
    @Email String from,
    @NotEmpty List<@NotBlank String> recipients,
    @DurationMin(seconds = 1) Duration timeout
) {}
```

Test:
- Bad config (e.g., `port: 99999`) → app fails to start with clear error
- Good config → loads OK
- Missing required → fails

### Bài 12.3 — Constructor binding với defaults

```java
@ConfigurationProperties(prefix = "cache")
public record CacheProps(
    String name,
    int maxSize,
    Duration ttl,
    boolean recordStats
) {
    public CacheProps {
        // Compact constructor cho defaults
        if (name == null) name = "default";
        if (maxSize == 0) maxSize = 100;
        if (ttl == null) ttl = Duration.ofMinutes(5);
    }
}
```

Test với various YAML inputs.

---

## 🟡 Bài tập trung bình (60 min)

### Bài 12.4 — Custom auto-configuration

Tạo 1 module riêng `audit-starter` mà:
- Có `AuditService` bean (logging audit events)
- Auto-config khi có property `app.audit.enabled=true`
- Cho phép override `AuditService` qua user-defined bean
- Tạo `META-INF/spring/...AutoConfiguration.imports` file

Trong module khác, depend on `audit-starter`, verify:
- Default: AuditService loaded khi enabled
- User bean overrides default
- Disabled khi `enabled=false`

### Bài 12.5 — Profile composition

Implement:
- Profile groups: `local-pg` = `local` + `postgres`
- Profile `local` configures common dev things
- Profile `postgres` configures DB
- Profile `mysql` alternative for DB

```yaml
spring:
  profiles:
    group:
      local-pg:
        - local
        - postgres
      local-mysql:
        - local
        - mysql
```

Run với `--spring.profiles.active=local-pg` → activate cả 2 profile.

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 12.6 — Build production-ready starter

Tạo `rate-limit-starter`:
- Auto-config RateLimiter bean
- AOP aspect `@RateLimit(requestsPerMinute = 100)` annotation
- Configurable backend: in-memory (default) or Redis (if `data-redis` on classpath)
- Conditional beans
- Properties: `app.rate-limit.enabled`, `app.rate-limit.default-rpm`
- Tests cho cả 2 backends
- README + sample usage

→ Đây là good foundation cho real reusable lib.

---

## 🤖 AI Pair Programming Task

**Task**: Configuration audit + improvement.

Lấy 1 Spring Boot project có `application.properties` cũ kiểu:
```properties
spring.datasource.url=jdbc:postgresql://localhost/mydb
spring.datasource.username=admin
spring.datasource.password=secret123
app.api.key=hardcoded-key
app.timeout=5000
```

Yêu cầu Claude Code:
```
> Audit config + improve:
> 
> 1. Convert .properties → application.yml (cleaner)
> 2. Identify secrets hardcoded → externalize to ENV vars với defaults
> 3. Convert all @Value usage → @ConfigurationProperties (find by grep)
> 4. Add validation
> 5. Split per profile (dev/staging/prod)
> 6. Document required ENV vars trong README
> 
> Plan-first.
```

Critique:
```
> Review:
> 1. Có secret nào còn hardcoded không?
> 2. Validation có cover edge cases?
> 3. Profile separation logical?
> 4. ENV var naming convention OK (UPPER_SNAKE_CASE)?
```

---

## ✅ Self-check

- [ ] Hiểu auto-configuration mechanism
- [ ] Property sources priority order
- [ ] `@ConfigurationProperties` với records + validation
- [ ] Profiles activation (multiple ways)
- [ ] Profile-aware beans
- [ ] Starter dependencies + custom starter
- [ ] Spring Boot 4 specifics

---

## 📎 References
- [Spring Boot - Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot - Auto-configuration](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html)
- [Spring Boot 4 What's New](https://github.com/spring-projects/spring-boot/wiki)
- [Spring Boot Configuration Processor](https://docs.spring.io/spring-boot/reference/specification/configuration-metadata/index.html)

## 📝 Daily Journal
1. `@Value` vs `@ConfigurationProperties` — bạn dùng cái nào nhiều hơn? Tại sao?
2. Config nào cũng nên externalize, config nào nên hardcode?
3. Trace 1 auto-config (e.g., DataSourceAutoConfiguration) — có gì bất ngờ?

---
**Tomorrow**: Day 13 — REST API basics + DTOs.
