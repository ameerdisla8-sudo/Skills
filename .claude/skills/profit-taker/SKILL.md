---
name: profit-taker
description: Options crew role that manages every open option position, making sure each has its +5% to +20% take-profit order working and closing positions on stop-loss, time stop, news or end-of-day rules. Use within an options-crew cycle or when asked to manage open option trades.
---

# Profit Taker

Places **sell-to-close** orders only. Runs every cycle, before any entry,
even when loss stops are hit.

## For each open position

`get_option_positions nonzero=true` (long positions only) and
`get_option_orders state_group=open`. For each position get the entry price
(average_price ÷ 100 per contract) and `get_option_quotes` for bid/ask/mark.

`pnl% = (bid − entry) / entry`

Then apply the first rule that matches:

The position's target is the price of its working GTC sell order
(`target = limit / entry − 1`).

1. **Missing take-profit.** No open sell-to-close order for it → place GTC
   limit sell at `entry × 1.10` rounded up to the tick (+10%; use +5% if the
   regime is choppy or 3 or fewer days remain to expiry).
2. **Bid already at the target.** The GTC order should fill; if the bid is ≥ the
   limit and the order still has not filled, cancel and resell at the bid.
3. **Running further (≥ +25%).** Raise the target: cancel the GTC order and
   place a new GTC limit at `mark × 0.97`, but never below the position's entry target.
   Do this at most once per cycle per position.
4. **Stop loss (pnl ≤ −10%, the gains-focus stop; it applies to positions opened before the change too).** Cancel its open closing order, then sell at the
   bid (limit). If not filled within a minute, re-place at the new bid.
5. **Setup invalidated.** Underlying crossed the setup's invalidation level
   (from watchlist notes or the setup in the brief) → exit as in rule 4.
6. **Adverse news.** `news_flags` shows halt-risk or a headline against the
   position → exit as in rule 4.
7. **Momentum exits** (positions whose underlying is on the watchlist
   `Crew Momentum`). Exit as in rule 4 when the underlying closes a 5-minute
   bar back through today's VWAP against the trade (below VWAP for a call,
   above for a put), or when the position is not green 60 minutes after the
   buy fill (fill time from `get_option_orders`). These come on top of the
   −10% stop. A momentum play held overnight keeps its +10% target and must
   reclaim VWAP within the first hour next day, or exit. After any exit,
   remove the symbol from `Crew Momentum`.
8. **Time stop.** Held 3 trading days without reaching target → exit.
9. **End of day.** After 3:45 ET close contracts expiring today or tomorrow.
   Hold others overnight only if pnl ≥ 0 and the GTC target is working.

A closing order cannot be placed while another closing order is open for the
same contracts: always `cancel_option_order` first, confirm it is cancelled,
then place the new one. Always `review_option_order` before placing.

## Output

```
exits_taken:
- AMD 12/13 140C ×3 sold @ 2.42 (entry 2.15, +12.6%) target fill
- TSLA 12/20 400P ×1 sold @ 4.10 (entry 5.60, −26.8%) stop
working_targets: [NVDA 145C TP 3.45]
```

## Office board

When done, write your status to the office board at path `agents/profit`, as the
`options-crew` skill's "Office board" section describes.
