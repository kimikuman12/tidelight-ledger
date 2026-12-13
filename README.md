# tidelight-ledger

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/kimikuman12/tidelight-ledger/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/kimikuman12/tidelight-ledger/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

**TIDELIGHT LEDGER — the tide writes the map.** A complete fishing game where
every cast advances the tide clock one tide-hour, and species migrate between
depth zones as the tide phase changes. The best water, depth and bait change
every hour: read the tide chart, or catch only commons.

## Content

- 8 waters, from Embermere Lake (volcanic caldera) to Starfall Reservoir
  (meteor crater lake), each with its own sky, boss fish and species table
- 96 species (12 per water) across 5 rarities, migrating through 4 depth
  zones: Shallow, Midwater, Deep and Abyss
- 24 baits in 4 tiers, each favouring a depth; 12 rods with rising power
- 36 contracts (depth catches, daily earnings, new species, rare catches)
- 8 legendary boss fish, one per water, catchable only in their migrated
  depth with a top-tier bait
- 6 weathers that change bite rates, a 24-tide-hour chart, a species log,
  a day ledger, and a shop for baits and rods

## How to play

Open `game/index.html` in a desktop browser (no network needed), or serve it:

```sh
node serve.ts   # then open http://localhost:8080
```

- Click a water on the map to fish it
- Click a depth zone (or press 1–4) to cast; each cast advances the tide
- Hold Space / mouse to reel: gain line while keeping tension in the green,
  release when the fish surges or the line snaps
- B cycles bait, R cycles rod, Shift+B / Shift+R buys the next one
- M returns to the map, L opens the ledger (species log, contracts, shop)
- Progress saves in localStorage; a new day starts every 24 tide-hours

Screenshot screens: `game/index.html?screen=map|fish|catch|log`.

## Run the entrypoint

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes the
judge dossier with the vendored make.fun library.

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>
