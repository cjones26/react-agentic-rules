---
title: TypeScript Avoids Unsafe Casts
impact: HIGH
impactDescription: Prevents type safety from becoming decorative
tags: typescript, quality, type-safety
---

## TypeScript Avoids Unsafe Casts

**Impact: HIGH (Prevents type safety from becoming decorative)**

Types should describe real contracts. Avoid casts that silence uncertainty instead of modeling it. Validate boundary data and keep internal types precise.

**Incorrect (cast away uncertainty):**

```ts
const payload = JSON.parse(raw) as BackupPayload;
const id = route.params.id as any;
const options = ['daily', 'weekly'] as const;
```

**Correct (validate and type explicitly):**

```ts
const payload = payloadSchema.parse(JSON.parse(raw));
const id = requireStringParam(route.params.id);
const options: GoalSchedule[] = ['daily', 'weekly'];
```

Key rules:

- Do not use `as any`, broad double casts, `// @ts-ignore`, or `as const` assertions in project code.
- Use Zod at user input, persisted import, and external data boundaries.
- Prefer string unions for closed discriminants.
- Use `import type` for TypeScript-only imports.
- Export types only when another module needs them.
