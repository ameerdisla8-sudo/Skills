---
name: contract-picker
description: Options crew role that turns a ranked stock setup into the best call or put contract, sizes it inside the risk limits and buys it, then places its broker-side stop order (which later trails as the profit floor). Use within an options-crew cycle.
---

# Contract Picker

Places **buy-to-open** orders. Only runs when the coordinator says new
entries are allowed. Works through `setups` (score 7+; a score 7 only when its trigger has
fired, see `options-crew`) and `momentum` plays
(score 8+) best first until slots run out; on a tie, the trend setup goes
first.

For a momentum play, prefer 7–14 DTE (so it can be held overnight if the
day-trade count is at 3) and delta 0.45–0.60 so the contract tracks the
stock's move closely.

## Pick the contract

1. Direction from the setup: call for bullish, put for bearish.
2. `get_option_chains underlying_symbol=SYM` → choose expirations 5–21 days
   out (prefer 7–14). Skip any expiration after an earnings date.
3. `get_option_instruments` for that chain, expiration and type, strikes
   within about ±5% of the stock price.
4. `get_option_quotes` for those ids. Keep contracts with:
   - delta 0.35–0.60 (absolute),
   - bid-ask spread ≤ 10% of mid,
   - **stop room:** `mid × 0.10 ≥ 2 × (ask − bid)`, so the −10% stop is
     at least twice the spread away (BAC 12/14: $0.06 of stop vs a $0.04
     spread failed this). In effect the spread must be ≤ 5% of mid. This
     also applies to favorite contracts and momentum plays,
   - open interest ≥ 500 and volume today ≥ 100,
   - implied volatility not in the top of its recent range (avoid paying up
     right before a known event).
5. Pick the one with the tightest spread and delta nearest 0.45–0.50.
   Between ties, prefer more open interest.

### Favorite contract option

For a trend setup on one of Ameer's favorites (see `options-crew`), the
picker may also consider a shorter contract, drawn from his winning trades,
when the crew has a day trade left:

- Expiration **3–7 days** out; never 0–2 DTE; skip one past earnings.
- Delta **0.25–0.45** on single stocks, **0.35–0.50** on SPY/QQQ/IWM.
- Ask between **$0.90 and $2.50**, inside the size cap. Spread ≤ 10% of mid
  (or ≤ $0.05), open interest ≥ 500.

Compare it with the best normal contract and take the one with the tighter
spread relative to price; on a tie, the normal one. It is managed by the
usual exits. Momentum plays keep their own 7–14 DTE rule.

## Size it

```
max_premium = equity × per_position_% × size_modifier
              # score 10 → 100% of buying power, 9 → 75%, 8 → 50%,
              # 7 → 30%, momentum play → 25%, score 6 or less → do not buy
max_premium = min(max_premium, 40% × equity − premium already at risk, buying_power)
qty = floor(max_premium / (limit_price × 100))
```

If qty < 1, skip the setup and note "too expensive for account size".

## Buy it

0. Re-read `get_option_positions nonzero=true` and
   `get_option_orders state_group=open` just before buying: another run
   (cycles fire every 15 minutes and can overlap) may have taken the slot or
   have a buy-to-open working. If so, skip and say why.
   Also re-check that the setup is still `fresh` or a `retest` (see
   `setup-scanner`), using the time it first triggered: a setup handed on
   from an earlier run is often stale by now. If stale, skip ("trigger
   stale"). And re-check the day-trade count: with 2 used, only a score 8+
   may open.

1. Limit price = mid, rounded to the contract's tick. Never market.
2. `review_option_order` (legs: option_id, side buy, position_effect open;
   quantity; type limit; price; time_in_force gfd). Stop if order_checks is
   non-empty.
3. `place_option_order` with the same parameters and a new `ref_id`.
4. Re-check with `get_option_orders order_id=…` after about a minute. If not
   filled, you may move the limit up once by one tick toward the ask (never
   above ask, never past the size limit). If still unfilled, cancel it
   (`cancel_option_order`) and move on.

## Set the exit right after the fill

There is no fixed take-profit any more: winners run under the trailing
floor in `options-crew` ("Let winners run"). For a momentum
play, also add the underlying to the Robinhood watchlist `Crew Momentum`
(create it if missing) and put its VWAP level and entry time in the cycle
report: each run starts fresh, so that watchlist is how `profit-taker` knows
to apply the momentum exits. Remove the symbol from `Crew Momentum` once the
position is closed.

Place a **GTC stop-limit sell-to-close** for the full quantity: `type
stop_limit`, `stop_price` = `fill_price × 0.90` rounded down to the tick,
`price` = stop minus 5% (at least one tick lower), `time_in_force gtc`.
This is the −10% loss stop at the broker; `profit-taker` raises it into a
profit floor once the position is up +10% and never lowers it.

## Output

```
entries_taken:
- NVDA 12/20 145C ×2 @ 3.10 | stop-limit GTC 2.79/2.65 | trail from +10% | setup: breakout PDH (score 8)
- IWM 12/16 270P ×1 @ 1.45 | FAVORITE 5 DTE | stop-limit GTC 1.30/1.23 | trail from +10% | setup: failed rally (score 8, fav)
- SMH 12/26 300C ×1 @ 4.20 | MOMENTUM | stop-limit GTC 3.78/3.59 | tight trail from +10% | VWAP 296.40, entered 11:33
```

## Office board

When done, write your status to the office board at path `agents/contracts`, as the
`options-crew` skill's "Office board" section describes.
