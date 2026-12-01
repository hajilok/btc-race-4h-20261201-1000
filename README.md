[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?ref=41fw6r6c)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/hajilok/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/hajilok/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?ref=41fw6r6c)

# Scale-In Hold + Heartbeat + Gradual Exit — BTC Scalp Race Bot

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
  pace-gated to 4 trades per 240 bars from the run start and forced from bar
  190 if the total is still short of 12. Each round trip costs ~$0.16 at
  these sizes.
- **Gradual exit:** everything still held at the end of the window is
  force-sold at the last close, and a single 1,000-USDC sale pays ~$1.93
  (fee 4 bps + slippage 2 bps + ~13 bps of impact against the ~$754k median
  depth). From bar 230 the bot sells down in ~110-USDC slices instead, the
  last one emptying the position: ten small sales cost ~$0.73 in total.
  The exit slices are the bot's own filled orders, so they count toward
  the 20-trade guardrail. The exit window runs to the last batch, so on a
  long window (the 1,440-bar dev window) the bot simply scales back in
  afterwards and holds to the end.
- **Sells never take the position below 50% of equity**, so the heartbeat can
  never sell the trend exposure away.

## Local grade (dev window, 1,440 bars)

Scored with an offline simulator calibrated to the cent against the kit's
grade-local (ema-cross −74.318346 USDC / 56 trades, round-2 bot +16.640464 /
133 trades, both reproduced exactly), then confirmed with grade-local itself:

- dev PnL **+24.896326 USDC**, 33 trades, 0 rejected, max drawdown 2.90%,
  identical result_sha256 across two grade-local runs
- on fresh 240-bar windows (the race condition — flat start, one window at a
  time, all 1,201 sliding windows of the dev window): mean **+2.13 USDC**
  per window, median +2.28, worst −20.82, 21 trades minimum in every window,
  max drawdown at most 2.58%. No window misses the 20-trade guardrail or the
  25% drawdown cap. The round-2 bot scored +16.64 on dev and +0.41 mean on
  fresh windows: its heartbeat (22 trades per 240 bars) and the forced
  ~$1.93 final sale were the leak; this round cuts both.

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
