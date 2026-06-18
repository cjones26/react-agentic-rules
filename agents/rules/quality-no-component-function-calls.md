---
title: Render Components With JSX
impact: HIGH
impactDescription: Preserves React component identity, hooks behavior, and lifecycle semantics
tags: react, components, jsx, hooks
---

## Render Components With JSX

**Impact: HIGH (Preserves React component identity, hooks behavior, and lifecycle semantics)**

React components must be rendered with JSX. Do not call component functions directly; direct calls bypass React's component model and can break hooks, lifecycle behavior, and reconciliation.

**Incorrect (component called as a function):**

```tsx
export function Layout() {
  return <Screen>{GoalSummary()}</Screen>;
}
```

**Correct (component rendered by React):**

```tsx
export function Layout() {
  return (
    <Screen>
      <GoalSummary />
    </Screen>
  );
}
```

Key rules:

- Render components as `<Component />`.
- Do not call `Component()` directly.
- Extract non-React helper logic into plain functions with non-component names.
- Keep hooks inside React components or custom hooks only.
