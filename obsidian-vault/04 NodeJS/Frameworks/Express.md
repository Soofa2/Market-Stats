---
tags:
  - nodejs
  - express
  - framework
created: 2026-05-20
---

# Express.js

> **The foundation. Learn Express before NestJS to understand the concepts.**

---

## Core Concepts

- **Routing** — `app.get()`, `app.post()`, `app.use()`
- **Middleware** — Functions that process requests before route handlers
- **Error Handling** — Centralized error middleware
- **Request/Response** — req.params, req.query, req.body, res.json(), res.send()

---

## Basic Server

```javascript
const express = require('express');
const app = express();

app.use(express.json());

app.get('/api/users', async (req, res, next) => {
  try {
    const users = await userService.findAll();
    res.json(users);
  } catch (err) {
    next(err);
  }
});

// Error middleware
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'Internal server error' });
});

app.listen(3000);
```

---

## Move to NestJS

After 2-3 Express projects, switch to NestJS. Everything you learned:
- Routing → NestJS controllers
- Middleware → NestJS guards + interceptors
- Error handling → NestJS exception filters
- Module organization → NestJS modules

---

## Related

- [[NestJS]] — Next step after Express
- [[Node.js Core APIs]] — Express is built on http module
