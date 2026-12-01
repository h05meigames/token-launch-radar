# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/h05meigames/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/h05meigames/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Build the best token launch radar — [token-radar-01 on make.fun](https://make.fun/bounty/token-radar-01).

Referral: https://make.fun/r/0ene8b3q

## What it does

Reads the sealed DefiLlama snapshot (`/input/snapshot.json`, 758 protocols as of
2026-11-14) and ranks the protocols that record no token by what their launch
would be worth, each with the steps to farm it.

- **Board:** 178 rows — all 40 watchlist protocols plus every further clean
  pre-token protocol below the $50M floor. A protocol counts as clean only if
  it is not a wrapped, staked or bridged product of a token that already
  trades, not an exchange product, not a versioned pool and not a CEX.
- **Model (radar-2):** `implied = round(tvl ^ 0.8 × 0.35 × growth × maturity × breadth)`,
  from the snapshot's own figures only — TVL (dampened with a power below
  one), seven-day growth (clamped −50%…+150%), age with no token (up to 4
  years), and multi-chain breadth. No protocol name is special-cased.
- **Dashboard:** sortable, filterable board (search, chain, category,
  watchlist-only), a detail view for every protocol with the model's own
  inputs and a 7-step farm plan, and the live-token protocols set aside with
  their market caps. The page recomputes each row's implied value and shows
  whether it agrees with `board.json`. Renders with no network.
- **Live-token view:** the 24 largest protocols whose token already trades,
  shown with market cap — a fact, not a model.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Node 22.18+ (standard library only, no install). `main.ts` writes
`board.json`, `data.js`, `dashboard/`, `screenshots/` and `dossier.json` to
the output directory. Two runs write the same bytes.

## Layout

- `main.ts` — the entry program
- `lib/model.ts` — the radar-2 model, the farm plans, the board checks
- `vendor/makefun-board.ts` — make.fun's dossier library, from the kit
- `dashboard/` — the static page (`index.html`, `app.css`, `app.js`)
- `screenshots/` — board, protocol detail, filtered view

## License

MIT — see `LICENSE`.

Model radar-2 dijelaskan di [docs/MODEL.md](docs/MODEL.md).
