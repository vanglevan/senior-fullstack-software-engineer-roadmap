# Day 15 — Spring Data JPA: Entities & Relationships

> 🎯 **Mục tiêu**: Mô hình hoá domain với JPA entities, hiểu relationships, tránh các pitfall phổ biến (N+1, LazyInitializationException, equals/hashCode).

⏱️ **Time budget**: 6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. JPA, Hibernate & Spring Data — phân biệt

- **JPA** = specification (`jakarta.persistence.*`)
- **Hibernate** = JPA implementation (default trong Spring Boot)
- **Spring Data JPA** = abstraction trên JPA (Repository pattern, query method DSL)

### 2. Entity lifecycle

```
NEW (transient) ──persist()──▶ MANAGED ──remove()──▶ REMOVED
                                  │
                              detach() / close session
                                  ▼
                              DETACHED ──merge()──▶ MANAGED
```

### 3. Entity skeleton (modern Java)

```java
@Entity
@Table(name = "users", indexes = @Index(name = "idx_users_email", columnList = "email"))
@Getter
@Setter
@NoArgsConstructor
@ToString(of = {"id", "email"}) // tránh stack overflow
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 255)
    private String email;

    @Column(nullable = false)
    private String passwordHash;

    @CreatedDate
    @Column(updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    @Version
    private Long version; // optimistic locking

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof User u)) return false;
        return id != null && id.equals(u.id);
    }

    @Override
    public int hashCode() {
        return getClass().hashCode(); // CONSTANT for entities!
    }
}
```

⚠️ **Quan trọng**: `equals/hashCode` cho JPA entity **không** dùng all fields. Lý do: Hibernate có thể proxy lazy-load, gọi `equals` trên proxy chưa init sẽ trigger query. Best practice: dùng `id` (sau khi persist) + constant hashCode.

### 4. Relationships cheat sheet

| Relationship | Owning side | Inverse side |
|---|---|---|
| `@ManyToOne` | Always owns FK | n/a |
| `@OneToMany` | Use `@JoinColumn` if owning, or `mappedBy` if inverse |
| `@OneToOne` | One side owns FK |
| `@ManyToMany` | One side has join table, other has `mappedBy` |

### 5. Fetch strategies

- **`@ManyToOne` default = EAGER** ❌ thường gây N+1
- **`@OneToMany` default = LAZY** ✅
- **Best practice**: TẤT CẢ relationships → `FetchType.LAZY`. Eager fetch có chủ đích bằng JPQL JOIN FETCH hoặc `@EntityGraph`.

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "user_id")
private User user;
```

### 6. Cascade types

- `PERSIST`: save parent → save children
- `REMOVE`: delete parent → delete children
- `ALL = PERSIST + MERGE + REMOVE + REFRESH + DETACH`
- `orphanRemoval = true`: child bị remove khỏi collection → DB delete

⚠️ KHÔNG dùng `CascadeType.REMOVE` trên `@ManyToMany` (xoá user → xoá hết roles → xoá hết users khác có roles đó!)

---

## 🧪 Code-along (120 min)

### Step 1: Setup audit base class

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
@Getter
public abstract class Auditable {

    @CreatedDate
    @Column(updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String updatedBy;
}
```

```java
@Configuration
@EnableJpaAuditing
public class JpaConfig {
    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> Optional.of(SecurityContextHolder.getContext().getAuthentication())
            .map(Authentication::getName)
            .or(() -> Optional.of("system"));
    }
}
```

### Step 2: Domain — Blog với Posts & Tags

```java
@Entity
@Table(name = "posts")
public class Post extends Auditable {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    @Lob
    @Column(nullable = false)
    private String content;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "author_id")
    private User author;

    @ManyToMany
    @JoinTable(
        name = "post_tags",
        joinColumns = @JoinColumn(name = "post_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private Set<Tag> tags = new HashSet<>();

    @OneToMany(mappedBy = "post", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Comment> comments = new ArrayList<>();

    // Helper methods — luôn maintain cả 2 side
    public void addComment(Comment c) {
        comments.add(c);
        c.setPost(this);
    }
    public void removeComment(Comment c) {
        comments.remove(c);
        c.setPost(null);
    }
}
```

### Step 3: Embedded value objects

```java
@Embeddable
public record Address(
    String street,
    String city,
    String country,
    String postalCode
) {}

@Entity
public class User {
    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "street", column = @Column(name = "billing_street"))
    })
    private Address billingAddress;
}
```

### Step 4: Inheritance — `SINGLE_TABLE` vs `JOINED`

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "payment_type")
public abstract class Payment {
    @Id @GeneratedValue Long id;
    BigDecimal amount;
}

@Entity
@DiscriminatorValue("CARD")
public class CardPayment extends Payment {
    String last4;
}

@Entity
@DiscriminatorValue("BANK")
public class BankPayment extends Payment {
    String accountNumber;
}
```

| Strategy | Pros | Cons |
|---|---|---|
| `SINGLE_TABLE` | Fast, 1 query | Many NULL columns, no NOT NULL on subclass fields |
| `JOINED` | Normalized | JOIN required, slower |
| `TABLE_PER_CLASS` | No NULL, no JOIN | UNION queries, polymorphic queries chậm |

### Step 5: Soft delete

```java
@Entity
@SQLDelete(sql = "UPDATE posts SET deleted = true WHERE id = ?")
@Where(clause = "deleted = false")
public class Post {
    private boolean deleted = false;
}
```

⚠️ Hibernate 6.4+ ưu tiên `@SoftDelete` annotation thay cho `@SQLDelete + @Where`:
```java
@Entity
@SoftDelete
public class Post { ... }
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **Entity `Book`** với `id`, `title`, `isbn` (unique), `pageCount`, `publishedAt`. Auditing fields. Verify schema bằng `spring.jpa.show-sql=true`.
2. **One-to-Many**: `Author` ↔ `Book`. Bidirectional với helper methods.
3. **Many-to-Many**: `Book` ↔ `Category`. Sửa `equals/hashCode` đúng.

## 🟡 Bài tập trung bình (90 min)

**E-commerce domain**:
- `Customer` (1) — (n) `Order`
- `Order` (1) — (n) `OrderItem`
- `OrderItem` (n) — (1) `Product`
- `Order` có `Address` (embedded) + `OrderStatus` (enum: PENDING, PAID, SHIPPED, DELIVERED, CANCELLED)
- Tính total amount as derived value (don't store)
- Soft delete cho `Product`

Tạo seed data 5 customers, 20 orders. Verify schema bằng pgAdmin / DBeaver.

## 🔴 Bài tập nâng cao (90 min)

**Polymorphic notifications**:
- Base `Notification` (abstract): `id`, `recipient`, `createdAt`, `read`
- Subtypes: `EmailNotification` (`subject`, `body`), `SmsNotification` (`phone`, `message`), `PushNotification` (`deviceToken`, `payload`)
- Implement với `JOINED` strategy
- Repository: `findUnreadByRecipient(userId)` trả về `List<Notification>` polymorphic
- Compare với `SINGLE_TABLE`: chạy explain plan, đo performance với 100k rows

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Review this entity for JPA anti-patterns. Check: equals/hashCode, fetch strategies, cascade, orphanRemoval, lazy proxy issues, missing indexes. Output as a numbered list with severity (critical/warning/info) and code suggestion. Don't rewrite the whole class — just point out issues with diffs."

Paste 1 entity của exercise trên, đánh giá AI's review. AI có catch được:
- `EAGER` fetch trên `@ManyToOne` không?
- Missing `mappedBy` causing duplicate join table không?
- `equals` dùng all fields gây bug không?

---

## ✅ Self-check

- [ ] Hiểu entity lifecycle (NEW/MANAGED/DETACHED/REMOVED)
- [ ] Implement `equals/hashCode` đúng cho JPA entity
- [ ] Phân biệt owning vs inverse side
- [ ] Setup auditing với `@CreatedDate`, `@CreatedBy`
- [ ] Default LAZY cho mọi relationship
- [ ] Embedded value object
- [ ] Inheritance strategies
- [ ] Soft delete

## 📎 References

- Spring Data JPA Reference: https://docs.spring.io/spring-data/jpa/reference/
- Vlad Mihalcea blog: https://vladmihalcea.com/tutorials/hibernate/
- Hibernate User Guide: https://docs.jboss.org/hibernate/orm/6.5/userguide/html_single/
- "JPA Buddy" IntelliJ plugin (highly recommended)

## 📝 Journal prompt

"Hôm nay mình thấy nhất pattern nào? Project cũ có anti-pattern nào (e.g., EAGER everywhere, equals dùng all fields)? Plan migration thế nào nếu phải fix?"
