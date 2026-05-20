---
tags:
  - concept
  - database
  - distributed-systems
created: 2026-05-20
---

# CAP Theorem

> **You can only have two of three: Consistency, Availability, Partition Tolerance.**

---

## Definition

In distributed systems, the CAP theorem states that you can only guarantee two out of three properties simultaneously:

- **Consistency (C):** Every read receives the most recent write (or an error).
- **Availability (A):** Every request receives a (non-error) response, without guarantee of latest data.
- **Partition Tolerance (P):** The system continues to operate despite network failures.

---

## Practical Implications

| Database | Type | CA/CP/AP | Use Case |
|----------|------|----------|----------|
| PostgreSQL | Relational | CP | Strong consistency needed |
| MongoDB | Document | CP (default) | Flexible schema |
| Cassandra | Wide-column | AP | High availability |
| Redis | In-memory | CP | Caching, fast reads |

---

## Why It Matters for Backend

- **When designing APIs:** Understand if your service needs strong consistency (financial transactions) or can tolerate eventual consistency (social feed).
- **When choosing databases:** PostgreSQL for transactions, Redis for caching, MongoDB for flexible documents.
- **For system design interviews:** CAP theorem is a fundamental concept for distributed system questions.
