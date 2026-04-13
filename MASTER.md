# EXO_DOS — Master Reference Document
## Agent Memory / Rules / Architecture / Plans
### Last updated: April 13, 2026

---

## 1. WHO WE ARE

**Operator:** xela (eyeamxela) — creative video director / producer
**Brands managed:** MYST, FRTL/Fractal Forest, MUSTI, GORP, FURI, MIA, EMBER, YMK, RELIK, KROTCHY
**Primary machine:** Mac Mini — exo_dos001@exo-doss-mac-mini-1 (100.74.112.27)
**Dev machine:** MacBook (Cursor IDE)
**Communication:** Telegram DM → Hermes AI

---

## 2. THE SYSTEM — WHAT IT IS

A stack of connected tools and services that lets AI agents autonomously build software, manage fulfillment, process video assets, and run brand operations — with a human reviewing and approving via Telegram.

```
YOU (Telegram)
     │
  HERMES (AI brain — memory, reasoning, scheduling, orchestration)
     │
     ├── GOOSE (local Mac Mini agent — executes tasks, writes code, manages files)
     │     └── 93 tools: shell, filesystem, git, GitHub, firecrawl, memory, arkhitek MCP
     │
     └── EXO_DOS (agent hub — task routing, ops dashboard, event bus)
           ├── ARKHITEK / fire-crawl (brand intelligence, fulfillment, Shopify)
           ├── ARKIVE beta002 (asset/file management)
           ├── Frame.io (video review/delivery)
           ├── Shopify (orders, products)
           ├── Notion, Telegram, Firecrawl
           └── Browser Service (Playwright automation)
```

---

## 3. REPOSITORIES

| Repo | Local Path | GitHub | Deployed | Stack |
|------|-----------|--------|----------|-------|
| exo_dos | ~/Documents/projects/exo_dos | eyeamxela/exo_dos | NOT YET (Railway ready) | Express + React + TypeScript + Drizzle |
| fire-crawl (Arkhitek) | ~/Documents/projects/fire-crawl | eyeamxela/fire-crawl | Railway: web-production-ba45f.up.railway.app | Python/Flask + gunicorn |
| arkive_beta002 | ~/Documents/projects/arkive_beta002 | eyeamxela/arkive_beta002 | NOT YET | Express + TypeScript + SQLite |
| sku-tool | ~/Documents/projects/sku-tool | eyeamxela/sku-tool | GitHub Pages | Single HTML file |
| frameio-tool | ~/Documents/projects/frameio-tool | eyeamxela/frameio-tool | NOT YET | Python |
| goose | ~/Documents/projects/goose | aaif-goose/goose | — | Rust (source reference) |
| hermes-agent-orange-book | ~/Documents/projects/hermes-agent-orange-book | alchaincyf/hermes-agent-orange-book | — | Reference PDF |

---

## 4. EXO_DOS — DEEP REFERENCE

### What it is
Agent orchestration hub + ops dashboard. The structured task routing layer between Hermes/Goose and all external services. Receives tasks, routes them to the right adapter, returns results as cards on the canvas.

### Stack
- **Backend:** Express + TypeScript, Drizzle ORM, Neon PostgreSQL
- **Frontend:** React + Vite + Tailwind CSS + React Flow (canvas)
- **Auth:** Clerk
- **Runtime:** tsx (no build step for server in dev)
- **Port:** 3335 (server) / 3336 (Vite client)

### Branch status
- `main` — stable baseline
- `feature/frameio-uploader` — active branch (Frame.io upload system + goose adapter)

### Key commands
```bash
npm run dev          # start server + client together
npm run dev:server   # server only (:3335)
npm run dev:client   # vite client only (:3336)
npm run build        # build client to dist/client/
npm run db:generate  # generate drizzle migrations
npm run db:migrate   # run migrations
npm run db:studio    # open drizzle studio
```

### Routes
```
/api/boards              — canvas boards CRUD
/api/boards/:id/cards    — cards CRUD
/api/boards/:id/zones    — zones CRUD
/api/boards/:id/edges    — edges CRUD
/api/agent               — task inbox + agentRouter
/api/apps                — apps registry
/api/events              — SSE event bus
/api/frameio             — Frame.io upload queue + SKU routing
/api/connections         — connected systems
/api/push-queue          — outbound push jobs
```

### Adapters (src/adapters/)
| File | Service | Status |
|------|---------|--------|
| arkhitek.ts | fire-crawl API | Live — brand sync, geo audit |
| arkive.ts | arkive_beta002 | Local only |
| browser.ts | browser-service Playwright | Local only |
| firecrawl.ts | Firecrawl API | Live |
| frameio.ts | Frame.io v4 Adobe IMS | Auth built, OAuth PKCE pending |
| goose.ts | Local Goose binary | Live — goose.* task type |
| notion.ts | Notion API | Live |
| shopify.ts | Shopify Admin API | Live — read only |
| telegram.ts | Telegram Bot | Live |

### agentRouter — task types
```
scrape.*         → firecrawlAdapter
browser.*        → browser-service (Playwright + BullMQ)
goose.*          → gooseAdapter — runs goose locally
push.notion      → notionAdapter
push.arkhitek    → arkhitekAdapter
push.arkive      → arkiveAdapter
push.telegram    → telegramAdapter
analyze.shopify  → shopifyAdapter
build.app        → needs-review
content.*        → needs-review
general          → needs-review
```

### DB Schema tables
- tenants, boards, cards, zones, edges
- agentInbox, agentTasks, appRuns
- events, sourceConnections

### DO NOT
- Modify DB schema without explicit instruction
- Push secrets to git
- Push directly to main — always branch + PR
- Change Clerk auth flow without instruction

### Deployment blockers (as of April 2026)
- `DATABASE_URL` — needs Neon production URL (currently localhost)
- `CLERK_PUBLISHABLE_KEY` — placeholder, needs real key from dashboard.clerk.com
- `FRAMEIO_CLIENT_ID` — placeholder, needs Adobe Developer Console value
- Railway project not linked yet (`railway login` needed)

---

## 5. ARKHITEK / FIRE-CRAWL — DEEP REFERENCE

### What it is
Brand intelligence + fulfillment platform. Python/Flask backend deployed on Railway.

### URL
https://web-production-ba45f.up.railway.app

### Auth
Bearer token via `ARKHITEK_API_KEY`

### What it does today
- Brand HQ dashboard (brand data, geo visibility, AI audits)
- Shopify analytics (orders, revenue, products, inventory)
- Shopify shipping + label generation → PrintNode → iMac print daemon
- Meta ads, Google ads/analytics, Klaviyo, Reddit scraper, Instagram OAuth
- AI content: blog generator, reply optimizer, script generator
- Affiliate CRM, pixel tracking embed

### What it DOES NOT have yet — needed for Goose automation
```
GET  /api/fulfillment/orders?status=pending   — fulfillment queue
GET  /api/fulfillment/orders/stats            — queue stats
POST /api/fulfillment/queue/:id/approve       — approve order
POST /api/fulfillment/queue/:id/cancel        — cancel order
POST /api/fulfillment/orders/:id/mark-shipped — mark shipped
POST /api/fulfillment/pull-orders/:brand      — pull from Shopify
POST /api/fulfillment/labels/generate/:id     — generate label
```

---

## 6. GOOSE — DEEP REFERENCE

### What it is
Open source AI agent (41k stars, Linux Foundation). Runs locally on Mac Mini. Handles all local execution tasks — file ops, code writing, git, shell commands, macOS automation.

### Install locations
- CLI: /opt/homebrew/bin/goose
- Desktop app: /Applications/Goose.app
- Config: ~/.config/goose/config.yaml
- Sessions DB: ~/.local/share/goose/sessions/sessions.db
- Extensions dir: ~/goose-extensions/
- Recipes dir: ~/goose-recipes/

### Provider config
- **Default:** Ollama / qwen2.5-coder:14b (local, free, for all routine tasks)
- **Fallback:** Anthropic / claude-sonnet-4-5 (for complex reasoning, used in recipes)
- Switch: `goose run --provider anthropic --model claude-sonnet-4-5`

### Ollama models installed
| Model | Size | Use |
|-------|------|-----|
| qwen2.5-coder:14b | 9GB | Default — code tasks, file ops, shell |
| llama3.2:3b | 2GB | Fast lightweight tasks |
| nomic-embed-text | 274MB | Local embeddings / RAG |

### Extensions loaded (93 tools)
| Extension | Type | Tools |
|-----------|------|-------|
| developer | builtin | shell, write, edit, tree, analyze |
| computercontroller | builtin | macOS UI, browser, PDF, DOCX, XLSX |
| memory | builtin | persistent notes across sessions |
| github | stdio (npx) | full GitHub API — PRs, issues, commits, repos |
| filesystem | stdio (npx) | scoped to ~/Documents/projects + Glyph 48TB |
| firecrawl | stdio (npx) | web scraping + crawling |
| fetch | stdio (uvx) | lightweight URL fetch |
| git | stdio (uvx) | git operations on exo_dos repo |
| arkhitek | stdio (uv) | Fractal Forest fulfillment MCP (custom) |

### Arkhitek MCP extension
- Location: ~/goose-extensions/arkhitek/server.py
- Tools: get_pending_orders, get_order_stats, get_repeat_orders, approve_order, cancel_order, mark_shipped, pull_shopify_orders, generate_label, check_print_daemon

### Recipes
| File | Schedule | Provider | Purpose |
|------|----------|----------|---------|
| morning-fulfillment-check.yaml | 7AM Pacific (launchd) | Anthropic | Daily order briefing |
| approve-all-samples.yaml | Manual / triggered | Anthropic | Approve non-repeat orders |
| fulfillment-daily-report.yaml | 8PM Pacific (launchd) | Anthropic | EOD report |

### launchd jobs
```
com.goose.morning-check  — fires 15:00 UTC (7AM Pacific)
com.goose.daily-report   — fires 04:00 UTC (8PM Pacific)
Logs: ~/logs/goose/
```

### How Hermes → Goose works
```
# ACP subprocess (Hermes delegates live task)
delegate_task(
  acp_command: "goose",
  acp_args: ["acp"]
)

# exo_dos task routing (scheduled/programmatic)
POST /api/agent {
  type: "goose.local",
  input: { prompt: "...", workdir: "..." }
}
→ gooseAdapter.run() → goose run --text "..."
```

---

## 7. HERMES — DEEP REFERENCE

### What it is
The AI brain. Persistent memory, skills, reasoning, Telegram interface, cron scheduler. Runs on Anthropic API (claude-sonnet-4-5 / claude-opus-4).

### Memory locations
- ~/.hermes/config.yaml — settings
- ~/.hermes/.env — all API keys
- ~/.hermes/hermes-agent/ — core codebase

### Key env vars in ~/.hermes/.env
```
ANTHROPIC_API_KEY    — primary LLM
TELEGRAM_BOT_TOKEN   — 8777107851:...
TELEGRAM_ALLOWED_USERS
TELEGRAM_HOME_CHANNEL
FIRECRAWL_API_KEY    — web scraping
```

### How Hermes connects to exo_dos
Via HTTP to localhost:3335 (when running locally) or Railway URL (when deployed).
Agent tasks posted to `/api/agent` with `X-Agent-Secret` header.

---

## 8. LOCAL MACHINE — MAC MINI

### Hardware
- **Chip:** Apple M4, 10-core (4P + 6E)
- **RAM:** 24GB unified memory
- **macOS:** 15.7.4 Sequoia
- **Internal:** 460GB (379GB free)
- **Glyph 48TB:** /Volumes/Glyph 48 TB (21TB used, 22TB free)

### Glyph drive — camera footage
| Format | Folders |
|--------|---------|
| RED .RDC/.RDM | 14+ folders — MONSTRO 8K, INFRARED 7K, ADS/TYLER, SHILAJIT |
| Blackmagic BRAW | BLACK MAGIC 001-004, Musti :: 001, ojai 2025 :: mutsi (8.2TB) |
| Fuji RAF | Bali, Oregon-Bali, GORP, OJAI SHOOTS, YAMASE |
| Sony MXF/XAVC | MuSTI, 4TB dumps |

### Key services running
| Service | How | Port/Location |
|---------|-----|---------------|
| Ollama | brew service (always on) | :11434 |
| Goose CLI | on-demand / ACP | /opt/homebrew/bin/goose |
| Goose Desktop | /Applications/Goose.app | GUI |
| exo_dos | npm run dev (manual) | :3335/:3336 |

---

## 9. DEVELOPMENT WORKFLOW — AGENT RULES

### Branch naming
```
agent/feature-name     — agent-created feature branches
agent/fix-description  — agent-created fixes
feature/name           — human feature branches
fix/name               — human fixes
main                   — stable, protected
```

### Agent coding rules
1. NEVER push directly to main
2. ALWAYS create a branch: `git checkout -b agent/feature-name`
3. ALWAYS run `npm run build` before committing to catch TS errors
4. NEVER modify `src/schema.ts` without explicit instruction — affects live DB
5. NEVER commit `.env` files or any secrets
6. ALWAYS write a clear commit message: `feat:`, `fix:`, `chore:` prefixes
7. ALWAYS create a PR after pushing — include what changed and why
8. For DB changes: generate migration with `npm run db:generate` THEN migrate
9. Test server starts with `npm run dev:server` before marking task complete
10. Report back: PR URL + summary of what was changed

### Task flow
```
Telegram message → Hermes understands task
               → delegates to Goose via ACP
               → Goose: checkout branch, write code, build, commit, push, create PR
               → PR URL returned to Hermes
               → Hermes sends PR link to Telegram
               → Human reviews on Cursor/GitHub
               → Merge to main
```

### Provider selection for coding tasks
| Task complexity | Provider | Why |
|----------------|----------|-----|
| Read file, small edit, rename | Ollama/qwen2.5-coder:14b | Free, fast |
| Multi-file feature, new adapter | Anthropic/claude-sonnet-4-5 | Needs reasoning |
| Architecture decision, debug | Anthropic/claude-sonnet-4-5 | Complex |
| Shell ops, file scans | Ollama | Overkill to use Anthropic |

---

## 10. SKU SYSTEM

### Format
`[BRAND]-[TYPE]-[LOCATION]-[SEQ]-[DESC]`

### Brands
MYST, FRTL, MUSTI, GORP, FURI, MIA, EMBER, YMK, RELIK, KRTCHY, XELA

### Types
RAW, ADS, PROD, LIFE, BTS, SEL, EDT, PHO, AUD, DEL, REV

### Tool
Live at GitHub Pages — eyeamxela/sku-tool

---

## 11. FRAME.IO INTEGRATION

### Auth
- Adobe Developer Console — OAuth Native App
- PKCE flow (Client ID only, no secret)
- Frame.io v4 API (Adobe IMS auth)

### Status
- frameio-tool/ — standalone Python uploader (scaffolded, OAuth PKCE incomplete)
- exo_dos/src/adapters/frameio.ts — full adapter built
- exo_dos/src/routes/frameio.ts — upload queue + SKU routing built
- Blocker: need to complete PKCE OAuth flow to get access token

### Plan
Glyph drive watcher → detect new footage → SKU → Frame.io upload → Telegram notification

---

## 12. PRIORITY BUILD LIST

In order of what unlocks the most:

| # | Task | Repo | Unlocks |
|---|------|------|---------|
| 1 | Build /api/fulfillment/* routes | fire-crawl | All 3 Goose recipes go live |
| 2 | Deploy exo_dos to Railway | exo_dos | Remote agent task routing |
| 3 | Get Neon DB + Clerk keys | exo_dos | Deployment unblocked |
| 4 | Complete Frame.io PKCE OAuth | frameio-tool | Glyph → Frame.io auto-upload |
| 5 | Glyph drive watcher | goose recipe | New footage auto-detected |
| 6 | Create @goose_ops_bot Telegram | — | Kayra order queries |
| 7 | Deploy arkive_beta002 | arkive | Asset management live |
| 8 | BrowserWire into browser-service | exo_dos | Safe form/login automation |

---

## 13. CONNECTED EXTERNAL SERVICES

| Service | URL / Handle | Auth method | Used for |
|---------|-------------|------------|---------|
| Anthropic | api.anthropic.com | ANTHROPIC_API_KEY | Hermes + Goose reasoning |
| Ollama | localhost:11434 | none | Local free inference |
| Railway | railway.app | CLI token | Hosting fire-crawl + exo_dos |
| Neon | console.neon.tech | connection string | PostgreSQL for exo_dos |
| Clerk | dashboard.clerk.com | secret + publishable keys | Auth for exo_dos |
| Frame.io | api.frame.io | Adobe IMS PKCE | Video review + delivery |
| Shopify | multiple stores | Admin API token | Orders, products, fulfillment |
| GitHub | github.com/eyeamxela | gh CLI + token | All repos |
| Firecrawl | api.firecrawl.dev | FIRECRAWL_API_KEY | Web scraping |
| Notion | notion.so | NOTION_API_KEY | Knowledge push |
| Telegram | t.me | BOT_TOKEN | Primary comms interface |
| Tailscale | — | — | Mac Mini ↔ iMac SSH (print daemon) |
| PrintNode | — | — | Shipping label printing |

---

## 14. WHAT THE AGENTS KNOW

### Hermes knows
- Full conversation history + memory across sessions
- All project architecture (this document)
- How to delegate to Goose via ACP
- All API keys via ~/.hermes/.env
- Cron job scheduling

### Goose knows (via config + AGENTS.md)
- exo_dos codebase structure and conventions
- Branch + PR workflow rules
- How to run the dev server
- What not to touch (schema, secrets, main branch)
- Arkhitek MCP tools for fulfillment
- Glyph drive location and structure

### Neither agent should
- Approve merges to main without human review
- Make production DB schema changes autonomously
- Send messages as the human
- Spend money / place orders autonomously
- Access `.env` files or log secrets

---

## 15. GOOSEHINTS — PERSISTENT CONTEXT FOR GOOSE

The following should be in `~/.config/goose/GOOSE_HINTS.md` and injected every session:

```
You are working on the exo_dos stack for xela (eyeamxela).

PROJECTS at ~/Documents/projects/:
- exo_dos        — agent hub, Express+React, port 3335/3336
- fire-crawl     — Arkhitek brand platform, Python/Flask, live on Railway
- arkive_beta002 — asset management, Express, port 3334
- sku-tool       — single HTML SKU generator
- frameio-tool   — Frame.io uploader (Python)

RULES:
- Never push to main — always branch as agent/feature-name
- Never modify src/schema.ts without explicit instruction
- Always run npm run build before committing
- Always create a PR and return the URL
- Never commit .env or secrets
- Dev server: npm run dev:server (port 3335)

GLYPH DRIVE: /Volumes/Glyph 48 TB — 48TB storage, video production footage
RED camera raw (.RDC/.RDM), Blackmagic BRAW, Fuji RAF, Sony MXF

ARKHITEK API: https://web-production-ba45f.up.railway.app
AUTH: Bearer token via ARKHITEK_API_KEY env var

When coding tasks are complete:
1. Run npm run build to verify no TypeScript errors
2. Commit with descriptive message (feat:/fix:/chore: prefix)
3. Push branch
4. Create GitHub PR
5. Return PR URL
```
