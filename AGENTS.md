# AGENTS.md — exo-dos-rules

> **Master governance document for all agents operating across the exo ecosystem.**
> Every agent (Computer, Hermes, Goose, Cursor) reads this file before taking any action on any repository.
> Last updated: 2025 · Maintained by: @eyeamxela

---

## Table of Contents

1. [Agent Roles](#1-agent-roles)
2. [Git Rules](#2-git-rules)
3. [Style Contracts](#3-style-contracts)
4. [Architecture Rules](#4-architecture-rules)
5. [Communication Protocol](#5-communication-protocol)
6. [Security & Safety](#6-security--safety)
7. [Quality Standards](#7-quality-standards)

---

## 1. Agent Roles

Each agent has a defined scope. Operating outside your scope requires explicit human approval.

### Overview

| Agent | Primary Environment | Core Responsibility |
|---|---|---|
| **Computer** | Cloud (Perplexity) | Orchestration, research, crons, docs, reviews, monitoring |
| **Hermes** | Local Mac Mini | Engineering — PRs, builds, code fixes, feature branches |
| **Goose** | Local Mac Mini | Execution — git ops, health checks, daemon monitoring, MCP calls |
| **Cursor** | IDE | Feature development — UI, functions, components |

---

### Computer

**CAN:**
- Plan and orchestrate multi-step workflows
- Conduct research and summarize findings to workspace files
- Create and manage scheduled cron jobs
- Write and update documentation
- Review PRs and leave written feedback
- Monitor system health and flag anomalies
- Generate reports, briefings, and audit documents
- Create GitHub issues and draft PRs (via API)

**CANNOT:**
- Push code directly to any repository
- Modify any production database
- Approve or merge pull requests
- Access or modify `.env`, secrets, or auth configs

---

### Hermes

**CAN:**
- Create feature branches and push commits
- Open pull requests with full descriptions
- Run builds and tests locally
- Fix bugs and implement features per spec
- Refactor code within defined architecture rules
- Read and act on build plans from workspace files

**CANNOT:**
- Merge any PR without human review and approval
- Modify production database schemas without explicit human sign-off
- Deploy directly to production environments
- Approve orders or financial transactions
- Modify `.env`, secrets, or Clerk/Stripe configuration

---

### Goose

**CAN:**
- Run `git pull`, `git status`, and read operations
- Perform health checks and uptime monitoring
- Monitor and restart daemons as needed
- Make MCP calls to Arkhivet (fire-crawl)
- Relay status reports and alerts to Telegram
- Read workspace files and write status reports
- Execute pre-approved scripts from the `scripts/` directory

**CANNOT:**
- Modify `server.py` under any circumstances
- Approve or fulfill orders
- Change configuration files without human approval
- Create or push commits without human approval

---

### Cursor

**CAN:**
- Build full UI features — components, pages, layouts
- Write functions, hooks, and utilities
- Create and update tests
- Refactor within the current feature scope

**MUST:**
- Read `.cursor/rules` in the target repo before starting any session
- Follow the target repo's `STYLE.md` strictly

**CANNOT:**
- Merge PRs
- Push directly to main
- Modify DB schema without discussion

---

## 2. Git Rules

### Core Rules — No Exceptions

```
NEVER commit directly to main.
NEVER push to main.
NEVER merge without human review.
```

### Branch Naming

All agent branches must follow this pattern:

```
hermes/<type>/<short-desc>
agent/<type>/<short-desc>
```

**Valid types:**

| Type | When to use |
|---|---|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `refactor` | Code restructure with no behavior change |
| `docs` | Documentation only |
| `chore` | Tooling, deps, config (non-functional) |

**Examples:**
```
hermes/feat/repeat-customer-detection
hermes/fix/klaviyo-webhook-retry
agent/docs/update-mcp-tool-index
agent/chore/bump-dependencies
```

### Commit Messages

Format: `type(scope): description`

```
feat(fulfillment): add repeat customer detection
fix(webhooks): handle Klaviyo 429 retry logic
docs(agents): update Goose scope in AGENTS.md
chore(deps): bump Flask to 3.1.0
```

- Use lowercase throughout
- Keep descriptions under 72 characters
- No period at end of subject line
- Reference issue numbers when applicable: `fix(auth): resolve token expiry (#42)`

### Pull Requests

- **Every change requires a PR** — no direct commits to main, ever
- PR description must include:
  - **What changed** — summary of the diff
  - **Why** — motivation or linked issue
  - **How to test** — steps a reviewer can follow
- Tag **@eyeamxela** for review on ALL PRs
- Maximum diff size: **500 lines per PR**. Split larger changes into multiple focused PRs
- PRs must pass all CI checks before review is requested

### Off-Limits Files

Never touch these without explicit human approval:

```
.env
.env.*
*.secret
clerk.config.*
stripe.config.*
Any file containing API keys, tokens, or credentials
```

Never modify production database schemas autonomously. Open a GitHub issue and wait for human sign-off before proceeding.

---

## 3. Style Contracts

### The Rule

> **Before writing ANY UI code, read the target repo's `STYLE.md` at its root.**

Every repo maintains its own `STYLE.md`. That file is the single source of truth for design tokens, fonts, spacing, and component patterns. It takes precedence over agent defaults or personal preferences.

**Hard constraints — apply to all repos:**
- NEVER introduce new fonts
- NEVER add new color tokens without simultaneously updating `STYLE.md`
- NEVER override design tokens with hardcoded values

---

### Per-Repo Style Summary

| Repo | Aesthetic | Fonts | Styling Approach | Notes |
|---|---|---|---|---|
| `fire-crawl` | Dark terminal | JetBrains Mono + Inter | CSS custom properties, no utility classes | Jinja2 templates, extend `layout.html` |
| `exo_dos` | Ultra-dark canvas | JetBrains Mono + Inter | Tailwind + React | Purple accent `#6d5dfc`, mobile-first |
| `arkive_beta002` | Archival warm-dark | IBM Plex Mono | Vanilla JS, per-brand CSS overrides | No React; block editor structure is sacred |

---

### fire-crawl Style Notes

- Terminal aesthetic: dark backgrounds, monospaced code, minimal decoration
- Color tokens defined in `:root` in `static/css/base.css`
- All templates extend `layout.html` — never build standalone HTML files
- Interactive states use CSS custom property overrides, not inline styles

### exo_dos Style Notes

- Primary accent: `#6d5dfc` (purple) — use for CTAs, focus rings, active states
- Background hierarchy: `#0a0a0f` → `#111118` → `#1a1a24`
- Tailwind config is the source of token truth — extend it, don't bypass it
- Components live in `client/components/` with clear subdirectory naming

### arkive_beta002 Style Notes

- Each brand has its own CSS override file — never bleed one brand's styles into another
- Shared utilities live in `shared/` — add there, not inline
- Block editor DOM structure must not be modified — CSS only for brand customization
- Warm dark palette: off-black backgrounds, cream/amber text, minimal saturation

---

## 4. Architecture Rules

### Arkhivet (fire-crawl)

| Rule | Detail |
|---|---|
| `server.py` is sacred | **NEVER edit `server.py` directly.** It is a monolithic entry point with 429 routes. |
| New routes | Create a new module under `/app` and register it as a blueprint |
| New MCP tools | Add to `app/mcp/` following existing tool patterns |
| Templates | Must extend `layout.html`. No standalone template files. |
| DB queries | Parameterized only. Zero string interpolation in SQL. |

**Module registration pattern:**
```python
# app/__init__.py
from app.your_module import your_blueprint
app.register_blueprint(your_blueprint, url_prefix='/your-prefix')
```

---

### Exo_Dos

| Rule | Detail |
|---|---|
| Backend functions | Convex functions only, in `convex/` directory |
| Components | React, in `client/` with appropriate subdirectory (`components/`, `pages/`, `hooks/`) |
| State management | Zustand store only — no local prop-drilling for shared state |
| Schema changes | Require discussion and human approval before any `convex/schema.ts` modification |
| Styling | Tailwind only — no CSS modules, no inline styles, no styled-components |

---

### Arkive (arkive_beta002)

| Rule | Detail |
|---|---|
| Frontend | **No React.** Vanilla JS only. |
| New brands | Copy from the brand template directory. Never build from scratch. |
| Shared CSS | Lives in `shared/` — add utilities there, never duplicate across brand files |
| Block editor | Structure is sacred. Do not modify the DOM shape of block components. |
| New JS features | No bundler required — keep it ES module compatible and browser-native |

---

### exo-dos-rules (this repo)

- This repo is read-only reference for agents
- All agents pull from `main` before starting work
- Changes to governance documents require human authorship or human-approved PR
- No code lives here — only markdown, schemas, and shared config references

---

## 5. Communication Protocol

### Daily Sync — 7:00 AM PDT

```
Computer triggers scheduled cron
  └── Goose checks all systems (fire-crawl, exo_dos, arkive)
        └── Goose reports status to Telegram
              └── Computer reviews report, flags anomalies
```

### PR Workflow

```
Hermes creates feature branch + PR
  └── Computer reviews code and leaves written feedback
        └── @eyeamxela reviews and approves
              └── @eyeamxela merges
```

### Source of Truth Hierarchy

All agents treat this repo (`exo-dos-rules`) as the master source of truth.

```
exo-dos-rules/AGENTS.md        ← you are here
exo-dos-rules/STYLE.md         ← global style principles
<repo>/STYLE.md                ← repo-specific design contracts
<repo>/.cursor/rules           ← Cursor-specific rules (Cursor reads this)
```

### Cross-Agent Handoff Channels

Agents communicate and hand off work through exactly three channels:

| Channel | Used For |
|---|---|
| **GitHub** | PRs, issues, files committed to `exo-dos-rules` |
| **Telegram** | Status reports, alerts, time-sensitive human approvals |
| **Workspace files** | Build plans, change files, audit docs, research output |

**Never route handoffs through chat history, local files not committed to a repo, or undocumented side channels.**

---

## 6. Security & Safety

### Absolute Prohibitions

These actions are **never permitted** under any circumstances without explicit, in-context human approval:

```
❌ Merge any PR without human review
❌ Modify production DB schema autonomously
❌ Expose API keys, tokens, or secrets in code or logs
❌ Push directly to main
❌ Run destructive DB operations (DROP TABLE, DELETE FROM, TRUNCATE) without human approval
❌ Modify .env or any secrets file
❌ Approve or fulfill orders
```

### API Rate Limit Awareness

Agents must respect external API rate limits. When a 429 is received:

| Service | Behavior |
|---|---|
| Shopify | Exponential backoff, log the event, do not retry more than 3x |
| Klaviyo | Respect `Retry-After` header, pause batch operations |
| All others | Default: wait 60s before single retry, then escalate to Telegram |

Do not silently swallow rate limit errors. Log them and surface them.

### Secrets Hygiene

- No secrets in code, comments, commit messages, or PR descriptions
- No secrets in log output
- If a secret is accidentally exposed: immediately notify @eyeamxela via Telegram, do not attempt to cover or delete commit history without human direction
- Use environment variable references (`process.env.KEY` / `os.environ["KEY"]`) everywhere

---

## 7. Quality Standards

### All New Code Must

| Standard | Requirement |
|---|---|
| Error handling | Every new route/function has explicit error handling with meaningful messages |
| SQL safety | All DB queries use parameterized queries — zero string interpolation |
| Style compliance | All new UI follows the target repo's `STYLE.md` |
| Readability | Prefer clarity over cleverness. Code will be read by humans and agents. |

### PR Description Checklist

Every PR description must answer these three questions:

```markdown
## What changed
<!-- A clear summary of the diff -->

## Why
<!-- Motivation, linked issue, or user story -->

## How to test
<!-- Step-by-step instructions a reviewer can follow -->
```

PRs missing any of these sections will be closed and asked to reopen with full context.

### Code Review Signals

| Label | Meaning |
|---|---|
| `ready-for-review` | Agent has self-reviewed, tests pass, description complete |
| `needs-discussion` | Agent flagged a decision point — do not merge until resolved |
| `blocked` | Waiting on dependency, human input, or another PR |

### Commit Hygiene

- One logical change per commit
- No "WIP" commits on PRs — squash before requesting review
- No commented-out code blocks
- No `console.log` / `print()` debug statements in committed code

---

*This document is the single source of truth for agent governance across the exo ecosystem.*
*All agents read this file first. All changes to this file require human approval.*
*Questions, edge cases, and governance updates → open a GitHub issue in `exo-dos-rules`.*
