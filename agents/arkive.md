# AGENTS.md — Arkive (arkive_beta002)

> Drop this file into the root of `eyeamxela/arkive_beta002` as `AGENTS.md`.

---

## Identity

- **Alias**: Arkive
- **Stack**: Vanilla HTML/CSS/JS (intentional — no build step) + Express/Node/Neon
- **Hosting**: Railway
- **Port**: 3334
- **Auth**: Clerk JWT + webhook sync
- **~15,000 lines** across 50+ files

---

## Architecture

### Block Engine
- 23 entry types: audio, voice, text, link, image, video, location, event, person, note, quote, bookmark, file, embed, poll, task, habit, metric, mood, tag, collection, template, connection
- Bidirectional connection graph — weighted, strengthens with use, clusters form naturally
- Persistence: IndexedDB + localStorage + optional server persistence
- PWA-capable

### Visual System (Apr 2026)
- Three.js + GSAP visual modules: `visual-core`, `visual-presets`, `visual-timeline`
- Particle scene + scroll orchestration

### Templates
- Life 2.0, Nexus, Analog, Map
- Brand templates with dot-notation URL routing: `/s/brand.listening`

### UI
- 10 UI versions, 2 brand UIs
- Admin dashboard with user management (IG-style usernames)
- Personal metrics: GitHub-style heatmap, streaks, achievements

### Cursor Rules
- `arkive-version-completeness.mdc`
- `cli-ui-map.mdc`
- `session-logging.mdc`

### Cursor Plans
- 12+ stored in `.cursor/plans/`: master plan, vision architecture, infrastructure plan, brand templates, etc.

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
- **Do not modify**: `.env`, secrets, Clerk config.
- **Respect the vanilla stack.** No build tools, no React, no bundlers. This is intentional.
- **All commits** must include `Made-with:` tag (`Hermes`, `Goose`, `Cursor`, `Computer`).

### What Agents Can Do
- Add new block types to the engine
- Extend visual modules (Three.js/GSAP)
- Add new templates
- Update `.cursor/plans/` and `.cursor/rules/`
- Fix bugs, improve performance
- Add server-side routes in Express

### What Agents Cannot Do
- Introduce build tools or frameworks (no webpack, vite, etc.)
- Change the vanilla HTML/CSS/JS architecture
- Modify DB schema in production
- Modify `.env` or secret files
- Deploy to Railway (human-only)
- Approve or merge their own PRs

---

## Migration Path

Phase C → Convex backend. Reference model: `xelabconvex/overripe-app`.
Migration order: Ops Dashboard → Arkive → Exo_Dos (Arkive is second).

---

## Design System (RawDose)

| Token | Value |
|---|---|
| Background | `#000000` → sage gradient |
| Accent | `#4F98A3` (teal) |
| Heading font | Satoshi |
| Code/data font | JetBrains Mono |
| Mode | Dark only |

No emojis in UI. Clean, minimal, raw.

---

## Related Docs

- Full ecosystem context: see `XELAB.md` in `eyeamxela/exo-dos-rules`
- Data Packs / Arweave vision: `XELAB.md` section 6
- Sprint priorities: `XELAB.md` section 9
