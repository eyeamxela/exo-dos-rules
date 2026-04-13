# AGENTS.md — Arkhitek (fire-crawl)

> Drop this file into the root of `eyeamxela/fire-crawl` as `AGENTS.md`.

---

## Identity

- **Alias**: Arkhitek
- **Stack**: Python 3.12, Flask, Gunicorn, PostgreSQL (prod) / SQLite (local)
- **Hosting**: Railway — `https://web-production-ba45f.up.railway.app`
- **Auth**: Bearer `ARKHITEK_API_KEY` / Clerk (cloud) or local auth
- **Billing**: Stripe

---

## Architecture

- `server.py` — 15,465 lines, 429 routes. **Monolithic. Do not edit unless absolutely necessary.**
- Prefer adding new route modules in `/app` directory.
- `db.py` — compatibility layer for Postgres (prod) + SQLite (local).
- 85 DB tables.
- `.cursor/plans/` — 20+ stored plans (geo tracking, inventory, Apollo, prompt templates, etc.)

---

## Key Modules

SEO, CRM, supply chain/inventory, Apollo enrichment, Klaviyo, Firecrawl, Meta Ads, Google Ads, GA4, Instagram OAuth, Shopify, Telegram, review automation, brand management (10+ brands), geo visibility audits, affiliate CRM, blog/script generators, analytics dashboards, pixel tracking, prompt template system (41 baseline templates, 2-pass render engine).

### Fulfillment Module (Apr 2026)
- 5 tables: `fulfillment_orders`, `print_queue`, `products`, `boxes`, `exo_webhooks`
- 20 API routes under `/api/fulfillment/*`
- Sample order auto-detection, repeat customer checks, weight calc, HMAC webhook validation
- Telegram alerts, EXO_DOS event dispatch
- Command center UI: Inventory > Fulfillment

---

## Agent Rules

### Branch Workflow
```
git checkout -b hermes/feat/short-description
# ... make changes ...
git add . && git commit -m "feat: description [Made-with: Hermes]"
git push origin hermes/feat/short-description
gh pr create --title "feat: description" --body "What: ...\nWhy: ..." --reviewer eyeamxela
```

### Hard Rules
- **NEVER commit to main.** Always feature branch → PR.
- **Branch naming**: `hermes/<type>/<desc>` — types: `fix`, `feat`, `refactor`, `chore`, `docs`
- **Tag @eyeamxela** for review on all PRs.
- **Max 500-line diff** per PR. Split larger changes.
- **Do not modify**: `.env`, secrets, Clerk config, Stripe config, production DB connection strings.
- **Do not edit `server.py`** unless there is no alternative. Add new modules in `/app`.
- **Run tests before PR**: `python -m pytest tests/`
- **All commits** must include `Made-with:` tag (`Hermes`, `Goose`, `Cursor`, `Computer`).

### What Agents Can Do
- Create new route modules in `/app`
- Fix bugs in existing modules (non-`server.py`)
- Add/update `.cursor/plans/` and `.cursor/rules/`
- Update documentation
- Add tests

### What Agents Cannot Do
- Modify `server.py` without human approval
- Change DB schema in production
- Modify `.env` or secret files
- Deploy to Railway (human-only)
- Approve or merge their own PRs

---

## MCP Integration

Arkhitek routes are being wrapped as MCP tools via FastMCP. Priority routes:
- SEO audit, Apollo enrich, Firecrawl crawl, Klaviyo sync, geo report, brand data, fulfillment status

**API Base**: `https://web-production-ba45f.up.railway.app`
**Auth**: `Authorization: Bearer $ARKHITEK_API_KEY`

---

## Related Docs

- Full ecosystem context: see `XELAB.md` in `eyeamxela/exo-dos-rules`
- Fulfillment pipeline: `XELAB.md` section 5
- Sprint priorities: `XELAB.md` section 9
