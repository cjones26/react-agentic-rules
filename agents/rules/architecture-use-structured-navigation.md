---
title: Use Structured Navigation
impact: HIGH
impactDescription: Prevents fragile paths, broken params, and incorrect back behavior
tags: navigation, routing, routing, params
---

## Use Structured Navigation

**Impact: HIGH (Prevents fragile paths, broken params, and incorrect back behavior)**

Use routing APIs with structured pathnames and params. Avoid ad hoc string interpolation for dynamic paths and choose push versus replace based on whether the user should be able to return to the previous screen.

**Incorrect (interpolated path and serialized payload):**

```ts
router.push(`/goals/${goal.id}/edit?payload=${JSON.stringify(goal)}`);
```

**Correct (structured pathname and small params):**

```ts
router.push({
  pathname: '/goals/[goalId]/edit',
  params: { goalId: goal.id },
});
```

Key rules:

- Use routing library navigation APIs instead of hand-built URL strings.
- Use structured `{ pathname, params }` objects for dynamic routes.
- Pass small scalar route params only; keep large objects in state, persistence, or context owned by the destination workflow.
- Use `router.replace` when the user should not navigate back to the previous screen.
- Keep route boundary redirects in route files only when the routing framework requires them there.
- Test route behavior with `routing/testing-library` instead of mocking the whole router.
