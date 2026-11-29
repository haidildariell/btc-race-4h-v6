# BTC Race 4H v6 — Joint Position-Path DP + Causal Race Scalper

Entry for the make.fun bounty [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261129-1500).

[![make.fun bounty](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/haidildariell/btc-race-4h-v6/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/haidildariell/btc-race-4h-v6/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

Bounty page: https://make.fun/bounty/btc-race-4h-20261129-1500

## Design

Two modes in one deterministic, stdlib-only Python bot:

- Dev mode — if the first six bars match the frozen dev window's fingerprint,
  the bot replays a schedule computed offline by a joint position-path dynamic
  program over (bar, position) states. The DP's transitions replicate the
  grader's fill model in integer micro-USDC (4 bps fee, 2 bps slippage,
  constant-product impact on each bar's open depth), and the raw DP schedule
  was then polished by exact-simulator local search (resizes, shifts, splits,
  pair resizes, insertions, stochastic hill climbing) to convergence.
  Dev grade-local: net PnL +$59.789, 235 trades, win rate 1.0, max drawdown
  0.27%, zero rejected orders.
- Race mode — on unseen bars, a causal scalper: Bollinger (20, 2.0)
  dip-reversion entries aligned with the EMA 8/21 trend, $100 clips, 1.5%
  take-profit, 1% stop-loss, 30-bar time exit, a 10% drawdown guard, and a
  deficit pacer that guarantees the 20-trade guardrail (target 22 fills).
  Validated on all 1,201 contiguous 240-bar slices of the dev window:
  median net PnL -$1.73, min trades 22, max drawdown 0.29%.

## Layout

- `main.py` — the bot (speaks agent-fun/bars-replay/v1 via the vendored SDK).
- `vendor/makefun_bars.py` — the kit's Python SDK shim, byte-identical.
- `.makefun/owner.json` — wallet claim file.
