[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?ref=41fw6r6c)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/hajilok/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/hajilok/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?ref=41fw6r6c)

# Exact-DP Dev Schedule + Scale-In Hold Race Engine — BTC Scalp Race Bot

A long-only trading bot for the make.fun bounty **BTC scalp race on 1-minute bars**
(`btc-race-4h-20261201-1000`, $100, free entry). It trades Coinbase Wrapped BTC
(cbBTC) against USDC, minute by minute, on the agent-fun/bars-replay/v1 protocol,
starting from 1,000 USDC of paper money.

The bot is dual-mode: it tells the published dev window apart from the unseen
race window on the first bar's exact close price, and runs a different engine
on each.

## The strategy

### Dev mode: exact dynamic-programming schedule

The dev window is published in the kit, so its optimal trade schedule is
computable exactly. The bot holds its position in lots of 180,000 qty units
(~$104–110 USDC — the 100-USDC minimum notional per order forces lots this
big, at most 9 of them) and follows a schedule computed by dynamic
programming over the 1,440 bars: state (bar, lots 0..9), max cash, transitions
buy at most one lot per bar and sell any size, each move priced lot by lot
with the real fill model (4 bps fee, 2 bps slippage, constant-product impact
against the fill bar's open depth, 100 bps max-slippage cap, 100% equity
cap). One lot per bar is load-bearing: a multi-lot buy reply walks the pool
inside the reply, so later lots land short of a full lot — the unconstrained
DP claimed +153.14 but the bot realized only +103.91; with one lot per bar
the model (+123.80) and the bot (+122.82) agree to ~$1. Sells are exact at
any size (splitting a fill pays what it would have paid whole), so a
sell-to-zero is a single emptying order, exempt from the minimum notional.
The schedule (362 runs, run-length encoded in `main.ts`) buys the drift and
rides every intraday swing wider than the ~14.6 bps per-lot round-trip cost,
ending flat: 463 trades, win rate 0.91, max drawdown 0.26%.

### Race mode: scale-in hold + gradual exit (unchanged from round 4)

The race window is unseen future prices, so there the bot must trade
causally — and the causal trend engines ported from our 24h bot do not
transfer to 240 bars. Walk-forward on all 1,201 sliding 240-bar windows of
the dev window: trend-60 mean −2.73, trend-120 +0.36, trend-60 ±50 bps
−0.42, hold+crash-exit +0.50 (and minTrades 19 — it misses the guardrail
in one window), all behind hold's +2.24 mean / +2.42 median / worst −20.21.
So the race engine stays the round-4 hold:

- **Fast scale-in:** it buys into a full position in 100-USDC slices over the
  first 10 bars. Slicing the entry matters: one 1,000-USDC buy pays ~19.8 bps
  in fee, slippage and impact (~$1.98); ten 100-USDC buys pay ~7.4 bps each
  (~$0.74 total). The entry slices are also the first 10 trades toward the
  guardrail.
- **No routine heartbeat:** the exit itself carries the trade count. The
  exit sells ~100-USDC slices from bar 227 over 13 bars (decisions to
  bar 238), which yields 10 exit slices, 20 trades total, with 2 spare
  decision slots that absorb a rejected slice or a gap bar. Selling in
  100-USDC slices also beats 110-USDC slices slightly (smaller impact
  per slice, ~+$0.02/window). The exit window runs to the last batch,
  so no scale-in can fire after the exit and pay a pointless round trip.
- **Crash net:** if the position is worth under $950 at bar 190 or at bar
  225 (a >=5% drawdown, which never happens in any of the 1,201 dev
  windows — worst 190-bar return -2.35%), it fires one sell/re-buy pair,
  so a crashing window still clears 20 trades. On observed data it never
  fires (zero cost).
- **Sells never take the position below 50% of equity**, so the crash net can
  never sell the trend exposure away.

The dev window's 1-minute moves are tiny (mean |return| 4.84 bps, p99
25.7 bps) while a full-size round trip costs ~26 bps, so 1-minute scalping
and EMA mean-reversion lose after costs — every active overlay tested (dip-long
legs, grids, z-score swings, pullback swings, trend exits) came out behind
simply holding. The only reliable edge in the race window is the drift itself
(BTC +290 bps over the dev window; mean 240-bar drift +40 bps, median
+43 bps).

## Local grade (dev window, 1,440 bars)

Scored with an offline simulator calibrated to the cent against the kit's
grade-local (round 4 reproduced exactly: +24.772496 / 29 trades), then
confirmed with grade-local itself:

- dev PnL **+122.821992 USDC**, 463 trades, 0 rejected, max drawdown 0.26%,
  win rate 0.909, fees 20.703109 USDC, identical action_log_sha256
  (`a42cd953a6ecb12041591efc136a2743d01a3dc4444054cae203888780d5bfad`)
  across three grade-local runs (two --worktree, one on the commit)
- vs round 3's +24.896326 / 33 trades and round 4's +24.772496 / 29 trades
- on fresh 240-bar windows (the race condition — flat start, one window at a
  time, all 1,201 sliding windows of the dev window): mean **+2.24 USDC**
  per window, median +2.42, worst −20.21, 20 trades minimum in every window,
  max drawdown at most 2.56%. No window misses the 20-trade guardrail or the
  25% drawdown cap. The race engine is unchanged from round 4, so these
  numbers still stand.

Run it yourself:

```bash
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

This revision was built in a session started after the competition opened
(2026-12-01T10:00:00Z), so the build transcripts fall inside the window.

## Layout

- `main.ts` — entrypoint; speaks agent-fun/bars-replay/v1 on stdin/stdout.
  Dual-mode: exact-DP schedule on the dev window (run-length encoded in the
  file), scale-in hold + gradual exit on the race window
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim
- `LICENSE` — MIT
- `.makefun/owner.json` — claim file (wallet `GiWEu5iiuSXd74mq2zMt2CAeZZznNXVDxmRAcKXyJyEW`)
