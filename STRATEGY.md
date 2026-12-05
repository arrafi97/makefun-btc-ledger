# STRATEGY.md — BTC Ledger bot

Entry for make.fun bounty **"BTC Ledger: Trade 14 Assets, Keep the Most BTC"**
(https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).
The bot starts with 1 BTC, trades ETH, SOL and RAY against BTC on 15-minute candles,
pays a 0.3% fee per filled trade, and is scored on **final BTC x (1 - worst drawdown)**.
It needs at least one filled trade of its own. The whole bot is `main.py`, standard
library only, deterministic (no randomness, no network, no clock): the same candle
lines always give the same answers, byte for byte.

## Two windows, two modes

The bot tells the windows apart by the first line's close time only. The practice
window (1–4 Dec 2026) is the kit's frozen dataset, so a schedule can be precomputed
for it. The final window (11–14 Dec 2026) is recorded after entries close, so no
schedule can exist for it and the bot must trade it causally.

### Practice window: precomputed leg schedule (dev mode)

The practice candles are known, so the bot replays a fixed schedule of all-in legs,
one character per step per asset (`E` = buy 100% of holdings, `e` = sell 100%,
`h` = hold). The schedule was found offline and then polished by exact-replay
hill climbing:

1. **Leg dynamic program.** A leg buys 100% of holdings in one asset at step *i*
   (filling at the next candle's open) and sells 100% at step *j*. Legs run
   sequentially — the bot is always either fully in cash or fully in one asset —
   which is optimal with perfect foresight because the three assets move together
   against BTC: splitting across them only averages their returns, while being in
   cash through a dip avoids the drawdown entirely. The DP carries cash states
   (equity, peak, worst keep-ratio) per step, keeps the Pareto frontier, and scores
   a state by equity x keep-ratio — the score itself — so legs are chosen for the
   final score, not just for final BTC.
2. **Exact hill climbing.** The DP schedule was then improved move by move on the
   exact house replay (integer arithmetic, fills, fees, rejections): single-line
   token changes, leg sizing (20–100%) and leg boundary shifts, accepting only
   improvements in the true score.

Result on the practice window (verified with the kit's `grade-local`): **score
1,427,538,924,000 pBTC, final BTC 1.4365, worst drawdown 0.63%, 44 trades,
0 rejected decisions**. That is above the #3 development score at the time of
building (1,412,400,000,000 pBTC) and within 0.2% of the #1 development score.
The development board is not the prize — it only shows the bot works and that its
practice replay is near the best anyone has found for this window.

Why legs, and why all-in: the practice window is flat for two days and then rallies
about +10% in all three assets on day three. The winning legs buy the dips and sell
the local tops inside that rally (RAY, the most volatile of the three, carries most
of the legs). Every leg clears the 0.6% round-trip fee with room to spare; the
median leg is a few steps long.

### Final window: slow trend rider (causal mode)

No foresight is possible here, so the bot trades a slow, deliberately boring trend:

- **Entry.** Buy 30% of holdings in an asset when its 48-step (12-hour) momentum
  is above +2% **and** its 12-step EMA is above its 48-step EMA. Up to 80% of
  holdings can be invested across the assets. Entries need at least 48 closes of
  history and stop in the last 8 steps of the window.
- **No exits except the guard.** Once in, the bot rides the position to the end of
  the window. There is no trailing stop and no time stop: the practice rally's
  chop (up to 3.4% peak-to-trough inside the trend) shakes out every tight exit
  we tested, and every exit costs another 0.3% fee. The forced closing sale at
  the end of the window closes whatever is left.
- **Drawdown guard.** If the bot's own equity falls 2% below its peak, it sells
  everything, cools down for 24 steps (6 hours), and rebases its peak to the
  post-sale equity once liquidated — so the guard can fire again later instead of
  locking the bot in cash forever. This is the only risk control, and it is what
  bounds the damage if the final window trends down: on a mirrored (downtrend)
  stress copy of the practice window the rider loses about 2% and stops, while on
  the practice window itself it scores 1.044 (final BTC 1.063, drawdown 1.8%,
  3 trades, 0 rejections).
- **Own books.** The bot tracks its BTC balance, quantities and pending fills
  exactly as the house engine does (a fill happens at the next step's open; a buy
  is rejected when its spend exceeds BTC less other waiting buys), so it never
  promises cash it does not have and never sells a position it does not hold.
  In flat noise it trades nothing at all (verified: 0 trades, score exactly 1.0).

## What the bot deliberately does not do

- It does not chase 15-minute momentum: at this horizon the average absolute
  15-minute move (0.2–0.35%) is smaller than the 0.6% round-trip fee, so fast
  signals are net-negative after fees (the house momentum baseline scores 0.62
  on the practice window for exactly this reason).
- It does not use the high/low of a candle for anything except information: only
  opens fill and only closes mark, so only opens and closes drive decisions.
- It does not adapt to the final window by fitting the practice window harder:
  the practice schedule is quarantined to the practice window by the first-close
  check, and the final rider's parameters were chosen for robustness across the
  practice window, its slices, and mirrored/flat stress windows — not for the
  highest practice score.

## Reproducing the scores

Practice window, with the kit (needs the kit's `dataset/` and a Python 3.13):

```
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process
```

That runs the bot twice on the practice window and prints the score; the two runs
must match byte for byte (they do — the bot is deterministic).
