# Phase 3 — Angular Foundation (Days 23-32)

> **Goal**: Build SPA với Angular 21 hiện đại — Signals-first, Standalone Components, Control Flow.

## Tại sao quan trọng?

Angular 21 đã chuyển hoàn toàn sang Signals-first và Standalone APIs. Code "Angular cũ" (Module-based, RxJS-everywhere) sẽ outdated trong vòng 1-2 năm. Học đúng từ đầu là tiết kiệm thời gian.

## Ngày học

| Day | File | Topic | Key concepts |
|---|---|---|---|
| 23 | `day-23.md` | Angular 21 setup + Standalone | `bootstrapApplication`, no NgModules |
| 24 | `day-24.md` | Components + Templates + Control Flow | `@if`, `@for`, `@switch` |
| 25 | `day-25.md` | Signals — fundamentals | `signal()`, `computed()`, `effect()` |
| 26 | `day-26.md` | DI + Services | `inject()`, `providedIn: 'root'` |
| 27 | `day-27.md` | Routing + Lazy Loading | Standalone routes, guards |
| 28 | `day-28.md` | HttpClient + RxJS basics | `httpResource`, signals interop |
| 29 | `day-29.md` | Reactive Forms (typed) | `FormGroup`, validators, signals |
| 30 | `day-30.md` | Component patterns | Smart vs presentational, content projection |
| 31 | `day-31.md` | Testing (Vitest + TestBed) | Unit tests, component tests |
| 32 | `day-32.md` | Mini-project: Blog reader | Tổng hợp Phase 3 |

## End-of-phase checklist

- [ ] Hiểu rõ Signals (signal/computed/effect) khi nào dùng
- [ ] Standalone components, không còn dùng NgModules
- [ ] Reactive forms với strict typing
- [ ] HttpClient + httpResource integrate với signals
- [ ] Lazy loading + route guards
- [ ] Mini-project blog reader chạy được

## Tiếp theo

→ `phase-4-angular-advanced/` (Days 33-40)
