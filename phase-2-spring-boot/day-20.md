# Day 20 — Spring Security 7 + JWT Authentication

> 🎯 **Mục tiêu**: Implement stateless JWT auth với Spring Security 7. Hiểu filter chain, password encoding, refresh tokens.

⏱️ **Time budget**: 6-7 giờ ⚠️ **Difficult day**

---

## 📚 Lý thuyết (90 min)

### 1. Spring Security 7 — what's new

- Java 25 baseline (Spring Framework 7)
- Lambda DSL **only** (XML & ~~`http.*().*()`~~ removed)
- `OAuth2Login`, `oauth2ResourceServer` polished
- Better composition for filter chains
- Default `SecureRandom` for CSRF
- Modern SHA-256 for `RememberMe`

### 2. Authentication vs Authorization

- **AuthN** (who are you?): credentials → identity
- **AuthZ** (what can you do?): roles, permissions, ABAC

### 3. Filter chain (simplified)

```
Request
   ↓
SecurityContextPersistenceFilter
   ↓
JwtAuthenticationFilter (custom)  ← parse "Authorization: Bearer ..."
   ↓
UsernamePasswordAuthenticationFilter (form login)
   ↓
ExceptionTranslationFilter (handles AuthN/AuthZ exceptions)
   ↓
AuthorizationFilter (check authorities)
   ↓
DispatcherServlet → Controller
```

### 4. Stateless JWT flow

```
1. POST /auth/login  { email, password }
   → server verifies, returns { accessToken, refreshToken }

2. GET /api/me   Authorization: Bearer <accessToken>
   → server validates JWT signature + expiry → extracts userId → 200

3. POST /auth/refresh   { refreshToken }
   → server validates refresh, returns new access token

4. POST /auth/logout   (with refresh token)
   → server blacklists refresh token (Redis/DB)
```

### 5. JWT structure

```
header.payload.signature
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMiLCJleHAiOjE3...}.signature
```

- **Header**: `{"alg":"HS256","typ":"JWT"}`
- **Payload (claims)**: `{"sub":"123","email":"...","roles":["USER"],"exp":...,"iat":...}`
- **Signature**: HMAC(header.payload, secret)

⚠️ JWT **không được encrypt mặc định** — payload đọc được. Đừng để PII/secrets vào.

### 6. Access token vs refresh token

| | Access | Refresh |
|---|---|---|
| Lifespan | 15 min — 1 hour | 7-30 days |
| Where stored | Memory / sessionStorage (XSS risk) | httpOnly cookie (recommended) |
| Used for | API calls | Get new access |
| Revocable | Hard (stateless) | Easy (DB blacklist) |

---

## 🧪 Code-along (180 min)

### Step 1: Dependencies

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
<dependency>
    <groupId>com.auth0</groupId>
    <artifactId>java-jwt</artifactId>
    <version>4.4.0</version>
</dependency>
<!-- OR Nimbus (Spring's choice for OAuth2 RS) -->
```

Recommended: **Use Spring's `oauth2-resource-server`** với `nimbus-jose-jwt` thay vì viết JWT manual. Below shows manual cho hiểu sâu, then migrate sang Spring's.

### Step 2: SecurityConfig (Spring Security 7)

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtFilter;
    private final UserDetailsService userDetailsService;

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable()) // stateless API
            .cors(Customizer.withDefaults())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/login", "/auth/register", "/auth/refresh").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/posts/**").permitAll() // public read
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .exceptionHandling(eh -> eh
                .authenticationEntryPoint((req, res, ex) -> {
                    res.setStatus(401);
                    res.setContentType("application/problem+json");
                    res.getWriter().write("""
                        {"type":"about:blank","title":"Unauthorized","status":401,"detail":"%s"}
                        """.formatted(ex.getMessage()));
                })
                .accessDeniedHandler((req, res, ex) -> {
                    res.setStatus(403);
                    res.setContentType("application/problem+json");
                    res.getWriter().write("""
                        {"type":"about:blank","title":"Forbidden","status":403,"detail":"%s"}
                        """.formatted(ex.getMessage()));
                })
            )
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12); // 12 rounds, ~250ms hash time
    }

    @Bean
    AuthenticationManager authManager(AuthenticationConfiguration cfg) throws Exception {
        return cfg.getAuthenticationManager();
    }
}
```

### Step 3: UserDetailsService

```java
@Service
@RequiredArgsConstructor
public class AppUserDetailsService implements UserDetailsService {

    private final UserRepository userRepo;

    @Override
    public UserDetails loadUserByUsername(String email) {
        var user = userRepo.findByEmail(email)
            .orElseThrow(() -> new UsernameNotFoundException("User not found: " + email));

        return org.springframework.security.core.userdetails.User.builder()
            .username(user.getEmail())
            .password(user.getPasswordHash())
            .roles(user.getRoles().toArray(String[]::new))
            .accountLocked(!user.isActive())
            .build();
    }
}
```

### Step 4: JWT service

```java
@Service
@RequiredArgsConstructor
public class JwtService {

    private final SecurityProperties props;

    public String generateAccessToken(User user) {
        var algo = Algorithm.HMAC256(props.jwtSecret());
        return JWT.create()
            .withSubject(user.getId().toString())
            .withClaim("email", user.getEmail())
            .withClaim("roles", user.getRoles())
            .withIssuedAt(Instant.now())
            .withExpiresAt(Instant.now().plus(props.jwtExpiryMinutes(), ChronoUnit.MINUTES))
            .sign(algo);
    }

    public DecodedJWT verify(String token) {
        return JWT.require(Algorithm.HMAC256(props.jwtSecret()))
            .build()
            .verify(token); // throws JWTVerificationException
    }

    public Long extractUserId(String token) {
        return Long.parseLong(verify(token).getSubject());
    }
}
```

### Step 5: JwtAuthenticationFilter

```java
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {

        String authHeader = req.getHeader("Authorization");
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            chain.doFilter(req, res);
            return;
        }

        try {
            String token = authHeader.substring(7);
            var jwt = jwtService.verify(token);
            String email = jwt.getClaim("email").asString();

            var userDetails = userDetailsService.loadUserByUsername(email);
            var auth = new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
            auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(req));
            SecurityContextHolder.getContext().setAuthentication(auth);
        } catch (JWTVerificationException ex) {
            // invalid token — let downstream handle (401)
            log.debug("JWT verification failed: {}", ex.getMessage());
        }

        chain.doFilter(req, res);
    }
}
```

### Step 6: AuthController

```java
@RestController
@RequestMapping("/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthenticationManager authManager;
    private final JwtService jwtService;
    private final RefreshTokenService refreshTokenService;
    private final UserService userService;

    @PostMapping("/login")
    public TokenResponse login(@Valid @RequestBody LoginRequest req) {
        try {
            var auth = authManager.authenticate(
                new UsernamePasswordAuthenticationToken(req.email(), req.password())
            );
            User user = userService.findByEmail(req.email());
            String access = jwtService.generateAccessToken(user);
            String refresh = refreshTokenService.create(user);
            return new TokenResponse(access, refresh, "Bearer", 3600);
        } catch (BadCredentialsException ex) {
            throw new InvalidCredentialsException();
        }
    }

    @PostMapping("/refresh")
    public TokenResponse refresh(@Valid @RequestBody RefreshRequest req) {
        var rt = refreshTokenService.verify(req.refreshToken());
        return new TokenResponse(jwtService.generateAccessToken(rt.user()), req.refreshToken(), "Bearer", 3600);
    }

    @PostMapping("/logout")
    @PreAuthorize("isAuthenticated()")
    public void logout(@RequestBody RefreshRequest req) {
        refreshTokenService.revoke(req.refreshToken());
    }
}

public record LoginRequest(@Email String email, @NotBlank String password) {}
public record RefreshRequest(@NotBlank String refreshToken) {}
public record TokenResponse(String accessToken, String refreshToken, String tokenType, long expiresIn) {}
```

### Step 7: Refresh token (stateful)

```java
@Entity
@Table(name = "refresh_tokens")
public class RefreshToken {
    @Id @GeneratedValue Long id;
    @Column(unique = true) String token;
    @ManyToOne User user;
    Instant expiresAt;
    boolean revoked;
}

@Service
@RequiredArgsConstructor
public class RefreshTokenService {
    private final RefreshTokenRepository repo;

    public String create(User user) {
        var rt = new RefreshToken();
        rt.setToken(UUID.randomUUID().toString());
        rt.setUser(user);
        rt.setExpiresAt(Instant.now().plus(30, ChronoUnit.DAYS));
        repo.save(rt);
        return rt.getToken();
    }

    public RefreshToken verify(String token) {
        var rt = repo.findByToken(token).orElseThrow(InvalidRefreshTokenException::new);
        if (rt.isRevoked() || rt.getExpiresAt().isBefore(Instant.now())) {
            throw new InvalidRefreshTokenException();
        }
        return rt;
    }

    public void revoke(String token) {
        repo.findByToken(token).ifPresent(rt -> {
            rt.setRevoked(true);
            repo.save(rt);
        });
    }
}
```

---

## 🟢 Bài tập cơ bản (60 min)

1. Setup `SecurityConfig` permit `/public/**`, secure rest, return 401 JSON.
2. Hash 1 password bằng `BCryptPasswordEncoder`. Verify match thành công, fail với password khác.
3. Generate + verify 1 JWT thủ công (CLI / test).

## 🟡 Bài tập trung bình (120 min)

**Login + register full flow**:
- POST /auth/register: validate email unique, hash password
- POST /auth/login: return access + refresh token
- GET /api/me: protected, return current user info
- Integration test full flow với Testcontainers + WebTestClient
- Test edge cases: invalid creds, expired token, malformed token

## 🔴 Bài tập nâng cao (120 min)

**Token rotation + revocation**:
- Mỗi lần `/refresh`, issue new refresh token, revoke old (rotation)
- Implement "token family": nếu reuse old refresh → revoke entire family (suspect breach)
- Logout from all devices: revoke all refresh tokens of user
- Use Redis cho blacklist short-lived (access tokens chưa expire)
- Test scenarios bằng integration tests

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Review my SecurityConfig for vulnerabilities and Spring Security 7 best practices. Check for:
> - CSRF correctly disabled for stateless API
> - CORS properly configured
> - Password encoding strength (BCrypt rounds)
> - JWT secret strength (length, source)
> - Logout properly invalidates tokens
> - Public endpoints minimal & explicit
> - Error responses don't leak (e.g., 'user not found' vs 'invalid credentials')
>
> [paste config]
>
> Provide diff suggestions, severity-ranked. Don't rewrite the whole class."

Implement suggestions, then test với OWASP ZAP scanner (basic).

---

## ✅ Self-check

- [ ] Hiểu authentication vs authorization
- [ ] Filter chain Spring Security
- [ ] Stateless JWT flow (access + refresh)
- [ ] BCrypt password hashing
- [ ] `SecurityFilterChain` với lambda DSL
- [ ] Custom `UserDetailsService` từ DB
- [ ] Custom `JwtAuthenticationFilter`
- [ ] Refresh token rotation

## 📎 References

- Spring Security 7 Reference: https://docs.spring.io/spring-security/reference/
- OWASP JWT Best Practices: https://owasp.org/www-project-cheat-sheets/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html
- "OAuth2 vs JWT — should I use both": https://www.scottbrady.io/oauth/oauth-vs-oauth2
- Spring Security Architecture: https://spring.io/guides/topicals/spring-security-architecture

## 📝 Journal prompt

"Hôm nay khó nhất ở đâu? Filter chain mình hiểu thật sự hay chỉ copy code? Vẽ ra giấy filter order chạy thế nào khi hit `/api/posts/1` với & không có Bearer token."
