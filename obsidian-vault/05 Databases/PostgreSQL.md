---
tags:
  - database
  - postgresql
  - sql
  - learning
created: 2026-05-20
---

# PostgreSQL

> **Use for EVERY project. No exceptions.**

---

## Why PostgreSQL?

- **Most advanced open-source relational database**
- **Strong ACID compliance** — data integrity
- **Excellent indexing** — performance at scale
- **JSON support** — hybrid relational/document
- **pgvector extension** — vector similarity search (AI!)
- **Huge ecosystem** — TypeORM, Prisma, Knex
- **Industry standard** — most job postings mention PostgreSQL

---

## SQL Fundamentals

```sql
-- Basic queries
SELECT * FROM users WHERE status = 'active';
SELECT u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id
HAVING COUNT(o.id) > 5;

-- Joins
INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN, CROSS JOIN

-- Aggregations
COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING

-- Subqueries
SELECT * FROM users WHERE id IN (SELECT user_id FROM orders);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);
```

---

## Key Concepts

- [[Normalization]] — 1NF, 2NF, 3NF
- [[Indexing Strategies]] — B-tree, Hash, GiST, GIN
- [[Transactions and ACID]] — BEGIN, COMMIT, ROLLBACK
- [[Query Optimization]] — EXPLAIN ANALYZE
- [[Migrations]] — Schema changes with version control
- [[Connection Pooling]] — pgBouncer

---

## PostgreSQL with Node.js

```javascript
// Using TypeORM with NestJS
// entities/user.entity.ts
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true })
  email: string;

  @Column()
  password: string;

  @OneToMany(() => Order, order => order.user)
  orders: Order[];
}
```

---

## Advanced Features

- **Window Functions** — ROW_NUMBER, RANK, LAG, LEAD
- **CTEs (Common Table Expressions)** — WITH queries
- **Full-Text Search** — tsvector, tsquery
- **JSON/JSONB** — Flexible schema within relational
- **pgvector** — Vector embeddings for AI applications
- **Partitioning** — Table partitioning for large datasets

---

## AI Connection

PostgreSQL with pgvector is a key part of [[RAG Systems]]:
```sql
CREATE EXTENSION vector;
CREATE TABLE embeddings (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding VECTOR(1536)
);
-- Similarity search
SELECT * FROM embeddings
ORDER BY embedding <=> '[0.1, 0.2, ...]'
LIMIT 5;
```

---

## Learning Resources

- [[PostgreSQL Tutorial]] — Practical exercises
- [[Use the Index, Luke]] — Indexing deep dive
- [[pgvector Docs]] — Vector search
