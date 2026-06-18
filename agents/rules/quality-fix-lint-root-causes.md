---
title: Fix Lint Root Causes
impact: HIGH
impactDescription: Keeps lint rules meaningful and prevents hidden code quality regressions
tags: lint, quality, eslint, tooling
---

## Fix Lint Root Causes

**Impact: HIGH (Keeps lint rules meaningful and prevents hidden code quality regressions)**

Lint failures should be fixed by changing the code, not by disabling the rule. Suppressions hide risk from future agents and reviewers. Treat a lint failure as design feedback: improve the import boundary, dependency list, type model, component structure, or naming so the rule passes naturally.

**Incorrect (disable the rule instead of fixing code):**

```tsx
// eslint-disable-next-line react-hooks/exhaustive-deps
useEffect(() => {
  loadGoal(goalId);
}, []);
```

**Correct (fix the dependency):**

```tsx
useEffect(() => {
  void loadGoal(goalId);
}, [goalId]);
```

Key rules:

- Do not add `eslint-disable`, `eslint-disable-next-line`, `eslint-disable-line`, `@ts-ignore`, or broad config ignores to silence project code.
- Fix the code shape that triggered the rule: imports, dependencies, types, ownership, naming, unused code, or component boundaries.
- Delete unused code instead of prefixing names or disabling unused rules.
- Split code or move ownership when a restricted import rule fails; do not bypass the boundary.
- If a rule is genuinely wrong for a recurring project pattern, discuss changing the shared ESLint config instead of adding local suppressions.
- Allow tool-required suppressions only with a narrow scope, a concrete reason, and evidence that no code-level fix exists.
