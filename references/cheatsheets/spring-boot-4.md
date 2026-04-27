# 🍃 Spring Boot 4 Cheatsheet

> Quick reference cho Spring Boot 4.0.x (Spring Framework 7, Spring Security 7, Hibernate 7).

---

## 1. Project bootstrap

```bash
# Spring Initializr
curl https://start.spring.io/starter.zip \
  -d type=maven-project \
  -d language=java \
  -d bootVersion=4.0.5 \
  -d javaVersion=25 \
  -d groupId=com.example \
  -d artifactId=demo \
  -d dependencies=web,data-jpa,security,validation,actuator,postgresql,flyway \
  -o demo.zip
unzip demo.zip
```

Hoặc dùng `start.spring.io` web UI.

---

## 2. Application structure

```
src/main/java/com/example/demo/
├── DemoApplication.java          // @SpringBootApplication
├── config/                       // @Configuration classes
│   ├── SecurityConfig.java
│   ├── WebConfig.java
│   └── JpaConfig.java
├── domain/                       // entities + value objects
├── repository/                   // Spring Data interfaces
├── service/                      // business logic
├── api/                          // controllers + DTO
│   ├── controller/
│   ├── dto/
│   └── mapper/                   // MapStruct
└── infra/                        // external integrations
```

---

## 3. Bean & Dependency Injection

```java
@Service
public class UserService {
    private final UserRepository repo;
    private final EmailSender email;

    // Constructor injection (no @Autowired needed when single ctor)
    public UserService(UserRepository repo, EmailSender email) {
        this.repo = repo;
        this.email = email;
    }
}

// Configuration class
@Configuration
public class AppConfig {
    @Bean
    public Clock clock() { return Clock.systemUTC(); }

    @Bean
    @ConditionalOnProperty(name = "feature.x", havingValue = "true")
    public XService xService() { return new XServiceImpl(); }
}

// Bean scopes
@Service @Scope("singleton")  // default
@Service @Scope("prototype")  // new instance per injection
@Service @Scope(value = WebApplicationContext.SCOPE_REQUEST)

// Properties
@ConfigurationProperties(prefix = "app.mail")
public record MailProps(String host, int port, String user, String pass) {}
// In application.yml:
// app.mail.host: smtp.example.com
```

---

## 4. application.yml essentials

```yaml
spring:
  application:
    name: my-service
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: ${DB_USER}
    password: ${DB_PASS}
    hikari:
      maximum-pool-size: 20
  jpa:
    hibernate:
      ddl-auto: validate           # never `update` in prod!
    properties:
      hibernate:
        format_sql: true
        jdbc.batch_size: 50
  flyway:
    enabled: true
    locations: classpath:db/migration
  threads:
    virtual:
      enabled: true                # virtual threads in Boot 4
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com

server:
  port: 8080
  shutdown: graceful
  forward-headers-strategy: framework

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  metrics:
    tags:
      application: ${spring.application.name}

logging:
  level:
    root: INFO
    com.example: DEBUG
    org.hibernate.SQL: DEBUG
    org.hibernate.orm.jdbc.bind: TRACE   # show SQL params
```

---

## 5. REST Controller

```java
@RestController
@RequestMapping("/api/v1/users")
@RequiredArgsConstructor
public class UserController {
    private final UserService service;

    @GetMapping
    public Page<UserDto> list(
            @RequestParam(required = false) String q,
            @PageableDefault(size = 20) Pageable pageable) {
        return service.search(q, pageable);
    }

    @GetMapping("/{id}")
    public UserDto get(@PathVariable UUID id) {
        return service.get(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ResponseEntity<UserDto> create(@Valid @RequestBody CreateUserReq req) {
        var created = service.create(req);
        return ResponseEntity
            .created(URI.create("/api/v1/users/" + created.id()))
            .body(created);
    }

    @PutMapping("/{id}")
    public UserDto update(@PathVariable UUID id, @Valid @RequestBody UpdateUserReq req) {
        return service.update(id, req);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable UUID id) {
        service.delete(id);
    }
}
```

---

## 6. Validation (Bean Validation 3.0)

```java
public record CreateUserReq(
    @NotBlank @Size(max = 100) String name,
    @NotBlank @Email String email,
    @NotNull @Min(18) Integer age,
    @Pattern(regexp = "^\\+?[0-9]{9,15}$") String phone,
    @Valid Address address
) {}

public record Address(
    @NotBlank String street,
    @NotBlank String city
) {}

// Custom annotation
@Target(FIELD)
@Retention(RUNTIME)
@Constraint(validatedBy = StrongPasswordValidator.class)
public @interface StrongPassword {
    String message() default "Password too weak";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Trigger
@PostMapping
public void create(@Valid @RequestBody CreateUserReq req) { }
```

---

## 7. Exception handling (RFC 7807)

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail notFound(ResourceNotFoundException ex) {
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Resource Not Found");
        pd.setProperty("resourceId", ex.getId());
        return pd;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail validation(MethodArgumentNotValidException ex) {
        var errors = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(FieldError::getField, FieldError::getDefaultMessage));
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, "Validation failed");
        pd.setProperty("errors", errors);
        return pd;
    }
}
```

---

## 8. Spring Data JPA

```java
@Entity
@Table(name = "users")
public class User {
    @Id @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false, unique = true, length = 255)
    private String email;

    @Enumerated(EnumType.STRING)
    private Role role;

    @CreatedDate
    private Instant createdAt;
    @LastModifiedDate
    private Instant updatedAt;
    @Version
    private long version;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Task> tasks = new ArrayList<>();
    // … getters/setters or use Lombok's @Getter @Setter
}

// Repository
public interface UserRepository extends JpaRepository<User, UUID> {

    Optional<User> findByEmailIgnoreCase(String email);
    List<User> findByRoleAndEnabledTrue(Role role);
    boolean existsByEmail(String email);

    @Query("select u from User u where u.email = :email")
    Optional<User> findOneByEmail(@Param("email") String email);

    @Modifying
    @Query("update User u set u.lastLoginAt = :now where u.id = :id")
    int updateLastLogin(@Param("id") UUID id, @Param("now") Instant now);

    // Projection
    interface UserSummary {
        UUID getId();
        String getName();
    }
    List<UserSummary> findByRole(Role role);
}

// Pageable / Sort
Page<User> page = repo.findAll(PageRequest.of(0, 20, Sort.by("createdAt").descending()));

// Specifications (dynamic queries)
public static Specification<User> withRole(Role r) {
    return (root, q, cb) -> r == null ? null : cb.equal(root.get("role"), r);
}
```

---

## 9. Transactions

```java
@Service
@Transactional(readOnly = true)        // default for class
public class UserService {

    @Transactional                      // overrides — read-write
    public User create(CreateUserReq req) {
        // ...
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void audit(...) { }

    @Transactional(rollbackFor = Exception.class)
    public void risky() { }              // rollback on checked too
}
```

> **Rule**: `@Transactional` ở **service**, không ở controller.
> **Pitfall**: self-invocation không trigger transaction proxy. Tách method ra class khác.

---

## 10. Spring Security 7 (JWT example)

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity     // for @PreAuthorize on methods
public class SecurityConfig {

    @Bean
    public SecurityFilterChain chain(HttpSecurity http, JwtFilter jwtFilter) throws Exception {
        return http
            .csrf(c -> c.disable())                                  // stateless API
            .cors(c -> c.configurationSource(corsConfig()))
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .requestMatchers("/api/auth/**", "/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .exceptionHandling(e -> e
                .authenticationEntryPoint((req, res, ex) -> res.sendError(401))
                .accessDeniedHandler((req, res, ex) -> res.sendError(403))
            )
            .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }

    @Bean
    public AuthenticationManager authManager(AuthenticationConfiguration cfg) throws Exception {
        return cfg.getAuthenticationManager();
    }
}

// Method-level
@PreAuthorize("hasRole('ADMIN')")
public void adminOnly() {}

@PreAuthorize("#userId == authentication.principal.id or hasRole('ADMIN')")
public User get(UUID userId) {}
```

---

## 11. Testing

```java
// Unit test (no Spring context)
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock UserRepository repo;
    @InjectMocks UserService service;

    @Test
    void shouldCreateUser() {
        when(repo.existsByEmail("a@x.com")).thenReturn(false);
        when(repo.save(any())).thenAnswer(i -> i.getArgument(0));

        var result = service.create(new CreateUserReq("Alice", "a@x.com"));

        assertThat(result.email()).isEqualTo("a@x.com");
        verify(repo).save(any(User.class));
    }
}

// Slice test — only web layer
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mvc;
    @MockBean UserService service;

    @Test
    void shouldReturn404() throws Exception {
        when(service.get(any())).thenThrow(new ResourceNotFoundException("x"));
        mvc.perform(get("/api/v1/users/{id}", UUID.randomUUID()))
           .andExpect(status().isNotFound());
    }
}

// Integration test — full context + real DB
@SpringBootTest
@AutoConfigureMockMvc
@Testcontainers
class UserControllerIT {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", postgres::getJdbcUrl);
        r.add("spring.datasource.username", postgres::getUsername);
        r.add("spring.datasource.password", postgres::getPassword);
    }
    // ...
}

// @DataJpaTest — only JPA slice
@DataJpaTest
class UserRepositoryTest {
    @Autowired UserRepository repo;
    @Test
    void shouldFindByEmail() {
        repo.save(new User("a@x.com"));
        assertThat(repo.findByEmail("a@x.com")).isPresent();
    }
}
```

---

## 12. Profiles & config

```java
@Profile("dev")
@Component
public class DevDataSeeder { }

@Profile("!prod")
@Component
public class DebugLogger { }

// Profile-specific config files
// application.yml          (default)
// application-dev.yml
// application-prod.yml
// application-test.yml

// Activate
// SPRING_PROFILES_ACTIVE=prod ./mvnw spring-boot:run
// java -jar app.jar --spring.profiles.active=prod
```

---

## 13. Caching

```java
@EnableCaching
@Configuration
public class CacheConfig {
    @Bean
    public CacheManager cacheManager() {
        return new CaffeineCacheManager("users", "products");
    }
}

@Service
public class UserService {
    @Cacheable("users")
    public User get(UUID id) { /* hits cache */ }

    @CacheEvict(value = "users", key = "#user.id")
    public void update(User user) { }

    @CacheEvict(value = "users", allEntries = true)
    public void clearAll() { }
}
```

For Redis: add `spring-boot-starter-data-redis` and `spring.cache.type=redis`.

---

## 14. Observability (Actuator + Micrometer)

```yaml
management:
  endpoints.web.exposure.include: "*"
  endpoint.health.show-details: always
  metrics.distribution.percentiles-histogram.http.server.requests: true
  tracing.sampling.probability: 1.0
```

Endpoints:
- `/actuator/health`
- `/actuator/info`
- `/actuator/metrics`
- `/actuator/prometheus`
- `/actuator/loggers` — change log level at runtime
- `/actuator/threaddump`
- `/actuator/heapdump`

```java
// Custom metric
@Service
public class OrderService {
    private final Counter orders;
    public OrderService(MeterRegistry reg) {
        this.orders = reg.counter("orders.created");
    }
    public void place() {
        // ...
        orders.increment();
    }
}
```

---

## 15. Async & Scheduling

```java
@Configuration
@EnableAsync
@EnableScheduling
public class AsyncConfig { }

@Service
public class ReportService {
    @Async
    public CompletableFuture<Report> generate() {
        // runs in background
    }

    @Scheduled(cron = "0 0 2 * * *")     // every day at 2am
    public void cleanup() { }

    @Scheduled(fixedDelay = 60_000)       // every 1 min after previous finishes
    public void poll() { }
}
```

> Boot 4 + virtual threads: async tasks chạy trên virtual thread → cheap.

---

## 16. WebClient (reactive HTTP)

```java
@Bean
public WebClient webClient(WebClient.Builder b) {
    return b.baseUrl("https://api.example.com")
            .defaultHeader("X-API-Key", apiKey)
            .build();
}

// Use
User u = webClient.get()
    .uri("/users/{id}", id)
    .retrieve()
    .bodyToMono(User.class)
    .block();                     // sync — fine on virtual thread
```

---

## 17. Useful annotations cheatsheet

| Annotation | Where | Purpose |
|---|---|---|
| `@SpringBootApplication` | Main | `@Configuration + @EnableAutoConfig + @ComponentScan` |
| `@Component, @Service, @Repository, @Controller` | Class | Stereotype |
| `@Configuration` | Class | Defines beans via `@Bean` |
| `@Bean` | Method | Registers return as bean |
| `@Autowired` | Field/setter | DI (constructor injection preferred) |
| `@Qualifier` | Param | Pick specific bean |
| `@Primary` | Bean | Default if multiple candidates |
| `@Value("${prop}")` | Field | Inject property |
| `@ConfigurationProperties` | Class | Bind props to record/POJO |
| `@Profile` | Class/method | Active profile filter |
| `@Conditional...` | Bean | Conditional registration |
| `@Transactional` | Class/method | TX boundary |
| `@RestController` | Class | `@Controller + @ResponseBody` |
| `@RequestMapping`, `@GetMapping`, ... | Class/method | HTTP routes |
| `@RequestBody`, `@PathVariable`, `@RequestParam` | Param | Bind input |
| `@Valid`, `@Validated` | Param/class | Trigger validation |
| `@ExceptionHandler`, `@RestControllerAdvice` | Method/class | Global error handling |
| `@PreAuthorize`, `@Secured` | Method | Method-level security |

---

## 18. Common pitfalls

❌ `ddl-auto: update` in prod → schema drift. Use Flyway.
❌ `@Transactional` on private method → no proxy → no TX.
❌ Self-invocation: `this.someTransactionalMethod()` → not transactional.
❌ Returning `Optional` from controller → JSON body `{}` instead of 404.
❌ Lazy field accessed outside session → `LazyInitializationException`. Fetch eagerly or use DTO query.
❌ `@PathVariable` mismatch with URL → 404 mysterious.
❌ Forget `consumes = "application/json"` for non-JSON endpoints.

---

## 19. Quick troubleshoot

| Symptom | Likely cause |
|---|---|
| `Failed to determine a suitable driver class` | datasource URL/driver missing |
| `LazyInitializationException` | EntityManager closed, fetch eagerly or use DTO |
| `MultipleBagFetchException` | 2+ `@OneToMany` fetched at once → use `@OrderColumn` or split queries |
| `JpaSystemException: identifier of an instance was altered` | Don't change PK! |
| `Circular dependency` | A → B → A. Re-architect or use `@Lazy` |
| `403 Forbidden` after login | `@PreAuthorize` mismatch role / missing `ROLE_` prefix |

---

> 📚 [Spring Boot 4 reference](https://docs.spring.io/spring-boot/) | [Spring Security 7](https://docs.spring.io/spring-security/reference/) | [Hibernate 7](https://hibernate.org/orm/documentation/7.0/)
