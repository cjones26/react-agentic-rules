# Command Template

This file is a template for React projects that copy these rules. Most app commands are intentionally examples; keep, rename, or delete them to match the target project's actual package scripts.

## Commands This Rules Repo Provides

- `npm run agents:rules:sync` - Regenerate `agents/README.md`, `agents/rules/README.md`, `_sections.md`, and `_template.md` from rule frontmatter.
- `npm run agents:rules:check` - Validate rule frontmatter/body markers and fail if generated rule docs are stale.
- `npm run format` - Format this rules repository with Prettier.
- `npm run format:check` - Check Prettier formatting in this rules repository.
- `npm run validate` - Run the rules repository validation checks.

Run `npm run agents:rules:sync` after adding, deleting, renaming, or changing frontmatter for `agents/rules/*.md`.

## Example App Commands

These are common React app scripts, not requirements from this repository:

- `npm run dev` - Start the local development server.
- `npm run build` - Build the app for production.
- `npm run lint` - Run ESLint across the project.
- `npm run lint:fix` - Run ESLint and apply safe fixes.
- `npm run typecheck` - Run TypeScript with `tsc --noEmit`.
- `npm run test` - Run tests.

## Audit Prompt

- `agents/rule-compliance-audit.md` - Reusable prompt and checklist for auditing code against every project rule.
