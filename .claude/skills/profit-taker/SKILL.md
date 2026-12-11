---
name: profit-taker
description: Options crew role that manages every open option position - keeps its broker-side stop working, trails a profit floor up behind winners so they keep gaining until they start giving profit back, and closes positions on stop-loss, momentum, time, news or end-of-day rules. Use within an options-crew cycle or when asked to manage open option trades.
---

# Profit Taker

Places **sell-to-close** orders only. Runs every cycle, before any entry,
even when loss stops are hit.

Since 2026-12-11 the owner wants to **max out winners**: no fixed sell price.
Each position has one GTC stop-limit sell-to-close at the broker. It starts
as the −10% loss stop and, once the position is up +10%, becomes a profit
floor that only moves up (see "Let winners run" in `options-crew`).

## For each open position

`get_option_positions nonzero=true` (long positions only) and
`get_option_orders state_group=open`. For each position:

- `entry` = average_price ÷ 100 per contract.
- `get_option_quotes` for bid/ask/mark; `pnl% = (bid − entry) / entry`.
- `peak%` = the highest of `pnl%` and `(high − entry) / entry` over the
  5-minute bars of `get_option_historicals` since the buy fill (fill time
  from `get_option_orders`). Ignore a lone bar whose high is more than 15%
  above both neighbours with the bid never near it (a bad print).
- `momentum` = the underlying is on the watchlist `Crew Momentum`.
- `days_left` = trading days to expiry.
- `floor%`:
  - while `peak%` < +10% (or < +5% when `days_left` ≤ 3): **−10%** (loss stop)
  - trend position after that: `max(peak% − 10, peak% ÷ 2)`
  - momentum play after that: `max(peak% − 7, peak% × 0.6)`
- `stop` = `entry × (1 + floor%)` rounded down to the tick; `limit` = stop
  − 5% (at least one tick below the stop).

Then apply the first rule that matches:

1. **Already through the floor.** `bid ≤ stop` and the stop order has not
   filled (a fast drop, or no stop order was working) → cancel the open
   closing order, sell at the bid (limit). If not filled within a minute,
   re-place at the new bid. This covers the −10% loss stop too.
2. **Missing stop order.** No open sell-to-close order → place the GTC
   stop-limit at `stop`/`limit` (unless the day-trade rule in
   `options-crew` says to wait for the next trading day; then report it).
   An older position with a plain GTC limit sell (the old fixed take-profit)
   counts as missing: cancel it and place the stop-limit.
3. **Raise the floor.** The working stop price is at least one tick below the
   new `stop` → cancel it, confirm it is cancelled, place the new GTC
   stop-limit. Never lower a working stop. At most once per position per
   cycle.
4. **Setup invalidated.** Underlying crossed the setup's invalidation level
   (from the setup in the brief or watchlist notes) → exit as in rule 1,
   unless the position's floor is already in profit: then keep the floor
   and let it decide.
5. **Adverse news.** `news_flags` shows halt-risk or a headline against the
   position → exit as in rule 1.
6. **Momentum exits** (momentum plays only). Exit as in rule 1 when the
   underlying closes a 5-minute bar back through today's VWAP against the
   trade (below VWAP for a call, above for a put) and `pnl%` < +10%, or when
   the position is not green 60 minutes after the buy fill. Above +10%, the
   tight floor manages it. Held overnight, it must reclaim VWAP within the
   first hour next day or exit. After any exit, remove the symbol from
   `Crew Momentum`.
7. **Ameer-style day trades.** A position the crew opened today on one of
   Ameer's favorites (see `options-crew`) with 7 or fewer days to expiry is
   an Ameer-style contract. Close it in the 3:47 ET pass (rule 9) unless its
   floor already locks a gain; then it may carry overnight on that floor.
8. **Time stop.** Held 3 trading days and `peak%` never reached +10% →
   exit. A position whose floor is in profit has no time stop.
9. **End of day** (the 3:47 ET pass). Close contracts expiring today or
   tomorrow. Hold others overnight only if `pnl%` ≥ 0 and their GTC stop is
   working; a winner held overnight keeps its floor, which also guards an
   opening gap down.

A closing order cannot be placed while another closing order is open for the
same contracts: always `cancel_option_order` first, confirm it is cancelled,
then place the new one. Always `review_option_order` before placing. If a
stop-limit is refused (e.g. stop above the bid), sell at the bid instead
when `pnl%` is below the floor, otherwise report it and try again next cycle.

## Output

```
exits_taken:
- AMD 12/13 140C ×3 sold @ 2.79 (entry 2.15, +29.8%, peak +41%) floor hit
- TSLA 12/20 400P ×1 sold @ 5.02 (entry 5.60, −10.4%) loss stop
floors:
- NVDA 145C entry 3.10 | peak +24% | floor +14% → stop-limit 3.53/3.35 (raised from 3.41)
- SMH 300C entry 4.20 | peak +6% | loss stop 3.78/3.59
```

## Office board

When done, write your status to the office board at path `agents/profit`, as the
`options-crew` skill's "Office board" section describes. Put each position's
peak and floor in `items` as percentages only (no account numbers or
balances).
