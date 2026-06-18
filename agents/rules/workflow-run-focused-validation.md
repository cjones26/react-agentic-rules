---
title: Run Focused Validation
impact: MEDIUM
impactDescription: Prevents handoff with avoidable formatting, type, lint, or test failures
tags: workflow, validation, git
---

## Run Focused Validation

**Impact: MEDIUM (Prevents handoff with avoidable formatting, type, lint, or test failures)**

Run the smallest validation set that proves the touched behavior, then broaden when the change affects shared contracts or multiple features.

**Incorrect (claiming checks without running them):**

```text
Summary: should pass tests.
```

**Correct (state exact validation):**

```text
Validation: npm run typecheck; npm run lint; npm run test -- Button.test.tsx
```

Key rules:

- Run `npm run typecheck` for TypeScript changes.
- Run `npm run lint` for code changes.
- Run relevant Jest tests for behavior changes.
- Run `npm run format:check` or format touched files.
- Do not claim a check passed unless it was run.
