# exo-dos-rules

> The living operations bible for the XELAB agent network.

This repo is the single source of truth for how agents (Hermes, Computer, Goose) interact with the XELAB ecosystem — codebases, hardware, services, workflows, and rules.

---

## Structure

| File | Purpose | Maintained By |
|---|---|---|
| `XELAB.md` | **Master operations bible** — the authoritative reference for all agents | Computer + Hermes + Human |
| `MASTER.md` | Historical — original Hermes-created doc (Apr 13 2026) | Archived |
| `agents/fire-crawl.md` | AGENTS.md rules for the Arkhitek (fire-crawl) repo | Computer + Hermes |
| `agents/arkive.md` | AGENTS.md rules for the Arkive (arkive_beta002) repo | Computer + Hermes |

---

## How Agents Should Use This

### Hermes
Before working on any codebase, read the relevant `agents/*.md` file and `XELAB.md` sections 2, 7, and 8 for current rules, architecture, and sprint context.

### Computer (Perplexity)
Updates `XELAB.md` after significant changes — new crons, completed tasks, architecture decisions, sprint updates. Always via PR, never direct to main.

### Goose
Reference `XELAB.md` section 3 (Agent Network) for its role boundaries and MCP tool list.

---

## Rules

- **Never commit directly to main.** Always feature branch → PR → human review.
- **Branch naming:** `hermes/<type>/<desc>` or `agent/<type>/<desc>`
- **Tag @eyeamxela for review** on all PRs.
- **Max 500-line diffs** per PR.
- This repo should stay lean — operational docs only, no code.
