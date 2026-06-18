---
title: Handle Async Errors Explicitly
impact: HIGH
impactDescription: Prevents silent failures, stale state, and lost error context
tags: async, errors, quality, promises
---

## Handle Async Errors Explicitly

**Impact: HIGH (Prevents silent failures, stale state, and lost error context)**

Await async work when ordering, cleanup, or failure matters. Detached async work must be intentional, marked with `void`, and handle failures locally. Use `async`/`await` consistently for normal control flow and preserve error context when rethrowing.

**Incorrect (fire-and-forget failure disappears):**

```ts
function handleBackup() {
  saveSettings();
  setStatus('done');
}
```

**Correct (caller owns the outcome):**

```ts
async function handleBackup() {
  try {
    await saveSettings();
    setStatus('done');
  } catch (error) {
    setStatus('failed');
    throw new Error('Settings save failed.', { cause: error });
  }
}
```

Key rules:

- Await async work when the caller needs ordering, cleanup, or failure handling.
- Prefix intentionally detached promises with `void` and handle errors inside the async function or with a local `.catch()`.
- Prefer `async`/`await` with `try`/`catch`/`finally` for normal control flow.
- Do not mix `await` with chained `.then()`/`.catch()` in the same workflow.
- Throw `Error` objects, not strings or plain objects.
- Wrap lower-level errors with `cause` when adding context.
- Map errors at the layer that can act on them; do not branch UI behavior on fragile message text.
