# Multi-Agent IDE Prompting & Rules for Windsurf, Cursor & OpenAI Codex

Multi-Agent IDE Prompting & Rules for Windsurf, Cursor & OpenAI Codex — production Agent Skills (windsurf, cursor-rules-hub, cursor-rules, cursor, codex) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `TempoUncover/windsurf-cursor-codex-kit`
- **Skills**: 7 domain-native Agent Skills
- **Stacks**: Cursor IDE Rules (.cursor/rules/*.mdc) & MCP Governance (1), Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts (1), GitHub Copilot Customization (`.github/copilot-instructions.md` & `.instructions.md`) (1), Node.js ESM / Agent Skills Specification (SKILL.md & Progressive Disclosure) (1), Node.js ESM / `.cursor/rules/*.mdc` Rule Authoring & CI Governance Linter (1), Python / Autonomous Coding Agent Harness & Sandboxed Tool Loop (1), Windsurf Cascade Architecture (`.windsurf/rules/*.md`, Workflows & `.codeiumignore`) (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add TempoUncover/windsurf-cursor-codex-kit
```

List available skills or install specific skills selectively:

```bash
npx skills add TempoUncover/windsurf-cursor-codex-kit --list
npx skills add TempoUncover/windsurf-cursor-codex-kit --skill windsurf
npx skills add TempoUncover/windsurf-cursor-codex-kit --skill windsurf --skill cursor-rules-hub
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`windsurf`](./skills/windsurf/SKILL.md) | Windsurf | AI Coding IDEs | Windsurf Cascade Architecture (`.windsurf/rules/*.md`, Workflows & `.codeiumignore`) | [`check-windsurf.mjs`](./skills/windsurf/scripts/check-windsurf.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit --skill windsurf` |
| 2 | [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Cursor Rules Hub | AI Coding Workflows & Rules | Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit --skill cursor-rules-hub` |
| 3 | [`cursor-rules`](./skills/cursor-rules/SKILL.md) | Cursor Rules | AI Coding IDEs | Node.js ESM / `.cursor/rules/*.mdc` Rule Authoring & CI Governance Linter | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit --skill cursor-rules` |
| 4 | [`cursor`](./skills/cursor/SKILL.md) | Cursor | AI Coding IDEs | Cursor IDE Rules (.cursor/rules/*.mdc) & MCP Governance | [`check-cursor.mjs`](./skills/cursor/scripts/check-cursor.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit --skill cursor` |
| 5 | [`codex`](./skills/codex/SKILL.md) | Codex | AI Coding Agents | Python / Autonomous Coding Agent Harness & Sandboxed Tool Loop | [`check-codex.mjs`](./skills/codex/scripts/check-codex.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit --skill codex` |
| 6 | [`copilot`](./skills/copilot/SKILL.md) | Copilot | AI Coding Agents | GitHub Copilot Customization (`.github/copilot-instructions.md` & `.instructions.md`) | [`check-copilot.mjs`](./skills/copilot/scripts/check-copilot.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit --skill copilot` |
| 7 | [`agent-skills`](./skills/agent-skills/SKILL.md) | Agent Skills | Agent Ecosystems | Node.js ESM / Agent Skills Specification (SKILL.md & Progressive Disclosure) | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx skills add TempoUncover/windsurf-cursor-codex-kit --skill agent-skills` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`windsurf`](./skills/windsurf/SKILL.md) | Production Windsurf IDE Cascade configuration covering trigger-scoped `.windsurf/rules/*.md` files, character-budget discipline, `.windsurf/workflows/` playbooks, and `.codeiumignore` secret hygiene. | [Architecture](./skills/windsurf/references/architecture-rules.md) · [Checklist](./skills/windsurf/references/verification-checklist.md) |
| [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enforceable architectural invariants, and deterministic post-edit verification gates. | [Architecture](./skills/cursor-rules-hub/references/architecture-rules.md) · [Checklist](./skills/cursor-rules-hub/references/verification-checklist.md) |
| [`cursor-rules`](./skills/cursor-rules/SKILL.md) | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global rule budgets, conflict detection, and automated CI rule-suite linting. | [Architecture](./skills/cursor-rules/references/architecture-rules.md) · [Checklist](./skills/cursor-rules/references/verification-checklist.md) |
| [`cursor`](./skills/cursor/SKILL.md) | Production Cursor IDE agent architecture covering glob-scoped .cursor/rules/*.mdc files, .cursorignore context budgeting, read-only MCP tool policies, and deterministic verification loops. | [Architecture](./skills/cursor/references/architecture-rules.md) · [Checklist](./skills/cursor/references/verification-checklist.md) |
| [`codex`](./skills/codex/SKILL.md) | Production autonomous coding-agent patterns covering workspace-jailed file tools, explicit command allowlists, bounded step/output budgets, and deterministic test-gated patches. | [Architecture](./skills/codex/references/architecture-rules.md) · [Checklist](./skills/codex/references/verification-checklist.md) |
| [`copilot`](./skills/copilot/SKILL.md) | Production GitHub Copilot repository customization covering `.github/copilot-instructions.md`, glob-scoped `.github/instructions/*.instructions.md` files, reusable prompt files, and CI-aligned verification. | [Architecture](./skills/copilot/references/architecture-rules.md) · [Checklist](./skills/copilot/references/verification-checklist.md) |
| [`agent-skills`](./skills/agent-skills/SKILL.md) | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive disclosure budgets, symlink-safe references, and deterministic CLI validators. | [Architecture](./skills/agent-skills/references/architecture-rules.md) · [Checklist](./skills/agent-skills/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
windsurf-cursor-codex-kit/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── windsurf/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-windsurf.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/windsurf/scripts/check-windsurf.mjs
node skills/windsurf/scripts/check-windsurf.mjs --json --cwd .
node skills/windsurf/scripts/check-windsurf.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Tempo Uncover. See [LICENSE](./LICENSE).
