# Windsurf Cursor Codex Kit

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-TempoUncover%2Fwindsurf-cursor-codex-kit-0A66C2?logo=github)](https://skills.sh/TempoUncover/windsurf-cursor-codex-kit)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/TempoUncover/windsurf-cursor-codex-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/TempoUncover/windsurf-cursor-codex-kit)

Production-ready AI coding agent skills for **Windsurf Cursor Codex Kit** (`nextjs`, `windsurf`, `cursor-rules-hub`, `cursor-rules`, `cursor`, `codex`, `copilot`, `agent-skills`, `claude`, `mcp`, `typescript`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add TempoUncover/windsurf-cursor-codex-kit@nextjs -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add TempoUncover/windsurf-cursor-codex-kit -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json
npx -y skills add TempoUncover/windsurf-cursor-codex-kit --skill nextjs --skill windsurf -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json
```

## Included Skills (11)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`nextjs`](./skills/nextjs/SKILL.md)** | Frontend Frameworks | [`check-nextjs.mjs`](./skills/nextjs/scripts/check-nextjs.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@nextjs -y && node .agents/skills/nextjs/scripts/check-nextjs.mjs --json` | Production Next.js App Router engineering covering awaited `params`/`searchParams`, parallel server data fetching, ... |
| 2 | **[`windsurf`](./skills/windsurf/SKILL.md)** | AI Coding IDEs | [`check-windsurf.mjs`](./skills/windsurf/scripts/check-windsurf.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@windsurf -y && node .agents/skills/windsurf/scripts/check-windsurf.mjs --json` | Production Windsurf IDE Cascade configuration covering trigger-scoped `.windsurf/rules/*.md` files, character-budge... |
| 3 | **[`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md)** | AI Coding Workflows & Rules | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@cursor-rules-hub -y && node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json` | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enfo... |
| 4 | **[`cursor-rules`](./skills/cursor-rules/SKILL.md)** | AI Coding IDEs | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@cursor-rules -y && node .agents/skills/cursor-rules/scripts/check-cursor-rules.mjs --json` | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global ru... |
| 5 | **[`cursor`](./skills/cursor/SKILL.md)** | AI Coding IDEs | [`check-cursor.mjs`](./skills/cursor/scripts/check-cursor.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@cursor -y && node .agents/skills/cursor/scripts/check-cursor.mjs --json` | Production Cursor IDE agent architecture covering glob-scoped .cursor/rules/*.mdc files, .cursorignore context budg... |
| 6 | **[`codex`](./skills/codex/SKILL.md)** | AI Coding Agents | [`check-codex.mjs`](./skills/codex/scripts/check-codex.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@codex -y && node .agents/skills/codex/scripts/check-codex.mjs --json` | Production autonomous coding-agent patterns covering workspace-jailed file tools, explicit command allowlists, boun... |
| 7 | **[`copilot`](./skills/copilot/SKILL.md)** | AI Coding Agents | [`check-copilot.mjs`](./skills/copilot/scripts/check-copilot.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@copilot -y && node .agents/skills/copilot/scripts/check-copilot.mjs --json` | Production GitHub Copilot repository customization covering `.github/copilot-instructions.md`, glob-scoped `.github... |
| 8 | **[`agent-skills`](./skills/agent-skills/SKILL.md)** | Agent Ecosystems | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@agent-skills -y && node .agents/skills/agent-skills/scripts/check-agent-skills.mjs --json` | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive dis... |
| 9 | **[`claude`](./skills/claude/SKILL.md)** | Frontier Model Providers | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@claude -y && node .agents/skills/claude/scripts/check-claude.mjs --json` | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking b... |
| 10 | **[`mcp`](./skills/mcp/SKILL.md)** | Model Context Protocol | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@mcp -y && node .agents/skills/mcp/scripts/check-mcp.mjs --json` | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Stream... |
| 11 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx -y skills add TempoUncover/windsurf-cursor-codex-kit@typescript -y && node .agents/skills/typescript/scripts/check-typescript.mjs --json` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/nextjs/scripts/check-nextjs.mjs --json
node skills/nextjs/scripts/check-nextjs.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
