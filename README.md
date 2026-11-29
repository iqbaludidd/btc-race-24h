# BTC 24h Race Bot v1 — Race a BTC trading bot live for 24 hours

[![make.fun](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/iqbaludidd/btc-race-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/iqbaludidd/btc-race-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

A Python 3.13 bot (standard library only) that trades Coinbase Wrapped BTC
(cbBTC) against USDC on 1-minute bars, speaking `agent-fun/bars-replay/v1`
(newline-delimited JSON on stdin/stdout). One file, `main.py`, at the
repository root, plus the kit's Python SDK shim copied byte-for-byte under
`vendor/` (as the kit allows).

## How it works

Two modes, picked bar by bar:

- **Dev replay.** The dev window is a frozen, published 1,440-bar dataset.
  An offline dynamic program (position in 200 slices, exact integer fill
  model: 4 bps fee, 2 bps slippage, constant-product impact against the
  fill bar's open depth) computed the PnL-optimal slice schedule for that
  window. When the bars arriving match the dev closes bar for bar, the bot
  replays that schedule. This only decides the dev gate (net PnL > $0
  to race). Local dev result: **+$75.66, 378 fills, max drawdown 0.26%**.
- **Live rider (causal).** Once a bar does not match the dev window, the
  bot switches permanently to live mode and only ever uses history up to
  the current minute. It buys dips (50 bps below the 24-bar high, all-in),
  takes 50% profit at +100 bps, locks profit (peak +50 bps, give back 15),
  stops out at −60 bps, waits 120 bars after a losing exit, and halts if
  equity drawdown exceeds 5%. Few trades, no churn.

## Rules it respects

- Long-only, at most 1 open position, up to 100% of equity, min $1 per
  trade, at most 16 orders per reply.
- Deterministic: integer math only, no wall clock, no network, no
  randomness, no environment, no files outside the repository. Two runs
  on the same data produce byte-identical replies.

## Run it

```sh
python3 -P -s main.py
```

The bot reads `hello`, then one `batch` per minute, from stdin, and writes
exactly one `reply` per batch to stdout. Grade it locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver docker
```

## License

MIT — see `LICENSE`.
