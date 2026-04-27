# Day 58: Production Checklist - Sẵn sàng cho real users

## 🎯 Mục tiêu

- Có checklist toàn diện trước khi ship production
- Tránh "chạy local OK, prod 5xx storm"
- Hiểu các tầng concern: security, performance, reliability, observability, ops
- Biết tradeoff: 80% checklist ship được, 100% impossible
- Build "go-live" runbook cho team

**Time budget**: 6 hours

---

## 📚 Lý thuyết (45 min)

### 1. Tại sao production khác nghiệt hơn dev

| Aspect | Dev | Production |
|---|---|---|
| Concurrency | 1 user (you) | 1000+ users |
| Latency | Localhost ms | Internet 10-500ms, occasional spikes |
| Failure | Tests pass = OK | Hardware fail, network partition, dependency timeout |
| Data | 10 rows seed | 10M rows, hot keys, skew |
| Attack | Không có | Bots, scrapers, spammers, hostile actors |
| Observability | console.log | Cần metrics, traces, logs structured |
| Operations | Restart laptop | 24/7, no downtime, on-call |
| Cost | Free tier | $$$, optimize compute/storage |

### 2. The 5 Pillars of Production Readiness

1. **Security** — auth, authz, secrets, deps, OWASP
2. **Reliability** — health checks, retries, timeouts, circuit breakers, graceful shutdown
3. **Performance** — load tested, bottlenecks identified, autoscaling
4. **Observability** — metrics, traces, logs, alerts, dashboards
5. **Operability** — runbooks, deploy/rollback, on-call rotation

### 3. Anti-patterns "ship and pray"

- "Tests pass on CI" mà không load test
- Secrets committed in git history
- No backup of DB
- Single AZ, single instance
- No graceful shutdown — SIGTERM khô maple, in-flight requests fail
- No alerts — phát hiện vấn đề từ user complaint
- Deploy = ssh + restart manual
- "Fix forward" mindset — không có rollback
- Magic env vars khắp nơi, không doc

---

## 📋 The Production Checklist (Master)

### A. Security (60 min để verify)

**Auth & Authz**:
- [ ] Tất cả endpoints (trừ public) có auth check
- [ ] Authz check ở tier service (không chỉ controller)
- [ ] Admin endpoints có role check + audit log
- [ ] JWT signing key trong secret manager (KHÔNG hardcode, KHÔNG env file commit)
- [ ] JWT expiration ngắn (access ≤ 15min, refresh ≤ 7d)
- [ ] Refresh token rotation enforced
- [ ] Password hashing: bcrypt cost ≥ 12, hoặc Argon2id
- [ ] Rate limit login endpoint (5/min/IP)
- [ ] Account lockout sau N fail attempts
- [ ] Email verification trước khi access
- [ ] OAuth state + PKCE cho login social

**Input validation**:
- [ ] Mọi input validate (Bean Validation / Zod)
- [ ] Max length cho strings (tránh DoS qua giant payloads)
- [ ] Whitelist (không blacklist) cho enums
- [ ] File upload: size limit + MIME check + virus scan (nếu critical)
- [ ] SQL: parameterized queries only, no string concat
- [ ] HTML: escape output, CSP header
- [ ] CSRF protection (cho cookie-based auth)

**Secrets**:
- [ ] `.env` trong `.gitignore`
- [ ] `git secrets --scan` history không có leak
- [ ] Secrets rotation plan (DB password, API keys ≤ 90d)
- [ ] Cloud secret manager (AWS SSM, GCP Secret Manager, Vault)
- [ ] Secrets không log (filter request/response trong logger)

**Headers**:
- [ ] HTTPS only (HSTS header)
- [ ] CSP appropriate
- [ ] X-Frame-Options: DENY (hoặc allow specific)
- [ ] X-Content-Type-Options: nosniff
- [ ] Referrer-Policy: strict-origin-when-cross-origin
- [ ] CORS chỉ allow domains cần

**Dependencies**:
- [ ] `pnpm audit` / `mvn dependency-check` clean (no CRITICAL/HIGH)
- [ ] Dependabot/Renovate enabled
- [ ] Image base updated (Alpine/distroless gần đây)
- [ ] Trivy scan trong CI

### B. Reliability (45 min)

**Health checks**:
- [ ] `/actuator/health/liveness` — process alive
- [ ] `/actuator/health/readiness` — sẵn sàng accept traffic
- [ ] Readiness check DB, Redis, downstream deps
- [ ] Liveness KHÔNG check downstream (chỉ self)

**Timeouts & Retries**:
- [ ] HTTP client timeout (≤ 5s default)
- [ ] DB query timeout
- [ ] Retry với exponential backoff + jitter
- [ ] Idempotency key cho POST/PUT/DELETE
- [ ] Circuit breaker cho external services (Resilience4j)

**Graceful shutdown**:
- [ ] Spring `server.shutdown=graceful`
- [ ] Drain connections trước SIGKILL
- [ ] Kubernetes `terminationGracePeriodSeconds` ≥ shutdown time
- [ ] preStop hook + readinessProbe fail trước

**Data**:
- [ ] DB backup automated (daily + WAL/PITR)
- [ ] Backup restore tested (last 30d)
- [ ] Migrations idempotent (Flyway versioned, không edit applied)
- [ ] No destructive migration without backup
- [ ] Soft delete cho sensitive data (compliance)

**Multi-instance**:
- [ ] Stateless (no in-memory session)
- [ ] Sticky session OFF (hoặc explicit lý do)
- [ ] Cron jobs có lock (ShedLock) — không double-run
- [ ] Cache eviction strategy (TTL, max size)

### C. Performance (45 min)

**Baseline**:
- [ ] Load test với k6/Gatling: target RPS ≥ peak forecast × 2
- [ ] P95 latency < SLA (vd 200ms cho API)
- [ ] Error rate < 0.1%
- [ ] No memory leak (chạy 1h ổn định)

**DB**:
- [ ] All queries có index plan reviewed
- [ ] Slow query log enabled
- [ ] Connection pool size phù hợp (≤ DB max_connections / N instances)
- [ ] N+1 queries audited (Hibernate, JPA — log SQL trong test)
- [ ] Pagination giới hạn (max 100/page)

**Cache**:
- [ ] Redis cho hot reads
- [ ] Cache key naming convention
- [ ] TTL phù hợp (không infinite)
- [ ] Stampede protection (lock, randomized TTL)

**Frontend**:
- [ ] Lighthouse score ≥ 80 trên Performance/Accessibility
- [ ] Bundle size analyzed (no accidental import giant lib)
- [ ] Lazy load routes
- [ ] CDN cho static assets
- [ ] Preconnect/preload cho critical resources

### D. Observability (45 min)

**Metrics** (Prometheus):
- [ ] App-level: http_server_requests_seconds, jvm_memory_used, db_pool_active
- [ ] Business: orders_placed_total, signups_total
- [ ] Frontend: Core Web Vitals (LCP, INP, CLS)

**Traces** (OpenTelemetry):
- [ ] Tracing enabled, propagation cross-services
- [ ] Sampling: 100% errors, 1-10% success
- [ ] Custom spans cho critical flows

**Logs**:
- [ ] Structured JSON
- [ ] Correlation ID (traceId) trong mọi log line
- [ ] Log level production: INFO (not DEBUG)
- [ ] No PII trong logs
- [ ] Logs shipped tới Loki/CloudWatch

**Alerts**:
- [ ] 5xx rate > 1% → P1
- [ ] P95 latency > SLA → P2
- [ ] Disk usage > 80% → P2
- [ ] Memory > 90% → P2
- [ ] DB connection pool saturated → P1
- [ ] Cert expiring < 14d → P3
- [ ] Daily backup failed → P1
- [ ] Each alert có runbook link

**Dashboards**:
- [ ] Service overview (RPS, latency, errors)
- [ ] Per-endpoint breakdown
- [ ] Dependency health (DB, cache, external APIs)
- [ ] Business KPIs (real-time)

### E. Operations (30 min)

**Deploy**:
- [ ] CI/CD pipeline green
- [ ] Blue/green hoặc canary deploy
- [ ] Rollback < 5 min
- [ ] Migration strategy: backwards-compatible (V0/V1 coexist)
- [ ] Feature flags cho risky changes

**Documentation**:
- [ ] README quick-start
- [ ] Architecture diagram
- [ ] ADRs cho key decisions
- [ ] Runbook cho top 5 alerts
- [ ] On-call playbook
- [ ] Disaster recovery plan

**On-call**:
- [ ] Rotation schedule
- [ ] PagerDuty/OpsGenie configured
- [ ] Escalation policy
- [ ] Post-mortem template
- [ ] Blameless culture

**Compliance** (nếu cần):
- [ ] GDPR: data export, delete endpoints
- [ ] PCI: SAQ assessment (nếu xử lý card)
- [ ] SOC 2: access logs, change management
- [ ] Audit trail cho admin actions

---

## 🧪 Code-along: Setup checklist cho TaskFlow capstone (120 min)

### Section 1: Security audit (30 min)

```bash
# Java deps
mvn dependency-check:check
# → check report tại target/dependency-check-report.html

# Frontend deps
pnpm audit --audit-level high

# Image scan
trivy image taskflow-api:latest

# Secret scan history
git log -p | grep -i "password\|api_key\|secret" | head -50
```

Fix issues (bump versions hoặc add exception with justification).

### Section 2: Health checks endpoint (15 min)

```java
// Spring Boot 4 actuator
@Configuration
public class HealthConfig {
    @Bean
    HealthIndicator dbHealth(DataSource ds) {
        return () -> {
            try (var conn = ds.getConnection()) {
                conn.isValid(2);
                return Health.up().build();
            } catch (Exception e) {
                return Health.down(e).build();
            }
        };
    }
}
```

`application.yml`:
```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      show-details: when-authorized
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

`Dockerfile` healthcheck:
```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -f http://localhost:8080/actuator/health/liveness || exit 1
```

### Section 3: Load test với k6 (30 min)

`load-test.js`:
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 50 },
    { duration: '5m', target: 200 },
    { duration: '2m', target: 0 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<200'],
    http_req_failed: ['rate<0.01'],
  },
};

const BASE = 'https://taskflow.example.com';
let token;

export function setup() {
  const res = http.post(`${BASE}/api/v1/auth/login`, JSON.stringify({
    email: 'load-test@example.com',
    password: 'TestPass123!',
  }), { headers: { 'Content-Type': 'application/json' } });
  return { token: res.json('accessToken') };
}

export default function (data) {
  const headers = { 'Authorization': `Bearer ${data.token}` };
  const r1 = http.get(`${BASE}/api/v1/tasks`, { headers });
  check(r1, { 'list tasks 200': (r) => r.status === 200 });
  sleep(1);
  const r2 = http.post(`${BASE}/api/v1/tasks`, JSON.stringify({
    title: `Task ${__VU}-${__ITER}`,
    description: 'Load test task',
  }), { headers: { ...headers, 'Content-Type': 'application/json' } });
  check(r2, { 'create task 201': (r) => r.status === 201 });
  sleep(2);
}
```

```bash
k6 run load-test.js
# → check P95 < 200ms? error rate < 1%?
```

### Section 4: Alerts setup (Prometheus + Alertmanager) (30 min)

`prometheus/alerts.yml`:
```yaml
groups:
  - name: taskflow
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
          / sum(rate(http_server_requests_seconds_count[5m])) > 0.01
        for: 5m
        labels:
          severity: page
        annotations:
          summary: "5xx rate > 1% on {{ $labels.app }}"
          runbook: "https://wiki.example.com/runbook/high-5xx"

      - alert: HighLatency
        expr: |
          histogram_quantile(0.95,
            sum(rate(http_server_requests_seconds_bucket[5m])) by (le, uri)
          ) > 0.5
        for: 10m
        labels:
          severity: warn

      - alert: DBPoolSaturated
        expr: hikaricp_connections_active / hikaricp_connections_max > 0.9
        for: 5m
        labels:
          severity: page

      - alert: DiskHigh
        expr: 100 - (node_filesystem_avail_bytes / node_filesystem_size_bytes * 100) > 85
        for: 15m
```

### Section 5: Runbook template (15 min)

Tạo `docs/runbooks/high-5xx.md` (xem template Day 55).

---

## 🟢 Bài tập cơ bản (45 min)

### Exercise 1: Audit secrets

Run on capstone repo:
```bash
docker run --rm -v $(pwd):/repo zricethezav/gitleaks detect --source /repo --verbose
```

Document findings, remediate.

### Exercise 2: Health check verify

Stop DB → check `/actuator/health/readiness` → should return 503. Restart DB → return 200.

### Exercise 3: Load test một endpoint

k6 script test `GET /api/v1/tasks` 100 RPS in 5 min. Plot results.

---

## 🟡 Bài tập trung bình (60 min)

### Exercise 4: Run full checklist

Capstone TaskFlow project — go through full checklist (A-E). Mark done/not-done. Open issues cho không-done items, prioritize.

### Exercise 5: Blameless post-mortem template

Tạo template `docs/postmortems/TEMPLATE.md`:
- Summary, Impact, Detection, Response, Root cause, Action items
- "What went well", "What went wrong", "Where we got lucky"

Apply cho 1 fictional incident (vd "DB pool exhausted dẫn đến 30 min downtime"). Write full post-mortem.

---

## 🔴 Bài tập nâng cao (75 min)

### Exercise 6: Chaos test

Setup chaos experiment với Litmus hoặc thủ công:
1. Kill 1 of 3 API pods → verify service vẫn responds (LB drain)
2. Stop Redis → verify graceful degradation (read DB direct)
3. Block DB port via iptables → verify retries + circuit breaker
4. Spike traffic 10x → verify autoscaling kicks in
5. Disk full simulation → verify alert fires

Document each scenario: expected behavior vs actual. Fix gaps.

---

## 🤖 AI Pair Programming Task (mandatory)

**Production readiness review với Claude**:

1. Bảo Claude:
   > "Đây là toàn bộ codebase TaskFlow [paste tree + key files]. Audit cho production readiness theo 5 pillars (security/reliability/performance/observability/operability). Output Markdown với severity (critical/high/medium/low) và remediation steps."

2. Triage findings:
   - Critical: fix trước go-live
   - High: fix trong sprint 1 sau go-live
   - Medium/Low: backlog

3. Tạo issues GitHub cho từng item, link runbook nếu có.

---

## ✅ Self-check

- [ ] Security checklist 100% green (hoặc documented exceptions)
- [ ] Load test P95 < SLA target
- [ ] Health checks (liveness + readiness) implemented đúng
- [ ] Top 5 alerts configured + runbooks written
- [ ] Backup strategy tested (restore từ backup successful)
- [ ] Rollback rehearsed
- [ ] On-call playbook reviewed với team

## 📎 References

- [12 Factor App](https://12factor.net/)
- [Google SRE Book](https://sre.google/sre-book/)
- Will Larson — *An Elegant Puzzle*
- [OWASP Top 10](https://owasp.org/Top10/)
- [Production Readiness Review Template (Google)](https://landing.google.com/sre/sre-book/chapters/evolving-sre-engagement-model/)
- [k6 Load Testing](https://k6.io/docs/)
- [Resilience4j](https://resilience4j.readme.io/)

## 📝 Daily journal

> Item nào trong checklist trước nay bạn skip "vì project nhỏ"? Cái nào regret nhất khi miss? Production incident gần nhất bạn handle — nguyên nhân thuộc pillar nào? Đã có alert/runbook chưa?
