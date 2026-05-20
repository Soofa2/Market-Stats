---
tags:
  - roadmap
  - planning
  - master
created: 2026-05-20
modified: 2026-05-21
cssclass: dashboard
---

# 🗺️ Personalized 18-Month Career Roadmap

> **Your exact path: Egyptian CS student → Backend Engineer → Remote/Europe.** AI Engineering is a Year 2-3 transition, not a Year 1 goal.

---

## 👤 YOUR PROFILE

<div class="grid-2">

<div>

| Attribute | Detail |
|-----------|--------|
| 🎓 Background | CS Student, Egypt |
| 💻 Current | Learning JavaScript deeply |
| 📚 Planned | Max Schwarzmüller's Node.js course |
| 🎯 **Primary Focus** | **Backend Employability** |
| 🌍 Target | Remote work or Europe relocation |
| 🇬🇧 English | Good (target: C1) |
| ⏳ Commitment | 12-18 months to first job |
| 🤖 Long-term | AI Engineering transition (Year 3+) |

</div>

<div>

```mermaid
flowchart TD
    subgraph Journey["Your 18-Month Journey"]
        A[🎓 CS Student] --> B[🌱 Foundation<br/>M1-M3]
        B --> C[🚀 Backend Depth<br/>M4-M6]
        C --> D[⚙️ System Design + Jobs<br/>M7-M9]
        D --> E[💼 Job Landing<br/>M10-M18]
    end
    subgraph Result["OUTPUT"]
        E --> F1[🏠 Remote Backend Role<br/>$20-40K]
        E --> F2[🇪🇺 Europe Offer]
    end

    style Journey fill:#1a1a2e,stroke:#6c63ff,color:#fff
    style Result fill:#0f3460,stroke:#10b981,color:#fff
```

</div>

</div>

---

## 🏛️ FULL ROADMAP OVERVIEW

```mermaid
gantt
    title 18-Month Backend Career Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  MMM 'YY

    section 📚 Foundation (M1-M3)
    JavaScript Deep Dive            :done, js, 2026-05-20, 45d
    Node.js + Express               :active, node, after js, 60d
    TypeScript Basics               :ts, after js, 30d
    PostgreSQL Intro                :sql, after node, 30d
    Docker Basics                   :docker, 2026-08-01, 30d

    section 🚀 Backend Depth (M4-M6)
    Project 1 - Blog API            :p1, after node, 30d
    Project 2 - Multi-Tenant Sys    :p2, after p1, 45d
    Project 3 - Event-Driven Sys    :p3, after p2, 45d
    CI/CD + Deployment              :cicd, after p1, 90d

    section ⚙️ System Design + Apps (M7-M9)
    System Design Deep              :sd, 2027-01-01, 60d
    Kubernetes Intro                :k8s, 2027-01-15, 45d
    Production Engineering          :prod, 2027-02-01, 45d
    Start Applying                  :milestone, apply, 2027-02-01, 0d

    section 💼 Job (M10-M18)
    Interview Prep                  :iv, 2027-03-01, 60d
    Applications                    :apps, 2027-03-01, 240d
    AWS Cert Options                :certs, 2027-04-01, 90d
    Job Target                      :milestone, job, 2027-11-01, 0d
```

---

## 🎯 PHASE 1 — Foundation (Months 1-3)
### JavaScript Mastery → Node.js Backend Core

| Area | Details | Status |
|------|---------|--------|
| 🎯 **Focus** | JS Deep → Node.js → Express → PostgreSQL | 🟡 In Progress |
| 📚 **Course** | Max Schwarzmüller Node.js course | ⚪ Planned |
| 🏁 **Milestone** | Deployed API with auth, DB, Docker, CI | 🟡 Month 3 target |

### Tech Stack Progression

```mermaid
flowchart LR
    subgraph Phase1["Phase 1 Stack — Backend Foundation"]
        JS[JavaScript Deep] --> TS[TypeScript]
        JS --> Node[Node.js]
        Node --> Express[Express.js]
        TS --> Nest[NestJS intro]
        Node --> PG[PostgreSQL]
        Express --> Dock[Docker]
    end

    style Phase1 fill:#1a1a2e,stroke:#6c63ff
```

### 🎯 Key Actions
- [ ] Complete Max's Node.js course
- [ ] Understand event loop deeply (interview ace card 🃏)
- [ ] Build REST APIs with Express → NestJS
- [ ] Use PostgreSQL for every project (never SQLite)
- [ ] TypeScript by month 2
- [ ] Containerize everything with Docker

### ❌ Mistakes to Avoid
`⬜ No deployment` · `⬜ No TypeScript` · `⬜ MongoDB instead of PostgreSQL` · `⬜ Tutorial hopping` · `⬜ Starting Python/AI before backend is solid`

### 🔗 Next: [[Phase 1 - Foundation]]

---

## 🚀 PHASE 2 — Backend Depth (Months 4-6)
### Pure Backend — No AI Distractions

| Area | Details | Status |
|------|---------|--------|
| 🎯 **Focus** | Build 3 production-quality backend projects | ⚪ Future |
| 🏁 **Milestone** | 3 live projects, CI/CD, production-grade | ⚪ Month 6 target |
| ☁️ **Cloud** | AWS S3/EC2 basics, deployment | ⚪ |

### Tech Stack Progression

```mermaid
flowchart LR
    subgraph Phase2["Phase 2 Stack — Backend Depth"]
        Nest[NestJS Deep] --> Redis[Redis Cache]
        Nest --> AWS[AWS S3/EC2]
        Nest --> CI[GitHub Actions CI/CD]
        Express --> Jest[Jest Testing]
        Nest --> MQ[Message Queues/BullMQ]
        Nest --> Ws[WebSockets]
    end

    style Phase2 fill:#16213e,stroke:#22c55e
```

### 🎯 Key Actions
- [ ] Build Project #2: Multi-tenant system with RBAC
- [ ] Add Redis for caching + session management
- [ ] Build Project #3: Event-driven system with message queues
- [ ] CI/CD with GitHub Actions for all projects
- [ ] Start system design basics (caching, CAP, load balancing)
- [ ] **Do NOT start Python/AI yet** — focus 100% on backend depth

### 🔗 Next: [[Phase 2 - Real Projects]]

---

## ⚙️ PHASE 3 — Advanced Backend + Job Applications (Months 7-9)
### Production Engineering, System Design, Job Search

| Area | Details | Status |
|------|---------|--------|
| 🎯 **Focus** | System Design → Production Engineering → Apply | ⚪ Future |
| 🏁 **Milestone** | First applications sent | ⚪ Month 7 target |
| 🛠️ **Backend** | Monitoring, profiling, K8s, architecture | ⚪ |

### 🎯 Key Actions
- [ ] Study system design deeply (not just patterns — WHY)
- [ ] Production engineering: logging, monitoring, error tracking, profiling
- [ ] Deploy one project on Kubernetes (minikube/K3s)
- [ ] **Start applying in month 7** 🚀 — portfolio is strong enough
- [ ] Write technical blog posts (2-3 on dev.to/Hashnode)
- [ ] Python/AI can wait. Backend depth is what lands the job.

### 🔗 Next: [[Phase 3 - Deep Dive]]

---

## 💼 PHASE 4 — Job Landing + Europe Strategy (Months 10-18)
### Land the Job, Build the Path

| Area | Details | Status |
|------|---------|--------|
| 🎯 **Focus** | Applications → Interview → Offer | ⚪ Future |
| 💰 **Target Salary** | $20-40K USD (remote) | ⚪ |
| 🇪🇺 **Visa** | Germany/Netherlands/Ireland | ⚪ |

### Strategies

```mermaid
flowchart TD
    subgraph Phase4["Phase 4: Job Strategy"]
        A[🎯 Strategy A<br/>Remote from Egypt] --> D[💰 $20-40K]
        B[🇪🇺 Strategy B<br/>EU Company Direct] --> D
        C[🇦🇪 Strategy C<br/>UAE First] --> D
    end

    style Phase4 fill:#0f3460,stroke:#f59e0b
```

### 🎯 Key Actions
- [ ] LeetCode: 50 Medium problems
- [ ] LinkedIn profile optimized 🇬🇧
- [ ] [[Interview Preparation]] materials
- [ ] AWS SA Associate cert (optional)
- [ ] IELTS exam (needed for EU visa)
- [ ] **Python/AI transition starts Year 2+ after you're hired**

### 🔗 Next: [[Phase 4 - Job Landing]]

---

## 📂 PORTFOLIO BY MONTH 12

| Project | Stack | What It Proves | Priority |
|---------|-------|---------------|----------|
| 🏗️ Production API with Auth | NestJS + PostgreSQL + Redis + Docker | Core backend mastery | 🔴 Must Have |
| 🏢 Multi-Tenant System | NestJS + TypeScript + PostgreSQL + Docker | Architecture, RBAC, complex SQL | 🔴 Must Have |
| ⚡ Event-Driven Microservice | NestJS + Redis Pub/Sub + BullMQ | Event-driven arch, queues | 🟡 Strong Plus |
| 🚀 Deployed System + CI/CD | Any backend + Docker + GH Actions | Production thinking, DevOps | 🔴 Must Have |

> **On AI/LLM projects:** Consider adding an LLM-integrated project in months 9-12 AFTER backend foundation is solid. It's a differentiator — not a requirement for your first job. Backend fundamentals come first.

---

## 🏆 CERTIFICATION ROADMAP

| Cert | Cost | Worth It? | Timing |
|------|------|-----------|--------|
| ☁️ AWS Solutions Architect | ~$300 | ✅ Opens EU/Gulf doors | Month 10-12 |
| ☁️ AWS Cloud Practitioner | ~$100 | ✅ SA prep | Month 8-9 |
| 🇬🇧 IELTS | ~$200 | ✅ EU visa req | Before EU apps |
| 🧠 DeepLearning.AI Courses | Free | ✅ For AI transition | Year 2+ only |

---

## 🔄 AFTER THE 18-MONTH ROADMAP (Year 2-3)

> Once you are employed as a backend engineer, your next phase begins. See [[MOC - AI Engineering]] for the full transition plan.

### Phase 5 (Year 2) — Bridge Building
- Working as a backend developer
- Learn Python on weekends
- Build one LLM-integrated project
- Learn RAG foundations
- Position: "Backend Engineer with AI experience"

### Phase 6 (Year 3+) — AI Engineering Transition
- Python deep + FastAPI proficiency
- LangChain, vector DBs, agent patterns
- Apply for AI Engineer roles
- Backend + AI = highest-paid hybrid role in 2026

---

<div align="center">

**← [[Main Dashboard]] · [[Career Dashboard]] · [[Roadmap Phases]]**

</div>
