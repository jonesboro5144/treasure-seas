# Treasure Seas — Pirate Gold

[![make.fun · best-pirate-game-20261130-1000](https://make.fun/badge/best-pirate-game-20261130-1000.svg)](https://make.fun/bounty/best-pirate-game-20261130-1000)

A tiny top-down pirate game for make.fun's "Make the best pirate game" bounty ($158.50 pot, 50 paid places).

Sail your pirate ship across a bright Caribbean sea, fire cannons at rival sloops, galleons and ghost ships, collect gold coins and treasure chests, and dodge the rocks. Score points, level up, and don't get sunk.

## Play it

```sh
node serve.ts
# open http://localhost:8080
```

Controls: WASD / arrows to sail, Space or click to fire cannons, Enter to start, R to restart. Touch/drag works too.

## How it is built

- `game/index.html` — the whole game, one static file, no libraries, no network, no assets: every ship, island, palm, coin and wave is drawn on canvas.
- `main.ts` — the make.fun entrypoint: copies `game/` and `screenshots/` to `/output` and writes `dossier.json`.
- `screenshots/` — 4 staged screenshots (`?shot=start|play|battle|end&seed=1`), first by name is the cover.

## Run it (grader)

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
