---
title: Test User Paths Precisely
impact: MEDIUM-HIGH
impactDescription: Keeps tests readable, resilient, and focused on behavior
tags: testing, react, jest, user-event
---

## Test User Paths Precisely

**Impact: MEDIUM-HIGH (Keeps tests readable, resilient, and focused on behavior)**

Write tests that read like user paths. Prefer user interactions and accessible assertions over implementation calls, truthiness checks, or private helper assertions.

**Incorrect (test IDs and implementation calls hide user behavior):**

```tsx
fireEvent.press(screen.getByTestId('save'));
expect(onSave).toHaveBeenCalledTimes(1);
expect(screen.queryByText('Saved')).toBeTruthy();
```

**Correct (shared setup and visible result):**

```tsx
describe('SaveGoalButton', () => {
  const user = userEvent.setup();
  const handleSave = jest.fn();

  beforeEach(() => {
    handleSave.mockClear();
  });

  it('saves the goal from the button', async () => {
    render(<SaveGoalButton onSave={handleSave} />);

    await user.press(screen.getByRole('button', { name: 'Save goal' }));

    expect(handleSave).toHaveBeenCalledTimes(1);
    expect(screen.getByText('Goal saved')).toBeOnTheScreen();
  });
});
```

Key rules:

- Prefer `userEvent` for user interactions when practical.
- Define reusable setup once at the nearest `describe` scope, including `userEvent.setup()`, repeated mock handlers, repeated option arrays, and repeated render helpers.
- Clear describe-scoped mocks in `beforeEach`; do not create repeated mocks inside each `it` unless the mock is genuinely test-specific.
- Use `fireEvent` only when the lower-level event is the behavior under test.
- Assert presence with Testing Library matchers, not `toBeTruthy()`.
- Cover loading, error, empty, disabled, selected, checked, long-content, and edge states when the component supports them.
- Test exported helpers through focused input/output assertions when UI cannot cover them.
- Do not test private helpers or internal wiring when observable behavior covers the same confidence.
- Add `testID` only when no accessible query represents the behavior.
