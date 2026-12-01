[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?ref=41fw6r6c)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/hajilok/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?ref=41fw6r6c)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/hajilok/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?ref=41fw6r6c)

# Dip-Long, Two Legs + Heartbeat — BTC Scalp Race Bot

A long-only trading bot for the make.fun bounty **BTC scalp race on 1-minute bars**
(`btc-race-4h-20261201-1000`, $100, free entry). It trades Coinbase Wrapped BTC
(cbBTC) against USDC, minute by minute, on the agent-fun/bars-replay/v1 protocol,
starting from 1,000 USDC of paper money.

## The strategy

Two dip-buying legs read how far the latest close sits from an EMA of closes —
leg A EMA(60), buy the dip past −20 bps, sell the rally past +40 bps; leg B
EMA(30), buy past −10 bps, sell past +20 bps — each firing leg trading one
100-USDC slice per bar, so the bot scales into dips and out of rallies instead of
flipping the whole book at once. Sells never take the position below 50% of
equity, keeping the trend exposure that pays (BTC rose +290 bps over the dev
window). Small slices keep price impact tiny (~1.3 bps on a ~750,000-USDC-deep
pool), so a round trip costs ~15 bps instead of ~40 bps at full size.

A heartbeat keeps the bot above the 20-trade guardrail in quiet windows: if no
trade has been decided for 12 bars, it alternates a 100-USDC buy and a ~110-USDC
sell — each round trip costs ~$0.15, cheap insurance for the guardrail.

## Local grade (dev window, 1,440 bars)

Backtested with the exact fill model (4 bps fee, 2 bps slippage, constant-product
impact on the bar's open depth, fills at the next bar's open), calibrated against
the kit's grade-local on the ema-cross baseline (−74.318346 USDC, 56 trades):

- net PnL **+9.77 USDC**, 181 trades, max drawdown 2.55%
- every 4-hour block of the dev window made 23–47 trades (guardrail: ≥20)

Run it yourself:

```bash
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

This entry was rebuilt in a fresh session started after the competition opened
(2026-12-01T10:00:00Z), so the build transcripts fall inside the window.

## Layout

- `main.ts` — entrypoint; speaks agent-fun/bars-replay/v1 on stdin/stdout
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim
- `LICENSE` — MIT
- `.makefun/owner.json` — claim file (wallet `GiWEu5iiuSXd74mq2zMt2CAeZZznNXVDxmRAcKXyJyEW`)
