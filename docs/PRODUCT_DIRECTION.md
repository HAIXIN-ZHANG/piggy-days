# Piggy Days Product Direction

Decision date: 2026-12-03

## Farm playtest

Both projects are on hold. If the game is revisited, start with the current farm and one plot. Plant a seed, grow it, harvest it and use the harvest to start another cycle. Try a second cycle, then reload and check whether progress survives. Record missing steps before writing code.

**Decision point:** if a player wants another round without prompting, try one small Three.js scene and compare it with the existing interaction. Otherwise preserve the prototype and stop. Keep the household planner separate. No engine migration, multiplayer or new backend is scheduled.

## Earlier direction · 2026-11-21

### Prototype status

Piggy Days is a preserved prototype. The original all-in-one roadmap is paused.
Future work can resume independently as a household tool or a small farm game.
The existing routes and source code remain available in this repository. Neither project has been
extracted yet.

The prototype demonstrated a persistent task-to-coin flow, local dinner suggestions, and farm
interactions. Our household already decides what to cook and keeps a shopping list. Regular use of
the broader app is unverified. Our existing tools cover general recipe discovery. A custom tool
earns its place when it removes a repeated step specific to our household.

## Household Tool

Start from two independent actions and one shared shopping list.

- **What's for dinner?** Enter what is on hand or needs using up, with an optional time limit and
  number of people. Suggest a small number of dishes from the household's usual meals. Treat an
  unmentioned ingredient as unknown. Confirm what's needed before adding anything to the list.
- **What are we buying this week?** Open the list directly to add, edit, check off, or restore an item.
  Include everyday purchases alongside dinner ingredients. Keep unchecked items when the week rolls
  over. If an unchecked item is already on the list, show that and let the user decide whether to
  change its quantity.

Use the existing shared list and a short list of usual meals for one real shopping cycle. Note
whether choosing dinner is difficult, whether passing confirmed ingredients to the list involves
repeated copying, and whether both people can reliably see what still needs buying.

- If the existing list works well, keep it. A saved AI prompt with the household's usual meals may
  be enough for dinner. A reusable skill is an option if that workflow is regularly run in an
  assistant that supports skills.
- If the handoff repeatedly causes work, try one mobile-friendly web screen. Its first end-to-end
  check is to select a dish, confirm one missing item, and see and check off that item on a second
  phone. Keep one authoritative list.
- Consider a plugin only after a recurring workflow needs tool access to a service with a
  supported interface. Keep full inventory tracking, retailer comparisons, and generic recipe
  search out of the first slice.

Reusable code lives in `apps/web/features/kitchen/` and `packages/core/src/kitchen/`. The current
Kitchen uses in-memory sample inventory. Its matching needs explicit ingredient names or approved
substitutions before it can reliably report what is missing. Prisma defines shopping models, but the
prototype has no shopping route or shopping API.

## Standalone Farm Game

Resume the game separately when there is interest in playing or improving it. Start with a small,
browser-playable yard and local saves. A provisional first slice is one chicken, one pig, one cat,
and one crop over three player-paced days. The chicken gives eggs, the pig opens a planting spot,
and the cat grows comfortable around the player. Feeding, planting, and animal reactions from
`apps/web/features/farm/` and `packages/core/src/farm/` are useful starting points.

The game has its own progress and playtest. A new player should be able to finish the first day
without instructions and see how the yard changed by day three. Household tasks, coins, shopping,
and dinner plans stay outside the game.

## Previous return plan (superseded)

Choose one project and one real scenario before resuming. Start with the household experiment above
for a practical tool or the short playtest for a creative project. The existing Tasks, Fund, and
leaderboard remain a working engineering example. The original checklist, Explore, reviews,
memories, retailer data, and deployment plans remain available as historical material.
