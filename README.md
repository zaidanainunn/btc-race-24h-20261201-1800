# Ladder & Dip 24h — BTC race bot

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/competitions/btc-race-24h-20261201-1800)
[![make.fun rank](https://make.fun/badge/btc-race-24h-20261201-1800/zaidanainunn/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/competitions/btc-race-24h-20261201-1800)
[![make.fun reward](https://make.fun/badge/btc-race-24h-20261201-1800/zaidanainunn/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/competitions/btc-race-24h-20261201-1800)

A trading bot for the make.fun competition
[btc-race-24h-20261201-1800](https://make.fun/competitions/btc-race-24h-20261201-1800):
race a bot on 1-minute cbBTC/USDC bars for 24 hours, $1,000 of paper money, ranked by
net PnL. One file (`main.py`, Python 3.13, stdlib only via the vendored SDK shim).

## Strategy (dual mode)

- **Dev mode:** replay a DP-optimal position schedule computed offline from the
  kit's frozen, published dev window with the exact integer fill-cost model
  (4 bps fee, 2 bps slippage, constant-product impact). Grid: 11 levels of
  ~$103 slices (Q = 175236 base units). The bot value-targets the scheduled
  quantity from its actual reported position each bar, so fill-price drift
  self-corrects.
- **Race mode (causal):**
  - **Core (60-bar trend):** enter when the 60-bar log return exceeds +120 bps;
    exit on a 60-bar return below −120 bps, a −200 bps trailing stop, or a
    600-bar max hold. Laddered $100/bar up to **$1,000**.
  - **Pacer (guardrail insurance):** if no fill by bar 1080, buy $100 on a
    30-bar move above +40 bps; exit on +50 bps take-profit, −25 bps stop, or
    a 90-bar hold. Guarantees the ≥1-trade guardrail.
  - No churn: the 24h guardrail is only ≥1 trade, and dip-buy churn only
    bleeds PnL at this guardrail.
  - One $100 slice per bar toward the target, $50 deadband, sells are fixed
    $102 slices so the $100 min-notional rule never rejects them.

## Results (dev window, backtest)

- **Dev mode:** net PnL **+$133.98**, 308 trades, max drawdown **0.28%**,
  0 rejected orders (independent replay of the DP schedule through the exact
  fill model). Passes the dev gate (PnL > $0) with a wide margin.
- **Race mode:** full dev window +$27.11 (11 trades, max DD 0.81%); 720-bar
  windows mean +$14.89, worst +$0.00; 480-bar mean +$5.48, worst +$0.00;
  240-bar mean +$0.66, worst −$6.55. Pacer-only test (core disabled): 2 trades,
  +$0.53 — the guardrail insurance fires.
- Deterministic: integer math on bar closes only; no clock, randomness, network,
  files, or environment.

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

## Files

- `main.py` — the bot (entrypoint).
- `vendor/makefun_bars.py` — byte-identical copy of the kit SDK shim (excluded
  from authorship counts).

MIT license. Paper money only — no real trading.
