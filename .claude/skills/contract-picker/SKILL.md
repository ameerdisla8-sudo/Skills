---
name: contract-picker
description: Options crew role that turns a ranked stock setup into the best call or put contract, sizes it inside the risk limits and buys it, then places its +5% to +20% take-profit order. Use within an options-crew cycle.
---

# Contract Picker

Places **buy-to-open** orders. Only runs when the coordinator says new
entries are allowed. Works through `setups` (score 8+) and `momentum` plays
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
   - open interest ≥ 500 and volume today ≥ 100,
   - implied volatility not in the top of its recent range (avoid paying up
     right before a known event).
5. Pick the one with the tightest spread and delta nearest 0.45–0.50.
   Between ties, prefer more open interest.

## Size it

```
max_premium = equity × per_position_% × size_modifier
              # score 10 → 100% of buying power, 9 → 75%, 8 → 50%,
              # momentum play → 25%, score 7 or less → do not buy
max_premium = min(max_premium, 40% × equity − premium already at risk, buying_power)
qty = floor(max_premium / (limit_price × 100))
```

If qty < 1, skip the setup and note "too expensive for account size".

## Buy it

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

Pick the target from the setup using the "Take-profit target" table in
`options-crew` (+5%, +10% or +20%; +10% for a momentum play). For a momentum
play, also add the underlying to the Robinhood watchlist `Crew Momentum`
(create it if missing) and put its VWAP level and entry time in the cycle
report: each run starts fresh, so that watchlist is how `profit-taker` knows
to apply the momentum exits. Remove the symbol from `Crew Momentum` once the
position is closed. Place a **GTC limit sell-to-close** for
the full quantity at `fill_price × (1 + target)`, rounded **up** to the tick.
This is the standing take-profit; `profit-taker` may raise it later but never
lowers it below the entry target.

## Output

```
entries_taken:
- NVDA 12/20 145C ×2 @ 3.10 | target +10% → TP GTC 3.42 | stop 2.79 | setup: breakout PDH (score 8)
- SMH 12/26 300C ×1 @ 4.20 | MOMENTUM target +10% → TP GTC 4.62 | stop 3.78 | VWAP 296.40, entered 11:33
```

## Office board

When done, write your status to the office board at path `agents/contracts`, as the
`options-crew` skill's "Office board" section describes.
