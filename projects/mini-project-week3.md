# Mini-Project Week 3: Secure URL Shortener

**Days**: 20-22 (cuối Phase 2)
**Effort**: ~10 hours
**Skill check**: Spring Security, JWT, JPA advanced, integration tests

## 🎯 Mục tiêu

URL shortener (như bit.ly) với auth, analytics, rate limiting.

## 🌐 User flow

1. Anonymous: shortcuts với rate limit 10/day per IP
2. Registered user: unlimited, custom slugs, analytics dashboard
3. Admin: ban URLs, view all stats

## 📋 Endpoints

```
POST   /api/v1/auth/register           -- {email, password}
POST   /api/v1/auth/login              -- returns access + refresh JWT
POST   /api/v1/auth/refresh            -- rotate

POST   /api/v1/urls                    -- shorten {longUrl, customSlug?}
GET    /api/v1/urls                    -- my URLs (paginated)
GET    /api/v1/urls/{slug}/stats       -- clicks, top countries, last 30d
DELETE /api/v1/urls/{slug}             -- delete (soft)

GET    /{slug}                         -- 302 redirect to long URL + record click

POST   /api/v1/admin/urls/{slug}/ban   -- admin only
GET    /api/v1/admin/stats             -- global analytics
```

## 📦 Tech

- Spring Boot 4 + Security 7
- JWT (access 15min, refresh 7d, rotation + reuse detection)
- BCrypt cost 12
- PostgreSQL
- Redis: rate limit (Bucket4j) + click cache
- Resilience4j circuit breaker
- Structured logging (correlation ID)
- OpenTelemetry tracing
- Actuator + Prometheus metrics

## 🏗️ Schema

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'USER',  -- USER | ADMIN
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    token_hash VARCHAR(64) NOT NULL,
    family_id UUID NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    revoked_at TIMESTAMPTZ,
    INDEX idx_token_hash (token_hash)
);

CREATE TABLE urls (
    id UUID PRIMARY KEY,
    slug VARCHAR(20) UNIQUE NOT NULL,
    long_url VARCHAR(2048) NOT NULL,
    user_id UUID REFERENCES users(id),  -- nullable = anonymous
    is_banned BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ
);

CREATE TABLE clicks (
    id BIGSERIAL PRIMARY KEY,
    url_id UUID NOT NULL REFERENCES urls(id),
    clicked_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ip_hash VARCHAR(64),
    country VARCHAR(2),
    user_agent VARCHAR(500),
    referer VARCHAR(2048)
);
CREATE INDEX idx_clicks_url_time ON clicks(url_id, clicked_at DESC);
```

## 🔐 Security requirements

- [ ] Passwords hashed (BCrypt cost ≥ 12)
- [ ] JWT signed RS256, public key in resources, private key in secret
- [ ] Refresh token rotation: each refresh = new token, old revoked
- [ ] Reuse detection: if revoked token presented → invalidate entire family
- [ ] Rate limit anonymous shorten: 10/day per IP (Redis)
- [ ] Rate limit login: 5 fails in 15min → 15min lockout
- [ ] Long URL validation: only http(s), block localhost/private IPs (SSRF)
- [ ] Slug validation: alphanumeric + hyphen, 4-20 chars
- [ ] No PII in click logs (hash IP)
- [ ] CORS configured
- [ ] Security headers (HSTS, CSP, X-Frame-Options)

## 🧪 Test requirements

- [ ] @WebMvcTest cho controllers (auth scenarios: anonymous, user, admin)
- [ ] Integration test với Testcontainers PG + Redis
- [ ] Security tests: unauthenticated → 401, wrong role → 403
- [ ] Rate limit tests: 11 requests → 429
- [ ] Refresh rotation tests: reuse old → all family revoked
- [ ] Coverage ≥ 80%, mutation ≥ 65%

## ✅ Acceptance criteria

- [ ] Full flow demo: register → login → shorten → click → stats
- [ ] Admin can ban a URL → redirect returns 410 Gone
- [ ] Click recording async (don't block redirect)
- [ ] Stats endpoint < 200ms P95 (use Redis cache)
- [ ] Docker Compose: api + postgres + redis + grafana
- [ ] OpenAPI documented + Postman collection

## 🔴 Stretch

- [ ] Email verification flow
- [ ] OAuth2 login (Google) ngoài email/password
- [ ] QR code generation cho shortened URL
- [ ] WebSocket: real-time click counter trên dashboard
- [ ] Bulk import URLs từ CSV
- [ ] API key auth alternative

## 🤖 AI Pair task

- Spec-driven: viết `THREAT-MODEL.md` với attack scenarios trước
- Generate test cases từ threat model
- AI review mỗi PR cho security issues

## 📤 Submission

GitHub + README + THREAT-MODEL.md + RETRO + 5-min screencast.
