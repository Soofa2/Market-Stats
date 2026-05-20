---
tags:
  - remote
  - tracking
  - job-search
created: 2026-05-20
---

# Application Tracking

> **Track every application. 200+ applications = job offer.**

---

## Application Log

```dataview
TABLE
  company as "Company",
  role as "Role",
  date_applied as "Applied",
  status as "Status",
  next_step as "Next Step"
FROM "10 Remote Career/Outreach"
WHERE type = "application"
SORT date_applied DESC
```

---

## Application Template

```markdown
---
tags:
  - application
type: application
company: ""
role: ""
date_applied: ""
status: "applied" | "rejected" | "interview" | "offer"
next_step: ""
created: {{date}}
---

# Application: [Company] - [Role]

**Applied:** {{date}}
**Status:** Applied
**Source:** LinkedIn / Arc.dev / Company website

## Company Research
- Product:
- Stack:
- Funding:
- Culture:

## CV Version Used:
- [ ] Standard Node.js CV
- [ ] AI-adjacent CV
- [ ] Full Stack CV

## Notes
- 

## Follow-ups
- [ ] Day 5: Follow-up email
- [ ] Day 14: Second follow-up
- [ ] Day 30: Final follow-up
```

---

## Target: 200 Applications

| Stage | Count | Conversion |
|-------|-------|------------|
| Applications | 200 | 100% |
| Responses | 60 | 30% |
| Interviews | 20 | 10% |
| Final rounds | 8 | 4% |
| Offers | 3-5 | 1.5-2.5% |

---

## Application Sources

| Source | % of Apps | Quality |
|--------|-----------|---------|
| LinkedIn | 40% | Medium |
| Arc.dev | 20% | High |
| Direct company sites | 15% | Highest |
| WeWorkRemotely | 10% | High |
| RemoteOK | 10% | Medium |
| Referrals | 5% | Highest (10-30% conversion) |

→ [[MOC - Remote Career]]
