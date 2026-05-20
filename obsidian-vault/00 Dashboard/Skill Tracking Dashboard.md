---
tags:
  - dashboard
  - skills
  - tracking
created: 2026-05-20
modified: 2026-05-20
cssclass: dashboard
---

# 📊 Skill Tracking Dashboard

> **Live skill progression tracker.** Update each skill as you progress. See your growth in real time.

---

## 🎯 SKILL RADAR

```mermaid
radar
    title Current Skill Profile
    JavaScript: 60
    Node.js: 10
    TypeScript: 5
    PostgreSQL: 5
    Docker: 5
    Python: 5
    System Design: 10
    English: 70
```

---

## 📈 SKILL MATRIX

| Skill | Level | Progress | Status | Priority | Timeline |
|-------|-------|----------|--------|----------|---------|
| [[JavaScript Core]] | L2 | `████████░░░░` 40% | 🟢 Active | 🔴 High | Month 1-2 |
| [[Node.js Core APIs]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🔴 High | Month 2-3 |
| [[TypeScript]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🔴 High | Month 3-4 |
| [[PostgreSQL]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🔴 High | Month 2-6 |
| [[Express.js]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🔴 High | Month 3-4 |
| [[NestJS]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🔴 High | Month 4-7 |
| [[Docker]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🔴 High | Month 3-6 |
| [[CI/CD]] (GitHub Actions) | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🔴 High | Month 4-7 |
| [[Redis]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🟡 Medium | Month 5-8 |
| [[System Design]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🟡 Medium | Month 6-9 |
| [[AWS]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🟡 Medium | Month 8-12 |
| [[Python]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🟢 Low | Year 2+ |
| [[AI Engineering]] | L0 | `░░░░░░░░░░░░` 0% | ⚪ Not Started | 🟢 Low | Year 3+ |

---

## 🗺️ SKILL DEPENDENCY GRAPH

```mermaid
flowchart TD
    subgraph Foundation["Foundation Layer (M1-3)"]
        JS[JavaScript] --> Node[Node.js]
        JS --> TS[TypeScript]
    end
    subgraph Backend["Backend Layer (M4-6)"]
        Node --> Express
        Express --> Nest[NestJS]
        TS --> Nest
    end
    subgraph Data["Data Layer (M4-8)"]
        SQL[PostgreSQL] --> Advanced[Advanced Queries]
        Redis --> Caching
    end
    subgraph Infrastructure["Infrastructure (M5-9)"]
        Docker --> K8s[Kubernetes]
        Docker --> CI[CI/CD + Deploy]
    end
    subgraph Outcome["Immediate Goal"]
        Backend + Data + Infra --> Job[Backend Job 🏠]
    end
    subgraph Future["Future (Year 2-3+)"]
        Python --> AI[AI Engineering]
        Job --> AI
    end

    style Foundation fill:#1a1a2e,stroke:#6c63ff
    style Backend fill:#16213e,stroke:#22c55e
    style Data fill:#0f3460,stroke:#3b82f6
    style Infrastructure fill:#1a1a2e,stroke:#f59e0b
    style Outcome fill:#0f3460,stroke:#10b981
    style Future fill:#16213e,stroke:#7c3aed,stroke-dasharray: 5 5
```

---

## 🏆 PROFICIENCY LEVELS

| Level | Meaning | Evidence Required | Target Skills |
|-------|---------|-------------------|---------------|
| 🟤 **L0** | Never touched | — | Python, AWS, Redis, K8s |
| 🟣 **L1** | Can read/write basic code | 1-2 small demos | Node.js, Docker, TS |
| 🔵 **L2** | Can build simple projects | 1 deployed project | Express, PostgreSQL |
| 🟢 **L3** | Production-ready systems | 2+ production projects | JavaScript, NestJS |
| 🟡 **L4** | Can teach / deep mastery | Blog / talk / OSS | JavaScript (eventual) |

> **Graduation rule:** Foundation skills (JS, Node, SQL) to L3 before moving on. Secondary (Docker, Redis, TS) to L2. Future (Python, AI) to L2 by month 12.

---

## 🎯 CURRENT FOCUS AREAS

<div class="grid-3">

### 🔵 Active Now
- [[JavaScript Core]] — Event loop & closures
- [[Async JavaScript]] — Promises & async/await
- [[Event Loop]] — Deep understanding

### 🟡 Next Up (Month 3-4)
- [[Node.js Core APIs]]
- [[Express.js]]
- [[TypeScript Intro]]

### 🟢 Future Queue
- [[PostgreSQL]]
- [[Docker]]
- [[NestJS]]
- [[Python]]
- [[AWS]]
- [[Redis]]

</div>

---

## ⏱️ TIME ALLOCATION

```mermaid
xychart-beta
    title "Target Weekly Hours by Skill (30h total) — Backend Focus"
    x-axis ["JavaScript", "Node.js/Backend", "Project Building", "English", "System Design", "Rest"]
    y-axis "Hours" 0 --> 12
    bar [8, 8, 6, 4, 2, 2]
```

### Monthly Hours Log

```dataview
TABLE
  sum(rows.time) as "Hours Invested"
FROM "17 Journal"
WHERE date(file.name) >= date(today) - dur(30 days)
GROUP BY topic
SORT sum(rows.time) DESC
```

---

## 🔄 MONTHLY REVIEW PROMPT

> At the end of each month, answer:
> 1. Which skills moved up a level?
> 2. What evidence do I have (projects, notes, code)?
> 3. Am I spending time on the right priorities?
> 4. Should I re-order my Next Up queue?

---

<div align="center">

**[ [Main Dashboard](Main%20Dashboard.md) · [Weekly Dashboard](Weekly%20Dashboard.md) · [Project Tracker](Project%20Tracking%20Dashboard.md) · [Career Dashboard](Career%20Dashboard.md) ]**

</div>
