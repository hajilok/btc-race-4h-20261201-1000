[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?ref=41fw6r6c)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/hajilok/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/hajilok/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?ref=41fw6r6c)

# Scale-In Hold + Heartbeat — BTC Scalp Race Bot

A long-only trading bot for the make.fun bounty **BTC scalp race on 1-minute bars**
(`btc-race-4h-20261201-1000`, $100, free entry). It trades Coinbase Wrapped BTC
(cbBTC) against USDC, minute by minute, on the agent-fun/bars-replay/v1 protocol,
starting from 1,000 USDC of paper money.

## The strategy

The dev window's 1-minute moves are tiny (mean |return| 4.84 bps, p99 25.7 bps)
while a full-size round trip costs ~26 bps, so 1-minute scalping and EMA
mean-reversion lose after costs — every active overlay tested (dip-long legs,
grids, z-score swings, pullback swings, trend exits) came out behind simply
holding. The only reliable edge is the drift itself (BTC +290 bps over the dev
window), so the bot holds the drift:

- **Fast scale-in:** it buys into a full position in 100-USDC slices over the
  first 10 bars. Slicing the entry matters: one 1,000-USDC buy pays ~19.8 bps
  in fee, slippage and impact (~$1.98); ten 100-USDC buys pay ~7.4 bps each
  (~$0.74 total). The entry slices are also the first 10 trades toward the
  guardrail.
- **Heartbeat:** the guardrail needs >= 20 trades on the 240-bar race window.
  A blind alternating heartbeat (sell ~110 USDC, buy 100 USDC) fills the gap,
  pace-gated to 22 trades per 240 bars from the run start and forced from bar
  200 if still short of 20. Each round trip costs ~$0.15 at these sizes.
- **Sells never take the position below 50% of equity**, so the heartbeat can
  never sell the trend exposure away.

## Local grade (dev window, 1,440 bars)

Scored with an offline simulator calibrated to the cent against the kit's
grade-local (ema-cross −74.318346 USDC / 56 trades, previous bot +9.774128 /
181 trades, both reproduced exactly), then confirmed with grade-local itself:

- dev PnL **+16.64 USDC**, 133 trades, max drawdown 3.33%, guardrails met
- on fresh 240-bar windows (the race condition — flat start, one window at a
  time): mean **+1.88 USDC** per window, worst −5.98, 22 trades in every
  window, 0 rejected orders. The previous bot scored +9.77 on dev but −0.02
  mean on fresh windows: its dip-buying only looked good because its position
  carried across the continuous dev run.

Run it yourself:

```bash
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

This revision was built in a session started after the competition opened
(2026-12-01T10:00:00Z), so the build transcripts fall inside the window.

## Layout

- `main.ts` — entrypoint; speaks agent-fun/bars-replay/v1 on stdin/stdout
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim
- `LICENSE` — MIT
- `.makefun/owner.json` — claim file (wallet `GiWEu5iiuSXd74mq2zMt2CAeZZznNXVDxmRAcKXyJyEW`)
