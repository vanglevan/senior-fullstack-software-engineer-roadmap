# Day 71 — System Design Fundamentals + Estimation

## 🎯 Mục tiêu hôm nay

- Master **back-of-envelope estimation** — số liệu mọi engineer phải thuộc.
- Hiểu **latency hierarchy** (L1 → network) ở mức intuitive.
- Apply **4-step framework**: Requirements → API → Data → Scale.
- Giải quyết được 3 estimation problems chuẩn interview.

**Effective time**: 4–5h.

---

## 📚 1. Numbers every engineer should know (60 min)

### 1.1. Latency hierarchy

| Operation | Time | Reference |
|---|---|---|
| L1 cache reference | 0.5 ns | |
| Branch mispredict | 5 ns | |
| L2 cache reference | 7 ns | 14× L1 |
| Mutex lock/unlock | 25 ns | |
| Main memory reference | 100 ns | 200× L1 |
| Compress 1KB w/ Snappy | 3 μs | |
| Send 1KB over 1 Gbps | 10 μs | |
| Read 4KB random from SSD | 150 μs | |
| Read 1MB sequential from memory | 250 μs | |
| Round-trip in same datacenter | 500 μs | |
| Read 1MB sequential from SSD | 1 ms | 4× memory |
| HDD seek | 10 ms | |
| Read 1MB sequential from HDD | 20 ms | |
| Send packet CA→Netherlands→CA | 150 ms | |

**Mental model**:
- L1 cache: 1 second
- Memory: 3 minutes
- SSD: 1 hour
- Network same DC: 8 minutes
- Cross-continent: 4 years

→ **Why this matters**: nếu request hit cache (memory) thay vì DB (SSD or network) → 100–1000x faster. Đây là lý do caching là pattern #1 cho perf.

### 1.2. Storage / Throughput numbers

| Resource | Capacity / Throughput |
|---|---|
| 1 server (modern, 2026) | 64–128 cores, 256GB–1TB RAM |
| Postgres single instance | ~10K–50K QPS read, 1K–10K writes |
| Redis single instance | ~100K QPS |
| Kafka single broker | ~1M msgs/sec |
| Single SSD random read | ~100K IOPS |
| 1 Gbps network | 125 MB/s |
| 10 Gbps network | 1.25 GB/s |
| AWS S3 bandwidth per prefix | 5500 GET/s, 3500 PUT/s |
| HTTP request size (typical) | 1–10 KB |
| HTTP response size (API) | 1–100 KB |
| Web page (typical) | 2–5 MB |

### 1.3. Time conversions

| Time | Seconds |
|---|---|
| 1 day | 86,400 (~10⁵) |
| 1 month | 2.5M (~2.5×10⁶) |
| 1 year | 31.5M (~3×10⁷) |

→ "1M users sending 10 msgs/day" = 10M msgs/day = ~115 msgs/sec average. Peak = 3–5x avg = ~500 msgs/sec.

### 1.4. Powers of 2 (storage)

| Power | Value | ~Decimal |
|---|---|---|
| 2¹⁰ | 1,024 | 1K |
| 2²⁰ | 1,048,576 | 1M |
| 2³⁰ | ~10⁹ | 1G |
| 2⁴⁰ | ~10¹² | 1T |

---

## 📚 2. The 4-step Framework (60 min)

### Step 1: Requirements (5–10 min)

#### Functional
- Who are users?
- What can they do? (list 3–5 main features)
- What's IN scope, what's OUT?

#### Non-functional
- **Scale**: # users? # active? read/write ratio?
- **Latency**: target p50, p99?
- **Availability**: 99%? 99.9%? 99.99%?
- **Consistency**: strong? eventual? read-your-writes?
- **Durability**: can lose 0% data? 0.001%?

### Step 2: API Design (5–10 min)

- 3–5 main endpoints
- Request/response shape
- Auth strategy
- Error handling

```
POST /api/messages         { channelId, text } → { messageId, timestamp }
GET  /api/messages?channel=&before=&limit=  → { messages[], cursor }
```

### Step 3: Data Model (10 min)

- Entities + relationships
- Storage choice (SQL? NoSQL? Both?)
- Indexes
- Estimated size

```
users      (id, email, ...) — 1KB × 10M = 10GB
messages   (id, channel_id, user_id, text, ts) — 200B × 1B/year = 200GB/year
```

### Step 4: Scale & Bottlenecks (15–20 min)

- Where will it break first?
- Add: cache, replicas, sharding, queues
- Draw architecture diagram with each component justified

```
Browser ──► CDN ──► API Gateway ──► [App servers ×N]
                                       │
                                       ├──► Redis (cache, hot keys)
                                       ├──► Postgres primary (writes)
                                       ├──► Postgres replicas ×3 (reads)
                                       └──► Kafka ──► [Workers] ──► Search index
```

---

## 🧪 3. Worked Example: Design URL Shortener (90 min)

### Step 1: Requirements

**Functional**:
- POST /shorten { longUrl } → shortUrl
- GET /:code → 302 redirect
- Custom alias optional
- Analytics: count clicks per short URL

**Non-functional**:
- 100M new URLs/month
- 100B clicks/month (1000x reads vs writes)
- p99 redirect < 100ms
- 99.9% uptime
- URLs never expire (durability critical)

### Step 2: Estimation

```
Writes:  100M/month = 100M / 2.5M = 40 writes/sec average. Peak 5x = 200/s. ✅ trivial.
Reads:   100B/month = 40K reads/sec avg. Peak 5x = 200K/sec. ⚠️ need caching.

Storage: 100M URLs/month × 12 = 1.2B/year × 500 bytes = 600GB/year. ✅ Postgres OK.
Bandwidth: redirect = ~500 bytes response. 200K req/sec × 500B = 100MB/sec = 800Mbps. OK.

Cache: 80/20 rule → 20% of URLs = 80% traffic.
       = 240M URLs hot → 240M × 500B = 120GB. ⚠️ multi-node Redis cluster.
```

### Step 3: API

```
POST /shorten         { url, customAlias? } → 201 { shortUrl, code }
GET  /:code            → 302 Location: longUrl
GET  /:code/stats      → { clicks, lastClicked, ... }
```

Code generation: base62 encode of auto-increment ID, OR random 7-char (62^7 = 3.5 trillion).

### Step 4: Data

```sql
CREATE TABLE urls (
  code        VARCHAR(10) PRIMARY KEY,
  long_url    TEXT NOT NULL,
  user_id     UUID NULL,
  created_at  TIMESTAMP NOT NULL DEFAULT now(),
  click_count BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_urls_user ON urls(user_id) WHERE user_id IS NOT NULL;
```

### Step 5: Scale

```
              ┌────────────┐
              │   CDN      │ — cache 302 responses (TTL 1h)
              └─────┬──────┘
                    │
              ┌─────▼──────┐
              │  Gateway   │
              └─────┬──────┘
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
    [API ×10]  [API ×10]   [API ×10]   — stateless app
        │           │           │
        ├───────────┴───────────┤
        ▼                       ▼
    ┌────────────┐         ┌────────────┐
    │ Redis      │         │ Postgres   │
    │ Cluster    │         │ + replicas │
    │ (hot URLs) │         └────────────┘
    └────────────┘
```

**Click counting**: don't UPDATE row on every click (lock contention). Instead:
- Append to Kafka topic `clicks`
- Worker batches writes every 5s

→ Decouples read path from analytics.

**Code generation race**: 2 nodes generate same random code → DB unique constraint catches → retry. Or use distributed ID (Snowflake).

---

## 🟢 4. Bài tập cơ bản (45 min)

### EX-1: Estimate Twitter timeline read QPS

- 500M MAU, 200M DAU
- Each user opens app 3×/day
- Each session views 50 tweets
- Compute: requests/sec for timeline endpoint

**Answer**: 200M × 3 / 86400 = ~7K sessions/sec. Each = 1 timeline request → ~7K QPS for timeline. With peak 3x → 20K QPS.

### EX-2: Storage for Instagram

- 100M users, each uploads 1 photo/week, photo 2MB
- Compute storage growth/year + bandwidth

**Answer**: 100M × 52 = 5.2B photos/year × 2MB = 10.4 PB/year.

### EX-3: Design rate limit

100K requests/sec global, allow 10 req/min per user. How many concurrent users supported?

**Answer**: 100K × 60 = 6M req/min total. 6M / 10 = 600K active users/min that hit limit. Storage for rate limit (sliding window): 600K keys × 100 bytes = 60MB Redis. ✅ trivial.

---

## 🟡 5. Bài tập trung bình (90 min)

### EX-4: Design Pastebin

Spec:
- Users paste text, get short URL
- Optional expiration (1h, 1d, 1w, never)
- Public or private (with password)
- Syntax highlighting
- 1M new pastes/day, 10M reads/day, average paste 10KB

**Output**: 2-page design doc covering:
- API design
- Data model + storage
- Caching strategy
- Expiration handling
- Estimated bandwidth + storage costs
- Top 3 risks

### EX-5: Capacity model spreadsheet

Make a Google Sheet template với inputs:
- # users
- DAU/MAU ratio
- Avg sessions/day
- Avg requests/session
- Avg request/response size

Outputs:
- QPS avg/peak
- Bandwidth in/out
- Storage growth/year
- Server count needed (assume 5K QPS/server)

→ Use này cho mọi system design problem sau này.

---

## 🔴 6. Bài tập nâng cao (90 min)

### EX-6: Build "Latency calculator" CLI

Java CLI app:
- Input: list of operations (cache hit, cache miss → DB, network call → service B, ...)
- Output: estimated p50, p99 latency for full request

```
$ ./latency-calc --request "cache_miss db_query network_call"
p50: 12ms
p99: 250ms
breakdown:
  cache_miss:     2ms (sequential)
  db_query:       5ms
  network_call:   5ms
  jitter buffer: ...
```

→ Internalize feel for compounding latency.

---

## 🤖 7. AI Pair Programming Task

**Prompt**:
```
Tôi đang luyện system design interview. Hãy đóng vai interviewer.

Question: Design Uber's "real-time driver location tracking" system.

Quy tắc:
- Bạn hỏi câu hỏi clarifying như interviewer thật.
- Sau khi tôi clarify requirements, bạn để tôi propose architecture.
- Bạn challenge mọi quyết định: "Tại sao chọn X thay vì Y?"
- Cuối cùng, đưa feedback: 3 strengths, 3 weaknesses, 3 follow-ups Senior interview thường hỏi.

Bắt đầu bằng câu hỏi clarifying đầu tiên.
```

→ Tập 3 problem khác nhau với prompt này.

---

## ✅ 8. Self-check

- [ ] Thuộc lòng latency hierarchy (cache, memory, SSD, network).
- [ ] Estimate QPS / storage / bandwidth trong 5 phút.
- [ ] Apply 4-step framework cho problem mới.
- [ ] Explain trade-offs của 3 storage choices (SQL, NoSQL, KV).
- [ ] Identify bottleneck thứ nhất trong design 3 phút.

---

## 📎 References

- 📘 [System Design Primer](https://github.com/donnemartin/system-design-primer)
- 📘 *System Design Interview, Vol 1* — Alex Xu (Ch. 1–4)
- 📝 [Latency Numbers Every Programmer Should Know](https://gist.github.com/jboner/2841832)
- 📝 [Hussein Nasser — Back-of-envelope](https://www.youtube.com/c/HusseinNasser-software-engineering)
- 🎥 [ByteByteGo — System Design 101](https://www.youtube.com/c/ByteByteGo)

---

## 📝 Daily journal prompt

> Estimate cho service hiện tại của bạn: peak QPS, storage growth/year, bandwidth/month. So với capacity hiện tại, còn dư bao nhiêu %?
