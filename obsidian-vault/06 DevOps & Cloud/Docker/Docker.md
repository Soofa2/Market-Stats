---
tags:
  - devops
  - docker
  - container
  - learning
created: 2026-05-20
---

# Docker

> **Containerize every project. "It works on my machine" is not acceptable.**

---

## Why Docker?

- **Consistent environments** — Same behavior everywhere
- **Easy deployment** — Build once, run anywhere
- **Isolation** — Dependencies don't conflict
- **Team collaboration** — Everyone uses the same setup
- **Required for modern DevOps** — CI/CD, Kubernetes

---

## Dockerfile Example (Node.js)

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/main"]
```

---

## Docker Compose

```yaml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
    depends_on:
      - db
  db:
    image: postgres:16
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

---

## Essential Commands

```bash
docker build -t myapp .              # Build image
docker run -p 3000:3000 myapp        # Run container
docker compose up                    # Start all services
docker compose down                  # Stop all services
docker ps                            # List running containers
docker logs <container_id>           # View logs
docker exec -it <id> /bin/sh        # SSH into container
docker image prune                   # Clean unused images
```

---

## Learning Progression

1. Dockerfile basics — single container
2. Docker Compose — multi-service (app + db)
3. Multi-stage builds — smaller images
4. Docker networking — how containers communicate
5. Docker volumes — persistent data
6. Docker + CI/CD — build in pipeline

---

## Related

- [[CI/CD]]
- [[AWS ECS]] — Docker in production
- [[Kubernetes]] — Container orchestration
