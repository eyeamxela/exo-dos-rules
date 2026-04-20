---
name: EXO_DOS Convex Migration
overview: "Migrate EXO_DOS from Express/Drizzle/Neon to Convex. Full TypeScript. Keep the agent router, adapters, canvas UI, and dashboard — rebuild the data layer and API on Convex functions. Reference: xelabconvex/overripe-app."
---

# EXO_DOS → Convex Migration Plan

## Context

EXO_DOS is the agent orchestration hub — visual canvas workspace, agent task routing, event bus, 7 adapters, dashboard widgets. Currently Express + Drizzle ORM + Neon PostgreSQL + Vite + React + Tailwind.

**Goal**: Rebuild on Convex so there's no Express server, no Neon, no Drizzle. Convex handles DB, real-time sync, auth, file storage, crons, and serverless functions. Full TypeScript everywhere.

**What stays**: React + Tailwind frontend, canvas (xyflow), adapter logic, agent router patterns.
**What goes**: Express, Drizzle, Neon, manual SSE event streaming, Clerk Express middleware.
**Reference model**: `xelabconvex/overripe-app` (Convex + Next.js portfolio app with schema, queries, mutations, file storage, admin panel).

---

## Phase 1: Scaffold + Schema

### 1.1 Init Convex in existing repo

```bash
npm install convex
npx convex init
```

This creates `convex/` directory. Keep the existing `src/` and `client/` for now — we'll migrate incrementally.

### 1.2 Convex Schema (`convex/schema.ts`)

Translate the Drizzle schema 1:1. The current schema has 8 tables:

```typescript
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  // Multi-tenant support
  tenants: defineTable({
    slug: v.string(),
    name: v.string(),
    plan: v.optional(v.string()), // "sandbox" | "pro" | etc
  }).index("by_slug", ["slug"]),

  // Canvas boards
  boards: defineTable({
    tenantId: v.id("tenants"),
    title: v.string(),
    viewport: v.optional(v.object({
      x: v.number(),
      y: v.number(),
      zoom: v.number(),
    })),
  }).index("by_tenant", ["tenantId"]),

  // Cards on the canvas
  cards: defineTable({
    boardId: v.id("boards"),
    tenantId: v.id("tenants"),
    type: v.string(), // "agent-output" | "brand-data" | "task" | "push" | etc
    title: v.string(),
    content: v.optional(v.string()),
    x: v.number(),
    y: v.number(),
    width: v.number(),
    height: v.number(),
    zoneId: v.optional(v.id("zones")),
    status: v.optional(v.string()),
    source: v.optional(v.string()), // "user" | "agent" | "webhook"
    sourceRef: v.optional(v.any()),
    tags: v.optional(v.array(v.string())),
    color: v.optional(v.string()),
    meta: v.optional(v.any()),
  })
    .index("by_board", ["boardId"])
    .index("by_tenant", ["tenantId"])
    .index("by_type", ["type"])
    .index("by_status", ["status"]),

  // Canvas zones (lanes, groups)
  zones: defineTable({
    boardId: v.id("boards"),
    label: v.string(),
    type: v.string(), // "lane" | "group"
    x: v.number(),
    y: v.number(),
    width: v.number(),
    height: v.number(),
    color: v.optional(v.string()),
    collapsed: v.optional(v.boolean()),
  }).index("by_board", ["boardId"]),

  // Edges connecting cards
  edges: defineTable({
    boardId: v.id("boards"),
    fromCardId: v.id("cards"),
    toCardId: v.id("cards"),
    label: v.optional(v.string()),
  }).index("by_board", ["boardId"]),

  // Agent inbox — queued outputs waiting for review
  agentInbox: defineTable({
    tenantId: v.id("tenants"),
    type: v.string(),
    title: v.string(),
    content: v.optional(v.string()),
    meta: v.optional(v.any()),
    suggestedBoard: v.optional(v.string()),
    suggestedZone: v.optional(v.string()),
    tags: v.optional(v.array(v.string())),
    acked: v.boolean(),
    cardId: v.optional(v.id("cards")),
  })
    .index("by_tenant", ["tenantId"])
    .index("by_acked", ["acked"])
    .index("by_type", ["type"]),

  // Agent task queue
  agentTasks: defineTable({
    tenantId: v.id("tenants"),
    type: v.string(), // "scrape.*" | "push.notion" | "analyze.shopify" | etc
    title: v.string(),
    input: v.optional(v.any()),
    permissions: v.optional(v.array(v.string())),
    source: v.string(), // "user" | "webhook" | "cron" | "agent"
    sourceRef: v.optional(v.string()),
    boardId: v.optional(v.id("boards")),
    status: v.string(), // "pending" | "running" | "completed" | "failed" | "needs-review"
    progress: v.optional(v.string()),
    resultMessage: v.optional(v.string()),
    outputCardIds: v.optional(v.array(v.id("cards"))),
    outputEdgeIds: v.optional(v.array(v.id("edges"))),
    tokensUsed: v.optional(v.number()),
    error: v.optional(v.string()),
    claimedBy: v.optional(v.string()),
    claimedAt: v.optional(v.number()),
    startedAt: v.optional(v.number()),
    completedAt: v.optional(v.number()),
  })
    .index("by_tenant", ["tenantId"])
    .index("by_status", ["status"])
    .index("by_type", ["type"]),

  // App runs (execution logs)
  appRuns: defineTable({
    tenantId: v.id("tenants"),
    appCardId: v.optional(v.id("cards")),
    triggeredBy: v.optional(v.string()),
    inputs: v.optional(v.any()),
    outputCardIds: v.optional(v.array(v.id("cards"))),
    tokensUsed: v.optional(v.number()),
    status: v.string(), // "running" | "completed" | "failed"
    error: v.optional(v.string()),
    startedAt: v.optional(v.number()),
    completedAt: v.optional(v.number()),
  }).index("by_tenant", ["tenantId"]),

  // Event log
  events: defineTable({
    tenantId: v.id("tenants"),
    type: v.string(), // "agent.task.completed" | "card.created" | etc
    entityType: v.optional(v.string()),
    entityId: v.optional(v.string()),
    actor: v.optional(v.string()),
    payload: v.optional(v.any()),
  })
    .index("by_tenant", ["tenantId"])
    .index("by_type", ["type"]),

  // Source connections (integration configs)
  sourceConnections: defineTable({
    tenantId: v.id("tenants"),
    type: v.string(), // "arkhitek" | "shopify" | "notion" | "telegram" | etc
    name: v.string(),
    status: v.string(), // "active" | "inactive" | "error"
    config: v.optional(v.any()), // encrypted in prod
    lastTestedAt: v.optional(v.number()),
  })
    .index("by_tenant", ["tenantId"])
    .index("by_type", ["type"]),
});
```

---

## Phase 2: Convex Functions (Backend)

All Express routes become Convex queries, mutations, and actions. No more `src/routes/`.

### 2.1 Board & Canvas CRUD (`convex/boards.ts`, `convex/cards.ts`, `convex/zones.ts`, `convex/edges.ts`)

These are straightforward CRUD — queries and mutations.

```
convex/boards.ts    → list, get, create, update, delete
convex/cards.ts     → listByBoard, get, create, update, delete, moveToZone, bulkUpdate
convex/zones.ts     → listByBoard, create, update, delete, collapse
convex/edges.ts     → listByBoard, create, delete
```

**Key**: Cards, zones, and edges use `useQuery` on the client — Convex handles real-time sync automatically. No more SSE eventStream. The canvas updates live.

### 2.2 Agent Task System (`convex/agentTasks.ts`)

```typescript
// convex/agentTasks.ts
import { mutation, query, action } from "./_generated/server";
import { v } from "convex/values";

// Query: get pending tasks
export const listPending = query({
  args: { tenantId: v.id("tenants") },
  handler: async (ctx, args) => {
    return ctx.db
      .query("agentTasks")
      .withIndex("by_status", (q) => q.eq("status", "pending"))
      .filter((q) => q.eq(q.field("tenantId"), args.tenantId))
      .collect();
  },
});

// Mutation: create a task
export const create = mutation({
  args: {
    tenantId: v.id("tenants"),
    type: v.string(),
    title: v.string(),
    input: v.optional(v.any()),
    boardId: v.optional(v.id("boards")),
    source: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    return ctx.db.insert("agentTasks", {
      ...args,
      source: args.source ?? "user",
      status: "pending",
      permissions: [],
    });
  },
});

// Action: route and execute a task (calls external APIs)
export const execute = action({
  args: { taskId: v.id("agentTasks") },
  handler: async (ctx, args) => {
    // Read task
    const task = await ctx.runQuery(/* internal get */);
    // Mark running
    await ctx.runMutation(/* internal updateStatus */);
    // Call adapter (external API)
    const result = await routeToAdapter(task);
    // Save result
    await ctx.runMutation(/* internal complete */);
  },
});
```

**Key difference from Express version**: The agent router pattern stays the same — `scrape.*`, `push.notion`, `analyze.shopify`, etc. But instead of a function that directly writes to DB via Drizzle, actions call external APIs and then use mutations to write results.

### 2.3 Adapters (`convex/adapters/`)

Move adapter logic into Convex actions. These make external HTTP calls:

```
convex/adapters/arkhitek.ts   → syncBrandData, triggerGeoAudit, getOrders
convex/adapters/shopify.ts    → getProducts, getOrders, getAnalytics
convex/adapters/notion.ts     → pushPage, queryDatabase
convex/adapters/telegram.ts   → sendMessage, setWebhook
convex/adapters/firecrawl.ts  → scrape, crawl
convex/adapters/arkive.ts     → push, query
convex/adapters/browser.ts    → submitTask, getStatus
```

**Important**: Convex actions can make `fetch()` calls to external APIs. Store API keys as Convex environment variables (`npx convex env set ARKHITEK_API_KEY xxx`).

### 2.4 Event System (`convex/events.ts`)

Replace the custom EventBus + SSE with Convex's native reactivity:

```typescript
// No more eventBus.emitEvent() — just insert into events table
export const log = mutation({
  args: {
    tenantId: v.id("tenants"),
    type: v.string(),
    entityType: v.optional(v.string()),
    entityId: v.optional(v.string()),
    actor: v.optional(v.string()),
    payload: v.optional(v.any()),
  },
  handler: async (ctx, args) => {
    return ctx.db.insert("events", args);
  },
});

// Client subscribes with useQuery — auto-updates
export const recent = query({
  args: { tenantId: v.id("tenants"), limit: v.optional(v.number()) },
  handler: async (ctx, args) => {
    return ctx.db
      .query("events")
      .withIndex("by_tenant", (q) => q.eq("tenantId", args.tenantId))
      .order("desc")
      .take(args.limit ?? 50);
  },
});
```

**This is the biggest win of Convex**: The agent feed, dashboard widgets, task status — all update in real time via `useQuery`. No polling, no SSE, no WebSocket management.

### 2.5 Inbox (`convex/agentInbox.ts`)

```
convex/agentInbox.ts → listUnacked, ack, promote (inbox → card on board)
```

### 2.6 Connections (`convex/sourceConnections.ts`)

```
convex/sourceConnections.ts → list, create, update, test, delete
```

---

## Phase 3: Auth

### Option A: Convex Auth (Recommended)

Convex has built-in auth. Simpler than Clerk for this use case.

```typescript
// convex/auth.config.ts
export default {
  providers: [
    { domain: "https://your-clerk-domain.clerk.accounts.dev" }
  ]
};
```

If you want to keep Clerk (same app as Arkhitek), Convex supports Clerk as an auth provider natively. No middleware — just configure the domain.

### Option B: Simple API Key Auth

For agent-to-agent calls (Hermes → Exo_Dos, Goose → Exo_Dos), use Convex HTTP actions with API key validation:

```typescript
// convex/http.ts — for external agent calls
import { httpRouter } from "convex/server";
import { httpAction } from "./_generated/server";

const http = httpRouter();

http.route({
  path: "/api/agent/task",
  method: "POST",
  handler: httpAction(async (ctx, request) => {
    const authHeader = request.headers.get("Authorization");
    if (authHeader !== `Bearer ${process.env.EXODOS_AGENT_SECRET}`) {
      return new Response("Unauthorized", { status: 401 });
    }
    const body = await request.json();
    // Create task via mutation
    const taskId = await ctx.runMutation(/* ... */);
    return new Response(JSON.stringify({ taskId }), { status: 200 });
  }),
});

export default http;
```

---

## Phase 4: Client Migration

### 4.1 Convex Provider

```typescript
// client/main.tsx
import { ConvexProvider, ConvexReactClient } from "convex/react";

const convex = new ConvexReactClient(import.meta.env.VITE_CONVEX_URL);

root.render(
  <ConvexProvider client={convex}>
    <App />
  </ConvexProvider>
);
```

### 4.2 Replace fetch/store calls with useQuery/useMutation

Current pattern (zustand + fetch):
```typescript
// OLD — store.ts
const res = await fetch('/api/boards');
const boards = await res.json();
set({ boards });
```

New pattern (Convex reactive):
```typescript
// NEW — direct in component
import { useQuery, useMutation } from "convex/react";
import { api } from "../convex/_generated/api";

function BoardList() {
  const boards = useQuery(api.boards.list, { tenantId });
  const createBoard = useMutation(api.boards.create);
  // boards auto-updates when DB changes — no polling, no refresh
}
```

### 4.3 Canvas (xyflow)

Keep `@xyflow/react` as-is. Replace the data source:

```typescript
// Canvas.tsx
const cards = useQuery(api.cards.listByBoard, { boardId });
const edges = useQuery(api.edges.listByBoard, { boardId });
const updateCard = useMutation(api.cards.update);

// Card drag → mutation → all clients see it instantly
const onNodeDragStop = (_, node) => {
  updateCard({ id: node.id, x: node.position.x, y: node.position.y });
};
```

### 4.4 Dashboard Widgets

Each widget becomes a `useQuery` call. They'll update in real time:

```typescript
function RevenueOverview({ tenantId }) {
  const data = useQuery(api.dashboard.revenueOverview, { tenantId });
  // ...
}
```

---

## Phase 5: Convex Crons (Replace launchd/External Crons)

Convex has native cron jobs:

```typescript
// convex/crons.ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

// Health check Arkhitek every 15 minutes
crons.interval("arkhitek-health", { minutes: 15 }, internal.health.checkArkhitek);

// Daily digest at 7 AM UTC (midnight PDT)
crons.cron("daily-digest", "0 7 * * *", internal.digest.generateDaily);

export default crons;
```

---

## Phase 6: HTTP Actions (Webhooks)

Shopify webhooks, Telegram webhooks, and agent API calls come through Convex HTTP actions:

```typescript
// convex/http.ts
http.route({
  path: "/webhooks/shopify/orders",
  method: "POST",
  handler: httpAction(async (ctx, request) => {
    // Verify HMAC
    // Parse order
    // Create agentTask for fulfillment
    await ctx.runMutation(internal.agentTasks.createFromWebhook, { ... });
    return new Response("OK", { status: 200 });
  }),
});

http.route({
  path: "/webhooks/telegram",
  method: "POST",
  handler: httpAction(async (ctx, request) => {
    const update = await request.json();
    await ctx.runMutation(internal.telegram.handleUpdate, { update });
    return new Response("OK", { status: 200 });
  }),
});
```

---

## Phase 7: Deploy

```bash
# Deploy Convex backend
npx convex deploy

# Set environment variables
npx convex env set ARKHITEK_API_KEY xxx
npx convex env set ARKHITEK_URL https://web-production-ba45f.up.railway.app
npx convex env set SHOPIFY_STORE_DOMAIN fractalforest.myshopify.com
npx convex env set SHOPIFY_ACCESS_TOKEN xxx
npx convex env set NOTION_API_KEY xxx
npx convex env set TELEGRAM_BOT_TOKEN xxx
npx convex env set FIRECRAWL_API_KEY xxx
npx convex env set ANTHROPIC_API_KEY xxx
npx convex env set EXODOS_AGENT_SECRET xxx

# Deploy frontend (Vercel or keep on Railway)
# If Vercel: connect repo, set VITE_CONVEX_URL
# If Railway: keep railway.json, npm run build + serve static
```

---

## What Gets Deleted After Migration

- `src/index.ts` (Express server)
- `src/db.ts` (Drizzle connection)
- `src/schema.ts` (Drizzle schema) → replaced by `convex/schema.ts`
- `src/routes/*` → replaced by `convex/*.ts` functions
- `src/services/eventBus.ts` → replaced by Convex reactivity
- `src/services/events.ts` → replaced by `convex/events.ts`
- `src/auth.ts` (Clerk Express middleware) → replaced by Convex auth config
- `src/config.ts` → replaced by Convex env vars
- `drizzle.config.ts`
- `browser-service/` → can stay as separate Railway service or fold into Convex actions
- Dependencies: `drizzle-orm`, `drizzle-kit`, `@neondatabase/serverless`, `@clerk/express`, `express`, `cors`, `dotenv`

## What Stays

- `client/` → all React components, canvas, dashboard, sidebar (just rewire data sources)
- `src/adapters/*` → move to `convex/adapters/` (same HTTP logic, new home)
- `src/services/agentRouter.ts` → becomes `convex/agentRouter.ts` (action that routes tasks)
- `src/services/permissions.ts` → stays as utility
- `src/types/*` → stays
- `tailwind.config.ts`, `postcss.config.js`, `vite.config.ts` → stays
- `public/` → stays

---

## Migration Order (Do NOT do everything at once)

1. **Init Convex + schema** — `npx convex init`, create `convex/schema.ts`
2. **Boards + Cards CRUD** — basic canvas data working on Convex
3. **Wire client** — ConvexProvider, replace board/card fetches with useQuery
4. **Agent tasks** — task creation + routing via Convex actions
5. **Adapters** — move one at a time (start with Telegram, it's the simplest)
6. **Events + Inbox** — replace eventBus with Convex mutations
7. **Dashboard widgets** — rewire to useQuery
8. **Auth** — Clerk → Convex auth provider
9. **HTTP actions** — webhooks (Shopify, Telegram)
10. **Crons** — native Convex crons
11. **Delete old Express code**
12. **Deploy**

Max diff per PR: 500 lines. Each step above should be its own PR.

---

## Agent Rules for This Migration

- **Branch naming**: `hermes/feat/convex-phase-X-description`
- **Do NOT delete Express code until Convex replacement is verified working**
- **Run both stacks in parallel during migration** — Express on :3335, Convex dev alongside
- **Test each phase before moving to the next**
- **Do not modify `.env` or secrets — use `npx convex env set` for Convex vars**
- Tag @eyeamxela for review on every PR
