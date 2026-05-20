---
tags:
  - javascript
  - typescript
  - learning
created: 2026-05-20
---

# TypeScript

> **Not optional in 2026. Start using it at month 2.**

---

## Why TypeScript?

- **Required** for serious Node.js roles in 2026
- **Catches bugs** at compile time instead of runtime
- **Self-documenting** — types serve as documentation
- **Better IDE support** — autocomplete, refactoring
- **NestJS is built on TypeScript** — you'll need it

---

## Core Concepts

- [[Basic Types]] — string, number, boolean, array, tuple, enum
- [[Interfaces and Types]] — defining object shapes
- [[Functions]] — parameter types, return types, overloads
- [[Generics]] — reusable type-safe components
- [[Utility Types]] — Partial, Pick, Omit, Record, etc.
- [[Decorators]] — class decorators, property decorators (NestJS)

---

## Learning Path

1. Basic types (2 hours)
2. Interfaces + types (2 hours)
3. Functions + generics (3 hours)
4. Apply to existing JS project (convert to TS)
5. Utility types + advanced patterns (4 hours)
6. Decorators (for NestJS)

---

## TypeScript + Node.js Setup

```bash
npm init -y
npm install typescript @types/node --save-dev
npx tsc --init
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "experimentalDecorators": true
  }
}
```

---

## Common Mistakes in TypeScript

- Using `any` everywhere (defeats the purpose)
- Not configuring `strict: true`
- Not learning generics (they're essential)
- Writing JS and running it through TSC without type checking

---

## Related

- [[NestJS]] — Uses TypeScript extensively
- [[JavaScript Core]] — TypeScript is JS + types
