---
tags:
  - dashboard
  - moc
  - home
created: 2026-05-20
modified: 2026-05-20
cssclass: dashboard
---

# 🎯 Backend Engineering — Career Operating System

> **Purpose:** Become a strong backend engineer first. Remote/Europe is the mid-term goal. AI Engineering is the long-term transition (Year 3+). One step at a time.

> [!tip] **First-time setup guide**
> 1. **Allow community plugins** when Obsidian prompts you (popup on launch)
> 2. **Open Calendar** → Click the calendar icon ➡️ in right ribbon, or `Cmd/Ctrl+P` → "Calendar: Open"
> 3. **Start Pomodoro Timer** → `Cmd/Ctrl+P` → "Pomodoro Timer: Start" (configurable in settings)
> 4. **Install theme** → Settings → Appearance → Themes → Search **"Catppuccin"** → Install & select
> 5. **Icons** → `Cmd/Ctrl+P` → "Icon Folder: Add Icon" to customize folder icons
> 6. The custom **glassmorphic theme + CSS is already active** via snippets

---

<div class="three-column">

## 🔥 TOP PRIORITIES THIS WEEK

```dataview
TASK
FROM "14 Execution System"
WHERE !completed AND priority = "high"
LIMIT 5
```

## 📈 THIS WEEK'S FOCUS

```mermaid
gantt
    title Weekly Focus
    dateFormat  YYYY-MM-DD
    axisFormat %a
    section Deep Work
    JavaScript Core       :done, a1, 2026-05-20, 2d
    Event Loop            :active, a2, 2026-05-22, 1d
    section Project
    Blog API Setup        :a3, 2026-05-23, 2d
    section Review
    Weekly Review         :a4, 2026-05-24, 1d
```

## ⏱️ STUDY TIMER

```mermaid
pie title Time Allocation
    "JavaScript Deep" : 30
    "Node.js" : 25
    "Projects" : 25
    "English" : 10
    "System Design" : 10
```

</div>

---

## 📊 QUICK STATUS

| 🟢 On Track | 🟡 Needs Attention | ⚪ Not Started |
|------------|-------------------|----------------|
| [[JavaScript Core]] | — | [[NestJS]] |
| — | — | [[PostgreSQL]] |
| — | — | [[Docker]] |
| — | — | [[Portfolio]] |

| Area | Status | Next Action | Deadline |
|------|--------|-------------|----------|
| 🟣 [[JavaScript Core]] | `🟢 60%` `████████░░░░` | Finish closures + event loop | Week 4 |
| 🟣 [[Event Loop]] | `🟡 30%` `████░░░░░░░░` | Deep study + notes | Week 3 |
| 🟢 [[Node.js Core APIs]] | `⚪ 0%` `░░░░░░░░░░░░` | Start after JS deep | Month 2 |
| 🟢 [[NestJS]] | `⚪ 0%` `░░░░░░░░░░░░` | Start after Express | Month 3 |
| 🟡 [[PostgreSQL]] | `⚪ 0%` `░░░░░░░░░░░░` | Add to every project | Month 2 |
| 🔵 [[Docker]] | `⚪ 0%` `░░░░░░░░░░░░` | Containerize first project | Month 3 |
| 🟠 [[Portfolio]] | `⚪ 0%` `░░░░░░░░░░░░` | Build Project #1 | Month 3 |
| 🟣 [[System Design]] | `⚪ 0%` `░░░░░░░░░░░░` | Start at month 5 | Month 5 |
| 🤖 [[AI Engineering]] | `🔵 Future (Y2+)` `░░░░░░░░░░░░` | Start after backend job | Year 2+ |

---

## 🗺️ CAREER PATH

```mermaid
flowchart LR
  subgraph Phase1 ["Phase 1: Foundation (M 1-3)"]
    A[JavaScript Deep] --> B[Node.js + Express]
    B --> C[NestJS + PostgreSQL]
  end
  subgraph Phase2 ["Phase 2: Backend Depth (M 4-6)"]
    C --> D[3 Production Projects]
    D --> E[CI/CD + Docker + Redis]
  end
  subgraph Phase3 ["Phase 3: Job (M 7-18)"]
    E --> F[System Design + Apps]
    F --> G[🏠 Remote Backend Job]
    F --> H[🇪🇺 Europe Relocation]
  end
  subgraph Phase4 ["Phase 4: AI Transition (Y 2-3)"]
    G --> I[Python + AI Engineering 🤖]
    H --> I
  end

  style Phase1 fill:#1a1a2e,color:#fff,stroke:#6c63ff
  style Phase2 fill:#16213e,color:#fff,stroke:#22c55e
  style Phase3 fill:#0f3460,color:#fff,stroke:#f59e0b
  style Phase4 fill:#1a1a2e,color:#fff,stroke:#7c3aed
```

---

## 🎯 12-MONTH MILESTONES

```mermaid
gantt
    title 18-Month Backend Career Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  MMM

    section Foundation
    JavaScript Deep       :done, js, 2026-05-20, 45d
    Node.js Core          :active, node, after js, 45d
    TypeScript + Postgres :ts, after node, 30d

    section Backend Depth
    Project 1 - Blog API  :p1, after ts, 21d
    Project 2 - Multi-Tenant :p2, after p1, 42d
    Project 3 - Event-Driven :p3, after p2, 42d

    section System Design + Apps
    System Design         :sd, after p3, 45d
    Start Applying        :milestone, app, after sd, 0d
    Applications          :apps, after app, 180d
    Remote Job Target     :milestone, job, 2027-11-20, 0d
```

### Milestone Checklist

| # | Milestone | Target | Status | Visual |
|---|-----------|--------|--------|--------|
| 1 | First deployed API (Docker + CI) | Month 3 | `⬜` | `🔴 Not Started` |
| 2 | 3 production-grade backend projects | Month 6 | `⬜` | `🔴 Not Started` |
| 3 | System design fundamentals | Month 8 | `⬜` | `🔴 Not Started` |
| 4 | Start applying for backend roles | Month 7 | `⬜` | `🔴 Not Started` |
| 5 | Land remote backend role ($20-40K) | Month 12-18 | `⬜` | `🔴 Not Started` |
| 6 | Start Python/AI transition | Year 2+ | `⬜` | `⚪ Future` |
| 7 | Europe relocation or AI Engineering pivot | Year 3+ | `⬜` | `⚪ Future` |

---

## 📌 QUICK LINKS

<div class="grid-3">

### 🧭 Career
- [[Career Dashboard]]
- [[MOC - Career Strategy]]
- [[MOC - Backend Roadmap]]
- [[Multiple Career Strategies]]
- [[Top 10% Junior Analysis]]

### 📚 Learning
- [[MOC - JavaScript]]
- [[MOC - NodeJS]]
- [[MOC - Databases]]
- [[MOC - DevOps]]
- [[MOC - AI Engineering]]

### ⚡ Execution
- [[Weekly Dashboard]]
- [[Skill Tracking Dashboard]]
- [[Project Tracking Dashboard]]
- [[MOC - Execution]]
- [[Daily Execution System]]

### 🚧 Projects
- [[MOC - Projects]]
- [[Project 1 - Blog API]]
- [[Project 2 - Multi-Tenant System]]
- [[Project 3 - LLM-Powered API]]

### 🌍 Remote & Relocation
- [[MOC - Remote Career]]
- [[MOC - Europe Relocation]]
- [[Application Tracking]]
- [[Germany]]
- [[Visa Notes]]

### 📖 Reference
- [[Glossary]]
- [[MOC - Knowledge Base]]
- [[Courses]]
- [[Tools]]
- [[System Design Fundamentals]]

</div>

---

## 🏆 CAREER PATH VISUAL

```mermaid
timeline
    title Your Career Trajectory — Backend First
    Now : JavaScript Deep : Node.js Course
    Month 3 : First Deployed API : Docker + CI/CD
    Month 6 : 3 Backend Projects : Multi-Tenant + Event-Driven
    Month 7 : Start Applying : System Design Ready
    Month 12-18 : Remote Backend Job ($20-40K) : or Europe Offer
    Year 2+ : Add Python + AI : Bridge to AI Engineering
```

---

## 🔗 ACTIVE THREADS

<div class="tag-container">

`#dashboard` `#home` `#career` `#javascript` `#learning` `#active` `#nodejs` `#backend` `#project` `#ai` `#transition` `#remote` `#europe` `#interview` `#prep`

</div>

---

<div align="center">

> **"The market rewards depth, ownership, and business impact. Build things that work. Communicate clearly. Execute consistently."**

[ [Career Dashboard](Career%20Dashboard.md) · [Weekly Dashboard](Weekly%20Dashboard.md) · [Skill Tracking](Skill%20Tracking%20Dashboard.md) · [Projects](Project%20Tracking%20Dashboard.md) ]

</div>
