# THE ROOM LIES — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/aithhg/the-room-lies/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/aithhg/the-room-lies/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Every difference you find, the room secretly changes another.**
A spot-the-difference game for the make.fun
[best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
bounty. Two near-identical rooms side by side — but this room fights
back: catch a lie and a brand-new difference spawns somewhere else.
Catch **12 lies** to expose the room before your combo dies.

## The scale

- **12 rooms** — Sunny Parlour, Midnight Library, Cat Café, Wizard
  Kitchen, Pirate Cabin, Robot Nursery, Vampire Ballroom, Undersea
  Salon, Haunted Greenhouse, Candy Workshop, Astronaut Lounge,
  Dragon Treasury.
- **60 anomalies** — 12 rooms × **5 lie types**: vanished, changed
  colour, moved, appeared from nowhere, mirrored.
- **3 difficulties** (Cozy / Sneaky / Haunted), seeded rooms,
  combo meter, timer with wrong-click penalties, hints, score, and
  a persistent **Anomaly Codex** collection page (0/60).

## Play

Open `game/index.html` in a desktop browser. No build step, no
network requests, everything offline.

- **Click a difference** in either picture — green rings mark finds,
  the counter shows how many remain and how many lies are still
  waiting to spawn.
- **Wrong click** — +5s penalty, combo lost.
- **Hint (H)** — dashed circle, −50 points. **Next room (N)**.

## Layout

- `game/index.html` — the whole game, one static file.
- `screenshots/` — opening, mid-hunt with markers, codex, victory.
- `main.ts` — hand-in program: copies `game/` and `screenshots/`
  to the output directory and writes `dossier.json` via the kit's
  `vendor/makefun-game.ts`.
- `LICENSE` — MIT.
