---
title: Name Callbacks By Ownership
impact: MEDIUM
impactDescription: Makes event ownership and pass-through behavior obvious
tags: react, callbacks, naming, handlers
---

## Name Callbacks By Ownership

**Impact: MEDIUM (Makes event ownership and pass-through behavior obvious)**

Use `on*` names for callback props and `handle*` names for internal handlers. Name callbacks after the user action or domain event, not the implementation detail.

**Incorrect (callback names describe implementation, not ownership):**

```tsx
type Props = {
  saveGoal: (name: string) => void;
};

export function GoalNameForm({ saveGoal }: Props) {
  const [name, setName] = useState('');

  function onButtonClick() {
    saveGoal(name.trim());
  }

  return <Button label="Save" onPress={onButtonClick} />;
}
```

**Correct (prop is an event; handler is internal ownership):**

```tsx
type Props = {
  onGoalSaved: (name: string) => void;
};

export function GoalNameForm({ onGoalSaved }: Props) {
  const [name, setName] = useState('');

  function handleSavePress() {
    onGoalSaved(name.trim());
  }

  return <Button label="Save" onPress={handleSavePress} />;
}
```

Key rules:

- Callback props use `on*` names, such as `onPress`, `onDismiss`, or `onGoalSaved`.
- Internal event handlers use `handle*` names, such as `handlePress` or `handleDismiss`.
- Pass through an `on*` prop directly when the component adds no logic.
- Name callbacks after user actions or domain events, not implementation details.
- Do not wrap callbacks only to rename them.
