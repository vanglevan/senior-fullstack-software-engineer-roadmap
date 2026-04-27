# Day 86 — JVM Internals + GC Tuning

## 🎯 Mục tiêu hôm nay

- Hiểu **HotSpot JVM** internals đủ để tune.
- Phân biệt 5 GC: Serial, Parallel, G1, ZGC, Shenandoah — khi dùng cái nào.
- Tune Spring Boot service đạt p99 < 50ms target.
- Đọc được **GC log** + xác định pause patterns.

**Effective time**: 5h.

---

## 📚 1. JVM Internals (60 min)

### 1.1. JIT compilation tiers

```
Source → bytecode → Interpreter (slow, fast startup)
                          │ hot method (10K invocations)
                          ▼
                    C1 compiler (fast compile, ok perf)
                          │ even hotter
                          ▼
                    C2 compiler (slow compile, best perf)
```

**Tiered compilation** (default Java 8+): JVM auto promotes through tiers.

**Implications**:
- Cold start slow: code chưa được JIT → load test phải có warmup.
- Throughput peaks sau ~1–2 phút (C2 ổn định).
- AOT (`jlink`, GraalVM Native): bypass JIT → fast cold, slower peak.

### 1.2. Memory layout

```
┌──────────────────────────────────────────────────┐
│  JVM Process Memory                              │
│  ┌─────────────────┐  ┌──────────────────────┐  │
│  │  Heap (-Xmx)    │  │  Non-heap            │  │
│  │  ├─ Young Gen   │  │  ├─ Metaspace        │  │
│  │  │  ├─ Eden     │  │  │   (class metadata)│  │
│  │  │  ├─ Survivor│  │  ├─ Code Cache        │  │
│  │  │  └─ Survivor│  │  │   (JIT'd code)    │  │
│  │  └─ Old Gen     │  │  ├─ Thread Stacks    │  │
│  │                 │  │  └─ Direct buffers   │  │
│  └─────────────────┘  └──────────────────────┘  │
└──────────────────────────────────────────────────┘
```

**Key insight**: container OOM thường vì non-heap (off-heap, native, threads, metaspace) **vượt limit** mà -Xmx không cover.

→ **Tổng container memory ≠ -Xmx**. Rule of thumb:
- container = `-Xmx` + ~25% overhead (metaspace, code cache, threads, direct buffers)
- Or use `-XX:MaxRAMPercentage=75` để JVM tự tính

### 1.3. Object lifecycle (Generational hypothesis)

> **Most objects die young**.

```
new Foo()  →  Eden  (most die here, cleaned in minor GC)
                │ survives 1 GC
                ▼
              Survivor 0 ↔ Survivor 1
                │ survives N GCs (tenuring threshold)
                ▼
              Old Gen (cleaned in major GC, expensive)
```

**Allocation in Eden** is **cheap** (bump pointer). **GC pause** is the cost.

### 1.4. GC algorithms

| GC | Heap size | Pause goal | Throughput | Use case |
|---|---|---|---|---|
| **Serial** | < 1GB | High | Low | Tiny apps, single-core |
| **Parallel** | < 16GB | High (sec) | **Highest** | Batch jobs |
| **G1** (default 9+) | 4–32GB | < 200ms | High | **Default** for most apps |
| **ZGC** | 8GB–16TB | **< 1ms** | High (5-15% overhead) | Low-latency services |
| **Shenandoah** | 8GB–64GB | **< 10ms** | Medium | OpenJDK alternative ZGC |

**Decision tree**:
- App p99 latency < 50ms required → ZGC or Shenandoah
- 4–16GB heap, default workload → G1
- Throughput > latency (batch, ETL) → Parallel
- Native image → Serial

**Java 25 default**: G1.

### 1.5. JVM flags every Senior should know

```bash
# Heap
-Xms512m                          # initial heap (set = Xmx for stable)
-Xmx2g                            # max heap
-XX:MaxRAMPercentage=75.0         # use 75% container memory
-XX:InitialRAMPercentage=50.0

# GC selection
-XX:+UseG1GC                      # default 9+
-XX:+UseZGC                       # low-latency
-XX:+UseShenandoahGC

# G1 tuning
-XX:MaxGCPauseMillis=200          # target pause (G1 will adjust)
-XX:G1HeapRegionSize=16m          # region size
-XX:InitiatingHeapOccupancyPercent=45  # when to start concurrent GC

# ZGC tuning
-XX:+UseZGC -XX:+ZGenerational    # generational ZGC (Java 21+)

# GC logging
-Xlog:gc*=info:file=gc.log:time,uptime:filecount=5,filesize=10M
-Xlog:safepoint                   # safepoint times
-Xlog:gc+heap=debug

# OOM diagnostics
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/heap-dumps/
-XX:OnOutOfMemoryError="kill -9 %p"

# Other
-XX:+ExitOnOutOfMemoryError       # don't try to limp along
-XX:+UseStringDeduplication       # G1 only, save memory for String-heavy
-XX:NativeMemoryTracking=summary  # for jcmd VM.native_memory
```

### 1.6. Java 25 specific (2026)

```bash
# Compact Object Headers (preview)
-XX:+UseCompactObjectHeaders      # save ~10-20% heap

# Generational ZGC (default in 25)
-XX:+UseZGC                       # generational by default

# Project Lilliput improvements built-in
```

---

## 🧪 2. Code-along — Tune a Spring Boot service (90 min)

### Step 1: Baseline measurement

```bash
# Start service with default JVM
docker run --memory=1g --cpus=2 \
  -e JAVA_OPTS="-Xms512m -Xmx512m" \
  -p 8080:8080 \
  taskflow/collaboration:1.0

# k6 test
cat > load.js <<'EOF'
import http from 'k6/http';
import { check } from 'k6';
export const options = {
  vus: 100,
  duration: '5m',
  thresholds: {
    http_req_duration: ['p(95)<200', 'p(99)<500'],
  },
};
export default function () {
  http.get('http://localhost:8080/api/tasks?page=0&size=20');
}
EOF
k6 run load.js
```

Capture: p50, p95, p99, error rate, RPS.

### Step 2: Enable GC logging

```bash
JAVA_OPTS="-Xms512m -Xmx512m \
  -Xlog:gc*=info:file=/var/log/gc.log:time,uptime:filecount=5,filesize=10M \
  -Xlog:safepoint"
```

Run load test → analyze GC log:

```bash
# Use GCViewer or GCEasy.io online
brew install gcviewer
gcviewer /var/log/gc.log
```

Key metrics:
- **Throughput** (% time NOT in GC) — target > 95%
- **Pause time avg + max** — target < 100ms p99
- **Allocation rate** — high = problem
- **Promotion rate** — high = young gen too small

### Step 3: Switch to ZGC for low-latency

```bash
JAVA_OPTS="-Xms1g -Xmx1g \
  -XX:+UseZGC -XX:+ZGenerational \
  -Xlog:gc*=info:file=/var/log/gc.log"
```

Re-run load test. Expect:
- p99 latency drop significantly (no STW pauses > 1ms)
- CPU usage slightly higher (ZGC overhead)
- Throughput similar or 5-10% lower

### Step 4: Right-size the heap

```bash
# Allocation profiling
java -XX:+UnlockDiagnosticVMOptions \
     -XX:+UnlockExperimentalVMOptions \
     -XX:NativeMemoryTracking=summary \
     -jar app.jar

# After load test
jcmd <pid> VM.native_memory summary
```

Or use async-profiler alloc mode:
```bash
./async-profiler -e alloc -d 60 -f alloc.html <pid>
```

→ See allocation hot spots. Fix top 3 (e.g., string concatenation in loop, unnecessary boxing).

### Step 5: Heap analysis with JFR

```bash
JAVA_OPTS="$JAVA_OPTS \
  -XX:+FlightRecorder \
  -XX:StartFlightRecording=duration=60s,filename=app.jfr,settings=profile"
```

Open `app.jfr` in JDK Mission Control:
- Memory tab: object distribution
- Threads tab: contention
- Method profiling: top methods by self time

### Step 6: Container-aware JVM

```bash
# Wrong way (fixed Xmx, doesn't adapt)
JAVA_OPTS="-Xmx512m"

# Right way (Java 8u191+ container-aware)
JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -XX:InitialRAMPercentage=50.0"
# In a 1Gi container → heap = 768Mi, leaves 256Mi for non-heap
```

---

## 🟢 3. Bài tập cơ bản (45 min)

### EX-1: Read a flame graph

Generate flame graph:
```bash
./async-profiler -d 60 -f flame.html -e cpu <pid>
```

Identify:
- Top 5 widest frames (hottest CPU consumers)
- Any unexpected hot frames (e.g., logging, JSON serialization)
- Lock contention (look for "park" or "lock" frames)

### EX-2: Heap distribution

```bash
jcmd <pid> GC.class_histogram | head -20
```

Identify:
- Top object types by count + size
- Any unexpected (e.g., 1M of String, large arrays)
- Memory leak suspects?

### EX-3: GC log analysis

Take GC log of 10-min load test, calculate:
- Total time in GC
- # of minor vs major GC
- p99 pause time
- Allocation rate (MB/s)
- Promotion rate (MB/s)

---

## 🟡 4. Bài tập trung bình (90 min)

### EX-4: Tune for throughput vs latency

Same service, 2 configs:

**Config A**: Optimize throughput (batch processing)
```bash
-XX:+UseParallelGC -XX:ParallelGCThreads=8 -Xms2g -Xmx2g
```

**Config B**: Optimize latency (interactive API)
```bash
-XX:+UseZGC -XX:+ZGenerational -Xms2g -Xmx2g -XX:MaxGCPauseMillis=10
```

Run same load test, compare:
- RPS sustained
- p50, p95, p99
- CPU + memory usage

Document trade-offs in `docs/gc-tuning-experiment.md`.

### EX-5: Fix allocation hot spot

Profile with async-profiler in alloc mode. Pick top allocation site → optimize.

Common fixes:
- `String.format` → `StringBuilder` or template literal
- Stream chain → traditional for loop (sometimes)
- Boxing in hot path → primitive arrays
- Repeated small allocations → object pool (last resort)

Measure: alloc rate before/after.

---

## 🔴 5. Bài tập nâng cao (90 min)

### EX-6: Build "GC Health Dashboard"

Use Micrometer + Prometheus:

```java
@Component
@RequiredArgsConstructor
public class JvmMetrics {
    @Bean
    public MeterBinder gcMetrics() { return new JvmGcMetrics(); }

    @Bean
    public MeterBinder memMetrics() { return new JvmMemoryMetrics(); }

    @Bean
    public MeterBinder threadMetrics() { return new JvmThreadMetrics(); }
}
```

Create Grafana dashboard with panels:
- Heap usage (eden, survivor, old) over time
- GC frequency (minor + major) per minute
- GC pause time distribution
- Thread count + states
- Class loader stats

Save dashboard JSON → `observability/dashboards/jvm-health.json`.

---

## 🤖 6. AI Pair Programming Task

**Prompt**:
```
Đính kèm GC log của Spring Boot service (60 phút load test):

[paste gc.log]

Phân tích:

1. GC algorithm đang dùng + suitable cho workload không?
2. Heap sizing OK không (full GC frequency, allocation pressure)?
3. P99 pause time có vượt target 100ms không? Bao nhiêu lần?
4. Nguyên nhân pause dài (mixed GC? humongous alloc?)
5. Đề xuất 3 JVM flag tweaks cụ thể với lý do.

Output: phân tích + recommended JAVA_OPTS string.
```

---

## ✅ 7. Self-check

- [ ] Phân biệt 5 GC + biết khi dùng cái nào.
- [ ] Đọc được GC log + identify pause patterns.
- [ ] Generate flame graph + tìm hot path.
- [ ] Tune heap + GC cho specific workload.
- [ ] Container-aware JVM config.
- [ ] Build JVM health dashboard.

---

## 📎 References

- 📘 *Java Performance, 2nd Ed.* — Scott Oaks (must-read)
- 📝 [Aleksey Shipilëv blog](https://shipilev.net/) — JVM perf master
- 📝 [Inside Java — JVM Internals](https://inside.java/)
- 🛠️ [async-profiler](https://github.com/async-profiler/async-profiler)
- 🛠️ [GCEasy](https://gceasy.io/) — online GC log analyzer
- 🎥 [JVM tuning talks](https://www.youtube.com/results?search_query=jvm+tuning+shipilev)

---

## 📝 Daily journal prompt

> Service hiện tại của bạn: GC algorithm gì? P99 pause bao nhiêu? Đã đo bao giờ chưa, hay chỉ "feel"?
