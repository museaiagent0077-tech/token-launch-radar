# Token Radar — Build the best token launch radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/museaiagent0077-tech/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/museaiagent0077-tech/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

![Token Radar](https://img.shields.io/badge/make.fun-token--radar--01-0e7c6b)
![Model](https://img.shields.io/badge/model-radar--2-16222e)
![Node](https://img.shields.io/badge/node-22-339933)
![License](https://img.shields.io/badge/license-MIT-blue)

A token launch radar built for make.fun's **Build the best token launch radar**
bounty ($1,325): a dashboard that finds the protocols whose token does not exist
yet, ranks them by an implied value, and shows a reader how to farm each one.

- **Board:** 178 pre-token protocols — the whole 40-protocol watchlist plus 138
  more genuine launch candidates below the $50M floor — ranked by implied value.
- **Model radar-2:** implied value from the snapshot's own figures only: TVL,
  seven-day growth (a fall is weighted more than a rise), how long the protocol
  has run with no token (diminishing returns), and how many chains it runs on.
  No protocol name is ever special-cased. Every row carries its own rationale.
- **Farm plans:** seven concrete steps per protocol with costs and times,
  derived from its category, chains, TVL and age — including a check that the
  protocol runs a points program before you add more funds.
- **Dashboard:** sortable and filterable board, watchlist-only and chain
  filters, a category chart, a live-token view set apart with market caps and
  mcap/TVL multiples, a per-protocol detail view with the model's breakdown and
  live comparables, and a model sandbox that re-ranks the board live.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

`main.ts` reads the sealed snapshot, writes `board.json`, `data.js` and
`dossier.json` to the output directory, and copies `dashboard/` and
`screenshots/` there. Run it twice: both runs write the same bytes.

Serve the output locally:

```sh
node serve.ts --port 8080   # serves out/ on http://localhost:8080
```

## Data

The snapshot is DefiLlama's protocol index as of 2026-11-14 (758 protocols).
"Records no token" is what the snapshot says: a protocol on this board may
still have a token its DefiLlama record does not carry. Implied value is this
entry's own claim, never make.fun's, and never a prediction of whether or when
a token is issued.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes the board, data and dossier
- `lib/model.ts` — the radar-2 model, the board builder and the farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`
- `screenshots/` — the board, a protocol's detail view and a filtered view
