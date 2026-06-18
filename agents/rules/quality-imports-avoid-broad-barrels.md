---
title: Avoid Broad Barrels
impact: HIGH
impactDescription: Keeps ownership clear and prevents accidental dependency tangles
tags: imports, barrels, architecture, quality
---

## Avoid Broad Barrels

**Impact: HIGH (Keeps ownership clear and prevents accidental dependency tangles)**

Imports should point to the owner of the thing being used. Component-directory `index.ts` files are fine; broad package or feature barrels are not.

**Incorrect (broad barrel import):**

```ts
import { Button, Card, useTheme } from '@/shared/ui';
```

**Correct (owner-level import):**

```ts
import { Button } from '@/shared/ui/components/Button';
import { Card } from '@/shared/ui/components/Card';
import { useTheme } from '@/shared/ui/theme/hooks/useTheme';
```

Key rules:

- Use `@/*` aliases for cross-folder imports.
- Use `./` only inside the same small folder.
- Avoid parent-relative imports across folders.
- Component-directory `index.ts` exports only that directory's public API.
- Colocated tests may import concrete files directly unless testing public exports.
