# Day 21 — OAuth2 Resource Server + Method Security

> 🎯 **Mục tiêu**: Migrate sang OAuth2 Resource Server (chuẩn industry). Method-level security với SpEL.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### 1. OAuth2 vs JWT — clarification

**OAuth2** = authorization framework (gồm flows: authorization code, client credentials, password, refresh).

**JWT** = token format (1 cách encode token).

Bạn có thể có:
- OAuth2 + opaque tokens (không phải JWT)
- OAuth2 + JWT tokens
- Plain JWT (không OAuth2 flow) — như hôm qua

Hôm nay: dùng JWT làm token format trong OAuth2 Resource Server pattern.

### 2. Resource Server vs Authorization Server

```
┌──────────────────┐     ┌────────────────────┐
│  Authorization   │     │  Resource Server   │
│     Server       │     │    (Your API)      │
│  (Issues tokens) │ ──► │  (Validates token) │
│  e.g., Keycloak  │     │  e.g., Spring app  │
│  Auth0, Cognito  │     │                    │
└──────────────────┘     └────────────────────┘
```

Spring Boot làm **Resource Server**: nhận token, validate, extract authorities.

### 3. JWT validation strategies

| | Symmetric (HMAC) | Asymmetric (RSA/EC) |
|---|---|---|
| Secret | Shared 1 key | Private key signs, public key verifies |
| Use | Single app | Multi-service (microservices) |
| Verify | App needs secret | App fetches public JWK from issuer |
| Spring config | `jwt.secret-key` | `jwt.jwk-set-uri` |

### 4. Method security annotations

```java
@PreAuthorize("hasRole('ADMIN')")
@PostAuthorize("returnObject.owner.username == authentication.name")
@PreFilter("filterObject.owner == authentication.name")
@PostFilter("filterObject.public == true || filterObject.owner == authentication.name")
@Secured("ROLE_USER")  // older, less powerful
@RolesAllowed("USER")  // JSR-250
```

`@PreAuthorize` is **the** modern choice — supports SpEL.

### 5. SpEL (Spring Expression Language) trong security

```java
@PreAuthorize("hasRole('ADMIN')")
@PreAuthorize("hasAnyRole('ADMIN', 'EDITOR')")
@PreAuthorize("hasAuthority('SCOPE_post.write')")  // OAuth2 scopes prefix SCOPE_
@PreAuthorize("isAuthenticated()")
@PreAuthorize("#userId == authentication.principal.id")  // method param
@PreAuthorize("@postPermissionEvaluator.canEdit(authentication, #postId)")  // bean call
```

---

## 🧪 Code-along (120 min)

### Step 1: Migrate to OAuth2 Resource Server

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          # Option 1: Symmetric (HMAC)
          # secret-key: ${JWT_SECRET}

          # Option 2: Asymmetric (RSA) from external issuer
          issuer-uri: https://auth.example.com/realms/myapp
          # OR
          # jwk-set-uri: https://auth.example.com/realms/myapp/protocol/openid-connect/certs
```

### Step 2: Updated SecurityConfig

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain chain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/**", "/actuator/health").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthConverter()))
            )
            .build();
    }

    @Bean
    JwtAuthenticationConverter jwtAuthConverter() {
        var grantedConv = new JwtGrantedAuthoritiesConverter();
        grantedConv.setAuthoritiesClaimName("roles");
        grantedConv.setAuthorityPrefix("ROLE_");

        var conv = new JwtAuthenticationConverter();
        conv.setJwtGrantedAuthoritiesConverter(grantedConv);
        conv.setPrincipalClaimName("sub");
        return conv;
    }
}
```

→ Đơn giản hơn nhiều so với hôm qua. Spring tự handle filter chain, validation.

### Step 3: Custom JwtAuthenticationConverter cho domain logic

```java
@Component
public class CustomJwtAuthConverter implements Converter<Jwt, AbstractAuthenticationToken> {

    @Override
    public AbstractAuthenticationToken convert(Jwt jwt) {
        Collection<GrantedAuthority> authorities = extractAuthorities(jwt);
        return new JwtAuthenticationToken(jwt, authorities, jwt.getClaimAsString("preferred_username"));
    }

    private Collection<GrantedAuthority> extractAuthorities(Jwt jwt) {
        var roles = jwt.getClaimAsStringList("roles");
        var scopes = jwt.getClaimAsString("scope");

        Stream<GrantedAuthority> roleAuthorities = roles == null ? Stream.empty()
            : roles.stream().map(r -> new SimpleGrantedAuthority("ROLE_" + r));

        Stream<GrantedAuthority> scopeAuthorities = scopes == null ? Stream.empty()
            : Arrays.stream(scopes.split(" ")).map(s -> new SimpleGrantedAuthority("SCOPE_" + s));

        return Stream.concat(roleAuthorities, scopeAuthorities).toList();
    }
}
```

### Step 4: Method security examples

```java
@RestController
@RequestMapping("/api/posts")
@RequiredArgsConstructor
public class PostController {

    private final PostService postService;

    @GetMapping
    public List<PostDto> listAll() {
        return postService.findAll();
    }

    @PostMapping
    @PreAuthorize("isAuthenticated()")
    public PostDto create(@Valid @RequestBody CreatePostDto dto, @AuthenticationPrincipal Jwt jwt) {
        Long userId = Long.parseLong(jwt.getSubject());
        return postService.create(dto, userId);
    }

    @PutMapping("/{id}")
    @PreAuthorize("@postSecurity.isOwner(#id, authentication) or hasRole('ADMIN')")
    public PostDto update(@PathVariable Long id, @Valid @RequestBody UpdatePostDto dto) {
        return postService.update(id, dto);
    }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public void delete(@PathVariable Long id) {
        postService.delete(id);
    }

    @GetMapping("/admin/stats")
    @PreAuthorize("hasAuthority('SCOPE_admin.read')")
    public StatsDto adminStats() {
        return postService.stats();
    }
}
```

### Step 5: Custom permission evaluator (bean)

```java
@Component("postSecurity")
@RequiredArgsConstructor
public class PostSecurity {

    private final PostRepository postRepo;

    public boolean isOwner(Long postId, Authentication auth) {
        if (auth == null || !auth.isAuthenticated()) return false;

        var jwt = (Jwt) auth.getPrincipal();
        Long userId = Long.parseLong(jwt.getSubject());

        return postRepo.findById(postId)
            .map(post -> post.getAuthor().getId().equals(userId))
            .orElse(false);
    }

    public boolean canEdit(Long postId, Authentication auth) {
        if (auth.getAuthorities().stream()
                .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"))) {
            return true;
        }
        return isOwner(postId, auth);
    }
}
```

### Step 6: `@PostFilter` cho list filtering

```java
@PostFilter("filterObject.public == true or filterObject.author.id == #userId")
public List<Post> findAll(Long userId) { ... }
```

⚠️ **Performance trap**: `@PostFilter` filter sau khi load tất cả từ DB. Better: filter trong query.

### Step 7: Testing với Spring Security Test

```java
@WebMvcTest(PostController.class)
class PostControllerSecurityTest {

    @Autowired MockMvc mockMvc;
    @MockitoBean PostService postService;
    @MockitoBean PostSecurity postSecurity;

    @Test
    @WithMockUser(roles = "USER")
    void create_authenticated_201() throws Exception {
        mockMvc.perform(post("/api/posts")
                .contentType(APPLICATION_JSON)
                .content("""{"title":"x","content":"y"}"""))
            .andExpect(status().isCreated());
    }

    @Test
    void create_anonymous_401() throws Exception {
        mockMvc.perform(post("/api/posts").contentType(APPLICATION_JSON).content("{}"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @WithJwt("admin-jwt.json")  // custom annotation loading test JWT
    void delete_admin_200() throws Exception { ... }

    @Test
    void getOne_withMockJwt() throws Exception {
        mockMvc.perform(get("/api/posts/1")
                .with(jwt().jwt(j -> j.subject("123").claim("roles", List.of("USER")))))
            .andExpect(status().isOk());
    }
}
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **Migrate** Day 20's manual JWT setup sang `oauth2ResourceServer`. Compare lines of code.
2. **Method security**: thêm `@PreAuthorize("hasRole('ADMIN')")` cho 3 endpoints, verify với MockMvc.
3. **Test**: 1 test `@WithMockUser`, 1 test `with(jwt())`.

## 🟡 Bài tập trung bình (90 min)

**Multi-role permissions**:
- Roles: `USER`, `EDITOR`, `ADMIN`
- Rules:
  - USER: read all, write own
  - EDITOR: read all, write all, delete only own
  - ADMIN: full access
- Implement bằng `@PreAuthorize` + custom bean evaluator
- ≥10 integration tests covering role × action matrix

## 🔴 Bài tập nâng cao (120 min)

**Setup local Authorization Server với Keycloak**:
- Run Keycloak container: `docker run -p 8080:8080 -e KEYCLOAK_ADMIN=admin keycloak/keycloak:26.0`
- Configure realm `myapp`, client `my-spring-app`, users with roles
- Spring app validate tokens issued by Keycloak (asymmetric, JWK Set URI)
- Test full flow: get token from Keycloak → call API → verify role-based access
- Document setup trong README

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Design authorization rules for a project management API with these resources:
> - Project (owner, members)
> - Task (assignee, project)
> - Comment (author, task)
>
> Given roles: USER (default), PROJECT_ADMIN (per-project), SUPER_ADMIN (global).
>
> Generate:
> 1. A permission matrix table (resource × action × role)
> 2. @PreAuthorize annotations for each controller method
> 3. Custom permission evaluator beans where needed
> 4. Justification for any tricky cases (e.g., comment edit window)"

Verify AI's matrix completeness; có miss case nào không?

---

## ✅ Self-check

- [ ] OAuth2 Resource Server config với issuer-uri / jwk-set-uri
- [ ] Custom `JwtAuthenticationConverter`
- [ ] `@EnableMethodSecurity`
- [ ] `@PreAuthorize` với SpEL: `hasRole`, method params, bean calls
- [ ] Custom permission evaluator bean
- [ ] `@WithMockUser`, `with(jwt())` testing
- [ ] Hiểu trade-off `@PostFilter` (performance)

## 📎 References

- Spring Security OAuth2 Resource Server: https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html
- Method Security: https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html
- Keycloak Quickstart: https://www.keycloak.org/getting-started/getting-started-docker
- Spring Security Test: https://docs.spring.io/spring-security/reference/servlet/test/index.html

## 📝 Journal prompt

"Compare manual JWT (Day 20) vs OAuth2 RS (Day 21): lines of code, security guarantees, flexibility. Khi nào dùng cái nào? Project cũ mình đang dùng cách nào?"
