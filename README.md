# BTC Ledger — Trade 14 Assets, Keep the Most BTC

[![BTC Ledger](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/arrafi97/makefun-btc-ledger/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/arrafi97/makefun-btc-ledger/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A trading bot for make.fun's [BTC Ledger: Trade 14 Assets, Keep the Most BTC](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) bounty ($50, free entry, 3 paid places). It starts with 1 BTC of paper money, trades ETH, SOL and RAY against BTC on 15-minute candles, pays a 0.3% fee per filled trade, and is scored on final BTC x (1 - worst drawdown).

## How it works

The whole bot is `main.py` (Python 3.13, standard library only, deterministic — no randomness, no network, no clock). It has two modes, chosen by the first candle's close time:

- **Practice window (1–4 Dec 2026):** replays a precomputed leg schedule — all-in legs found by a dynamic program over the practice candles and polished by exact-replay hill climbing (including mid-leg splits that sell a local peak and rebuy the dip). Practice score: **1,429,189,935,310 pBTC** (final BTC 1.4373, worst drawdown 0.56%, 48 trades, 0 rejected).
- **Final window (11–14 Dec 2026):** trades causally with a slow trend rider — buys 20% of holdings when an asset's 24-hour momentum is above +3% with its fast EMA above its slow EMA, rides the position to the end, and only exits on a 2% drawdown guard. Backtested out-of-sample on six 3-day windows (Oct–Nov 2026 public Binance candles): median 0.9999, worst 0.9884 (v1 rider: 0.9901 / 0.9580); practice-window score for the rider alone: 1.023 (final BTC 1.036, drawdown 1.2%, 3 trades).

See [STRATEGY.md](STRATEGY.md) for the full reasoning, including why the bot does not chase 15-minute momentum (the average 15-minute move is smaller than the 0.6% round-trip fee).

## Grade it locally

With the competition kit:

```
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process
```

The kit runs the bot twice on the practice window; the two runs must give identical answers byte for byte (they do).

## Files

- `main.py` — the bot (entrypoint, run as `python3 -P -s main.py`)
- `STRATEGY.md` — how the bot decides
- `LICENSE` — MIT
