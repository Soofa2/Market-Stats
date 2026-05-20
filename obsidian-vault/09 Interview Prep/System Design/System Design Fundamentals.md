---
tags:
  - interview
  - system-design
  - learning
created: 2026-05-20
---

# System Design Fundamentals

> **40% of interview weight. Start studying at month 7.**

---

## Core Concepts

- [[Scalability]] — Horizontal vs vertical scaling
- [[Load Balancing]] — Distributing traffic
- [[Caching]] — Redis, CDN, browser cache
- [[Database Design]] — Indexing, sharding, replication
- [[Message Queues]] — Async processing
- [[Microservices]] — Service decomposition
- [[CAP Theorem]] — Consistency, Availability, Partition Tolerance
- [[Consistent Hashing]] — Distributed data distribution

---

## Common Design Problems

### Backend
- Design a URL shortener (like bit.ly)
- Design a chat system
- Design a rate limiter
- Design a notification system
- Design a task scheduler
- Design a real-time leaderboard

### Database
- Design a database schema for a multi-tenant SaaS
- Design a data model for a social media platform
- Design an indexing strategy for a reporting system

### Distributed
- Design a distributed key-value store
- Design a distributed queue
- Design a distributed cache

---

## Problem Solving Framework

For each system design question:
1. **Clarify requirements** (functional + non-functional)
2. **Estimate scale** (users, data, QPS)
3. **High-level design** (components + diagram)
4. **Deep dive** (database, API, key algorithms)
5. **Tradeoffs** (what did you optimize for?)

---

## Resources

- [[Designing Data-Intensive Applications]] — Book
- [[System Design Interview]] (Alex Xu) — Book
- [[ByteByteGo]] — YouTube channel
- [[Grokking System Design]] — Course

---

## Related

- [[MOC - Interview Prep]]
- [[DSA - Medium Problems]]
