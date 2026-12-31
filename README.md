# Piggy Days

A prototype of a household app for two people, in Chinese and English. Completing everyday tasks earns coins for a shared fund. The app also has a dinner planner and a small farm game.

The project is on hold. The code is kept as a working example and is not under active development.

## What it does

- **Tasks.** Create a task, assign it, and complete it with an optional note, place, cost or photo link.
- **Shared fund.** Each completed task adds one coin record. The fund, recent rewards and leaderboards are all calculated from those records.
- **Dinner planner.** Suggests dishes from sample ingredients.
- **Farm.** A small game with planting and animals.

Tasks and the fund use the database. The dinner planner and the farm are local prototypes with sample data.

| Route                      | Page                                       |
| -------------------------- | ------------------------------------------ |
| `/today`                   | Overview of tasks, fund and rewards        |
| `/tasks` and `/tasks/[id]` | Task list and task details                 |
| `/fund`                    | Shared fund, coin history and leaderboards |
| `/kitchen`                 | Dinner planner                             |
| `/farm`                    | Farm game                                  |
| `/settings`                | Language and current user                  |

## Run locally

You need Node.js 22 or later, pnpm 10.24.0 and Docker.

```bash
corepack enable
corepack prepare pnpm@10.24.0 --activate
pnpm install
docker compose up -d postgres
pnpm db:generate
export DATABASE_URL="postgresql://piggy_days:piggy_days@localhost:5432/piggy_days?schema=public"
pnpm --filter @piggy-days/database exec prisma db push --schema prisma/schema.prisma
pnpm dev
```

The database login is a local default from [docker-compose.yml](docker-compose.yml). See [.env.example](.env.example) for the other settings. Run `pnpm check` for lint, formatting, types, tests and a build.

## Repository

| Folder              | Contents                                                  |
| ------------------- | --------------------------------------------------------- |
| `apps/web`          | Next.js web app with Panda CSS                            |
| `apps/api`          | Express API                                               |
| `apps/scraper`      | Placeholder for retailer data, not implemented            |
| `packages/core`     | Shared types and rules for tasks, coins, farm and kitchen |
| `packages/database` | Prisma schema and client                                  |
| `packages/ui`       | Shared colours and accents                                |

[Architecture](docs/ARCHITECTURE.md) · [Data model](docs/DATA_MODEL.md) · [API](docs/API_CONTRACT.md) · [Technology](docs/TECH_STACK.md)
