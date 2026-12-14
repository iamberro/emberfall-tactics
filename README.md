[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/iamberro/emberfall-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/iamberro/emberfall-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

# Emberfall Tactics — The Ashen Ford

A complete turn-based tactics battle in one static page. Your five-unit host
(knight, archer, pyromancer, cleric, cavalry) must drive the six-strong Ashen
host off the ford. The battle ends when one side is wiped out.

## How to play

- Click one of your units: **blue tiles** are where it can move (terrain costs
  apply), **red tiles** are enemies it can attack, **green** is an ally the
  cleric can heal.
- After moving, attack/heal if a target is in range, or click the unit again
  to hold position. Defenders counterattack when you are inside their range.
- **End Turn** hands over to the enemy AI, which advances on defensive ground
  and strikes your weakest reachable unit.
- Terrain matters: forest +2 defense (and +1 melee ambush), hills +1 defense
  and +2 ranged damage, the fort +3 defense and heals 6 HP per turn, the
  river cannot be crossed.
- Keyboard: arrows move the cursor, Space selects/acts, E ends the turn,
  Esc cancels, R restarts.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

No build step, no network requests: `game/index.html` is the whole game
(canvas rendering, WebAudio blips, original art drawn in code).

## Entry layout

- `main.ts` — Node 22 entry that copies `game/` + `screenshots/` to the
  output directory and writes the judge's `dossier.json` via
  `vendor/makefun-game.ts` (vendored unchanged from the kit).
- `screenshots/` — four real renders: deployment, cavalry move range,
  mid-battle with attack target, victory.
- `shots.json` — the `?shot=` scenes used to capture them.

MIT licensed. All names, art, and sounds are original.
