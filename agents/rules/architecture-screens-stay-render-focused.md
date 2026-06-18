---
title: Screens Stay Render-Focused
impact: CRITICAL
impactDescription: Prevents persistence and service orchestration from crowding UI without forcing premature hooks
tags: architecture, hooks, screens, yagni
---

## Screens Stay Render-Focused

**Impact: CRITICAL (Prevents persistence and service orchestration from crowding UI without forcing premature hooks)**

Screens should stay easy to read as UI, but simple screen-local logic does not need a custom hook. Apply YAGNI: keep small derived values, simple route params, simple navigation handlers, and local UI state in the screen or component until the workflow becomes complex enough to justify extraction.

**Incorrect (screen coordinates persistence and async workflow):**

```tsx
export function GoalsScreen() {
  const database = useDatabase();
  const [goals, setGoals] = useState<Goal[]>([]);

  useEffect(() => {
    goalRepository.listActiveGoals(database).then(setGoals);
  }, [database]);

  return <Screen>{/* render goals */}</Screen>;
}
```

**Correct (simple UI stays local; workflow is extracted):**

```tsx
export function GoalsScreen() {
  const { goals, refreshGoals } = useGoalsScreen();
  const [selectedFilter, setSelectedFilter] = useState<GoalFilter>('active');
  const visibleGoals = goals.filter((goal) => goal.status === selectedFilter);

  return <Screen>{/* render visibleGoals and call refreshGoals */}</Screen>;
}
```

Key rules:

- Keep simple derived values, simple params, simple navigation handlers, and UI-only local state in the screen/component that uses them.
- Extract a feature hook when a screen owns async workflows, persistence orchestration, service calls, multi-step form coordination, or enough state/handlers that the render path becomes hard to follow.
- Hooks may call repositories. Screens may call simple app services directly, but should extract a feature hook when service calls combine with persistence, permissions, external side effects, or multi-step UI state.
- Screens and shared UI components do not import repositories or DB modules directly.
- Components below screens may own local presentation state.
- Do not create hooks that only rename `useState`, `useMemo`, simple route params, or one small event handler.
