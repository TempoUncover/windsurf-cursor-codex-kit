# Windsurf Cursor Codex Kit

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-TempoUncover%2Fwindsurf-cursor-codex-kit-0A66C2?logo=github)](https://skills.sh/TempoUncover/windsurf-cursor-codex-kit)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/TempoUncover/windsurf-cursor-codex-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/TempoUncover/windsurf-cursor-codex-kit)

Production-ready AI coding agent skills for **Windsurf Cursor Codex Kit** (`windsurf`, `cursor-rules-hub`, `cursor-rules`, `cursor`, `codex`, `copilot`, `agent-skills`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install

Install any individual skill with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add TempoUncover/windsurf-cursor-codex-kit@windsurf
```

Or install the complete repository pack:

```bash
npx skills add TempoUncover/windsurf-cursor-codex-kit
npx skills add TempoUncover/windsurf-cursor-codex-kit --skill windsurf --skill cursor-rules-hub
```

## Included Skills (7)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`windsurf`](./skills/windsurf/SKILL.md)** | AI Coding IDEs | [`check-windsurf.mjs`](./skills/windsurf/scripts/check-windsurf.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit@windsurf` | Production Windsurf IDE Cascade configuration covering trigger-scoped `.windsurf/rules/*.md` files, character-budge... |
| 2 | **[`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md)** | AI Coding Workflows & Rules | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit@cursor-rules-hub` | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enfo... |
| 3 | **[`cursor-rules`](./skills/cursor-rules/SKILL.md)** | AI Coding IDEs | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit@cursor-rules` | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global ru... |
| 4 | **[`cursor`](./skills/cursor/SKILL.md)** | AI Coding IDEs | [`check-cursor.mjs`](./skills/cursor/scripts/check-cursor.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit@cursor` | Production Cursor IDE agent architecture covering glob-scoped .cursor/rules/*.mdc files, .cursorignore context budg... |
| 5 | **[`codex`](./skills/codex/SKILL.md)** | AI Coding Agents | [`check-codex.mjs`](./skills/codex/scripts/check-codex.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit@codex` | Production autonomous coding-agent patterns covering workspace-jailed file tools, explicit command allowlists, boun... |
| 6 | **[`copilot`](./skills/copilot/SKILL.md)** | AI Coding Agents | [`check-copilot.mjs`](./skills/copilot/scripts/check-copilot.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit@copilot` | Production GitHub Copilot repository customization covering `.github/copilot-instructions.md`, glob-scoped `.github... |
| 7 | **[`agent-skills`](./skills/agent-skills/SKILL.md)** | Agent Ecosystems | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit@agent-skills` | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive dis... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/windsurf/scripts/check-windsurf.mjs --json
node skills/windsurf/scripts/check-windsurf.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
