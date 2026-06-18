# React Agentic Rules

Agent-readable engineering rules for React projects. The rules are plain Markdown with small generated indexes so they can be copied into an app repo, reviewed in pull requests, and audited by coding agents.

## Contents

- [AGENTS.md](AGENTS.md) - Main guide for AI agents
- [agents/](agents/) - Rule index, commands, audit prompt, and rule files
- [agents/rules/](agents/rules/) - Modular engineering rules

## Commands

```bash
npm install
npm run agents:rules:check
npm run agents:rules:sync
npm run format:check
npm run validate
```

Run `npm run agents:rules:sync` after adding, deleting, renaming, or changing rule frontmatter.
