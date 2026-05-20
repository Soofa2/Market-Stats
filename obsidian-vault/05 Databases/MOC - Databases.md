---
tags:
  - moc
  - database
  - sql
created: 2026-05-20
---

# 🗄️ Databases — Map of Content

> **Master PostgreSQL first.** Everything else is secondary.

---

## Core Focus

| Database | Priority | Use Case | Status |
|----------|----------|----------|--------|
| [[PostgreSQL]] | Critical | Primary database | 🟡 Soon |
| [[Redis]] | High | Caching, sessions, queues | ⚪ Future |
| [[MongoDB]] | Medium | Document store (secondary) | ⚪ Future |
| [[pgvector]] | High | Vector embeddings (AI) | ⚪ Future |

---

## PostgreSQL Deep Dive

- [[SQL Fundamentals]] — SELECT, JOINs, aggregations
- [[Database Design]] — Normalization, relationships
- [[Indexing Strategies]] — Performance
- [[Query Optimization]] — EXPLAIN ANALYZE
- [[Migrations]] — Schema changes
- [[Transactions and ACID]] — Data integrity

---

## Redis

- [[Redis Basics]] — Data structures
- [[Caching Patterns]] — Cache aside, write through
- [[Session Management]] — Express session store
- [[Pub/Sub]] — Real-time messaging

---

## Database Design Principles

- [[Normalization vs Denormalization]]
- [[When to Use NoSQL]]
- [[CAP Theorem]]
- [[Choosing Primary Keys]]

---

## Project Relevance

Every project uses PostgreSQL. Redis added from Level 2 onward.
