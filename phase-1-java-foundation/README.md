# Phase 1 — Modern Java Foundation (Days 4-10)

> **Goal**: Code Java 25 hiện đại — Records, Virtual Threads, Pattern Matching, Streams. Sẵn sàng vào Spring Boot 4.

## Tại sao quan trọng?

Spring Boot 4 chạy trên Java 25 và tận dụng các features mới (Records, Virtual Threads, Pattern Matching). Nếu vẫn code "Java 8 style" → code Spring Boot sẽ rất verbose và miss best practices.

## Ngày học

| Day | File | Topic | Key concepts |
|---|---|---|---|
| 4 | `day-04.md` | Java 25 syntax modern | `var`, text blocks, switch expressions |
| 5 | `day-05.md` | Records + Sealed types | Immutable data, exhaustive matching |
| 6 | `day-06.md` | Streams + Optional + Lambdas | Functional Java |
| 7 | `day-07.md` | Virtual Threads + Structured Concurrency | Loom era concurrency |
| 8 | `day-08.md` | Maven 4 deep dive | POM, lifecycle, multi-module |
| 9 | `day-09.md` | JUnit 5 + AssertJ + Mockito | Testing fundamentals |
| 10 | `day-10.md` | Mini-project: CLI todo manager | Tổng hợp Phase 1 |

## End-of-phase checklist

- [ ] Viết được class với Records + Sealed types
- [ ] Hiểu khi nào dùng Stream vs for-loop
- [ ] Dùng được Virtual Threads cho I/O-bound tasks
- [ ] Maven multi-module build chạy được
- [ ] CLI todo app sử dụng Records, Virtual Threads, có test coverage > 70%

## Tiếp theo

→ `phase-2-spring-boot/` (Days 11-22)
