---
title: Route Files Render Screens Only
impact: CRITICAL
impactDescription: Prevents navigation wrappers from accumulating app logic and side effects
tags: routing, routing, architecture, screens
---

## Route Files Render Screens Only

**Impact: CRITICAL (Prevents navigation wrappers from accumulating app logic and side effects)**

Leaf route files are route wrappers. Import a screen component and render it. Keep params, branching, effects, persistence, service calls, and workflow logic out of leaf route files unless the routing framework requires a redirect at the route boundary. Layout route files such as `_layout.tsx` are infrastructure boundaries and may compose providers, navigators, status bars, and required app bootstrap registration.

**Incorrect (route file owns app logic):**

```tsx
import { useLocalSearchParams } from 'routing';

import { GoalConfigScreen } from '@/features/goals/screens/GoalConfigScreen';

export default function EditGoalRoute() {
  const { goalId } = useLocalSearchParams<{ goalId: string }>();

  return <GoalConfigScreen goalId={goalId} mode="edit" />;
}
```

**Correct (route file renders the screen):**

```tsx
import { GoalConfigScreen } from '@/features/goals/screens/GoalConfigScreen';

export default function EditGoalRoute() {
  return <GoalConfigScreen />;
}
```

Key rules:

- Leaf route files render screen components only.
- Simple route param parsing can live in screen components.
- Feature screens may own simple navigation handlers.
- Leaf route files do not call data modules, service clients, or app bootstrap code.
- Leaf route files do not run effects or construct screen models.
- Leaf route files may return a redirect only when redirect behavior must exist at the route boundary.
- `Layout files may compose providers, navigators, and required bootstrap registration because they are routing infrastructure boundaries, not feature screens.
