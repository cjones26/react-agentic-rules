---
title: Components Are Accessible Controls
impact: HIGH
impactDescription: Preserves usable, testable React UI
tags: ui, react, accessibility, components
---

## Components Are Accessible Controls

**Impact: HIGH (Preserves usable, testable React UI)**

Expose interaction states, accessibility semantics, and stable layout behavior in shared and feature components. Compose project UI wrappers in feature screens instead of importing primitive packages directly.

**Incorrect (icon-only pressable without semantics):**

```tsx
<Pressable onPress={onClose}>
  <X />
</Pressable>
```

**Correct (accessible control):**

```tsx
<IconButton
  accessibilityLabel="Close"
  accessibilityRole="button"
  icon={X}
  onPress={onClose}
/>
```

Key rules:

- Use `Pressable` for interactive surfaces.
- Every interactive control exposes role, label, state, and hint when needed.
- Icon-only controls always need accessible labels.
- Text overflow behavior must be intentional.
- Use existing layout primitives for viewport, container, and safe-area behavior.
- Shared UI wrappers live in `src/shared/ui/components`.
