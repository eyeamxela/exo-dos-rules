# XELAB — Master Operations Bible

> Last updated: April 13, 2026
> Maintained by: Computer (Perplexity) + Hermes + Human

---

## 1. IDENTITY

- **Xelab** — creative video director / producer. Handles deep backend (strategy, funding, tek) and front-facing work (events, ads, documentaries)
- **Earth Tek Studio** (earthtek.studio) — R&D hub where business and creativity meet. Impact media, sustainable models, creator-owned data. 6-step project flow: Brand Joins → Project Posted → Creator Matched → Collab Created → Distribute → Giveback Loop
- **Fractal Forest** — wellness/superfoods DTC brand (Shopify). Products: Himalayan Shilajit (10ML drops sample, 30ML, 50ML), SYLV botanical inhaler balm (3 variants: BOREAL, TERRA, DUSK), Spark nicotine lozenge (in development), Flow State, teas, incense, essential oils. 72 active shippable variants.
- **RawDose Aesthetic** — dark-mode only, black-to-sage gradients (#000 → sage), off-white marks, cross+circle logo, wide-spaced monotype footer. Typography: Satoshi (headings), JetBrains Mono (code/data). Teal accent #4F98A3.
- **Brands Managed** — MYST, FRTL/Fractal Forest, MUSTI, GORP, FURI, MIA, EMBER, YMK, RELIK, KROTCHY, XELA
- **Key People** — Philip, Kogi, Peru, Zach Bush, Chris Waters (creators). Kayra (operations/tasks). Dan (email/Klaviyo campaigns).

---

## 2. CODEBASE MAP

### Active Repositories (eyeamxela)

| Repo | Alias | Stack | Port | Routes | Status |
|---|---|---|---|---|---|
| fire-crawl | Arkhitek | Python 3.12, Flask, Gunicorn, Postgres | 5001 | 429+ | Active, Railway. Main workhorse. Last push: Apr 13 2026 |
| arkive_beta002 | Arkive | Vanilla HTML/CSS/JS + Express/Node/Neon | 3334 | 55 | Active, Railway. Last push: Apr 9 2026 |
| hermes-agent | Hermes (fork) | Python, NousResearch fork | — | — | Local Mac Mini agent runtime |
| nanoclaw | NanoClaw | Node, Docker sandboxes | — | — | Legacy agent runtime. Being replaced by Hermes. |
| openclaw | OpenClaw | — | — | — | Legacy. Never used. |
| sku-tool | SKU Tool | — | — | — | SKU encoder/decoder for video production |
| xelabconvex | Convex Ref | Convex | — | — | Reference model for Arkive/Exo_Dos migration |
| exo-dos-rules | Ops Bible | Markdown | — | — | Agent rules, architecture, memory, plans |
| frameio-tool | Frame.io | Python | — | — | Frame.io uploader (Adobe IMS PKCE OAuth) |
| agents-polymarket | — | — | — | — | Polymarket agent experiments |
| crawl4ai | — | — | — | — | Crawling toolkit |

### Retired/Absorbed

- **ops-dashboard** — absorbed into Arkhitek
- **exo_dos** — infrastructure layer, repo not currently active on GitHub (being reimagined)
- **arkive-floppy-disk-component-001** — Next.js visual component, standalone

---

### Arkhitek (fire-crawl) — Deep Spec

- **server.py**: 15,465 lines, monolithic. 429 routes.
- **85 DB tables**: Postgres (prod), SQLite (local). Compatibility layer in db.py.
- **Auth**: Clerk (cloud) or local auth (admin-managed). `AUTH_MODE` flag.
- **Billing**: Stripe
- **Modules**: SEO, CRM, supply chain/inventory, Apollo enrichment, Klaviyo, Firecrawl, Meta Ads, Google Ads, GA4, Instagram OAuth, Shopify, Telegram, review automation, brand management (4 active brands), geo visibility audits, affiliate CRM, blog/script generators, analytics dashboards, pixel tracking, prompt template system (41 baseline templates, 2-pass render engine)
- **Fulfillment module** (NEW Apr 2026): 5 DB tables (`fulfillment_orders`, `print_queue`, `products`, `boxes`, `exo_webhooks`). Sample order auto-detection, repeat customer checks, weight calc, HMAC webhook validation, Telegram alerts, EXO_DOS event dispatch. 20 API routes. Command center UI under Inventory > Fulfillment.
- **Cursor plans**: 20+ stored in `.cursor/plans/` covering geo tracking, inventory, Apollo pipeline, prompt templates, data refresh, Klaviyo, lead management, brand HQ design
- **No AGENTS.md yet** — needs to be created

---

### Arkive (arkive_beta002) — Deep Spec

- **~15,000 lines** across 50+ files. Vanilla HTML/CSS/JS (intentional, no build step).
- **Block engine**: 23 entry types (audio, voice, text, link, image, etc.)
- **Bidirectional connection graph**: weighted, strengthens with use, clusters form naturally
- **Persistence**: IndexedDB + localStorage + optional server persistence. PWA.
- **10 UI versions**, 2 brand UIs
- **Visual system** (NEW): Three.js + GSAP visual modules (`visual-core`, `visual-presets`, `visual-timeline`). Particle scene + scroll orchestration.
- **SKU encoder/decoder** integrated
- **Templates**: Life 2.0, Nexus, Analog, Map, brand templates with dot-notation URL routing (`/s/brand.listening`)
- **Auth**: Clerk JWT + webhook sync
- **Admin**: User management with IG-style usernames, personal metrics (GitHub-style heatmap, streaks, achievements), admin dashboard
- **Cursor rules**: `arkive-version-completeness.mdc`, `cli-ui-map.mdc`, `session-logging.mdc`
- **Cursor plans**: 12+ including master plan, vision architecture, infrastructure plan, brand templates
- **No AGENTS.md yet** — needs to be created
- **Migration**: Phase C → Convex backend. Reference: `xelabconvex/overripe-app`

---

### Exo_Dos — Deep Spec

- **Stack**: Express + TypeScript, Drizzle ORM, Neon PostgreSQL. React + Vite + Tailwind + React Flow (canvas). Clerk auth.
- **Ports**: 3335 (server) / 3336 (Vite client)
- **Local**: `~/Documents/projects/exo_dos`
- **Branches**: `main` (stable), `feature/frameio-uploader` (active)
- **Routes**: `/api/boards`, `/api/boards/:id/cards`, `/api/boards/:id/zones`, `/api/boards/:id/edges`, `/api/agent` (task inbox + agentRouter), `/api/apps`, `/api/events` (SSE), `/api/frameio`, `/api/connections`, `/api/push-queue`
- **Adapters**: arkhitek.ts (live), arkive.ts (local), browser.ts (local), firecrawl.ts (live), frameio.ts (OAuth pending), goose.ts (live), notion.ts (live), shopify.ts (live, read-only), telegram.ts (live)
- **agentRouter task types**: `scrape.*` → firecrawl, `browser.*` → Playwright, `goose.*` → gooseAdapter, `push.notion/arkhitek/arkive/telegram` → respective adapters, `analyze.shopify` → shopifyAdapter
- **DB tables**: tenants, boards, cards, zones, edges, agentInbox, agentTasks, appRuns, events, sourceConnections
- **Deployment blockers**: needs Neon prod URL, Clerk real keys, Frame.io client ID, Railway project not linked
- **Role**: agent orchestration hub, x402 treasury/policy layer
- **Migration**: to Convex (last in order: Ops Dashboard → Arkive → Exo_Dos)

---

## 3. AGENT NETWORK

### Division of Labor

| Agent | Platform | Runs On | Owns | Key Tasks |
|---|---|---|---|---|
| Computer (Perplexity) | Web / Crons | Cloud | Research, reporting, orchestration | Daily briefings, Telegram monitoring, Klaviyo reports, codebase audits, document generation, memory management |
| Hermes | Telegram | Mac Mini (Ojai) | Codebase engineering, local automation | Git operations, PRs, code edits, Railway deploys, cron jobs, voice memo transcription |
| Goose | Terminal / Telegram | Mac Mini (Ojai) | Arkhitek MCP integration, fulfillment | Shopify order management, label generation, print relay, Arkhitek API calls |
| Manus | Web | Cloud | Meta ad metrics | Campaign monitoring, performance reports, ROAS tracking |
| Claude / Claude Projects | Web | Cloud | Thinking / planning | Context holding, strategy sessions, deep reasoning |

---

### Agent Rules

- **Hermes**: NEVER commit to main. Always feature branch (`hermes/type/desc`). Always PR. Tag @eyeamxela. Max 500-line diffs. No `.env` or secret modifications.
- **Goose**: Same branch rules (`agent/type/desc`). Focused on Arkhitek MCP tools and fulfillment pipeline. Default provider: Ollama qwen2.5-coder:14b (free, local). Fallback: Anthropic claude-sonnet-4-5 for complex reasoning.
- **Computer**: Does not push code. Creates docs, runs crons, monitors chats, generates reports.
- **Manus**: Read-only on ad platforms. Reports to Exo_Dos (future) or Telegram (current).
- **ALL agents**: Never approve merges without human review. Never modify production DB schema autonomously. Never send messages as the human. Never spend money or place orders.

### Goose — Deep Reference

- **93 tools loaded**: developer, computercontroller, memory, GitHub, filesystem (scoped to ~/Documents/projects + Glyph 48TB), firecrawl, fetch, git, arkhitek MCP
- **Arkhitek MCP extension**: `~/goose-extensions/arkhitek/server.py` — tools: get_pending_orders, get_order_stats, get_repeat_orders, approve_order, cancel_order, mark_shipped, pull_shopify_orders, generate_label, check_print_daemon
- **Recipes**: morning-fulfillment-check.yaml (7AM), approve-all-samples.yaml (manual), fulfillment-daily-report.yaml (8PM)
- **launchd jobs**: `com.goose.morning-check` (15:00 UTC / 7AM Pacific), `com.goose.daily-report` (04:00 UTC / 8PM Pacific)
- **Hermes → Goose delegation**: via ACP subprocess (`delegate_task(acp_command: "goose")`) or exo_dos task routing (`POST /api/agent {type: "goose.local"}`)

---

### Active Cron Jobs (Computer)

| ID | Name | Schedule | Target |
|---|---|---|---|
| `06d6ee22` | Samadhi chat monitor | 9am, 12pm, 3pm, 6pm PDT | frtl overview |
| `0319351d` | Klaviyo flow health watchdog | 12:15 AM PST daily | frtl // samadhi + frtl overview |
| `121aad32` | Klaviyo abandon flow daily revenue | 12:15 AM PST daily | frtl // samadhi + frtl overview |
| `7fad0595` | Klaviyo daily email overview | 12:15 AM PST daily | frtl // samadhi + frtl overview |
| (morning) | Daily briefing | 7:00, 7:05, 7:10, 7:15 AM | Telegram group |
| (evening) | Completion summary | 9:00 PM | Telegram group |

---

### Telegram Chats

| Chat | ID | Purpose |
|---|---|---|
| frtl // samadhi | `-5178599943` | Inbound monitoring (Dan's updates). Read-only. |
| frtl overview | `-5227652105` | Structured summaries + action items for Kayra |

---

## 4. HARDWARE NETWORK

| Machine | Location | Role | Access |
|---|---|---|---|
| Mac Mini (M4, 24GB, macOS 15.7.4) | Ojai, CA | Agent compute (Hermes, Goose), dev server | Tailscale: `exo-doss-mac-mini-1` (100.74.112.27). Admin: `exodos`. Auto-login. |
| Oregon iMac Pro | Oregon | Print station (Fractal Forest) | Tailscale VNC: `vnc://xelas-imac-pro`. Chrome: `hello@fractalforest.co`. Google Remote Desktop for Kayra. |
| Laptop | Mobile | Primary dev machine (Cursor) | Local |

### Mac Mini Specs
- Apple M4, 10-core (4P + 6E), 24GB unified RAM
- Internal: 460GB (379GB free)
- **Glyph 48TB**: `/Volumes/Glyph 48 TB` — 21TB used, 22TB free
  - RED .RDC/.RDM (14+ folders: MONSTRO 8K, INFRARED 7K, ADS/TYLER, SHILAJIT)
  - Blackmagic BRAW (BLACK MAGIC 001-004, Musti, ojai 2025 — 8.2TB)
  - Fuji RAF (Bali, Oregon-Bali, GORP, OJAI SHOOTS, YAMASE)
  - Sony MXF/XAVC

### Services Running on Mac Mini

| Service | How | Port |
|---|---|---|
| Ollama | brew service (always on) | :11434 |
| Hermes gateway | launchd (always on) | — |
| Goose CLI | on-demand / ACP | — |
| Goose Desktop | /Applications/Goose.app | GUI |
| exo_dos | npm run dev (manual) | :3335/:3336 |

### Tailscale Mesh

All three machines on Tailscale for seamless SSH/VNC/SCP between them.

- Mac Mini → iMac: SCP for label PDFs over Tailscale
- Laptop → Mac Mini: SSH for Hermes/Goose management
- Kayra → iMac: Google Remote Desktop for printer issues

---

## 5. BUSINESS OPERATIONS

### Fractal Forest (Shopify)

- **Products**: 72 active shippable variants across 3 weight tiers (Light <150g, Medium 150–500g, Heavy >500g)
- **Key SKUs**: 10ML Himalayan Shilajit Drops (samples), 30ML/50ML bottles, SYLV (in development), Spark (in development)

#### Fulfillment Pipeline

```
Shopify order
  → webhook → Arkhitek
  → Sample detection (single 10ML Shilajit Drops, qty 1, no other items)
  → Repeat customer check (flag: repeat_sample)
  → Weight calc + box selection (7 box sizes from Shopify packaging settings)
  → Label generation via Shopify Shipping API
  → PDF → SCP over Tailscale → Oregon iMac PrintQueue folder
  → Print daemon on iMac → DYMO label printer
  → Callback to Arkhitek → status update → Telegram notification
```

- **Sample rule**: Only auto-prints 10ML sample orders. Everything else → `"manual"` status for human fulfillment.
- **Box**: Padded Mailer - Small (9×6×1in, 1.3oz) for all sample orders
- **Carrier**: USPS primary via Shopify. ShipStation as potential API layer.

---

### ION* (Intelligence of Nature)

- Client project: brand audit including technical analysis, SEO, FDA compliance, competitive positioning
- Founded by Dr. Zach Bush (gut health supplements)

### Brands in Arkhitek

10+ brands managed: MYST, FRTL, MUSTI, GORP, FURI, MIA, EMBER, YMK, RELIK, KROTCHY. Brand bible + products injected into pitch prompts.

### SKU System

Format: `[BRAND]-[TYPE]-[LOCATION]-[SEQ]-[DESC]`
- **Brands**: MYST, FRTL, MUSTI, GORP, FURI, MIA, EMBER, YMK, RELIK, KRTCHY, XELA
- **Types**: RAW, ADS, PROD, LIFE, BTS, SEL, EDT, PHO, AUD, DEL, REV
- **Tool**: Live at GitHub Pages — eyeamxela/sku-tool

---

## 6. TECH VISION & ROADMAP

### x402 — Payment Layer for the Agentic Web

- HTTP 402 Payment Required activated as a machine-readable payment protocol
- Arkhitek routes become x402-gated paid API endpoints (SEO audit $0.01, Apollo enrich $0.005, Firecrawl crawl $0.02)
- Arkive blocks become per-query paid data (creators earn per-block micropayment)
- Exo_Dos holds platform USDC treasury + enforces spend policy
- Hermes operates with daily USDC budget — earns from external agents hitting Arkhitek, spends on its own tool calls
- Base (Ethereum L2): $0.0001/tx, 200ms finality
- Self-sustaining earn/spend loop

---

### Data Packs (Arkive)

- Curated bundles of semantic data: audio, text, connections, provenance
- Arweave permanent storage (pay once, 200+ years)
- UDL (Universal Data License) for programmable licensing: fee, commercial use, derivatives, revenue share
- AO Computer for royalty splits: 70% creator / 20% platform / 10% giveback
- DID identity: creator-signed, cryptographically provenant

---

### P2P Mesh (Future)

- Iroh (Rust) for P2P networking: QUIC, E2E encryption, NAT traversal
- Loro CRDTs for conflict-free document sync
- Convex as always-on relay with Automerge bridge pattern
- 4-phase evolution: standard web → Convex sync → Iroh P2P → full mesh

---

### Convex Migration

- **Order**: Ops Dashboard → Arkive → Exo_Dos
- Arkhitek stays on Railway (Python/Flask, too mature to migrate)
- Reference model: `xelabconvex/overripe-app`

---

### MCP Integration

- Arkhitek routes wrapped as MCP tools via FastMCP
- Hermes + Goose call them natively
- Priority routes to wrap: SEO audit, Apollo enrich, Firecrawl crawl, Klaviyo sync, geo report, brand data, fulfillment status
- **Arkhitek API**: `https://web-production-ba45f.up.railway.app` — auth via Bearer `ARKHITEK_API_KEY`

### Frame.io Integration

- Adobe Developer Console — OAuth Native App, PKCE flow
- `frameio-tool/` — standalone Python uploader (scaffolded, OAuth incomplete)
- `exo_dos/src/adapters/frameio.ts` — full adapter built
- **Planned**: Glyph drive watcher → detect new footage → SKU → Frame.io upload → Telegram notification
- **Blocker**: need to complete PKCE OAuth flow

---

## 7. ACTIVE WORKFLOWS

### Fulfillment Pipeline (In Progress)

Status: Arkhitek module built (`fulfillment.py`, 20 routes, 5 tables). Needs:

- [ ] Shopify webhook registration (`orders/create` → Arkhitek)
- [ ] DYMO printer physical setup on Oregon iMac
- [ ] Print daemon deployment on iMac (script + launchd plist)
- [ ] Label relay from Arkhitek → iMac via SCP/Tailscale
- [ ] Code fixes from `fulfillment-changes-needed.md` (8 items)
- [ ] Historical backfill (`POST /api/fulfillment/pull-orders/fractal-forest {days: 365}`)

---

### Daily Monitoring

- Samadhi chat monitor (4x daily) — reads Dan's updates, summarizes to frtl overview for Kayra
- Klaviyo reports (3 crons at 12:15 AM PST) — flow health, abandon revenue, email overview
- Morning briefing (7:00–7:15 AM) — overview, dev pickup, suggestions, Shopify stats
- Evening summary (9:00 PM)

---

### Hermes Setup (Completed Apr 9 2026)

- Installed v0.8.0 on Mac Mini
- Anthropic (`claude-sonnet-4-6`) via API key in `~/.hermes/.env`
- Telegram bot connected (user ID: `1018135594`)
- Firecrawl cloud provider configured
- launchd service for auto-start
- Gateway running

---

### AGENTS.md Files (TODO)

- [ ] `fire-crawl/AGENTS.md` — not yet created
- [ ] `arkive_beta002/AGENTS.md` — not yet created
- [ ] `Exo_Dos/AGENTS.md` — repo needs to be re-established first

---

## 8. RULES & STANDARDS

### Git Workflow

- All agents: NEVER commit to main directly
- Branch naming: `hermes/<type>/<short-desc>` or `goose/<type>/<short-desc>`
- Types: `fix`, `feat`, `refactor`, `chore`, `docs`
- All changes require a PR with description of what changed and why
- Tag @eyeamxela for review on all PRs
- Maximum diff: 500 lines per PR. Split larger changes.
- Run tests before PR: `python -m pytest tests/` (Arkhitek)
- Do not modify `.env`, secrets, Clerk/Stripe config, or production DB connection strings

---

### Design System (RawDose)

| Token | Value |
|---|---|
| Background | `#000000` → sage gradient |
| Accent | `#4F98A3` (teal) |
| Heading font | Satoshi (sans-serif) |
| Code/data font | JetBrains Mono (monospace) |
| Marks | Off-white |
| Logo | Cross + circle |
| Footer | Wide-spaced monotype |
| Mode | Dark only. No light mode. |

No emojis in UI. Clean, minimal, raw.

---

### Code Standards

- **Arkhitek**: `server.py` is monolithic — prefer new modules in `/app` over editing `server.py`
- **Arkive**: vanilla HTML/CSS/JS intentionally (no build step). Respect this.
- All commits: include `Made-with:` tag (`Cursor`, `Hermes`, `Goose`, `Computer`)
- All cursor plans live in `.cursor/plans/`
- All cursor rules live in `.cursor/rules/*.mdc`

---

## 9. CURRENT SPRINT (Week of Apr 13 2026)

### Active

- Fulfillment module code fixes (8 items) — Hermes
- Print daemon deployment on Oregon iMac — Computer/Hermes
- Goose MCP recipes for Arkhitek — Goose
- AGENTS.md creation in fire-crawl + arkive — Hermes (needs kickoff)

### Queued

- FastMCP wrapper for top 15 Arkhitek routes
- Convex Phase C kickoff for Arkive
- x402 middleware for Arkhitek
- Exo_Dos repo re-establishment as agent orchestration hub
- Hermes morning cron: Railway health check
- Hermes weekly cron: route usage digest

### Blocked

- Print relay depends on DYMO physical setup on iMac
- x402 requires USDC wallet setup on Base
- Frame.io integration blocked on PKCE OAuth flow completion
- Exo_Dos deployment blocked on Neon prod URL + Clerk real keys

---

## CONNECTED SERVICES

| Service | Auth | Used For |
|---|---|---|
| Anthropic | `ANTHROPIC_API_KEY` | Hermes + Goose reasoning |
| Ollama | none (localhost:11434) | Local free inference (Goose default) |
| Railway | CLI token | Hosting fire-crawl |
| Neon | connection string | PostgreSQL for exo_dos |
| Clerk | secret + publishable keys | Auth for exo_dos |
| Frame.io | Adobe IMS PKCE | Video review/delivery |
| Shopify | Admin API token | Orders, products, fulfillment |
| GitHub | gh CLI + token | All repos |
| Firecrawl | `FIRECRAWL_API_KEY` | Web extraction |
| Notion | `NOTION_API_KEY` | Knowledge push |
| Telegram | BOT_TOKEN | Primary comms interface |
| Tailscale | — | Mac Mini ↔ iMac mesh |
| Klaviyo | API key | Email metrics + flows |
| Meta Ads | API key | Ad metrics (via Manus + Arkhitek) |
| Google Ads/GA4 | OAuth | Analytics (via Arkhitek) |

---

## PRIORITY BUILD LIST

| # | Task | Repo | Unlocks |
|---|---|---|---|
| 1 | Build /api/fulfillment/* routes | fire-crawl | All 3 Goose recipes go live |
| 2 | Deploy exo_dos to Railway | exo_dos | Remote agent task routing |
| 3 | Get Neon DB + Clerk keys | exo_dos | Deployment unblocked |
| 4 | Complete Frame.io PKCE OAuth | frameio-tool | Glyph → Frame.io auto-upload |
| 5 | Glyph drive watcher | goose recipe | New footage auto-detected |
| 6 | Create @goose_ops_bot Telegram | — | Kayra order queries |
| 7 | Deploy arkive_beta002 | arkive | Asset management live |
| 8 | FastMCP wrapper for Arkhitek | fire-crawl | Native MCP tool calling |

---

## 10. CHANGELOG

### April 13, 2026

- Fulfillment module: strict sample detection, SQL injection fix, box seed data
- Goose integration begun on Mac Mini — Arkhitek MCP extension built, 3 recipes, launchd crons
- Hermes MASTER.md created in eyeamxela/exo-dos-rules
- Print daemon spec finalized
- XELAB bible created and merged with Hermes intel
- exo-dos-rules repo created as operations bible repo

### April 9, 2026

- Hermes v0.8.0 installed and configured on Mac Mini
- Telegram gateway running
- Arkive: visual system (Three.js + GSAP), SKU encoder, CLI UI map rule
- Klaviyo cron jobs expanded to both Telegram chats

### April 5–8, 2026

- x402 deep dive and Hermes Build Plan created
- Earth Tek Studio mapping portal designed
- Arkive tek stack architecture: Arweave + AO + UDL + Iroh + Loro
- Full tek spec + innovation map (830 lines, 9 components)

### April 2, 2026

- Initial ecosystem audit: 6 repos, 556+ routes, 112+ tables
- Ops Dashboard built (Shopify connection)
- Convex migration plan established
- Telegram monitoring crons set up

---

*END OF DOCUMENT*
