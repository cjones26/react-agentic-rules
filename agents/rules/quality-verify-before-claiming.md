---
title: Verify Before Claiming
impact: CRITICAL
impactDescription: Prevents invented facts and unsupported bug status claims
tags: assumptions, research, quality, communication
---

## Verify Before Claiming

**Impact: CRITICAL (Prevents invented facts and unsupported bug status claims)**

Do not present assumptions as facts. Before making a product, codebase, dependency, platform, or bug-status claim, verify it from the repository, project documentation, test output, issue tracker, changelog, official docs, or another credible source. If the answer cannot be verified and the decision matters, ask the user for clarification.

**Incorrect (unsupported known-issue claim):**

```ts
// This is a known issue with the date picker, so leave it as-is.
return renderDatePickerFallback();
```

**Correct (verified or escalated):**

```ts
// Verified in issue #418 and the upstream changelog; remove this fallback after upgrading date-picker past 3.2.1.
return renderDatePickerFallback();
```

Key rules:

- Do not say something is a known issue unless you can point to a project issue, upstream issue, documentation, source comment, failing test, changelog, or other credible reference.
- Do not invent product requirements, user intent, dependency behavior, platform behavior, or historical rationale.
- Inspect the repo before asking when the answer is discoverable from files, tests, scripts, docs, or existing code.
- Ask the user when a meaningful decision depends on information that is not discoverable from the repo or trustworthy docs.
- When making an inference, label it as an inference and name the evidence that supports it.
- Prefer saying "I have not verified that" over filling the gap with a plausible explanation.
