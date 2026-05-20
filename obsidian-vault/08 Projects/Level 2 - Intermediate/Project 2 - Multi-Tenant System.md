---
tags:
  - project
  - intermediate
  - future
type: project
level: L2
status: future
technologies: ["NestJS", "TypeScript", "PostgreSQL", "Redis", "Docker", "CI/CD"]
deployed: false
recruiter_impact: "7/10 — Shows production thinking"
created: 2026-05-20
---

# Project 2: Multi-Tenant Task Management API

> **Your first production-quality project. This one stands out.**

---

## Overview

| Detail | Value |
|--------|-------|
| **Level** | L2 — Intermediate |
| **Stack** | NestJS + TypeScript + PostgreSQL + Redis + Docker + CI/CD |
| **Timeline** | 4-6 weeks |
| **Difficulty** | 6/10 |
| **Recruiter Impact** | 7/10 — Shows production thinking |

---

## Why This Project Differentiates You

Most juniors build single-user todo apps. This project demonstrates:
- **Multi-tenancy** — real SaaS pattern
- **Role-based access** — admin/manager/member
- **Real-time features** — WebSocket notifications
- **File storage** — S3 integration
- **Complex SQL** — proper schema with migrations
- **Caching** — Redis for performance

---

## Features

- [ ] Organizations/teams/users with multi-tenancy
- [ ] Role-based access control (admin/manager/member)
- [ ] Task CRUD with assignments, due dates, priorities
- [ ] Comments on tasks
- [ ] Real-time notifications (WebSockets)
- [ ] File attachments (S3)
- [ ] Activity log / audit trail
- [ ] Search + filtering across tasks
- [ ] Rate limiting

---

## Architecture

```
NestJS API Gateway
  ├── Auth Module (JWT)
  ├── Organizations Module
  ├── Tasks Module
  ├── Notifications Module (WebSocket)
  ├── Files Module (S3)
  └── Activity Module
        ↕
PostgreSQL (Primary) + Redis (Cache + Pub/Sub)
```

---

## Deployment

- **Docker Compose** (api + db + redis)
- **CI/CD:** GitHub Actions
- **Hosting:** AWS EC2 or DigitalOcean
- **Domain:** Custom domain with HTTPS

---

## Recruiter Notes

> "This project shows production thinking — organizations, roles, real-time, proper DB design, caching, file storage. This is not a tutorial project."

---

## References

- [[NestJS]]
- [[PostgreSQL]]
- [[Redis]]
- [[AWS S3]]
- [[WebSockets]]
