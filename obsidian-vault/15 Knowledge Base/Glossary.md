---
tags:
  - glossary
  - reference
  - moc
created: 2026-05-20
---

# 📖 Glossary — Technical Terms

> **Living reference.** Add terms as you encounter them.

---

## A

- **ACID** — Atomicity, Consistency, Isolation, Durability. Database transaction properties.
- **Agile** — Iterative software development methodology.
- **API** — Application Programming Interface. Defines how components communicate.
- **Async/Await** — JavaScript pattern for handling asynchronous operations.
- **Authentication** — Verifying who a user is (login).
- **Authorization** — Verifying what a user can access (permissions).

## B

- **Backend** — Server-side logic, APIs, databases.
- **BFS/DFS** — Breadth-First Search / Depth-First Search. Tree/graph traversal algorithms.
- **Big O Notation** — Describes algorithm complexity (time/space).
- **BullMQ** — Redis-based queue system for Node.js.

## C

- **Caching** — Storing frequently accessed data in fast storage (Redis).
- **CAP Theorem** — Consistency, Availability, Partition Tolerance. Pick two.
- **CI/CD** — Continuous Integration / Continuous Deployment. Automated testing + deployment.
- **Closure** — Function with access to its outer scope, even after the outer function returns.
- **Containerization** — Packaging app + dependencies into a container (Docker).
- **CORS** — Cross-Origin Resource Sharing. Browser security mechanism.
- **CRUD** — Create, Read, Update, Delete. Basic data operations.

## D

- **Dependency Injection** — Passing dependencies to a class rather than creating them internally.
- **Docker** — Container platform. Package apps with all dependencies.
- **DTO** — Data Transfer Object. Defines data shape for API communication.

## E

- **EC2** — AWS Elastic Compute Cloud. Virtual servers in the cloud.
- **Event Loop** — JavaScript mechanism that handles async operations.
- **Event-Driven Architecture** — System design where components communicate via events.
- **Express.js** — Minimal Node.js web framework.

## J-K

- **JWT** — JSON Web Token. Stateless authentication mechanism.
- **Kubernetes (K8s)** — Container orchestration platform.

## L-M

- **Load Balancer** — Distributes traffic across multiple servers.
- **Microservices** — Architecture where each service is independent and focused.
- **Middleware** — Functions that execute during the request-response cycle.
- **MVC** — Model-View-Controller. Architectural pattern.
- **Message Queue** — Async communication between services (RabbitMQ, BullMQ).

## N-O

- **NestJS** — Enterprise-grade Node.js framework with DI, modules, decorators.
- **NoSQL** — Non-relational databases (MongoDB, Redis).
- **ORM** — Object-Relational Mapping. Maps database tables to code objects.

## P-R

- **PostgreSQL** — Advanced open-source relational database.
- **Pub/Sub** — Publish/Subscribe messaging pattern.
- **RAG** — Retrieval-Augmented Generation. AI pattern: retrieve context → generate response.
- **REST** — Representational State Transfer. API design style.
- **Redis** — In-memory data store. Used for caching, sessions, queues.

## S

- **S3** — AWS Simple Storage Service. File/object storage.
- **Scaling (Horizontal)** — Adding more servers to handle load.
- **Scaling (Vertical)** — Making a single server more powerful.
- **SQL** — Structured Query Language. For relational databases.
- **System Design** — High-level architecture decisions for software systems.

## T-Z

- **TypeScript** — JavaScript with type safety. Compiles to JS.
- **WebSocket** — Real-time bidirectional communication protocol.

---

## Type Definitions

```dataview
TABLE
  type as "Type",
  progress as "Progress",
  priority as "Priority"
FROM "15 Knowledge Base/Glossary"
WHERE type
SORT priority DESC
```
