---
title: Components Render Purely
impact: HIGH
impactDescription: Keeps React rendering predictable under re-rendering and concurrency
tags: react, purity, components, state
---

## Components Render Purely

**Impact: HIGH (Keeps React rendering predictable under re-rendering and concurrency)**

Components and hooks must be idempotent during render. Rendering the same props, state, and context should produce the same output without mutating external values or triggering side effects.

**Incorrect (side effect during render):**

```tsx
export function GoalRow({ goal }: GoalRowProps) {
  analytics.track('Goal Viewed', { goalId: goal.id });

  return <Text>{goal.name}</Text>;
}
```

**Correct (side effect belongs in an event or effect):**

```tsx
export function GoalRow({ goal }: GoalRowProps) {
  function handlePress() {
    analytics.track('Goal Pressed', { goalId: goal.id });
  }

  return <Button label={goal.name} onPress={handlePress} />;
}
```

Key rules:

- Do not cause side effects during render.
- Do not mutate props, state, context values, module-level objects, or external objects during render.
- Treat props and state as immutable snapshots.
- Derive display values during render when possible.
- Put side effects in event handlers or effects with cleanup.
- Do not define nested React components inside another component render body.
