---
tags:
  - dashboard
  - weekly
created: 2026-05-20
modified: 2026-05-20
cssclass: dashboard
---

# 📅 Weekly Dashboard — Week `= dateformat(date(today), "GGGG-[W]ww")`

> **Focus:** One week at a time. Execute consistently.

---

## 🎯 THIS WEEK'S MISSION

```mermaid
flowchart LR
    A[🎯 Primary<br/>JS Deep Dive] --> B[📐 Secondary<br/>Node.js Course]
    B --> C[🔧 Tertiary<br/>Docker + GitHub]
    C --> D[✅ Outcome<br/>Week Done Right]
```

| Priority | Area | Deliverable | Est. Hours |
|----------|------|-------------|-----------|
| 🔴 **Must Do** | [[JavaScript Core]] | Event loop deep read + notes | 6h |
| 🟡 **Should Do** | [[Node.js Core APIs]] | HTTP server + first script | 4h |
| 🟢 **Nice to Do** | [[GitHub]] | Clean profile + first repo | 2h |
| 🟢 **Daily** | English Practice | 30 min speaking/writing | 3.5h |

---

## 📆 DAILY BREAKDOWN

```mermaid
gantt
    title Weekly Schedule
    dateFormat  YYYY-MM-DD
    axisFormat %A

    section Deep Work
    Event Loop Study       :crit, done, d1, 2026-05-20, 1d
    Async Patterns         :crit, active, d2, 2026-05-21, 1d
    Node.js HTTP Module    :d3, 2026-05-22, 1d
    First Express Server   :d4, 2026-05-23, 1d

    section Project
    Project Setup          :p1, 2026-05-20, 1d
    GitHub Profile Clean   :p2, 2026-05-24, 1d

    section Review
    Weekly Review          :milestone, r1, 2026-05-24, 0d
```

| Day | Deep Work (2h) | Project (1h) | Review (30m) |
|-----|---------------|-------------|--------------|
| **Mon** | `📖` [[Event Loop]] | `⚙️` Project setup | `📝` Notes review |
| **Tue** | `📖` [[Async JavaScript]] | `⚙️` Code exercises | `📝` Concept mapping |
| **Wed** | `📖` [[Node.js Core APIs]] | `⚙️` First HTTP server | `📝` Error log review |
| **Thu** | `📖` [[Express.js]] intro | `⚙️` Basic routing | `📝` Week recap notes |
| **Fri** | `📖` Catch up | `⚙️` [[GitHub]] cleanup | `📝` Blog outline |
| **Sat** | `🔄` Review all | `📝` [[Weekly Review]] | `📊` Update dashboards |
| **Sun** | `🧘` **REST** | — | — |

---

## ⏱️ TIME TRACKING

```mermaid
pie title Weekly Time Budget — Backend Focus
    "JavaScript Deep" : 30
    "Node.js/Backend" : 25
    "Project Building" : 20
    "English Practice" : 10
    "Review & Notes" : 10
    "Rest & Buffer" : 5
```

### Hours Logged

```dataview
TABLE
  rows.L.minutes as "Minutes",
  rows.L.topic as "Topic"
FROM "17 Journal"
WHERE date(file.name) >= date(today) - dur(7 days)
  AND date(file.name) < date(today) + dur(1 day)
FLATTEN file.lists as L
GROUP BY L.topic
```

---

## 📋 TASK CHECKLIST

### 🔴 High Priority
- [ ] Event loop — understand phases deeply
- [ ] Async/await — write 10 practice exercises
- [ ] Node.js HTTP server — build from scratch
- [ ] JavaScript closures — practical examples

### 🟡 Medium Priority
- [ ] Set up ESLint + Prettier
- [ ] GitHub profile photo + bio + pinned repos
- [ ] First markdown notes in Obsidian
- [ ] Read 2 technical articles

### 🟢 Low Priority
- [ ] Explore Obsidian plugins
- [ ] Customize vault theme
- [ ] Bookmark useful resources

---

## 🧠 BURNOUT CHECK

| Question | Answer |
|----------|--------|
| 😴 Slept 7+ hours last night? | `⬜` |
| 🚶 Took a walk/exercise today? | `⬜` |
| 🍽️ Ate proper meals? | `⬜` |
| 🧘 Took breaks during work? | `⬜` |
| 📚 Still excited about learning? | `⬜` |

### Energy Tracker

| Time | Energy (1-10) | Notes |
|------|---------------|-------|
| Morning (8-12) | — | — |
| Afternoon (13-17) | — | — |
| Evening (18-21) | — | — |

---

## 📈 HABIT TRACKER

| Habit | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|-------|-----|-----|-----|-----|-----|-----|-----|
| 🕐 Deep Work 2h | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | — |
| 💻 Code/Commit | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | — |
| 📝 Notes/Review | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | — |
| 🇬🇧 English 30m | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | — |
| 🚶 Exercise | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| 😴 Sleep 7h+ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

---

## 🔮 NEXT WEEK PREVIEW

| Topic | Est. Difficulty | Prep Needed |
|-------|----------------|-------------|
| [[Express.js]] Deep | `🟡 Medium` | Event loop done |
| [[PostgreSQL]] Setup | `🟢 Easy` | Install Docker |
| [[TypeScript]] Start | `🟡 Medium` | JS foundation solid |

---

<div align="center">

**→ [[Main Dashboard]] · [[Skill Tracking Dashboard]] · [[Project Tracking Dashboard]] · [[Daily Execution System]]**

</div>
