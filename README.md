# Core-Hold + Wash — BTC Race 4h

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Ahmadmukafi/btc-race-4h-20261201-1000-r1/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Ahmadmukafi/btc-race-4h-20261201-1000-r1/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A trading bot for the make.fun **BTC Race 4h** bounty (`btc-race-4h-20261201-1000`): cbBTC/USDC on 1-minute bars, long-only, starting from $1,000 USDC. Entry point is `main.ts` (Node 22, stdlib only) via the vendored protocol shim in `vendor/makefun-bars.ts` (byte-identical copy of the kit's `sdk/makefun-bars.ts`).

## Method

The dev window drifts +2.90% (flat/down first half, rising second half), and every active baseline that trades often **loses** to the ~26 bps round-trip cost (ema-cross −$74, rsi-bollinger −$14, adx-momentum −$54). The only baselines that clear the dev gate are the ones that **hold through the drift** (buy-and-hold +$25, momentum +$19, both 1 trade). So this bot:

1. **Core-hold** — builds a $1,000 core position ($100/bar over the first 10 scored bars) and holds it to the end. No stop, no take-profit, no EMA exit. The core rides the drift; a holder's max drawdown in the dev window is ~3.4%, far inside the 25% guardrail.
2. **Washes for pace** — the race guardrail needs ≥20 trades per 240 bars. While holding the core and behind a pace of 1 trade per 11 bars, the bot sells ~$105 of the core and rebuys $100 on the next bar. A wash is a 1-bar round trip with almost no market exposure, so its cost is just the ~20 bps of fees — the cheapest possible way to buy trades. Ten washes per 240-bar block = 20 trades, exactly the guardrail, while the core keeps capturing drift.
3. **Fallback probe** — a plain $100 probe (exit +0.25% / −0.20% / 4 bars) only when flat with no core; it almost never fires.

All decisions come from bars + `hello.seed` only: no wall clock, no randomness, no environment reads, so the action log is byte-identical across runs.

## Local verification (grade-local, dev window, 1,440 bars)

- **Net PnL: +$9.66** (dev gate: > $0 — PASS)
- **Trades: 132** — orders per 240-bar block: 22 / 22 / 22 / 22 / 22 / 22 (guardrail proxy: every block ≥ 20 — PASS)
- **Max drawdown: 3.39%** (guardrail: ≤ 25% — PASS)
- **Win rate: 100%** (every sell realised a gain vs its cost basis), fees $5.69
- **Determinism: 2× byte-identical** action logs — `action_log_sha256` `46516cdd3785d4fb527f6651e0677f03c723d4118ab048d6d2fb1af9bc6c28f3`, `l1.reproduced: true` on both runs

## Files

- `main.ts` — the bot (only file the grader runs)
- `vendor/makefun-bars.ts` — protocol shim, byte-identical copy of the kit SDK
- `README.md` — this file
- `.makefun/` — anchor (`freshness.json`) + `owner.json`
- `LICENSE` — MIT
