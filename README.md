# Piggy Days

Piggy Days is a preserved prototype of a private bilingual PWA for two people. It includes a daily task and reward loop, a dinner planner, and a small farm prototype.

## Project Status

The original all-in-one roadmap is paused. The code here remains a runnable prototype. The plan for future work has two independent parts.

- **Household tool:** decide what to cook and keep a shared shopping list. Start with a real household shopping cycle using the existing tools.
- **Standalone farm game:** revisit the farm as a small playable project with its own progression and saves.

The latest product decision was recorded on 2026-11-21. Read [Product Direction](docs/PRODUCT_DIRECTION.md) before resuming either project.

## Current App Routes

Piggy Days uses one `apps/web` PWA, not multiple apps.

```txt
/             -> redirect to /today
/today        -> daily home with real task, fund, leaderboard, and reward snapshots
/tasks        -> create/list simple tasks
/tasks/[id]   -> task detail and simple task completion
/fund         -> Piggy Fund, coin ledger, weekly leaderboard, all-time leaderboard
/farm         -> local farm game prototype
/kitchen      -> local dinner planning prototype
/settings     -> language and current user
```

## Monorepo

- `apps/web`: Next.js PWA frontend with PandaCSS.
- `apps/api`: Express API.
- `apps/scraper`: future scheduled retailer data worker.
- `packages/core`: shared domain types, constants, CoinEvent/Fund/leaderboard rules, farm helpers, and kitchen recommendation logic.
- `packages/database`: Prisma schema and database client.
- `packages/ui`: shared UI tokens/components for the web app.

## Engineering Docs

- `docs/PRODUCT_DIRECTION.md`: current decisions and how to resume either project.
- `docs/PRODUCT_BRIEF.md` and `docs/MVP_PLAN.md`: original product brief and rollout plan.
- `docs/TODO.md`: preserved implementation backlog and restart pointers.
- `docs/ARCHITECTURE.md`: routes, boundaries, request flow, and pagination strategy.
- `docs/DATA_MODEL.md`: current Prisma model intent and next schema changes.
- `docs/API_CONTRACT.md`: protected routes, active endpoints, planned endpoints, and response shapes.
- `docs/TECH_STACK.md`: frontend, backend, i18n, database, testing, and deployment choices.
- `docs/DEPLOYMENT_PLAN.md`: AWS deployment runbook, phases, security boundary, and checklist.
- `docs/UX_TESTING_GUIDE.md`: small-slice iteration rules and wife-testing prompts.
- `docs/PIGGY_FARM_GAME_DESIGN.md`: original integrated farm design for reference.
- `docs/AGENT_GUIDE.md`: collaboration rules for future agents.

## Local Setup

```bash
corepack enable
corepack prepare pnpm@10.24.0 --activate
pnpm install
docker compose up -d postgres
pnpm db:generate
DATABASE_URL="postgresql://piggy_days:piggy_days@localhost:5432/piggy_days?schema=public" pnpm --filter @piggy-days/database exec prisma db push --schema prisma/schema.prisma
pnpm dev
```

Useful commands:

```bash
pnpm dev:web
pnpm dev:api
pnpm dev:scraper
pnpm typecheck
pnpm test
pnpm build
pnpm check
```

## Implemented Task Loop

The prototype's local task loop works as follows:

- Pick current user in `/settings`.
- Create a simple task in `/tasks`.
- Complete it in `/tasks/[id]` with optional note, place, cost, and photo URL.
- Write one immutable `CoinEvent`.
- Derive Piggy Fund, recent rewards, weekly leaderboard, and all-time leaderboard from `CoinEvent`.
- Show the real task/fund/leaderboard state on `/today` and `/fund`.

When a project resumes, use [the testing guide](docs/UX_TESTING_GUIDE.md) to verify one realistic scenario before expanding scope.
