---
title: Comments Explain Why
impact: MEDIUM
impactDescription: Keeps comments useful instead of noisy
tags: comments, quality, maintainability
---

## Comments Explain Why

**Impact: MEDIUM (Keeps comments useful instead of noisy)**

Comments should explain intent, tradeoffs, constraints, or edge cases. They should not restate ordinary code or excuse lint and type errors that should be fixed directly.

**Incorrect (comment repeats the code):**

```ts
// Set isLoading to true.
setIsLoading(true);
```

**Correct (comment captures the constraint):**

```ts
// Keep this before scheduling; the browser may invoke the callback after the component lifecycle changes.
await persistTimerState(state);
```

Key rules:

- Prefer clear names and small functions over explanatory comments.
- Comment surprising constraints, integration requirements, tradeoffs, and non-obvious edge cases.
- Do not add comments to justify ordinary lint suppressions or unsafe casts; fix the root cause instead.
- If a tool-required suppression is unavoidable, keep it narrow and explain why no code-level fix exists.
