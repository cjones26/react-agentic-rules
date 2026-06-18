# Build, Test & Development Commands

Adapt these commands to the React project that uses these rules.

## Common Commands

- `npm run dev` - Start the local development server.
- `npm run build` - Build the app for production.
- `npm run lint` - Run ESLint across the project.
- `npm run lint:fix` - Run ESLint and apply safe fixes.
- `npm run format` - Format files with Prettier.
- `npm run format:check` - Check Prettier formatting.
- `npm run typecheck` - Run TypeScript with `tsc --noEmit`.
- `npm run test` - Run tests.
- `npm run validate` - Run the project's full local validation command.

## Agent Rule Commands

- `agents/rule-compliance-audit.md` - Reusable prompt and checklist for auditing code against every project rule.
- `npm run agents:rules:sync` - Regenerate `agents/README.md`, `agents/rules/README.md`, `_sections.md`, and `_template.md` from rule frontmatter.
- `npm run agents:rules:check` - Validate rule frontmatter/body markers and fail if generated rule docs are stale.

Run `npm run agents:rules:sync` after adding, deleting, renaming, or changing frontmatter for `agents/rules/*.md`.
