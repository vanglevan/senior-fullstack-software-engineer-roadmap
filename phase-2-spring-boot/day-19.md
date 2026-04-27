# Day 19 — Integration Testing với Testcontainers

> 🎯 **Mục tiêu**: Test full-stack thật (DB, HTTP, queue) bằng Docker containers ephemeral. Không mock được nữa.

⏱️ **Time budget**: 6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Tại sao Testcontainers?

❌ Approaches cũ:
- **H2 in-memory**: SQL dialect khác PostgreSQL → bug ẩn
- **Shared dev DB**: tests interfere với nhau, slow
- **Mock DB layer**: không test JPQL/native queries thật

✅ **Testcontainers**:
- Spin up real container per test class / test suite
- Cleanup tự động sau test
- Reusable mode để tăng tốc local dev
- Hỗ trợ PostgreSQL, MySQL, Redis, Kafka, RabbitMQ, MongoDB, Elasticsearch...

### 2. Spring Boot 3.1+ integration

`spring-boot-testcontainers` cung cấp `@ServiceConnection` — auto-config datasource từ container.

```java
@SpringBootTest
@Testcontainers
class IntegrationTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine");

    @Test
    void test() { ... }
}
```

Spring Boot auto-detect, set `spring.datasource.*` từ container — **zero config**.

### 3. Test slices

| Annotation | Loads | Use for |
|---|---|---|
| `@SpringBootTest` | Full context | Integration end-to-end |
| `@WebMvcTest(UserController.class)` | MVC layer only | Controller tests |
| `@DataJpaTest` | JPA repositories | Repo + entity tests |
| `@JsonTest` | Jackson | Serialization tests |
| `@RestClientTest` | RestClient/RestTemplate | External HTTP tests |

### 4. `@MockMvc` vs `TestRestTemplate` vs `WebTestClient`

```java
// MockMvc — không qua HTTP, fake requests
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mockMvc;
    @MockitoBean UserService userService;

    @Test
    void getUser() throws Exception {
        when(userService.findById(1L)).thenReturn(new UserDto(1L, "a@x.com"));
        mockMvc.perform(get("/users/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.email").value("a@x.com"));
    }
}

// TestRestTemplate — real HTTP, full server
@SpringBootTest(webEnvironment = RANDOM_PORT)
class UserApiTest {
    @Autowired TestRestTemplate restTemplate;
    @Test void test() {
        var resp = restTemplate.getForEntity("/users/1", UserDto.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.OK);
    }
}

// WebTestClient (reactive, but works for MVC too) — modern, fluent
@SpringBootTest(webEnvironment = RANDOM_PORT)
@AutoConfigureWebTestClient
class UserWebTest {
    @Autowired WebTestClient client;
    @Test void test() {
        client.get().uri("/users/1")
            .exchange()
            .expectStatus().isOk()
            .expectBody().jsonPath("$.email").isEqualTo("a@x.com");
    }
}
```

⚠️ Spring Boot 3.4+ ưu tiên `@MockitoBean` thay cho deprecated `@MockBean`.

---

## 🧪 Code-along (120 min)

### Step 1: Dependencies

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

### Step 2: Abstract base class với reusable container

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
@AutoConfigureWebTestClient
public abstract class IntegrationTestBase {

    @Container
    @ServiceConnection
    static final PostgreSQLContainer<?> POSTGRES = new PostgreSQLContainer<>("postgres:17-alpine")
        .withDatabaseName("testdb")
        .withReuse(true);

    @Autowired protected WebTestClient webClient;
    @Autowired protected TestEntityManager em;
}
```

Enable container reuse (10x faster local):
```bash
echo "testcontainers.reuse.enable=true" >> ~/.testcontainers.properties
```

### Step 3: Repository test (`@DataJpaTest`)

```java
@DataJpaTest
@Testcontainers
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class PostRepositoryTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine");

    @Autowired PostRepository repo;
    @Autowired TestEntityManager em;

    @Test
    void findByPublishedTrue_returnsOnlyPublished() {
        var author = em.persistAndFlush(new User("a@x.com"));
        em.persistAndFlush(Post.builder().author(author).title("Draft").published(false).build());
        em.persistAndFlush(Post.builder().author(author).title("Published").published(true).build());

        var posts = repo.findByPublishedTrue();

        assertThat(posts).hasSize(1).extracting(Post::getTitle).containsExactly("Published");
    }
}
```

### Step 4: Controller integration test (full stack)

```java
class PostApiIT extends IntegrationTestBase {

    @Autowired PostRepository postRepo;
    @Autowired UserRepository userRepo;

    @BeforeEach
    void setup() {
        postRepo.deleteAll();
        userRepo.deleteAll();
    }

    @Test
    void createPost_authenticated_persistsAndReturns201() {
        var user = userRepo.save(new User("a@x.com", "hashed", "Alice"));
        var token = jwtService.generate(user);

        webClient.post().uri("/api/posts")
            .header(HttpHeaders.AUTHORIZATION, "Bearer " + token)
            .contentType(MediaType.APPLICATION_JSON)
            .bodyValue(Map.of("title", "Hello", "content", "World"))
            .exchange()
            .expectStatus().isCreated()
            .expectHeader().exists("Location")
            .expectBody()
              .jsonPath("$.id").isNumber()
              .jsonPath("$.title").isEqualTo("Hello")
              .jsonPath("$.author.email").isEqualTo("a@x.com");

        assertThat(postRepo.count()).isEqualTo(1);
    }

    @Test
    void getPost_notFound_returns404WithProblemDetail() {
        webClient.get().uri("/api/posts/9999")
            .exchange()
            .expectStatus().isNotFound()
            .expectHeader().contentType(MediaType.APPLICATION_PROBLEM_JSON)
            .expectBody()
              .jsonPath("$.title").isEqualTo("Resource not found")
              .jsonPath("$.status").isEqualTo(404);
    }
}
```

### Step 5: Multi-container — Postgres + Redis

```java
@SpringBootTest
@Testcontainers
class CacheIntegrationTest {

    @Container @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine");

    @Container @ServiceConnection
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);

    @DynamicPropertySource
    static void redisProps(DynamicPropertyRegistry reg) {
        reg.add("spring.data.redis.host", redis::getHost);
        reg.add("spring.data.redis.port", () -> redis.getMappedPort(6379));
    }

    @Autowired UserService service;
    @Autowired RedisTemplate<String, Object> redisTemplate;

    @Test
    void getUser_secondCall_hitsCache() {
        // ... call service twice, verify only 1 DB hit (use @Sql or counter)
        // verify Redis has key
        assertThat(redisTemplate.hasKey("user:1")).isTrue();
    }
}
```

### Step 6: Test data với `@Sql`

```java
@Test
@Sql("/test-data/posts.sql")
void searchPosts_returnsMatching() {
    var page = postService.search("spring", PageRequest.of(0, 10));
    assertThat(page.getContent()).hasSize(3);
}
```

`src/test/resources/test-data/posts.sql`:
```sql
INSERT INTO users (id, email, ...) VALUES (1, 'a@x.com', ...);
INSERT INTO posts (id, title, author_id) VALUES
  (1, 'Spring Boot 4', 1),
  (2, 'Java 25', 1),
  (3, 'Spring Security', 1);
```

---

## 🟢 Bài tập cơ bản (60 min)

1. **`@DataJpaTest` cho `BookRepository`**: 5 tests cho query methods.
2. **`@WebMvcTest` cho `UserController`** với mocked service: test 200, 404, 400 responses.
3. **Full integration test**: setup base class với `PostgreSQLContainer`. Test 1 endpoint POST end-to-end.

## 🟡 Bài tập trung bình (90 min)

**E-commerce Order API integration tests**:
- POST /orders — happy path 201, validation 400, unauthorized 401
- GET /orders/{id} — 200, 404, 403 (other user's order)
- Test concurrency: 2 requests cùng lúc giảm stock — verify chỉ 1 success
- Test pagination: seed 25 orders, verify `page=0&size=10` đúng
- Use `@DynamicPropertySource` để override JWT secret

## 🔴 Bài tập nâng cao (120 min)

**Test pyramid trên 1 feature**:
Pick feature "Comment on a post":
1. Unit tests: `CommentService` (mock repo, validate logic)
2. Slice tests: `CommentRepository` (`@DataJpaTest`)
3. API integration: POST /posts/{id}/comments full stack
4. **Contract test** với Spring Cloud Contract hoặc Pact (optional, advanced)
5. **Performance smoke test** với JMH hoặc k6 (optional)

Document ratio & decisions: tại sao test này ở layer này không phải layer khác?

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Generate integration tests for this controller [paste]:
> - Use Spring Boot 3.4+ with @SpringBootTest, WebTestClient, Testcontainers PostgreSQL
> - Each endpoint: 1 happy path + all error branches (validation, auth, not found, conflict)
> - Reset DB state in @BeforeEach using deleteAll, NOT @Transactional rollback
> - Verify HTTP status, Location header, response body, and DB state
> - Use @Sql for seed data when complex
> - Group with @Nested classes per endpoint
> - DO NOT mock the service layer — this is integration, not unit"

Run tests, AI có handle được async timing không? Có verify DB state đúng cách không?

---

## ✅ Self-check

- [ ] Setup Testcontainers PostgreSQL + `@ServiceConnection`
- [ ] Phân biệt test slices: `@WebMvcTest`, `@DataJpaTest`, `@SpringBootTest`
- [ ] `MockMvc` vs `WebTestClient`
- [ ] `@DynamicPropertySource` cho dynamic config
- [ ] `@Sql` để seed data
- [ ] Container reuse local
- [ ] Cleanup state giữa tests (deleteAll vs @Transactional)
- [ ] Multi-container Postgres + Redis

## 📎 References

- Testcontainers Docs: https://testcontainers.com/
- Spring Boot Testing Reference: https://docs.spring.io/spring-boot/reference/testing/index.html
- Spring Boot 3.1 Testcontainers: https://spring.io/blog/2023/06/23/improved-testcontainers-support-in-spring-boot-3-1
- "Modern Java Testing" — Marit van Dijk talks

## 📝 Journal prompt

"Project cũ test integration thế nào? Có dùng H2 không? Migrate sang Testcontainers gặp issue gì? List 3 query mà chỉ Postgres-specific (không chạy được trên H2)."
