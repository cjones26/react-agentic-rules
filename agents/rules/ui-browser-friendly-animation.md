---
title: Animate With Browser-Friendly Properties
impact: MEDIUM-HIGH
impactDescription: Keeps motion smooth and avoids layout-driven animation bugs
tags: ui, animation, react, css
---

## Animate With Browser-Friendly Properties

**Impact: MEDIUM-HIGH (Keeps motion smooth and avoids layout-driven animation bugs)**

Use project animation primitives for component motion. Animate properties that are cheap and predictable in browsers, and avoid layout-property animation unless the design explicitly requires it and the tradeoff is understood.

**Incorrect (layout property animation):**

```tsx
const animatedStyle = useAnimatedStyle(() => ({
  width: progress.value,
}));
```

**Correct (transform animation):**

```tsx
const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ scaleX: progress.value }],
}));
```

Key rules:

- Use the project animation primitive for component animations.
- Prefer `transform` and `opacity` for animated properties.
- Avoid animating layout properties such as `width`, `height`, `top`, `left`, `margin`, and `padding`.
- Use shared values for animation state.
- Use `useDerivedValue` for animation values computed from other shared values.
- Keep motion specs intentional; do not add decorative animation without product or interaction value.
- Test animated components through final observable states, not frame-by-frame implementation details.
