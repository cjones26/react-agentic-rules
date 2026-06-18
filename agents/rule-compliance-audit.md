# Rule Compliance Audit Workflow

Use this workflow after every implementation and before every commit. The goal is to prove the current diff follows `AGENTS.md` and every file in `agents/rules/`, not just that lint passes.

## Prompt

```text
Audit the current React project diff for compliance with AGENTS.md and every rule in agents/rules/.

Process:
1. Read AGENTS.md and every non-generated rule file under agents/rules/.
2. Read the files changed in the current diff.
3. Run required validation: npm run format:check, npm run typecheck, npm run lint, npm run test, npm run agents:rules:check.
4. Run targeted rule scans for route wrappers, persistence boundaries, hardcoded visual values outside theme files, unsafe casts, lint disables, broad imports, implementation-focused tests, and accessibility gaps.
5. Manually review any interactive controls for accessible role/name/state, any screens for over-abstraction or persistence leaks, and any side effects for service ownership.
6. Fix confirmed violations. Do not disable rules or weaken docs to make code pass.
7. Report exact validation commands run, any violations found, and any residual risks that could not be machine-verified.

Do not claim the code is compliant unless the checks were actually run and the manual review was performed.
```

## Required Commands

```bash
npm run format:check
npm run typecheck
npm run lint
npm run test
npm run agents:rules:check
```

## Targeted Scans

Leaf route files must stay thin. `_layout.tsx` is intentionally excluded because it is a routing infrastructure boundary.

```bash
rg -n "useLocalSearchParams|useEffect|useState|useDatabase|router\.|mode=|select\(|insert\(|update\(|delete\(" src/app --glob '!src/app/_layout.tsx'
```

Screens and shared UI must not import persistence internals or repositories directly. `AppProviders` may compose the database provider.

```bash
rg -n "from '@/db|from '@/features/.*/repositories|drizzle-orm|select\(|insert\(|update\(|delete\(" src/features src/shared src/app --glob '!src/shared/providers/AppProviders.tsx'
```

Visual values must come from theme tokens. Theme definition files are intentionally excluded because raw token values belong there.

```bash
rg -n "#[0-9a-fA-F]{3,8}|rgba\(|fontSize:|letterSpacing:|borderRadius: [0-9]|borderWidth: [0-9]|height: [0-9]|width: [0-9]|minHeight: [0-9]|padding: [0-9]|paddingHorizontal: [0-9]|paddingVertical: [0-9]|gap: [0-9]|opacity: [0-9]" src/app src/features src/shared src/services src/bootstrap --glob '!src/shared/ui/theme/**'
```

Tests should assert observable behavior and use user interactions.

```bash
rg -n "toBeTruthy\(|toMatchSnapshot\(|getByTestId\(|fireEvent" src
```

TypeScript and lint failures should be fixed at the root cause.

```bash
rg -n "eslint-disable|@ts-ignore|as any|as const|as unknown" src config app.config.ts jest.config.ts eslint.config.js scripts
```

Imports should target concrete owners instead of broad barrels.

```bash
rg -n "from '@/shared/ui';|from '@/shared/ui'" src config app.config.ts jest.config.ts eslint.config.js scripts
```

Native APIs should stay behind service or bootstrap boundaries.

```bash
rg -n "localStorage|sessionStorage|fetch\(" src/app src/features src/shared
```

## Manual Review Checklist

- Route files: leaf routes render one screen component or a required redirect only.
- Screens: simple UI logic may stay local; persistence, multi-step async workflows, and external-service orchestration do not crowd render code.
- Services: browser APIs and external clients stay behind feature or service boundaries.
- UI: interactive controls expose role, accessible name, and state when applicable.
- UI: feature screens use project UI wrappers and theme tokens.
- Tests: prefer role/label queries, then visible text, then `testID`; avoid snapshots and implementation assertions.
- TypeScript: no unsafe casts, no broad suppressions, and type-only imports use `import type`.
- Simplicity: do not introduce a layer, hook, helper, or class unless current code has a real ownership/readability problem.
- Storybook: shared UI changes include or update colocated stories for meaningful supported states.

## Audit Response Format

```text
Rule audit complete.

Validation run:
- npm run format:check: pass/fail
- npm run typecheck: pass/fail
- npm run lint: pass/fail
- npm run test: pass/fail
- npm run agents:rules:check: pass/fail

Violations found:
- none, or list file + rule + fix

Manual review notes:
- route wrappers: pass/fail
- persistence boundaries: pass/fail
- theme-token usage: pass/fail
- accessibility: pass/fail
- testing style: pass/fail
- service boundaries: pass/fail

Residual risk:
- note semantic areas that were reviewed manually but cannot be fully proven by scans
```
