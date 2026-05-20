---
tags:
  - phase
  - roadmap
  - future
phase: 2
months: "4-6"
status: future
created: 2026-05-20
modified: 2026-05-21
---

# Phase 2: Backend Depth (Months 4-6)

> **Goal:** 3 production-quality backend projects. CI/CD for all. Backend depth — no AI distractions.

---

## Focus Areas

- **Primary:** Build 3 real projects (multi-tenant, event-driven, production-grade)
- **Secondary:** Redis, CI/CD, Cloud, Message Queues, WebSockets
- **Do NOT start Python/AI** — pure backend focus this phase

---

## Monthly Breakdown

### Month 4 — NestJS Deep + Redis
| Week | Topic | Deliverable |
|------|-------|-------------|
| 13 | [[NestJS]] — modules, controllers, services | NestJS refactor |
| 14 | [[NestJS]] — guards, interceptors, pipes | Auth system |
| 15 | [[Redis]] — caching, session management | Caching layer |
| 16 | [[Project 2 - Multi-Tenant System]] start | Architecture |

### Month 5 — CI/CD + Cloud + Message Queues
| Week | Topic | Deliverable |
|------|-------|-------------|
| 17 | [[GitHub Actions]] — CI/CD pipeline | Auto-test + auto-deploy |
| 18 | [[AWS S3]] + [[AWS EC2]] basics | File upload + deploy |
| 19 | [[Project 2]] completion | Deployed multi-tenant system |
| 20 | [[BullMQ]] + message queues | Background jobs |

### Month 6 — Event-Driven Systems + Polish
| Week | Topic | Deliverable |
|------|-------|-------------|
| 21 | [[WebSockets]] (Socket.io) | Real-time features |
| 22 | [[Project 3 - Event-Driven System]] | Event-driven project |
| 23 | Testing (Jest) + Performance polish | All projects tested |
| 24 | Review + portfolio organization | Month 6 review |

---

## Milestone: Month 6

- [ ] 3 GitHub projects, all deployed with live URLs
- [ ] All projects have CI/CD pipelines
- [ ] All projects have Docker + docker-compose
- [ ] All projects have English READMEs with architecture diagrams
- [ ] Redis integrated in at least one project
- [ ] AWS basics (S3, EC2 concepts)
- [ ] Message queues understood (BullMQ or RabbitMQ)
- [ ] Portfolio looks professional (clean git history, no secrets)
- [ ] **No Python or AI touched yet** — 100% backend depth

---

## Mistakes to Avoid

- Building tutorial clones (todo, e-commerce without real features) ❌
- Avoiding TypeScript — by now, required ❌
- No testing — Jest is table stakes ❌
- Deploying without CI/CD ❌
- Not learning Docker properly ❌
- **Starting Python/AI before backend is solid** ❌

---

## Next Phase

→ [[Phase 3 - Deep Dive]]
