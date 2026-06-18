---
title: Project Structure and Naming
impact: HIGH
impactDescription: Makes files predictable for agents and humans
tags: architecture, naming, structure, files
---

## Project Structure and Naming

**Impact: HIGH (Makes files predictable for agents and humans)**

Put files in ownership-based folders. File and directory names must reveal whether code is a route, feature screen, hook, repository, shared UI component, service, or generated asset.

**Incorrect (ambiguous ownership and naming):**

```text
src/utils/helpers.ts
src/components/goal.tsx
src/features/goals/useStuff.ts
```

**Correct (role and ownership are visible):**

```text
src/features/goals/screens/GoalConfigScreen/GoalConfigScreen.tsx
src/features/goals/hooks/useGoalConfigScreen.ts
src/features/goals/repositories/goalRepository.ts
src/shared/ui/components/Button/Button.tsx
```

Key rules:

- `src/app` owns route wrappers only.
- `src/features` owns feature screens, hooks, feature components, repositories, and scoped context.
- `src/shared` owns reusable UI, providers, date helpers, and app-level utilities.
- `src/services` owns external service boundaries.
- `src/bootstrap` owns startup registration that must run before screens.
- Component and screen directories use PascalCase.
- Hook files use camelCase and start with `use`.
- Non-React TypeScript modules use camelCase.
- Tests and stories are colocated with the unit they cover.
