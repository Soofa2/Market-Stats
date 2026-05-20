---
tags:
  - nodejs
  - learning
  - core
created: 2026-05-20
---

# Node.js Core APIs

> **Understanding Node.js without frameworks first.**

---

## Key Modules

| Module | Purpose | Use Case |
|--------|---------|----------|
| `http` / `https` | Create HTTP servers and clients | Building APIs without Express |
| `fs` | File system operations | Read/write files, streams |
| `path` | Path manipulation | Cross-platform path handling |
| `os` | Operating system info | Get CPU, memory, network info |
| `events` | Event emitters | Custom event-driven patterns |
| `stream` | Streaming data | Large file processing |
| `buffer` | Binary data handling | Raw data manipulation |
| `child_process` | Spawn subprocesses | Run system commands |
| `cluster` | Multi-core processing | Horizontal scaling |

---

## The Node.js Runtime

- **V8 Engine** — Chrome's JavaScript engine
- **libuv** — Async I/O library (event loop, thread pool)
- **Event Loop** — 6 phases: timers → pending callbacks → idle → poll → check → close
- **Thread Pool** — 4 threads by default (UV_THREADPOOL_SIZE)

---

## First Node.js Server (Without Express)

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  if (req.url === '/api/health' && req.method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ status: 'ok' }));
  } else {
    res.writeHead(404);
    res.end('Not found');
  }
});

server.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

---

## Key Concepts

- [[Node.js Event Loop]] — How it differs from browser JS
- [[Streams and Buffers]] — Efficient data handling
- [[Error Handling Patterns]] — Async error handling
- [[Module System]] — CommonJS vs ESM

---

## Interview Questions

1. How does Node.js handle concurrent requests with a single thread?
2. What is libuv and what role does it play?
3. Explain the Node.js event loop phases.
4. What's the difference between `process.nextTick()` and `setImmediate()`?
5. How would you handle uncaught exceptions in Node.js?
