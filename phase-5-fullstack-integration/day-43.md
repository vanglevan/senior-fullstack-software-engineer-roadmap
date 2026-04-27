# Day 43 — JWT Authentication Flow End-to-End

## 🎯 Mục tiêu hôm nay

- Implement full auth flow: register → login → access protected → refresh → logout
- Hiểu **access token + refresh token** rotation pattern
- Xử lý token storage an toàn ở FE (cookie httpOnly vs memory vs localStorage)
- Auto-refresh token với HTTP interceptor
- Logout server-side (token blacklist với Redis)

**Time budget**: 6-7 giờ

---

## 📚 Lý thuyết (60 min)

### Token storage trade-offs

| Storage | XSS risk | CSRF risk | DX | Recommendation |
|---|---|---|---|---|
| `localStorage` | ❌ Cao (JS đọc được) | ✅ An toàn | Dễ | Tránh cho SPA production |
| Memory (signal/service) | ✅ An toàn | ✅ An toàn | Khó (reload mất) | OK với refresh-cookie |
| Cookie `httpOnly; Secure; SameSite=Strict` | ✅ An toàn | ⚠️ Cần CSRF token | Backend set | **Best practice** |

**Pattern khuyến nghị (TaskFlow)**:
- **Refresh token**: cookie `httpOnly; Secure; SameSite=Strict; Path=/api/auth/refresh`
- **Access token**: trả về body, lưu trong memory (Angular service signal)
- Mỗi reload → gọi `/api/auth/refresh` → có access token mới

### Refresh token rotation

```
[Login] ──> AT (15 min) + RT₁ (cookie, 7 days)
[Use AT until expired]
[POST /refresh với RT₁] ──> AT' + RT₂  (RT₁ bị invalidate trong DB)
[Re-use RT₁ sau khi đã rotate] ──> 401 + revoke ALL refresh tokens của user (token theft detection)
```

### JWT claims chuẩn

```json
{
  "iss": "taskflow-api",          // issuer
  "sub": "user-uuid-123",         // subject (user id)
  "aud": "taskflow-web",          // audience
  "exp": 1735689600,              // expiration (epoch sec)
  "iat": 1735688700,              // issued at
  "jti": "token-uuid",            // JWT ID (cho blacklist)
  "roles": ["USER"],              // custom
  "tenantId": "..."               // custom (nếu multi-tenant)
}
```

---

## 🧪 Code-along Backend (Spring Boot 4) — 90 min

### 1. Entity RefreshToken

```java
@Entity
@Table(name = "refresh_tokens", indexes = @Index(columnList = "tokenHash"))
public class RefreshToken {
    @Id @GeneratedValue
    private UUID id;

    @Column(nullable = false, unique = true, length = 64)
    private String tokenHash;        // SHA-256(token), KHÔNG lưu plain

    @ManyToOne(fetch = FetchType.LAZY)
    private User user;

    @Column(nullable = false)
    private Instant expiresAt;

    @Column(nullable = false)
    private boolean revoked = false;

    private Instant revokedAt;
    private String replacedByHash; // nếu rotate
    private String userAgent;
    private String ipAddress;

    // getters/setters
}
```

### 2. AuthService

```java
@Service
@RequiredArgsConstructor
public class AuthService {
    private final UserRepository userRepo;
    private final RefreshTokenRepository rtRepo;
    private final PasswordEncoder encoder;
    private final JwtService jwt;
    private final SecureRandom random = new SecureRandom();

    public AuthResponse login(LoginRequest req, HttpServletRequest http) {
        var user = userRepo.findByEmail(req.email())
            .orElseThrow(() -> new BadCredentialsException("Invalid credentials"));

        if (!encoder.matches(req.password(), user.getPassword())) {
            throw new BadCredentialsException("Invalid credentials");
        }

        var accessToken = jwt.generateAccessToken(user);
        var refreshToken = generateRefreshToken(user, http);

        return new AuthResponse(accessToken, refreshToken, jwt.accessTokenTtlSeconds());
    }

    private String generateRefreshToken(User user, HttpServletRequest http) {
        byte[] bytes = new byte[64];
        random.nextBytes(bytes);
        String token = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);

        var rt = new RefreshToken();
        rt.setTokenHash(sha256(token));
        rt.setUser(user);
        rt.setExpiresAt(Instant.now().plus(7, ChronoUnit.DAYS));
        rt.setUserAgent(http.getHeader("User-Agent"));
        rt.setIpAddress(http.getRemoteAddr());
        rtRepo.save(rt);

        return token;
    }

    @Transactional
    public AuthResponse refresh(String oldToken, HttpServletRequest http) {
        String hash = sha256(oldToken);
        var rt = rtRepo.findByTokenHash(hash)
            .orElseThrow(() -> new InvalidTokenException("Token not found"));

        if (rt.isRevoked()) {
            // 🚨 Token theft detected: revoke ALL of user's tokens
            rtRepo.revokeAllForUser(rt.getUser().getId());
            throw new InvalidTokenException("Token reuse detected");
        }
        if (rt.getExpiresAt().isBefore(Instant.now())) {
            throw new InvalidTokenException("Token expired");
        }

        // Rotate
        rt.setRevoked(true);
        rt.setRevokedAt(Instant.now());

        var newAccess = jwt.generateAccessToken(rt.getUser());
        var newRefresh = generateRefreshToken(rt.getUser(), http);
        rt.setReplacedByHash(sha256(newRefresh));

        return new AuthResponse(newAccess, newRefresh, jwt.accessTokenTtlSeconds());
    }

    public void logout(String refreshToken) {
        rtRepo.findByTokenHash(sha256(refreshToken))
            .ifPresent(rt -> {
                rt.setRevoked(true);
                rt.setRevokedAt(Instant.now());
            });
    }

    private static String sha256(String s) {
        try {
            var md = MessageDigest.getInstance("SHA-256");
            return HexFormat.of().formatHex(md.digest(s.getBytes(StandardCharsets.UTF_8)));
        } catch (NoSuchAlgorithmException e) { throw new IllegalStateException(e); }
    }
}
```

### 3. AuthController

```java
@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthService auth;

    @PostMapping("/login")
    public ResponseEntity<TokenResponse> login(
        @RequestBody @Valid LoginRequest req,
        HttpServletRequest http,
        HttpServletResponse response
    ) {
        var result = auth.login(req, http);
        setRefreshCookie(response, result.refreshToken());
        return ResponseEntity.ok(new TokenResponse(result.accessToken(), result.expiresIn()));
    }

    @PostMapping("/refresh")
    public ResponseEntity<TokenResponse> refresh(
        @CookieValue("refresh_token") String refreshToken,
        HttpServletRequest http,
        HttpServletResponse response
    ) {
        var result = auth.refresh(refreshToken, http);
        setRefreshCookie(response, result.refreshToken());
        return ResponseEntity.ok(new TokenResponse(result.accessToken(), result.expiresIn()));
    }

    @PostMapping("/logout")
    public ResponseEntity<Void> logout(
        @CookieValue(value = "refresh_token", required = false) String refreshToken,
        HttpServletResponse response
    ) {
        if (refreshToken != null) auth.logout(refreshToken);
        clearRefreshCookie(response);
        return ResponseEntity.noContent().build();
    }

    private void setRefreshCookie(HttpServletResponse res, String token) {
        var cookie = ResponseCookie.from("refresh_token", token)
            .httpOnly(true)
            .secure(true)
            .path("/api/auth")
            .sameSite("Strict")
            .maxAge(Duration.ofDays(7))
            .build();
        res.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
    }

    private void clearRefreshCookie(HttpServletResponse res) {
        var cookie = ResponseCookie.from("refresh_token", "")
            .path("/api/auth").maxAge(0).build();
        res.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
    }
}
```

---

## 🧪 Code-along Frontend (Angular 21) — 90 min

### 1. AuthService với Signals

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private http = inject(HttpClient);
  private router = inject(Router);

  private _accessToken = signal<string | null>(null);
  private _user = signal<User | null>(null);
  private _expiresAt = signal<number | null>(null);

  readonly accessToken = this._accessToken.asReadonly();
  readonly user = this._user.asReadonly();
  readonly isAuthenticated = computed(() => this._accessToken() !== null);

  login(email: string, password: string) {
    return this.http.post<TokenResponse>('/api/auth/login',
      { email, password },
      { withCredentials: true }
    ).pipe(
      tap(res => this.setSession(res))
    );
  }

  refresh() {
    return this.http.post<TokenResponse>('/api/auth/refresh', {},
      { withCredentials: true }
    ).pipe(
      tap(res => this.setSession(res)),
      catchError(err => {
        this.clearSession();
        return throwError(() => err);
      })
    );
  }

  logout() {
    return this.http.post('/api/auth/logout', {},
      { withCredentials: true }
    ).pipe(
      finalize(() => {
        this.clearSession();
        this.router.navigate(['/login']);
      })
    );
  }

  private setSession(res: TokenResponse) {
    this._accessToken.set(res.accessToken);
    this._expiresAt.set(Date.now() + res.expiresIn * 1000);
    const payload = decodeJwt(res.accessToken);
    this._user.set({ id: payload.sub, email: payload.email, roles: payload.roles });
  }

  private clearSession() {
    this._accessToken.set(null);
    this._user.set(null);
    this._expiresAt.set(null);
  }
}
```

### 2. AuthInterceptor (functional, Angular 21)

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.accessToken();

  // Skip auth endpoints (login, refresh)
  if (req.url.includes('/api/auth/')) {
    return next(req);
  }

  const authReq = token
    ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
    : req;

  return next(authReq).pipe(
    catchError((err: HttpErrorResponse) => {
      if (err.status === 401 && !req.url.includes('/refresh')) {
        return handle401(authReq, next, auth);
      }
      return throwError(() => err);
    })
  );
};

let isRefreshing = false;
let refreshSubject = new BehaviorSubject<string | null>(null);

function handle401(req: HttpRequest<any>, next: HttpHandlerFn, auth: AuthService) {
  if (!isRefreshing) {
    isRefreshing = true;
    refreshSubject.next(null);

    return auth.refresh().pipe(
      switchMap(res => {
        isRefreshing = false;
        refreshSubject.next(res.accessToken);
        return next(req.clone({
          setHeaders: { Authorization: `Bearer ${res.accessToken}` }
        }));
      }),
      catchError(err => {
        isRefreshing = false;
        return throwError(() => err);
      })
    );
  }

  // Đang refresh → đợi token mới
  return refreshSubject.pipe(
    filter(t => t !== null),
    take(1),
    switchMap(token => next(req.clone({
      setHeaders: { Authorization: `Bearer ${token}` }
    })))
  );
}
```

### 3. authGuard (functional)

```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isAuthenticated()) return true;

  // Thử refresh trước (cookie có thể vẫn còn)
  return auth.refresh().pipe(
    map(() => true),
    catchError(() => {
      router.navigate(['/login'], { queryParams: { returnUrl: state.url } });
      return of(false);
    })
  );
};
```

### 4. APP_INITIALIZER cho silent refresh khi reload

```typescript
export function initAuth(auth: AuthService) {
  return () => firstValueFrom(auth.refresh()).catch(() => null);
}

// app.config.ts
provideAppInitializer(() => {
  const auth = inject(AuthService);
  return firstValueFrom(auth.refresh()).catch(() => null);
}),
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **Decode JWT thủ công**: Viết function `decodeJwt(token: string)` không dùng lib (split `.`, base64 decode payload).
2. **Postman flow**: Test full flow login → access /me → refresh → logout. Verify cookie `refresh_token` set với `HttpOnly`.
3. **Curl test với cookie jar**:
   ```bash
   curl -c cookies.txt -X POST localhost:8080/api/auth/login \
     -H 'Content-Type: application/json' \
     -d '{"email":"a@b.com","password":"pass"}'
   curl -b cookies.txt -X POST localhost:8080/api/auth/refresh
   ```

## 🟡 Bài tập trung bình (90 min)

1. **Token theft simulation**: Login → lưu refresh token → call refresh thành công → call refresh lại với token cũ → verify ALL tokens của user bị revoke.
2. **Concurrent 401 handling**: Mở 3 tabs đang call API cùng lúc khi access token expired → verify chỉ **1** request `/refresh` được gửi (không phải 3).

## 🔴 Bài tập nâng cao (90 min)

**Token blacklist với Redis** cho access token:
- Khi user đổi password / admin force logout → push `jti` của tất cả access token đang active vào Redis với TTL = expiration của token
- JWT filter check Redis trước khi accept token
- Đo overhead (Redis lookup mỗi request → 1-2ms)

```java
@Component
@RequiredArgsConstructor
public class TokenBlacklist {
    private final StringRedisTemplate redis;

    public void blacklist(String jti, Instant expiresAt) {
        long ttl = expiresAt.getEpochSecond() - Instant.now().getEpochSecond();
        if (ttl > 0) redis.opsForValue().set("blacklist:" + jti, "1", Duration.ofSeconds(ttl));
    }

    public boolean isBlacklisted(String jti) {
        return Boolean.TRUE.equals(redis.hasKey("blacklist:" + jti));
    }
}
```

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt cho Claude Code**:
> "Generate Playwright E2E test cho TaskFlow auth flow:
> 1. Register user mới
> 2. Login → assert access token có trong response, cookie `refresh_token` set
> 3. Reload page → assert vẫn login (silent refresh)
> 4. Wait 16 phút (mock time) → call API → assert auto-refresh thành công
> 5. Logout → assert cookie cleared, redirect to /login
>
> Acceptance: 5 test pass, < 30s tổng. Dùng Playwright fixtures, network mocks khi cần."

Yêu cầu test phải có cả **happy path** và **failure path** (login sai password, refresh expired, etc).

---

## ✅ Self-check checklist

- [ ] Hiểu vì sao access token nên ngắn (15 min) còn refresh token dài (7 days)
- [ ] Phân biệt được khi nào dùng `httpOnly cookie` vs `Authorization header`
- [ ] Implement được rotation pattern và detect token theft
- [ ] Interceptor xử lý 401 với race condition (concurrent requests)
- [ ] APP_INITIALIZER giữ session khi user reload page
- [ ] CSRF protection enabled cho cookie-based auth (Spring Security mặc định)

---

## 📎 References

- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
- [RFC 8725 — JWT Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [Auth0 Refresh Token Rotation](https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation)
- Angular HTTP Interceptors (functional): https://angular.dev/guide/http/interceptors

## 📝 Daily journal

> Hôm nay khó nhất là gì? Refresh rotation? Race condition trong interceptor? Vẽ sequence diagram của full flow (login → access expired → refresh → logout) — nếu vẽ được không cần nhìn code thì xem như đã master.
