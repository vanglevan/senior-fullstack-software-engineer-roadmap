# Day 16 — Spring Data JPA: Queries, Specifications & Performance

> 🎯 **Mục tiêu**: Master query method DSL, JPQL, Specifications, projections, pagination. Detect & fix N+1.

⏱️ **Time budget**: 6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. Repository hierarchy

```
Repository (marker)
└── CrudRepository
    └── PagingAndSortingRepository
        └── JpaRepository  ← thường dùng
            ├── JpaSpecificationExecutor (dynamic queries)
            └── QueryByExampleExecutor (find by example object)
```

### 2. Query method DSL — naming convention

```java
List<User> findByEmail(String email);
List<User> findByEmailIgnoreCase(String email);
List<User> findByAgeGreaterThanEqual(int age);
List<User> findByEmailContainingIgnoreCase(String fragment);
List<User> findByCreatedAtBetween(Instant start, Instant end);
List<User> findByActiveTrueOrderByCreatedAtDesc();
Optional<User> findFirstByEmailOrderByCreatedAtDesc(String email);
long countByActive(boolean active);
boolean existsByEmail(String email);
```

📚 Full keyword list: https://docs.spring.io/spring-data/jpa/reference/repositories/query-keywords-reference.html

### 3. `@Query` — JPQL & native

```java
// JPQL — entity-aware
@Query("SELECT u FROM User u WHERE u.email = ?1 AND u.active = true")
Optional<User> findActiveByEmail(String email);

// Named param
@Query("SELECT u FROM User u WHERE u.email = :email")
Optional<User> findByEmailNamed(@Param("email") String email);

// Native SQL
@Query(value = "SELECT * FROM users WHERE LOWER(email) = LOWER(?1)", nativeQuery = true)
Optional<User> findByEmailNative(String email);

// Modifying
@Modifying
@Transactional
@Query("UPDATE User u SET u.active = false WHERE u.lastLoginAt < :threshold")
int deactivateInactiveUsers(@Param("threshold") Instant threshold);
```

### 4. Projections

#### Interface-based (closed projection)

```java
public interface UserSummary {
    Long getId();
    String getEmail();
    String getFullName();
}

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    List<UserSummary> findByActive(boolean active);
}
```

→ Hibernate chỉ select các field cần ⇒ tối ưu I/O.

#### DTO projection

```java
public record UserDto(Long id, String email, String fullName) {}

@Query("SELECT new com.example.dto.UserDto(u.id, u.email, u.fullName) FROM User u WHERE u.active = true")
List<UserDto> findActiveUsers();
```

### 5. Pagination & Sorting

```java
Page<User> findByActive(boolean active, Pageable pageable);

// Controller
@GetMapping("/users")
public Page<UserDto> list(
    @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable
) {
    return userRepo.findAll(pageable).map(this::toDto);
}
```

Request: `GET /users?page=0&size=20&sort=createdAt,desc`

⚠️ `Page<T>` → 2 queries (data + count). Nếu không cần total → dùng `Slice<T>` (chỉ check có next page không).

### 6. The N+1 problem

```java
// Kích thước 100 posts
List<Post> posts = postRepo.findAll();
for (Post p : posts) {
    System.out.println(p.getAuthor().getName()); // ← 1 query mỗi lần!
}
// Total: 1 + 100 = 101 queries 💥
```

**Solutions**:
- **JOIN FETCH** trong JPQL
- **`@EntityGraph`**
- **Batch fetching**: `@BatchSize(size = 20)`

---

## 🧪 Code-along (120 min)

### Step 1: JOIN FETCH

```java
@Query("SELECT p FROM Post p JOIN FETCH p.author WHERE p.published = true")
List<Post> findPublishedWithAuthor();

// Multiple associations — careful về cartesian product!
@Query("SELECT DISTINCT p FROM Post p " +
       "LEFT JOIN FETCH p.author " +
       "LEFT JOIN FETCH p.tags " +
       "WHERE p.published = true")
List<Post> findPublishedWithAuthorAndTags();
```

### Step 2: `@EntityGraph`

```java
@EntityGraph(attributePaths = {"author", "tags"})
List<Post> findByPublishedTrue();

// Named graph trên entity:
@NamedEntityGraph(
    name = "Post.withAuthorAndTags",
    attributeNodes = {@NamedAttributeNode("author"), @NamedAttributeNode("tags")}
)
@Entity
public class Post { ... }

@EntityGraph("Post.withAuthorAndTags")
List<Post> findByCategory(String category);
```

### Step 3: Specifications — dynamic queries

```java
public class PostSpecs {
    public static Specification<Post> hasTitle(String title) {
        return (root, q, cb) -> title == null ? null
            : cb.like(cb.lower(root.get("title")), "%" + title.toLowerCase() + "%");
    }
    public static Specification<Post> publishedAfter(Instant date) {
        return (root, q, cb) -> date == null ? null
            : cb.greaterThan(root.get("publishedAt"), date);
    }
    public static Specification<Post> byAuthor(Long authorId) {
        return (root, q, cb) -> authorId == null ? null
            : cb.equal(root.get("author").get("id"), authorId);
    }
}

@Repository
public interface PostRepository extends JpaRepository<Post, Long>, JpaSpecificationExecutor<Post> {}

// Use:
Specification<Post> spec = Specification
    .where(PostSpecs.hasTitle(filter.title()))
    .and(PostSpecs.publishedAfter(filter.publishedAfter()))
    .and(PostSpecs.byAuthor(filter.authorId()));

Page<Post> page = postRepo.findAll(spec, pageable);
```

### Step 4: Detect N+1 with `hibernate-statistics`

```yaml
spring:
  jpa:
    properties:
      hibernate:
        generate_statistics: true
        session:
          events:
            log:
              LOG_QUERIES_SLOWER_THAN_MS: 50
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.orm.jdbc.bind: TRACE
```

Hoặc dùng tools:
- **Hypersistence Optimizer** (Vlad Mihalcea) — phát hiện anti-patterns automated
- **JPA Buddy** plugin

### Step 5: Custom repository implementation

Khi cần logic phức tạp, không fit vào query method:

```java
public interface PostRepositoryCustom {
    List<PostDto> searchAdvanced(SearchCriteria criteria);
}

public class PostRepositoryImpl implements PostRepositoryCustom {
    @PersistenceContext
    private EntityManager em;

    @Override
    public List<PostDto> searchAdvanced(SearchCriteria c) {
        var cb = em.getCriteriaBuilder();
        var query = cb.createQuery(PostDto.class);
        var root = query.from(Post.class);

        var predicates = new ArrayList<Predicate>();
        if (c.keyword() != null) {
            predicates.add(cb.like(root.get("title"), "%" + c.keyword() + "%"));
        }
        // ... more predicates

        query.select(cb.construct(PostDto.class, root.get("id"), root.get("title")))
             .where(predicates.toArray(new Predicate[0]));

        return em.createQuery(query).getResultList();
    }
}

public interface PostRepository extends JpaRepository<Post, Long>, PostRepositoryCustom {}
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **Query DSL**: `findByLastNameStartingWithIgnoreCase`, `findByAgeBetween`, `findTop5ByOrderByCreatedAtDesc`.
2. **Projection**: tạo `UserSummary` interface chỉ chứa `id`, `email`, `fullName`. Verify SQL chỉ select 3 columns.
3. **Pagination endpoint**: `GET /api/posts?page=0&size=10&sort=createdAt,desc`. Trả về `Page<PostDto>` với `content`, `totalElements`, `totalPages`.

## 🟡 Bài tập trung bình (90 min)

**Search API với Specifications**:
- Endpoint `GET /api/posts/search` với params: `q`, `authorId`, `tags` (list), `publishedFrom`, `publishedTo`, `minLikes`, `page`, `size`, `sort`
- Build Specification dynamically (skip null params)
- Return `PageResponse<PostSummaryDto>` (custom DTO wrapper, không expose Spring `Page` cho FE)

## 🔴 Bài tập nâng cao (90 min)

**N+1 hunt**:
- Tạo seed: 50 authors, 500 posts, 2000 comments, 5000 likes
- Endpoint `GET /api/posts/feed` trả về `[{post, author{name}, commentCount, likeCount, tags[]}]`
- Đo SQL count bằng `Hypersistence Utils` `SQLStatementCountValidator.assertSelectCount(N)`
- Fix N+1 cho đến khi count ≤ 4 queries
- Document approach (JOIN FETCH? EntityGraph? Subquery? @Formula?)

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Given these entities [paste Post, Author, Tag, Comment], design 4 repository methods for these use cases:
> 1. List published posts with author (no comments)
> 2. Show single post with author, all comments, all tags
> 3. Author's post archive with pagination (just title + publishedAt)
> 4. Search posts by keyword in title or content with author filter (dynamic)
>
> For each, choose: query method DSL, @Query JPQL, @EntityGraph, or Specification — and explain why. Predict SQL count for each on a dataset of 100 posts averaging 10 comments and 3 tags each."

Verify AI's prediction by running with `SQLStatementCountValidator`.

---

## ✅ Self-check

- [ ] Tạo query bằng method naming convention
- [ ] `@Query` JPQL & native
- [ ] DTO projection vs entity projection
- [ ] Pagination với `Page<T>`, `Slice<T>`
- [ ] Detect N+1 qua logs hoặc Hypersistence Optimizer
- [ ] Fix N+1 bằng JOIN FETCH / @EntityGraph
- [ ] Build dynamic query với Specification

## 📎 References

- Spring Data JPA Query Methods: https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
- Vlad Mihalcea — N+1: https://vladmihalcea.com/n-plus-1-query-problem/
- High-Performance Java Persistence (book) — chương 12-15

## 📝 Journal prompt

"Repository nào của project cũ mình suspect có N+1? Plan attack: viết test với SQLStatementCountValidator → log queries → fix → re-test. Prioritize 1 endpoint hot nhất."
