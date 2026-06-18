---
title: Accessibility Details Are Intentional
impact: HIGH
impactDescription: Keeps controls usable with assistive technology and reliable in tests
tags: ui, accessibility, react, testing
---

## Accessibility Details Are Intentional

**Impact: HIGH (Keeps controls usable with assistive technology and reliable in tests)**

Every interactive control needs an accessible role, name, and state when state exists. Accessibility labels should describe the user's intent, not the visual shape of the control.

**Incorrect (visual label and missing state):**

```tsx
<IconButton
  accessibilityLabel="X icon"
  disabled={isSaving}
  icon={X}
  onPress={onDismiss}
/>
```

**Correct (intent and state are exposed):**

```tsx
<IconButton
  accessibilityLabel="Dismiss goal editor"
  accessibilityRole="button"
  accessibilityState={{ disabled: isSaving }}
  disabled={isSaving}
  icon={X}
  onPress={onDismiss}
/>
```

Key rules:

- Give every interactive control an accessible role and name.
- Use labels that describe intent, not visuals.
- Use `accessibilityState` for disabled, selected, checked, expanded, and busy states when applicable.
- Icon-only controls always need labels.
- Keep logical reading order aligned with visual order.
- Use one accessible container only when children should be announced as one unit.
- Move focus intentionally for modal and bottom-sheet workflows when the platform supports it.
- Keep primary tap targets at least 44 by 44 points, using `hitSlop` when the visual affordance is smaller.
- Do not rely on color alone to communicate completion, selection, error, or disabled state.
