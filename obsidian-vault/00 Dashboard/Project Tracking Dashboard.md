---
tags:
  - dashboard
  - projects
  - tracking
created: 2026-05-20
modified: 2026-05-20
cssclass: dashboard
---

# 🚀 Project Tracking Dashboard

> **Build projects that prove you can ship.** This timeline maps your learning into real, deployable systems.

---

## 🗺️ PROJECT ROADMAP — Backend First

```mermaid
flowchart TD
    subgraph L1["Level 1 - Foundation (Month 2-3)"]
        P1[📝 Blog API<br/>Node.js + PostgreSQL + Docker]
    end
    subgraph L2["Level 2 - Backend Architecture (Month 4-5)"]
        P2[🏢 Multi-Tenant System<br/>NestJS + PostgreSQL + Redis + RBAC]
    end
    subgraph L3["Level 3 - Production Backend (Month 5-7)"]
        P3[⚡ Event-Driven System<br/>NestJS + BullMQ + WebSockets + Docker]
    end
    subgraph L4["Level 4 - Advanced Backend (Month 7-9)"]
        P4[🏗️ SaaS Platform / Infra Project<br/>K8s + CI/CD + Monitoring]
    end
    subgraph Future["Future: AI Projects (Year 2+)"]
        P5[🤖 LLM-Powered API]
        P6[🧠 RAG System]
    end

    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 -.->|After Employment| Future

    style L1 fill:#1a1a2e,stroke:#6c63ff,color:#fff
    style L2 fill:#16213e,stroke:#22c55e,color:#fff
    style L3 fill:#0f3460,stroke:#f59e0b,color:#fff
    style L4 fill:#1a1a2e,stroke:#10b981,color:#fff
    style Future fill:#16213e,stroke:#7c3aed,color:#fff,stroke-dasharray: 5 5
```

---

## 📊 PROJECT STATUS

### Level 1 — Foundation

| Project | Status | Tech Stack | Deployed | CI/CD | Impact |
|---------|--------|-----------|----------|-------|--------|
| [[Project 1 - Blog API]] | 🟡 Planning | Node, Express, Postgres, Docker | ❌ | ❌ | ⭐ Medium |

### Level 2 — Backend Architecture

| Project | Status | Tech Stack | Deployed | CI/CD | Impact |
|---------|--------|-----------|----------|-------|--------|
| [[Project 2 - Multi-Tenant System]] | ⚪ Future | NestJS, Postgres, Redis, Docker | ❌ | ❌ | ⭐⭐⭐ High |

### Level 3 — Production Backend

| Project | Status | Tech Stack | Deployed | CI/CD | Impact |
|---------|--------|-----------|----------|-------|--------|
| [[Project 3 - Event-Driven System]] | ⚪ Future | NestJS, BullMQ, WebSockets, Docker | ❌ | ❌ | ⭐⭐⭐⭐ Very High |

### Level 4 — Advanced Backend (Pre-Job)

| Project | Status | Tech Stack | Deployed | CI/CD | Impact |
|---------|--------|-----------|----------|-------|--------|
| [[SaaS Billing Platform]] | ⚪ Future | NestJS, Stripe, Postgres, Docker | ❌ | ❌ | ⭐⭐⭐⭐⭐ Maximum |

### Future: AI Projects (Year 2+, After Employment)

| Project | Status | Tech Stack | Deployed | CI/CD | Impact |
|---------|--------|-----------|----------|-------|--------|
| [[Project 3 - LLM-Powered API]] | 🔵 Y2+ | Node, OpenAI, Pinecone, Docker | ❌ | ❌ | ⭐⭐⭐ Very High |
| [[Project 4 - RAG System]] | 🔵 Y2+ | Python, LangChain, Weaviate, Docker | ❌ | ❌ | ⭐⭐⭐⭐⭐ Maximum |

---

## 🎯 PORTFOLIO READINESS CHECKLIST

### Must Have (by Month 6)

| # | Project | Status | Deadline |
|---|---------|--------|----------|
| ✅ | [[Project 1 - Blog API]] with Auth + Docker + CI | `⬜` | Month 3 |
| ✅ | [[Project 2 - Multi-Tenant System]] with RBAC | `⬜` | Month 5 |
| ✅ | [[Project 3 - Event-Driven System]] with Message Queue | `⬜` | Month 7 |

### Strong Plus (Pre-Job)

| # | Project | Status | Deadline |
|---|---------|--------|----------|
| ⭐ | SaaS Platform (billing/multi-service) | `⬜` | Month 8-9 |
| ⭐ | Open Source Contribution | `⬜` | Month 7+ |

### Future (Year 2+, After Employment)

| # | Project | Status | Timeline |
|---|---------|--------|----------|
| 🤖 | LLM-Powered API | `🔵 Future` | After backend job |
| 🧠 | [[Project 4 - RAG System]] | `🔵 Future` | Year 2+ |

---

## 🗓️ PROJECT TIMELINE

```mermaid
gantt
    title Project Build Schedule — Backend First
    dateFormat  YYYY-MM-DD
    axisFormat  MMM

    section Level 1
    Blog API - Setup      :crit, s1, 2026-06-20, 7d
    Blog API - Core       :crit, s2, after s1, 14d
    Blog API - Deploy     :crit, milestone, s3, 2026-07-11, 0d

    section Level 2
    Multi-Tenant - Auth   :a1, after s3, 14d
    Multi-Tenant - Core   :a2, after a1, 21d
    Multi-Tenant - Deploy :milestone, a3, 2026-08-29, 0d

    section Level 3
    Event-Driven Setup    :b1, after a3, 14d
    Event-Driven Core     :b2, after b1, 21d
    Event-Driven Ship     :milestone, b3, 2026-10-03, 0d

    section Level 4
    SaaS Platform Setup   :c1, after b3, 14d
    SaaS Platform Full    :c2, after c1, 21d
    SaaS Platform Live    :milestone, c3, 2026-11-14, 0d

    section Future (Y2+)
    AI Projects           :future, after c3, 2027-06-01, 120d
```

---

## 🏆 PROJECT MILESTONE TIMELINE

| Month | Project | Level | Recruiter Impact | Status |
|-------|---------|-------|-----------------|--------|
| **2-3** | [[Project 1 - Blog API]] | L1 | ⭐ Medium | 🟡 Planning |
| **4-5** | [[Project 2 - Multi-Tenant System]] | L2 | ⭐⭐⭐ High | ⚪ Future |
| **5-7** | [[Project 3 - Event-Driven System]] | L3 | ⭐⭐⭐⭐ Very High | ⚪ Future |
| **7-9** | SaaS Platform / Infrastructure | L4 | ⭐⭐⭐⭐⭐ Maximum | ⚪ Future |
| **Y2+** | AI Projects (LLM + RAG) | — | ⭐⭐⭐⭐⭐ Maximum | 🔵 Post-Employment |

---

## ✅ QUALITY CHECKLIST (for EVERY project)

> **Use this checklist — it's what separates you from 90% of junior devs.**

| Check | Description | Pass? |
|-------|-------------|-------|
| 🚀 | Deployed with live URL | `⬜` |
| 🐳 | Docker containerized (with Dockerfile + compose) | `⬜` |
| 🔄 | CI/CD pipeline (GitHub Actions or similar) | `⬜` |
| 📖 | English README with architecture diagram | `⬜` |
| 🧪 | At least some unit / integration tests | `⬜` |
| 🧹 | Clean commit history (no "fix" spam) | `⬜` |
| 🔒 | No secrets/keys in repo (use .env.example) | `⬜` |
| 🟦 | TypeScript (for Node projects) | `⬜` |
| 🗄️ | PostgreSQL (no SQLite) | `⬜` |
| 🎨 | Clean code (ESLint, Prettier) | `⬜` |

---

## 🚧 ACTIVE SPRINT

| Task | Project | Est. Effort | Status |
|------|---------|-------------|--------|
| Design DB schema | Blog API | 3h | 🟡 Planning |
| Setup Express server | Blog API | 2h | ⚪ Not started |
| Dockerize app | Blog API | 2h | ⚪ Not started |
| Write README | Blog API | 1h | ⚪ Not started |
| Deploy to Render | Blog API | 1h | ⚪ Not started |

---

## 📈 PROGRESS GRAPH

```mermaid
xychart-beta
    title "Backend Projects Completed Over Time"
    x-axis ["M2", "M3", "M4", "M5", "M6", "M7", "M8", "M9"]
    y-axis "Projects" 0 --> 4
    line [0, 1, 1, 2, 3, 3, 4, 4]
```

---

## 🔗 QUICK REFERENCES

- [[Project 1 - Blog API]] — Full project spec
- [[Project 2 - Multi-Tenant System]] — Full project spec
- [[Project 3 - Event-Driven System]] — Full project spec
- SaaS Platform / Infrastructure — Build spec (future)
- [[MOC - Projects]] — All projects index
- [[Portfolio Candidate Tracker]] — Portfolio progress
- 🤖 AI Projects (LLM + RAG) — Year 2+ after employment

---

<div align="center">

**← [[Main Dashboard]] · [[Weekly Dashboard]] · [[Skill Tracking Dashboard]] · [[Career Dashboard]]**

</div>
