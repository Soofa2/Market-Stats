---
tags:
  - phase
  - roadmap
  - active
phase: 1
months: "1-3"
status: active
created: 2026-05-20
---

# Phase 1: Foundation (Months 1-3)

> **Goal:** JavaScript mastery → First deployed Node.js API

---

## Focus Areas

- **Primary:** JavaScript deep dive (event loop, closures, async)
- **Secondary:** Node.js basics → Express.js
- **Tertiary:** PostgreSQL + Docker + Git

---

## Weekly Breakdown

### Month 1 — JavaScript Foundations
| Week | Topic | Deliverable |
|------|-------|-------------|
| 1 | [[JavaScript Core]] — variables, types, functions | Notes + exercises |
| 2 | [[JavaScript Core]] — objects, arrays, destructuring | Notes + exercises |
| 3 | [[Event Loop]] + [[Closures and Scope]] | Deep notes |
| 4 | [[Async JavaScript]] — callbacks, promises, async/await | Async exercises |

### Month 2 — Node.js + Express
| Week | Topic | Deliverable |
|------|-------|-------------|
| 5 | [[Node.js Core APIs]] — HTTP, file system | First HTTP server |
| 6 | [[Express.js]] — routing, middleware, error handling | Express API |
| 7 | [[TypeScript]] basics + [[PostgreSQL]] intro | TS + SQL setup |
| 8 | [[Express.js]] + [[PostgreSQL]] integration | Full CRUD API |

### Month 3 — Deployment + First Project
| Week | Topic | Deliverable |
|------|-------|-------------|
| 9 | [[Docker]] basics — Dockerfile, docker-compose | Containerize app |
| 10 | [[Project 1 - Blog API]] build | Blog API completed |
| 11 | Deployment (Railway/Render) + CI/CD | Live URL |
| 12 | Polish + review + next phase setup | Review document |

---

## Milestone: Month 3

- [ ] One fully deployed API (Railway/Render)
- [ ] JWT authentication
- [ ] PostgreSQL database
- [ ] Docker containerized
- [ ] CI pipeline (GitHub Actions)
- [ ] English README with setup instructions

---

## Key Decisions

- Use **NestJS** after Express foundation (professional)
- Use **PostgreSQL** for every project (not MongoDB)
- **TypeScript** by month 2 (not optional)
- **Docker** from month 3 (every project)

---

## Mistakes to Avoid

- Using JSON files instead of PostgreSQL ❌
- Skipping TypeScript ❌
- No deployment — "works on my machine" ❌
- Tutorial hopping — finish one course before starting another ❌
- Learning React/Vue on the side — you're a backend dev ❌

---

## Resources

- [[Max's Node.js Course]] — Your primary resource
- [[JavaScript Info]] — Reference
- [[Node.js Documentation]] — Official docs

---

## Next Phase

→ [[Phase 2 - Real Projects]]
