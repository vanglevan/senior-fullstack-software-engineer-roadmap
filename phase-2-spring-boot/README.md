# Phase 2 — Spring Boot Core (Days 11-22)

> **Goal**: Build production-ready REST API với Spring Boot 4 — REST + JPA + Security + Test đầy đủ.

## Tại sao quan trọng?

Spring Boot là engine kiếm cơm. 12 ngày là minimum để cover REST + Data + Security + Test ở mức Middle. Đây là phase dài nhất trong foundation vì backend là "máu" của Senior fullstack.

## Ngày học

| Day | File | Topic | Key concepts |
|---|---|---|---|
| 11 | `day-11.md` | Spring Core (IoC, DI, Beans) | `@Component`, `@Autowired`, lifecycle |
| 12 | `day-12.md` | Spring Boot 4 fundamentals | Auto-config, profiles, properties |
| 13 | `day-13.md` | REST API basics | `@RestController`, DTOs, `ResponseEntity` |
| 14 | `day-14.md` | Validation + Exception handling | `@Valid`, `@ControllerAdvice`, RFC 7807 |
| 15 | `day-15.md` | Spring Data JPA — Entities | `@Entity`, relationships, lifecycle |
| 16 | `day-16.md` | Spring Data JPA — Queries | JPQL, Specifications, Projections |
| 17 | `day-17.md` | Flyway + Profiles + Config | Database migrations, env-based config |
| 18 | `day-18.md` | Unit testing (Mockito) | Service layer testing |
| 19 | `day-19.md` | Integration testing (Testcontainers) | Real DB tests |
| 20 | `day-20.md` | Spring Security 7 + JWT | Authentication |
| 21 | `day-21.md` | Method security + RBAC | Authorization patterns |
| 22 | `day-22.md` | Mini-project: Bookstore REST API | Tổng hợp Phase 2 |

## End-of-phase checklist

- [ ] Build được REST API có CRUD đầy đủ
- [ ] Có validation + exception handling đúng RFC 7807
- [ ] JPA entities với relationships đúng
- [ ] Flyway migrations chạy được
- [ ] JWT auth hoạt động
- [ ] Test coverage > 70% (unit + integration)
- [ ] Mini-project bookstore live trên local

## Tiếp theo

→ `phase-3-angular-foundation/` (Days 23-32)
