# Phase 5 — Fullstack Integration (Days 41-50)

> **Goal**: Connect BE + FE thành 1 app deployed lên cloud. Dockerize, CI/CD, observability cơ bản.

## Tại sao quan trọng?

Đây là phase "ráp" — kết nối những gì đã học ở Phase 1-4 thành 1 hệ thống chạy thật. Đây cũng là lúc bạn lần đầu chạm DevOps thật sự (Docker, K8s, CI/CD).

## Ngày học

| Day | File | Topic | Key concepts |
|---|---|---|---|
| 41 | `day-41.md` | Connect FE ↔ BE — CORS, proxy | Spring CORS config, Angular proxy |
| 42 | `day-42.md` | OpenAPI + codegen | Contract-first API |
| 43 | `day-43.md` | Auth flow end-to-end | Login, refresh token, logout |
| 44 | `day-44.md` | File upload + media | Multipart, S3-compatible storage |
| 45 | `day-45.md` | Dockerize backend + frontend | Multi-stage builds, BuildKit |
| 46 | `day-46.md` | Docker Compose dev env | Postgres + Redis + app |
| 47 | `day-47.md` | GitHub Actions CI | Test, build, scan |
| 48 | `day-48.md` | Deploy lên cloud (Fly.io / Railway / GCP) | First production deploy |
| 49 | `day-49.md` | Observability cơ bản — logs + metrics | Spring Actuator, structured logs |
| 50 | `day-50.md` | Mini-project: TaskFlow v0.1 | Tổng hợp Phase 5 |

## End-of-phase checklist

- [ ] FE + BE chạy được trên local Docker Compose
- [ ] CI pipeline pass: test + build + scan
- [ ] App deployed lên cloud, có URL public
- [ ] Auth flow login → refresh → logout đầy đủ
- [ ] Logs có structure (JSON), metrics expose
- [ ] TaskFlow v0.1 — bộ khung cho capstone

## Tiếp theo

→ `phase-6-agentic-and-capstone/` (Days 51-60)
