---
tags:
  - project
  - beginner
  - active
type: project
level: L1
status: planning
technologies: ["Node.js", "Express", "PostgreSQL", "Docker", "JWT"]
deployed: false
recruiter_impact: "2/10 — Foundation project, not a differentiator"
created: 2026-05-20
---

# Project 1: Blog API

> **Your first real backend project. Keep it clean, deployed, and well-structured.**

---

## Overview

| Detail | Value |
|--------|-------|
| **Level** | L1 — Beginner |
| **Stack** | Node.js + Express + PostgreSQL + JWT + Docker |
| **Timeline** | 2-3 weeks |
| **Difficulty** | 2/10 |
| **Recruiter Impact** | 2/10 (Foundation — not a differentiator) |
| **Why Build It** | Proves you understand basic backend fundamentals |

---

## Features

- [ ] User registration + login (JWT auth)
- [ ] CRUD posts (create, read, update, delete)
- [ ] Markdown support for post content
- [ ] Pagination + search
- [ ] User roles (admin, author, reader)
- [ ] Post categories/tags

---

## Architecture

```
Client → Express Routes → Controllers → Services → PostgreSQL
                                    ↕
                              JWT Middleware
```

---

## Database Schema

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(20) DEFAULT 'author',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  content TEXT NOT NULL,
  author_id INTEGER REFERENCES users(id),
  published BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

---

## API Endpoints

| Method | Route | Description | Auth |
|--------|-------|-------------|------|
| POST | /api/auth/register | Register user | No |
| POST | /api/auth/login | Login → JWT | No |
| GET | /api/posts | List posts (paginated) | No |
| GET | /api/posts/:id | Get single post | No |
| POST | /api/posts | Create post | JWT required |
| PUT | /api/posts/:id | Update post | JWT (author only) |
| DELETE | /api/posts/:id | Delete post | JWT (author or admin) |

---

## Deployment

- **Platform:** Railway or Render
- **Docker:** Yes (multi-stage build)
- **CI/CD:** GitHub Actions (test on push, deploy on main)
- **Database:** PostgreSQL (Railway managed or RDS)

---

## Why This Project Matters (Not Much)

This is a **foundation** project. It proves you can:
- Build a REST API
- Implement authentication
- Use SQL properly
- Deploy something

**It does NOT differentiate you.** Every junior has this project. Build it quickly (2-3 weeks) and move on.

---

## Mistakes to Avoid

- Using MongoDB "because it's easier" ❌
- Using SQLite instead of PostgreSQL ❌
- No TypeScript (add it if you're at month 2+) ❌
- No deployment ❌
- JSON file as database ❌

---

## References

- [[Express.js]]
- [[PostgreSQL]]
- [[JWT Authentication]]
