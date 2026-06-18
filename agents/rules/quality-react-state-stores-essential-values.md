---
title: State Stores Only Essential Values
impact: HIGH
impactDescription: Prevents stale duplicate state and unnecessary render cycles
tags: react, state, derived-state, context
---

## State Stores Only Essential Values

**Impact: HIGH (Prevents stale duplicate state and unnecessary render cycles)**

Store the smallest set of values that cannot be derived from props, query results, route params, or existing state. Compute derived values during render, and introduce shared state only when a clear owner and multiple consumers exist.

**Incorrect (stores duplicate derived state):**

```tsx
const [remaining, setRemaining] = useState(goal.target - entry.currentValue);

useEffect(() => {
  setRemaining(goal.target - entry.currentValue);
}, [goal.target, entry.currentValue]);
```

**Correct (derive from current inputs):**

```tsx
const remaining = goal.target - entry.currentValue;
```

Key rules:

- Store only non-derivable values in React state.
- Compute derived values during render instead of synchronizing state with effects.
- Treat state as immutable; update arrays and objects by creating new values.
- Use `undefined` for not-yet-initialized values and `null` for intentionally empty values when the distinction matters.
- Use `useMemo` and `useCallback` when stability or expensive computation requires them, not by default.
- Use context only for scoped shared state with a clear owner.
- Keep context providers in `context/` or provider modules, not generic `hooks/` folders.
- Do not add a shared-state library without a current need and explicit approval.
