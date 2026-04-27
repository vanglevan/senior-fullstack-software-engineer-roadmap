# Day 46 — Caching (Redis) & Rate Limiting

## 🎯 Mục tiêu hôm nay

- Master `@Cacheable`, `@CacheEvict`, `@CachePut` với Spring Cache
- Redis as cache backend + serialization gotchas
- Cache patterns: cache-aside, read-through, write-behind
- Cache invalidation strategies (TTL vs event-based)
- Rate limiting với Bucket4j + Redis (production-grade)
- Idempotency key pattern

**Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### Caching philosophy

> *"There are only two hard things in Computer Science: cache invalidation and naming things."* — Phil Karlton

**Câu hỏi trước khi cache**:
1. Data này đọc nhiều hay ghi nhiều? (read-heavy → cache có lợi)
2. Bao lâu staleness chấp nhận được? (TTL)
3. Khi update DB, cache invalidate thế nào?
4. Cache miss có acceptable latency không?

**Cache levels**:
| Level | Latency | Use case |
|---|---|---|
| L1 — In-process (Caffeine) | < 1µs | Hot data, single instance |
| L2 — Distributed (Redis) | 1-5ms | Cross-instance share |
| L3 — CDN | varies | Static content |

### Cache patterns

```
[Cache-aside (most common)]
read:  app → check cache → miss → DB → fill cache → return
write: app → write DB → evict cache

[Read-through]
read:  app → cache → cache calls DB on miss

[Write-through]
write: app → cache → cache writes DB synchronously

[Write-behind]
write: app → cache → DB written async (risk losing data on crash)
```

---

## 🧪 Code-along: Spring Cache + Redis (90 min)

### 1. Setup

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

```yaml
spring:
  data.redis:
    host: localhost
    port: 6379
  cache:
    type: redis
    redis:
      time-to-live: 10m
      key-prefix: "taskflow:"
      use-key-prefix: true
      cache-null-values: false
```

### 2. Config với JSON serializer

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {
        var mapper = JsonMapper.builder()
            .addModule(new JavaTimeModule())
            .activateDefaultTyping(LaissezFaireSubTypeValidator.instance,
                ObjectMapper.DefaultTyping.NON_FINAL)
            .build();

        return RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer(mapper)));
    }

    // Per-cache TTL override
    @Bean
    public RedisCacheManagerBuilderCustomizer customizer() {
        return builder -> builder
            .withCacheConfiguration("users",
                RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofHours(1)))
            .withCacheConfiguration("tasks-hot",
                RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofSeconds(30)));
    }
}
```

### 3. Service với annotations

```java
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository repo;

    @Cacheable(value = "users", key = "#id", unless = "#result == null")
    public User findById(UUID id) {
        return repo.findById(id).orElse(null);
    }

    @CachePut(value = "users", key = "#user.id")
    public User update(User user) {
        return repo.save(user);
    }

    @CacheEvict(value = "users", key = "#id")
    public void delete(UUID id) {
        repo.deleteById(id);
    }

    @CacheEvict(value = "users", allEntries = true)
    @Scheduled(fixedRate = 24 * 60 * 60 * 1000) // 1 day
    public void clearAllDaily() {}

    @Caching(evict = {
        @CacheEvict(value = "users", key = "#user.id"),
        @CacheEvict(value = "users-by-email", key = "#user.email")
    })
    public void evictMultiple(User user) {}
}
```

**⚠️ Gotchas**:
- `@Cacheable` chỉ áp dụng khi method gọi từ **bên ngoài bean** (proxy). Self-invocation không trigger cache!
- `@Cacheable` mặc định cache cả `null` → dùng `unless` để skip
- Key generation mặc định dùng `SimpleKey` → KHÔNG phù hợp object phức tạp, set custom

### 4. Cache stampede prevention với @Cacheable + sync

```java
@Cacheable(value = "expensive", key = "#id", sync = true)
public Report computeExpensiveReport(UUID id) {
    // Khi cache miss + nhiều request đồng thời, chỉ 1 thread compute
    // Các thread khác đợi → giảm load DB
    return expensiveComputation(id);
}
```

### 5. Manual Redis usage (khi @Cacheable không đủ)

```java
@Service
@RequiredArgsConstructor
public class LeaderboardService {

    private final StringRedisTemplate redis;

    public void recordScore(UUID userId, double score) {
        redis.opsForZSet().add("leaderboard:weekly", userId.toString(), score);
        redis.expire("leaderboard:weekly", Duration.ofDays(7));
    }

    public List<LeaderboardEntry> top(int n) {
        var set = redis.opsForZSet().reverseRangeWithScores("leaderboard:weekly", 0, n - 1);
        return set.stream()
            .map(t -> new LeaderboardEntry(UUID.fromString(t.getValue()), t.getScore()))
            .toList();
    }
}
```

---

## 🧪 Code-along: Rate Limiting (60 min)

### Bucket4j (token bucket algorithm)

```xml
<dependency>
  <groupId>com.bucket4j</groupId>
  <artifactId>bucket4j-redis</artifactId>
  <version>8.10.1</version>
</dependency>
```

### Filter implementation

```java
@Component
@RequiredArgsConstructor
public class RateLimitFilter extends OncePerRequestFilter {

    private final ProxyManager<String> bucketManager;

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                     FilterChain chain) throws IOException, ServletException {

        String key = resolveKey(req);
        var bucket = bucketManager.builder()
            .build(key, () -> BucketConfiguration.builder()
                .addLimit(limit -> limit.capacity(100).refillIntervally(100, Duration.ofMinutes(1)))
                .build());

        var probe = bucket.tryConsumeAndReturnRemaining(1);

        if (probe.isConsumed()) {
            res.setHeader("X-RateLimit-Remaining", String.valueOf(probe.getRemainingTokens()));
            chain.doFilter(req, res);
        } else {
            res.setStatus(429);
            res.setHeader("Retry-After",
                String.valueOf(Duration.ofNanos(probe.getNanosToWaitForRefill()).toSeconds()));
            res.setContentType("application/problem+json");
            res.getWriter().write("""
                {"type":"https://taskflow/errors/rate-limit",
                 "title":"Too Many Requests",
                 "status":429}
            """);
        }
    }

    private String resolveKey(HttpServletRequest req) {
        // Authenticated user → user ID; anonymous → IP
        var auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth != null && auth.isAuthenticated() && auth.getPrincipal() instanceof Jwt jwt) {
            return "rl:user:" + jwt.getSubject();
        }
        return "rl:ip:" + req.getRemoteAddr();
    }
}
```

### Tiered limits

```java
private BucketConfiguration configFor(HttpServletRequest req) {
    if (req.getRequestURI().startsWith("/api/auth/login")) {
        // Login: 5 lần / 15 phút (chống brute-force)
        return BucketConfiguration.builder()
            .addLimit(l -> l.capacity(5).refillIntervally(5, Duration.ofMinutes(15)))
            .build();
    }
    if (req.getRequestURI().startsWith("/api/uploads")) {
        // Upload: 20/phút
        return BucketConfiguration.builder()
            .addLimit(l -> l.capacity(20).refillIntervally(20, Duration.ofMinutes(1)))
            .build();
    }
    // Default
    return BucketConfiguration.builder()
        .addLimit(l -> l.capacity(100).refillIntervally(100, Duration.ofMinutes(1)))
        .build();
}
```

---

## 🧪 Idempotency key pattern (45 min)

Cho POST quan trọng (create payment, create order), client gửi `Idempotency-Key` header. Server lưu key + response trong Redis với TTL 24h. Lần thứ 2 với cùng key → trả response cũ.

```java
@Aspect
@Component
@RequiredArgsConstructor
public class IdempotencyAspect {

    private final StringRedisTemplate redis;
    private final ObjectMapper json;

    @Around("@annotation(idempotent)")
    public Object around(ProceedingJoinPoint pjp, Idempotent idempotent) throws Throwable {
        var attrs = (ServletRequestAttributes) RequestContextHolder.currentRequestAttributes();
        var req = attrs.getRequest();
        String key = req.getHeader("Idempotency-Key");
        if (key == null) return pjp.proceed();

        String cacheKey = "idem:" + key;
        String cached = redis.opsForValue().get(cacheKey);
        if (cached != null) {
            return json.readValue(cached, ((MethodSignature) pjp.getSignature()).getReturnType());
        }

        Object result = pjp.proceed();
        redis.opsForValue().set(cacheKey, json.writeValueAsString(result), Duration.ofHours(24));
        return result;
    }
}

@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME)
public @interface Idempotent {}

// Usage
@PostMapping("/orders")
@Idempotent
public OrderResponse create(...) { ... }
```

---

## 🟢 Bài tập cơ bản (45 min)

1. Thêm `@Cacheable` cho `findByEmail` trong UserService → đo latency với JMeter (100 req/s, đo p95).
2. Test cache eviction: update user → verify cache invalidated bằng `redis-cli KEYS "taskflow:users::*"`
3. Verify `sync = true` chống cache stampede: 100 concurrent miss → chỉ 1 hit DB (xem log).

## 🟡 Bài tập trung bình (75 min)

**Two-tier cache (Caffeine + Redis)**:
- L1 Caffeine in-memory (1000 entries, 1 min TTL)
- L2 Redis (10 min TTL)
- Read: L1 → L2 → DB
- Invalidation: publish event lên Redis pub/sub → các node khác clear L1

```java
@Bean
public CacheManager cacheManager() {
    var caffeine = new CaffeineCacheManager();
    caffeine.setCaffeine(Caffeine.newBuilder()
        .maximumSize(1000).expireAfterWrite(Duration.ofMinutes(1)));
    var redis = RedisCacheManager.builder(connectionFactory).build();
    return new CompositeCacheManager(caffeine, redis);
}
```

## 🔴 Bài tập nâng cao (90 min)

**Production-grade rate limiter** với:
- 3 tier: anonymous IP (60/min), authenticated user (1000/min), API key premium (10000/min)
- Sliding window thay vì fixed window
- Distributed (Redis-backed) → 4 instances share state
- Custom 429 response với `Retry-After` chính xác và `X-RateLimit-*` headers
- Whitelist cho `/api/health`, `/api/metrics`

Chạy load test với `wrk -t4 -c100 -d30s` và xác nhận giới hạn enforced đúng.

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt critique-loop**:
> "Đây là implementation của UserService với cache. Critique nó từ góc nhìn:
> 1. Race conditions
> 2. Cache key collisions
> 3. Stale data scenarios
> 4. Memory pressure
> 5. Observability (làm sao biết hit rate?)
>
> Cho mỗi vấn đề, đề xuất fix cụ thể. Đừng chỉ nói chung chung."

Sau khi nhận critique, tự fix 3 vấn đề đầu tiên rồi yêu cầu Claude review lại.

---

## ✅ Self-check

- [ ] Hiểu khi nào dùng `@Cacheable` vs manual `RedisTemplate`
- [ ] Phân biệt được cache-aside, read-through, write-behind
- [ ] Có thể vẽ diagram cache stampede và giải thích cách `sync = true` fix
- [ ] Implement được rate limiter distributed (Redis)
- [ ] Hiểu trade-off TTL ngắn vs dài

## 📎 References

- [Spring Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Bucket4j Documentation](https://bucket4j.com/)
- [Redis as Cache — Best Practices](https://redis.io/docs/manual/clients-guide/)
- [Stripe Idempotency Engineering Blog](https://stripe.com/blog/idempotency)

## 📝 Daily journal

> Cache invalidation luôn là vấn đề khó. Mô tả 1 production bug có thể xảy ra do cache stale, và cách bạn sẽ debug nó (logs nào, metrics nào, làm sao reproduce).
