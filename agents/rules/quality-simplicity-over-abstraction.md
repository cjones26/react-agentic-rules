---
title: Prefer Simplicity Over Abstraction
impact: CRITICAL
impactDescription: Prevents speculative layers from slowing feature work
tags: simplicity, architecture, quality, yagni
---

## Prefer Simplicity Over Abstraction

**Impact: CRITICAL (Prevents speculative layers from slowing feature work)**

This is a star rule. Start with the smallest clear implementation that fits the current feature. DRY is not a goal by itself: duplication is acceptable until it proves it has the same reason to change. Add a layer, hook, helper, component, or service only when it removes real complexity in the code that exists now. Do not build architecture for imagined future variants.

**Incorrect (speculative middle layer):**

```ts
export class GoalUseCaseFactory {
  createSaveGoalUseCase() {
    return new SaveGoalUseCase(new GoalService(new GoalRepository()));
  }
}
```

**Correct (direct ownership with one real boundary):**

```ts
export function useGoalConfig() {
  const database = useDatabase();

  async function handleSave(input: GoalInput) {
    await saveGoal(database, input);
  }

  return { handleSave };
}
```

Key rules:

- Keep behavior where it is used until repeated code has the same reason to change, or until a real test seam or readability problem exists.
- Do not abstract code only because it looks similar. Similar UI, similar query shapes, or similar handlers may still represent different product behavior.
- Accept small duplication across features when it keeps ownership clear. Remove duplication only after the shared rule is stable and named in product terms.
- Prefer duplicating two or three simple lines over introducing a generic helper with flags, mode arguments, callback slots, or vague names.
- A good abstraction has one clear job, a product-shaped name, and fewer branches than the duplicated code it replaces.
- Do not add `domain/`, `useCases/`, manager classes, factories, or generic service layers by default.
- Do not extract hooks for one `useState`, one `useMemo`, one route param, one navigation handler, or one small event handler.
- Do extract when code mixes separate responsibilities: persistence plus UI state, service calls plus form coordination, or repeated business rules across screens.
- Prefer feature-specific functions over generic abstractions. `saveGoal` is better than `executeGoalCommand` until multiple commands actually share behavior.
- Prefer plain functions and typed objects over classes unless lifecycle, identity, or dependency injection is genuinely needed.
- Extract components for real visual ownership, reuse, or readability; do not split JSX just to make files look layered.
- Keep repositories as the persistence boundary, but keep repository functions small and named for feature behavior.
- Prefer early returns over nested conditionals.
- Avoid nested ternaries.
- Before adding a new layer, name the current pain it removes. If the answer is only “we might need it later,” do not add it.
