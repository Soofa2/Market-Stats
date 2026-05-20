---
tags:
  - javascript
  - learning
  - active
created: 2026-05-20
---

# JavaScript Core

> **Your foundation. Master these concepts before touching Node.js.**

---

## Topics

- [[Variables and Types]] — let, const, var, primitives, type coercion
- [[Functions]] — declarations, expressions, arrow functions, higher-order
- [[Objects]] — creation, properties, methods, destructuring
- [[Arrays]] — methods, iteration, spread/rest, destructuring
- [[Event Loop]] — call stack, task queue, microtasks **← Critical for interviews**
- [[Closures and Scope]] — lexical scope, closure patterns
- [[Async JavaScript]] — callbacks, promises, async/await
- [[Prototypes and Classes]] — prototype chain, class syntax
- [[Modules]] — CommonJS (require) vs ESM (import/export)

---

## Interview Questions

### Event Loop
1. What is the event loop? Explain how it works.
2. What's the difference between microtasks and macrotasks?
3. What will this code log: `console.log(1); setTimeout(() => console.log(2)); Promise.resolve().then(() => console.log(3)); console.log(4);`
4. Explain how `async/await` works under the hood.
5. What happens when you call `setTimeout(fn, 0)`?

### Closures
1. What is a closure? Give a practical example.
2. How do closures work in loops? (Classic var vs let problem)
3. Create a counter function using closures.
4. What's a module pattern using closures?

### Async Patterns
1. What's the difference between `Promise.all`, `Promise.race`, `Promise.allSettled`?
2. How would you handle multiple async operations in sequence?
3. Convert a callback-based function to a promise-based one.
4. Error handling patterns with async/await.

---

## Resources

- [[You Don't Know JS]] — Deep JS understanding
- [[JavaScript Info]] — Reference
- [[MDN JavaScript Guide]] — Official docs

---

## Related

- [[Node.js Core APIs]] — Leverages all JS concepts
- [[TypeScript]] — Adds types to this foundation
