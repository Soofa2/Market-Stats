---
tags:
  - dashboard
  - career
created: 2026-05-20
modified: 2026-05-20
cssclass: dashboard
---

# 🏆 Career Dashboard — Backend-First Strategy

> **Command center for your career.** Backend employability is the #1 priority. Remote → Europe comes after. AI Engineering is Year 3+.

---

## 📊 CAREER STATUS OVERVIEW

```mermaid
flowchart TB
    subgraph Current["Current State"]
        A[🎓 CS Student<br/>Egypt] --> B[💻 JavaScript<br/>Learning Node.js]
    end
    subgraph MidTerm["Phase 1-3: Backend First (M 1-18)"]
        C[🏠 Remote Backend<br/>$20-40K USD]
    end
    subgraph LongTerm["Phase 4: Future (Y 2-3+)"]
        D[🇪🇺 Relocation<br/>Germany/Europe]
        E[🤖 AI Engineer<br/>$60-100K+]
    end
    B --> C
    C --> D
    C --> E

    style Current fill:#1a1a2e,color:#fff,stroke:#6c63ff
    style MidTerm fill:#0f3460,color:#fff,stroke:#22c55e
    style LongTerm fill:#1a1a2e,color:#fff,stroke:#7c3aed
```

| Metric | Current | Target (M12) | Target (M18) |
|--------|---------|--------------|--------------|
| 💰 Salary | `$0` | `$15-25K` | `$20-40K` |
| 🏗️ Projects | `0` | `3` | `5+` |
| 📝 Applications | `0` | `50+` | `100+` |
| 🤝 Freelance Clients | `0` | `1-2` | `3-5` |
| 🛠️ Skills | JS Learner | Backend Node.js Engineer | Backend Engineer |

---

## 🗺️ CAREER STRATEGIES

```mermaid
mindmap
  Career Strategy
    Phase 1: Backend Employability
      Node.js + NestJS
      PostgreSQL + Redis
      Docker + Kubernetes
      CI/CD + Deployment
      System Design
    Phase 2: Professional Growth
      Distributed Systems
      Cloud (AWS)
      Performance + Scaling
      Production Engineering
    Phase 3: AI Transition (Y 2-3)
      Python + LangChain
      RAG Systems
      LLM API Integration
      Agents + MLOps
    Income
      Remote Job (primary)
      Freelance (side)
    Location
      Remote from Egypt
      Europe Relocation
    Brand
      GitHub Portfolio
      Technical Blog
      LinkedIn Presence
      Open Source
```

---

## 🎯 STRATEGIC MOVES (by Month)

```mermaid
gantt
    title Strategic Career Timeline — Backend First
    dateFormat  YYYY-MM-DD
    axisFormat  MMM 'YY

    section Foundation
    JavaScript Deep Dive        :done, 2026-05-20, 45d
    Node.js + Express           :active, after js, 60d
    TypeScript + NestJS         :after node, 60d

    section Backend Depth
    Project 1 - Blog API        :p1, after ts, 30d
    Project 2 - Multi-Tenant    :p2, after p1, 45d
    Project 3 - Event-Driven    :p3, after p2, 45d
    CI/CD + Docker All          :cicd, after p1, 120d

    section Career Launch
    System Design Deep          :sd, after p3, 45d
    Start Full Applications     :milestone, apps, 2027-02-01, 0d
    Job Applications            :apps, 2027-02-01, 240d
    Remote Role Target          :milestone, job, 2027-11-01, 0d

    section AI Transition (Y2+)
    Python Basics               :py, 2027-11-01, 60d
    LangChain + RAG             :after py, 90d
    AI Engineer Applications    :after lang, 180d
```

---

## 💼 JOB TARGET PROFILES

| Role | Level | Salary | Companies | Timeframe |
|------|-------|--------|-----------|-----------|
| Junior Node.js Developer | Entry | $15-25K | Local/Egypt | M6-M9 |
| Backend Developer Node.js | Mid | $20-40K | Remote EU/US | M9-M18 |
| Freelance Backend Dev | Varies | $15-50/hr | Upwork/Arc/Toptal | M9 onwards |
| Senior Backend Engineer | Senior | $50-80K | Remote EU/US | Y2-Y3 |
| AI Engineer (transition) | Entry-Mid | $60-100K | Remote/EU | Y3-Y5 |
| Senior AI Engineer | Senior | $100-160K+ | EU/Remote | Y5+ |

---

## 📈 PIPELINE TRACKER

```dataview
TABLE
  rows.L.company as "Company",
  rows.L.role as "Role",
  rows.L.stage as "Stage",
  rows.L.status as "Status"
FROM "12 Remote Career/Application Tracking"
FLATTEN file.lists as L
GROUP BY L.company
SORT rows.L.stage DESC
```

### Stage Status Key

| Stage | Color | Meaning |
|-------|-------|---------|
| 🟢 Applied | `███████░░░` | Application sent |
| 🟡 Screening | `████████░░` | HR/email contact |
| 🟠 Interview | `█████████░` | Technical interview |
| 🔵 Offer | `██████████` | Offer received / negotiating |
| ✅ Accepted | `██████████` | Position accepted |

---

## 🏆 SKILL GAP ANALYSIS

| Area | Current Level | Target Level | Gap | Priority | Phase |
|------|--------------|-------------|-----|----------|-------|
| JavaScript | 🟡 40% `████░░░░░░` | 🟢 80% | Mid | 🔴 High | Phase 1 |
| Node.js | ⚪ 0% `░░░░░░░░░░` | 🟢 75% | Large | 🔴 High | Phase 1 |
| TypeScript | ⚪ 0% `░░░░░░░░░░` | 🟢 70% | Large | 🔴 High | Phase 1 |
| PostgreSQL | ⚪ 0% `░░░░░░░░░░` | 🟢 65% | Large | 🔴 High | Phase 1 |
| Docker/K8s | ⚪ 0% `░░░░░░░░░░` | 🟡 50% | Large | 🟡 Med | Phase 1-2 |
| System Design | ⚪ 0% `░░░░░░░░░░` | 🟡 50% | Large | 🟡 Med | Phase 2-3 |
| CI/CD | ⚪ 0% `░░░░░░░░░░` | 🟢 70% | Large | 🔴 High | Phase 1-2 |
| English | 🟢 70% `███████░░░` | 🟢 85% | Small | 🟡 Med | Always |
| Python/AI | ⚪ 0% `░░░░░░░░░░` | 🟢 60% | Large | 🟢 Low | Phase 4 (Y2+) |

---

## 💰 COMPENSATION TRACKER

```mermaid
xychart-beta
    title "Projected Salary Growth — Backend First"
    x-axis ["Now", "M6 (Intern)", "M12 (Jr Backend)", "M18 (Backend)", "Y3 (Sr Backend/AI)"]
    y-axis "Annual USD" 0 --> 100000
    bar [0, 6000, 25000, 40000, 75000]
```

---

## 📚 RESOURCES FOR THIS WEEK

- [ ] Review: [[Multiple Career Strategies]]
- [ ] Read: [[Top 10% Junior Analysis]]
- [ ] Setup: [[Application Tracking]] sheet
- [ ] Explore: Remote backend job boards (Arc.dev, WeWorkRemotely, remoteok)
- [ ] Read: [[Europe vs Remote Comparison]]
- [ ] Review: [[MOC - Backend Roadmap]] — stay on track

---

## 🔄 WEEKLY REVIEW RITUAL

```
Every Sunday / End of Week:
  1. Update skill levels in this doc
  2. Log applications sent
  3. Review what worked / didn't
  4. Plan next week's strategy moves
  5. Update [[Main Dashboard]]
```

---

<div align="center">

**← [[Main Dashboard]] · [[Weekly Dashboard]] · [[Skill Tracking Dashboard]] · [[Project Tracking Dashboard]]**

</div>
