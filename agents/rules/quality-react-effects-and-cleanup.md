---
title: Effects Synchronize External Systems
impact: HIGH
impactDescription: Prevents stale derived state, effect chains, and async leaks
tags: react, effects, cleanup, hooks
---

## Effects Synchronize External Systems

**Impact: HIGH (Prevents stale derived state, effect chains, and async leaks)**

Use effects to synchronize with external systems: subscriptions, timers, browser APIs, storage, network requests, and imperative integrations. Do not use effects to compute values that can be derived during render or to run event-driven workflows after state changes.

**Incorrect (effect stores derived state):**

```tsx
const [completedGoals, setCompletedGoals] = useState<Goal[]>([]);

useEffect(() => {
  setCompletedGoals(goals.filter((goal) => goal.isComplete));
}, [goals]);
```

**Correct (derive during render):**

```tsx
const completedGoals = goals.filter((goal) => goal.isComplete);
```

**Correct (effect synchronizes with an external system):**

```tsx
useEffect(() => {
  const subscription = timerService.subscribe(goalId, setElapsedMs);

  return () => subscription.remove();
}, [goalId]);
```

Key rules:

- Use effects only for synchronization with external systems.
- Compute derived values during render instead of storing them in state through an effect.
- Keep event-driven workflows in the event handler that starts them.
- Do not chain effects where one state update only exists to trigger another effect.
- Keep dependency arrays honest; fix unstable values instead of suppressing lint.
- Clean up subscriptions, timers, listeners, and cancellable async work.
- Do not track `isMounted` flags; cancel the work or ignore results through effect cleanup when cancellation is unavailable.
