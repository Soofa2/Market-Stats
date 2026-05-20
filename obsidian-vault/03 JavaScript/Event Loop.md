---
tags:
  - javascript
  - concept
  - interview
created: 2026-05-20
---

# Event Loop

> **The single most important JavaScript concept for interviews and real work.**

---

## What Is It?

JavaScript is single-threaded. The event loop is the mechanism that handles asynchronous operations by managing the call stack, task queues, and microtask queue.

---

## Components

```
Call Stack → Web APIs (async ops) → Task Queue / Microtask Queue → Event Loop checks → Back to Call Stack
```

1. **Call Stack** — Synchronous execution. One frame at a time.
2. **Web APIs** — Browser/Node APIs (setTimeout, fetch, DOM events)
3. **Microtask Queue** — Promise callbacks, queueMicrotask. Higher priority.
4. **Task Queue** — setTimeout, setInterval callbacks. Lower priority.
5. **Event Loop** — Checks: Is call stack empty? → Run all microtasks → Run one task → Repeat

---

## Order of Execution

```
1. All synchronous code (call stack)
2. All microtasks (Promise.then, catch, finally, queueMicrotask)
3. One macrotask (setTimeout, setInterval)
4. Repeat
```

### Example
```javascript
console.log('1');                    // Sync
setTimeout(() => console.log('2')); // Macrotask
Promise.resolve().then(() => {
  console.log('3');                  // Microtask
});
console.log('4');                    // Sync

// Output: 1, 4, 3, 2
```

---

## Why It Matters for Backend

- Node.js uses the event loop for ALL I/O operations
- Understanding it helps you write non-blocking code
- It's the #1 interview question for Node.js roles
- Explains why `setTimeout(fn, 0)` doesn't run immediately

---

## Common Interview Question

```javascript
async function foo() {
  console.log('A');
  await bar();
  console.log('B');
}
async function bar() {
  console.log('C');
}
foo();
console.log('D');
// Output: A, C, D, B
```

---

## Related

- [[Async JavaScript]]
- [[Node.js Event Loop]] — How Node's event loop differs from browser
