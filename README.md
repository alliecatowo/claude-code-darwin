<div align="center">

# darwin

**A self-improving coding-agent harness — persistent memory, reflection loops, goal verification, and cost-aware economics as a plugin.**

[![CI](https://github.com/alliecatowo/claude-code-darwin/actions/workflows/ci.yml/badge.svg)](https://github.com/alliecatowo/claude-code-darwin/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[Overview](#overview) · [Features](#features) · [Architecture](#how-it-works--architecture) · [Installation & Usage](#installation--usage) · [Configuration](#configuration) · [Development](#development)

<br />

<img src="docs/media/card.webp" alt="darwin — self-improving coding-agent harness" width="760" />
<br /><br />
<img src="docs/media/night-matrix.webp" alt="darwin visual showcase" width="760" />

</div>

---

> **Status: pre-release & work in progress.** Nothing is published to npm yet. `@darwin/core` and `@darwin/opencode-plugin` implement the harness for **opencode** v1 (`>=1.17.0 <2`), while **Claude Code** currently ships the bundled 9-skill plugin (`.claude-plugin/`). Full Claude Code harness parity (`packages/claude`, Phase 2) is not started yet — see [`docs/PLAN.md`](docs/PLAN.md).

## Overview

**darwin** is the self-evolution layer for coding agents — MiMo-Code's feature set ([`docs/SPEC.md`](docs/SPEC.md)) re-implemented as a host plugin rather than a fork, with documented parity trade-offs ([`docs/FEASIBILITY.md`](docs/FEASIBILITY.md), [`docs/RUNDOWN.md`](docs/RUNDOWN.md)).

It is organized around three loops:

1. **Remember** — persistent project, global, and session memory indexed in SQLite FTS5, plus read-only search over the host's raw session trajectory.
2. **Reflect** — consolidation (`/dream`), workflow packaging (`/distill`), standing self-modification (`evolve`), and cost/cache awareness (`darwin_economics`).
3. **Act better** — a 9-skill workflow corpus, evidence-based `/goal` verification, durable file-backed scheduling, and generation-guarded Phoenix session handoffs.

### Port Status

| Target | Package | State |
| --- | --- | --- |
| Core engine | `packages/core` (`@darwin/core`) | Implemented & unit-tested with `bun test` (SQLite FTS5 store, memory reconcile, scheduler, goal judge, handoff, host history, economics) |
| opencode v1 | `packages/opencode` (`@darwin/opencode-plugin`) | In progress — registers tools, slash commands, hidden subagents, system/message hooks, and cadence |
| Bundled skills | `packages/skills` | 9 de-branded skills packaged for both opencode (`skills.paths`) and Claude Code (`.claude-plugin/`) |
| Claude Code harness | `packages/claude` | Not started (Phase 2 in [`docs/PLAN.md`](docs/PLAN.md)) — Claude Code installs skills only today |

## Features

- **Persistent Memory & FTS5 Search (`darwin_memory`)**: Indexes markdown files across project (`MEMORY.md`), global (`MEMORY.md`), and session (`notes.md`) scopes into SQLite (`darwin.db`) with `fts5` (`porter unicode61`, BM25 ranking with a `0.15` score floor, and automatic `LIKE` fallback if FTS5 is unavailable). Uses size-mtime fingerprinting (`reconcile`) and injects a cache-stable system prompt plus a first-message `<darwin_memory_digest>` (`memoryDigestLines` defaults to `60`).
- **Memory Consolidation & Skill Distillation (`/dream`, `/distill`)**: Hidden subagents (`darwin-dream` and `darwin-distill`) verify candidate facts against raw host history, merge duplicates into structured `MEMORY.md` sections within a 200-line / 10 KB budget (archiving retired notes to `archive.md`), and package repeated workflows (seen ≥2 times) into `.darwin/skills/<name>/SKILL.md`. Supports optional auto-cadence (defaults: 7 days for dream, 30 days for distill).
- **Evidence-Based Goal Loop (`/goal`, `/goal-clear`)**: On session idle (`session.status` idle / `session.idle`), spawns a tool-less `darwin-judge` subagent to verify the stopping condition strictly against observed transcript evidence. Auto-continues up to `MAX_REENTRIES = 12` times, with a 180s judge timeout and fail-open release on spawn failure, timeout, or unparseable verdicts.
- **Read-Only Host Trajectory Inspection (`darwin_history`)**: Safely queries opencode's SQLite database (`OPENCODE_DB` or `$XDG_DATA_HOME/opencode`) using `sqlite_master` introspection (`recentSessions`, `searchMessages`, `sessionParts`) so dream/distill/agents can verify what actually happened.
- **Durable Scheduler & Phoenix Handoff (`/darwin-restart`)**: File-backed one-shot and recurring task scheduler (`tasks.json`) protected by an `O_EXCL` `scheduler.lock` (60s stale lock recovery) with missed one-shot catch-up on startup. `/darwin-restart` writes a generation-numbered `handoff.json` (`MAX_GENERATIONS = 10`, 5-minute cooldown unless `force: true`) and reloads the Linux opencode TUI via `SIGUSR2` or falls back to spawning a detached `opencode run`.
- **Cost-Aware Economics (`darwin_economics`)**: Tracks per-turn cost, token counts, and cache hit rate over the last 200 turns (`economics:turns`), supports optional spend thresholds (`economics:budgetUsd`, warning at 80% and writing a handoff note at 100%), and provides offline-first `models.dev` catalog pricing lookup.
- **Conflict Detection**: Warns via `darwin_doctor` when overlapping opencode plugins are installed (`opencode-supermemory`, `@cortexkit/opencode-magic-context`, `opencode-goal-plugin`, `oh-my-opencode`).

### Bundled Skill Corpus (`packages/skills`)

| Skill | Purpose |
| --- | --- |
| `compose-next` | End-to-end grill → spec → workspace → implement → verify → review → finalize → finish workflow |
| `compose-ask` | Structured single-question user clarification and unattended decision resolution |
| `compose-review` | Isolated code-reviewer subagent dispatch |
| `compose-tdd` | Test-first red-green-refactor discipline before writing implementation code |
| `compose-verify` | Evidence-before-assertions verification gate before claiming completion |
| `evolve` | Total self-modification guide for authoring tools, hooks, skills, and workflows in `.darwin/` |
| `memory-search` | Direct SQLite trajectory schema and query templates when `darwin_memory`/`darwin_history` aren't enough |
| `skill-creator` | Interactive guide for creating, reviewing, and validating `SKILL.md` skills |
| `super-research` | Autonomous multi-mode research (experiment loop, topic survey, quantitative analysis, benchmarks, root-cause, ablation, paper reproduction, citation audit) |

## How It Works & Architecture

```text
claude-code-darwin/
├── .claude-plugin/          # Claude Code plugin & marketplace manifests (skills only)
├── .opencode/               # Workspace opencode config (subagent_depth: 3, @darwin/opencode-plugin)
├── docs/                    # SPEC.md, RUNDOWN.md, FEASIBILITY.md, PLAN.md, EVALUATION.md
└── packages/
    ├── core/                # @darwin/core — host-agnostic engine (bun:sqlite + Node fs/crypto)
    │   └── src/
    │       ├── env.ts       # DARWIN_HOME / DARWIN_DB / XDG paths + project sha256 IDs
    │       ├── store.ts     # SQLite schema (memory, memory_fts, kv, goal) + BM25 search
    │       ├── memory.ts    # Markdown walk, fingerprint reconcile, digest & skeleton helpers
    │       ├── query.ts     # FTS5 query sanitization
    │       ├── goal.ts      # Judge system prompt, VERDICT parser, re-entry reminder
    │       ├── scheduler.ts # File-backed tasks.json + O_EXCL Lock
    │       ├── handoff.ts   # Generation-numbered Phoenix handoff.json + bootstrap prompt
    │       ├── history.ts   # Read-only opencode SQLite trajectory reader
    │       └── economics.ts # models.dev pricing parser, turn rollups, cache hit advisories
    ├── opencode/            # @darwin/opencode-plugin — opencode v1 server plugin
    │   └── src/
    │       ├── index.ts     # Plugin hooks, tools, commands, goal loop, cadence, phoenix
    │       ├── prompts.ts   # Dream, distill, judge, and slash-command templates
    │       └── sdk.ts       # opencode session/message helpers + transcript compaction
    └── skills/              # 9 de-branded MiMo-Code skills + ATTRIBUTION.md
```

### Plugin Tools & Commands (opencode)

| Surface | Name | Role |
| --- | --- | --- |
| Tool | `darwin_memory` | `search`, `add`, `get`, `stats`, `reconcile` over project/global/session markdown memory |
| Tool | `darwin_history` | `recentSessions`, `searchMessages`, `sessionParts` over opencode's SQLite DB |
| Tool | `darwin_doctor` | `report` (paths, FTS5 status, background subagents, conflicts, goal/cadence/phoenix state) and `restart` |
| Tool | `darwin_economics` | `report` (spend, tokens, cache hit rate, advisories) and `prices` (`models.dev` catalog) |
| Command | `/goal <condition>` | Set an idle-verified stopping condition for the current session (empty clears it) |
| Command | `/goal-clear` | Clear the active session goal |
| Command | `/dream` | Run memory consolidation via `darwin-dream` |
| Command | `/distill` | Package repeated workflows into `.darwin/skills/` via `darwin-distill` |
| Command | `/darwin` | Run `darwin_doctor` and print the diagnostic report verbatim |
| Command | `/darwin-restart` | Write session handoff notes and trigger a Phoenix restart |

## Installation & Usage

### Claude Code (skills only)

Install the bundled 9-skill corpus via the Claude Code plugin marketplace:

```text
/plugin marketplace add alliecatowo/claude-code-darwin
/plugin install darwin@darwin
```

> **Note:** This installs the skills only (`packages/skills`). The host-agnostic harness (`memory`, `scheduler`, `goal`, `economics`) is not ported to Claude Code yet.

### opencode v1 (local development workspace)

This repository is not yet published to npm. To run the plugin from a local checkout, open the repo with opencode (which reads [`.opencode/opencode.json`](.opencode/opencode.json)):

```bash
export OPENCODE_EXPERIMENTAL_BACKGROUND_SUBAGENTS=1
```

`.opencode/opencode.json` enables `@darwin/opencode-plugin` and sets `subagent_depth: 3`. Once running, verify the installation inside opencode with `/darwin`.

## Configuration

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `DARWIN_HOME` | `$XDG_DATA_HOME/darwin` (`~/.local/share/darwin`) | Root directory for `darwin.db`, `memory/`, `tasks.json`, and `scheduler.lock` |
| `DARWIN_DB` | `$DARWIN_HOME/darwin.db` | Override SQLite database path |
| `DARWIN_DISABLE` | unset | Set to any non-empty value to disable the plugin completely |
| `DARWIN_DISABLE_AUTO` | unset | Set to any non-empty value to disable automatic dream/distill cadence |
| `DARWIN_LOG_LEVEL` | `info` | Logging verbosity (`debug`, `info`, `warn`, `error`) |
| `OPENCODE_EXPERIMENTAL_BACKGROUND_SUBAGENTS` | unset | Set to `1` so `darwin_doctor` detects non-blocking background subagent support |
| `OPENCODE_DB` | auto-discovered in `$XDG_DATA_HOME/opencode` | Explicit path to opencode's SQLite trajectory DB for `darwin_history` |

### Plugin Options (`@darwin/opencode-plugin`)

When configured via opencode plugin options:

- `dream.auto` (`boolean`, default `false`) & `dream.intervalDays` (`number`, default `7`)
- `distill.auto` (`boolean`, default `false`) & `distill.intervalDays` (`number`, default `30`)
- `memoryDigestLines` (`number`, default `60`) — max lines of project `MEMORY.md` injected into the first-message digest
- `attachSkills` (`boolean`, default `true`) — attaches `packages/skills/skills` and `<project>/.darwin/skills` to `c.skills.paths`

## Development

Prerequisites: **Node.js 24+** and **Bun 1.4.2+** (`packages/core` uses `bun:sqlite`).

```bash
npm ci                     # install npm workspace dependencies
npm run typecheck          # tsc -p tsconfig.json --noEmit (packages/core & packages/opencode)
bun test packages/core     # run unit tests (store, memory, scheduler, goal, economics)
```

CI runs both `npm run typecheck` and `bun test packages/core` on every push and pull request via [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

### Further Reading

- [`docs/RUNDOWN.md`](docs/RUNDOWN.md) — capability × limits × keep/toss verdict table
- [`docs/SPEC.md`](docs/SPEC.md) — vendored MiMo-Code reference specification
- [`docs/FEASIBILITY.md`](docs/FEASIBILITY.md) — plugin-parity mapping and constraints
- [`docs/PLAN.md`](docs/PLAN.md) — v1 (opencode) and Phase 2 (Claude Code) plan
- [`docs/EVALUATION.md`](docs/EVALUATION.md) — long-horizon benchmark & evaluation strategy

## License

[MIT](LICENSE) © 2026 Allison Coleman. Bundled skills are adapted under the MIT License from `XiaomiMiMo/MiMo-Code`, `obra/superpowers`, and `multica-ai/andrej-karpathy-skills` — see [`packages/skills/ATTRIBUTION.md`](packages/skills/ATTRIBUTION.md).
