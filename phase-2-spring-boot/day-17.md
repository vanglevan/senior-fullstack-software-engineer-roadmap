# Day 17 — Flyway Migrations + Profiles + Externalized Configuration

> 🎯 **Mục tiêu**: Quản lý DB schema versioned, config theo env (dev/staging/prod), inject secrets an toàn.

⏱️ **Time budget**: 5 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Tại sao schema migration?

- DB schema = source of truth, phải versioned cùng code
- Avoid `ddl-auto=update` (chỉ dùng dev local). KHÔNG bao giờ trên prod.
- Tools: **Flyway** (SQL-first, recommended), **Liquibase** (XML/YAML/JSON DSL)

### 2. Flyway naming convention

```
src/main/resources/db/migration/
├── V1__create_users_table.sql
├── V2__add_email_index.sql
├── V3.1__add_orders_table.sql
├── V3.2__add_order_items.sql
├── R__create_views.sql           ← repeatable (re-runs khi checksum đổi)
├── U1__rollback_users.sql        ← undo (Flyway Teams)
└── B3__baseline.sql              ← baseline existing DB
```

- `V` = versioned, run once, in order
- `R` = repeatable, re-run when content changes
- `U` = undo (paid feature)

### 3. Profiles

```yaml
# application.yml — common
spring:
  application:
    name: my-app
  jpa:
    open-in-view: false  # ALWAYS disable

---
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:postgresql://localhost:5432/myapp
    username: postgres
    password: postgres

---
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
```

Activate: `--spring.profiles.active=prod` hoặc env `SPRING_PROFILES_ACTIVE=prod`.

### 4. Type-safe config với `@ConfigurationProperties`

```java
@ConfigurationProperties(prefix = "app.security")
@Validated
public record SecurityProperties(
    @NotBlank String jwtSecret,
    @Positive int jwtExpiryMinutes,
    @NotEmpty List<String> corsAllowedOrigins,
    Cors cors
) {
    public record Cors(
        boolean allowCredentials,
        @NotEmpty List<String> allowedMethods
    ) {}
}

// Enable
@SpringBootApplication
@EnableConfigurationProperties(SecurityProperties.class)
public class Application { ... }

// Inject
@Service
@RequiredArgsConstructor
public class JwtService {
    private final SecurityProperties props;
    public String generate(...) {
        // use props.jwtSecret(), props.jwtExpiryMinutes()
    }
}
```

```yaml
app:
  security:
    jwt-secret: ${JWT_SECRET}
    jwt-expiry-minutes: 60
    cors-allowed-origins:
      - http://localhost:4200
      - https://app.example.com
    cors:
      allow-credentials: true
      allowed-methods: [GET, POST, PUT, DELETE]
```

### 5. Secrets management — tránh leak

- ❌ Commit secret vào `application.yml`
- ❌ Hardcode trong code
- ✅ Env vars: `${DB_PASSWORD}`
- ✅ Spring Cloud Config Server
- ✅ Vault: HashiCorp, AWS Secrets Manager, Azure Key Vault
- ✅ K8s Secrets (mount as env or file)

---

## 🧪 Code-along (90 min)

### Step 1: Setup Flyway

`pom.xml`:
```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

`application.yml`:
```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
    validate-on-migrate: true
  jpa:
    hibernate:
      ddl-auto: validate  # validate, KHÔNG generate
```

### Step 2: First migration

`V1__create_users_table.sql`:
```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at DESC);
```

`V2__create_posts_table.sql`:
```sql
CREATE TABLE posts (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    author_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    published_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_posts_author ON posts(author_id);
CREATE INDEX idx_posts_published ON posts(published, published_at DESC);
```

### Step 3: Migration tooling

```bash
# Maven
./mvnw flyway:info       # show pending
./mvnw flyway:migrate    # apply
./mvnw flyway:validate   # check
./mvnw flyway:repair     # fix checksum mismatch
```

### Step 4: Profile-specific config

```
application.yml          ← common
application-dev.yml      ← dev override
application-test.yml     ← test (Testcontainers)
application-prod.yml     ← prod (env vars only)
```

`application-prod.yml`:
```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT:5432}/${DB_NAME}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5

logging:
  level:
    root: INFO
    com.example: INFO
    org.hibernate.SQL: WARN

server:
  compression:
    enabled: true
  http2:
    enabled: true
```

### Step 5: Conditional beans

```java
@Configuration
@Profile("!prod")
public class DevDataInitializer {
    @Bean
    CommandLineRunner seed(UserRepository repo) {
        return args -> {
            if (repo.count() == 0) {
                repo.save(new User("admin@local", "...", "Admin"));
            }
        };
    }
}

// Hoặc
@Bean
@ConditionalOnProperty(name = "app.feature.audit", havingValue = "true")
public AuditLogger auditLogger() { ... }
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **3 migrations**: `V1` users, `V2` add column `phone`, `V3` add `posts` table với FK.
2. **`@ConfigurationProperties`** cho `app.email` (`host`, `port`, `username`, `password`, `from`).
3. **Profiles**: `dev` (verbose logs, H2 in-memory), `prod` (PostgreSQL, INFO logs).

## 🟡 Bài tập trung bình (60 min)

**Migration zero-downtime cho production**:
Scenario: rename column `users.full_name` → `users.display_name`.
- Plan: V10 add column → V11 backfill → deploy app version 2 → V12 drop old column → deploy v3
- Implement V10, V11 (UPDATE batch), V12. Test rollback strategy.

## 🔴 Bài tập nâng cao (90 min)

**Multi-tenancy với schema-per-tenant**:
- 1 DB, mỗi tenant = 1 schema
- Flyway run migrations cho từng schema
- `TenantInterceptor` set `current_schema` per request
- Use `MultiTenantConnectionProvider` Hibernate
- Test với 2 tenants cùng tồn tại data riêng biệt

---

## 🤖 AI Pair Programming Task

> **Prompt**: "I have these existing tables: [paste DDL]. Generate Flyway migration scripts for:
> 1. Add `email_verified` column to `users` (boolean, default false, NOT NULL)
> 2. Create `email_verification_tokens` table (id, user_id FK, token unique, expires_at, used boolean)
> 3. Add composite index on (user_id, used, expires_at)
>
> Follow naming `V{n}__{description}.sql`, ensure compatibility with rolling deploy (no breaking changes, backfill safely). For each, explain the order matters and which migrations are 'safe' vs 'requires deploy coordination'."

Đánh giá AI có hiểu zero-downtime constraints không.

---

## ✅ Self-check

- [ ] Disable `ddl-auto=update`, dùng Flyway
- [ ] Migration naming convention
- [ ] Set `ddl-auto=validate` để confirm entity match schema
- [ ] Multiple profiles: dev/test/prod
- [ ] `@ConfigurationProperties` type-safe + validated
- [ ] Secrets qua env vars, không commit
- [ ] `@Profile`, `@ConditionalOnProperty`

## 📎 References

- Flyway Docs: https://documentation.red-gate.com/fd
- Spring Boot Profiles: https://docs.spring.io/spring-boot/reference/features/profiles.html
- 12-Factor Config: https://12factor.net/config

## 📝 Journal prompt

"Project cũ migration thế nào? Có dùng `ddl-auto=update` không? Nếu chuyển sang Flyway, plan cho các table existing thế nào (baseline)?"
