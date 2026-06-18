---
title: Avoid Component Tree Duplication
impact: MEDIUM-HIGH
impactDescription: Prevents loading, error, empty, and variant states from drifting apart
tags: react, ui, rendering, maintainability
---

## Avoid Component Tree Duplication

**Impact: MEDIUM-HIGH (Prevents loading, error, empty, and variant states from drifting apart)**

Do not duplicate a full component tree to represent loading, error, empty, permission, or variant states. Keep shared layout in one place and vary only the smallest branch that actually differs.

**Incorrect (duplicates the screen tree):**

```tsx
if (isLoading) {
  return (
    <Screen>
      <Header title="Goals" />
      <LoadingState />
    </Screen>
  );
}

return (
  <Screen>
    <Header title="Goals" />
    <GoalsList goals={goals} />
  </Screen>
);
```

**Correct (one shared tree):**

```tsx
const content = isLoading ? <LoadingState /> : <GoalsList goals={goals} />;

return (
  <Screen>
    <Header title="Goals" />
    {content}
  </Screen>
);
```

Key rules:

- Keep shared layout in one render tree.
- Vary only the smallest branch that differs by state.
- Use named variables for state-specific content when it improves readability.
- Use overlays or slots for loading/error states when the base layout should remain visible.
- Duplicate small leaf branches only when the branches are genuinely different.
