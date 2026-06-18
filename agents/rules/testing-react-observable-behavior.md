---
title: Test Observable React Behavior
impact: MEDIUM-HIGH
impactDescription: Keeps tests aligned with user-facing behavior instead of implementation details
tags: testing, react, jest, accessibility
---

## Test Observable React Behavior

**Impact: MEDIUM-HIGH (Keeps tests aligned with user-facing behavior instead of implementation details)**

Verify what users and integrations observe. Prefer screen/component tests that exercise behavior through rendered UI over tests that lock implementation details such as hook internals, call counts, or file splitting.

**Incorrect (implementation-focused assertions):**

```tsx
expect(router.push).toHaveBeenCalledWith('/settings');
expect(tree).toMatchSnapshot();
```

**Correct (observable behavior through the screen):**

```tsx
describe('SettingsRoute', () => {
  const user = userEvent.setup();

  it('opens settings from the visible control', async () => {
    render(<SettingsRoute />);

    await user.press(screen.getByRole('button', { name: 'Settings' }));

    expect(screen.getByRole('header', { name: 'Settings' })).toBeOnTheScreen();
  });
});
```

Key rules:

- Write tests with Jest or Vitest and Testing Library.
- Put reusable setup at the nearest `describe` scope instead of recreating it inside every `it`; reset shared mutable mocks with `beforeEach`.
- Test hooks through screens/components by default.
- Add direct hook tests only when a screen/component test cannot cover the hook behavior clearly or cheaply.
- Prefer role/label queries, then visible text, then `testID`.
- Do not snapshot-test.
- Use router test utilities for route behavior.
- Mock browser and external services at the service boundary.
