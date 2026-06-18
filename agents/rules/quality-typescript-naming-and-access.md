---
title: TypeScript Names Reveal Meaning
impact: MEDIUM-HIGH
impactDescription: Keeps domain states, booleans, and property access self-documenting
tags: typescript, naming, booleans, constants
---

## TypeScript Names Reveal Meaning

**Impact: MEDIUM-HIGH (Keeps domain states, booleans, and property access self-documenting)**

Use names and typed homes that make code meaning obvious. Avoid vague names, raw domain strings scattered through behavior code, and bracket notation for known properties.

**Incorrect (raw states, vague booleans, and bracket access):**

```ts
const done = entry.status === 'complete';
const value = goal['target'];
```

**Correct (typed states and names reveal meaning):**

```ts
type GoalEntry = {
  status: 'complete' | 'incomplete';
};

const isEntryComplete = entry.status === 'complete';
const targetValue = goal.target;
```

Key rules:

- Boolean values use `is*`, `has*`, or `should*` names.
- Collections use plural names; single values use singular names.
- Avoid vague abbreviations and generic names such as `data`, `item`, `stuff`, or `value` when domain names exist.
- Use dot notation for known properties.
- Use bracket notation only for dynamic keys.
- Give domain states and discriminants typed homes.
- Keep constants near their only use until they are truly shared.
- Extract repeated constants only when repetition is real and ownership is obvious.
