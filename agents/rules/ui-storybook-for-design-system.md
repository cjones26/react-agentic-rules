---
title: Storybook Builds the Design System
impact: MEDIUM-HIGH
impactDescription: Keeps reusable UI reviewable before feature wiring
tags: ui, storybook, design-system
---

## Storybook Builds the Design System

**Impact: MEDIUM-HIGH (Keeps reusable UI reviewable before feature wiring)**

Write colocated stories for shared UI components that exercise the states feature screens depend on. Stories should isolate component behavior and visual states; do not boot app persistence, external services, or real navigation just to render a reusable UI primitive.

**Incorrect (story boots real app dependencies):**

```tsx
export const Default = () => (
  <DatabaseProvider>
    <Button label="Save" />
  </DatabaseProvider>
);
```

**Correct (story uses UI-only providers):**

```tsx
export const Default = () => (
  <ThemeProvider>
    <Button label="Save" />
  </ThemeProvider>
);
```

Key rules:

- Add or update stories when adding or changing shared UI components.
- Colocate stories as `<Component>.stories.tsx` beside the component.
- Cover meaningful supported states: default, pressed/selected, disabled, loading, error, empty, long text, and icon-only variants when applicable.
- Use realistic labels and content that reveal layout, wrapping, and accessibility behavior.
- Use UI-only decorators and mocked props for reusable components.
- Do not boot real persistence or external service stacks in component stories.
- Do not hand-edit `.rnstorybook/storybook.requires.ts`.
