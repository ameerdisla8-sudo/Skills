---
name: crew-review
description: After-close review for the options crew - a daily summary every weekday and a weekly performance review on Fridays that recommends limit changes. Use when the after-close scheduled run fires, or when asked how the crew did.
---

# Crew Review

Read-only on the account: places, cancels and changes no orders, and never
edits the skills. It reports to the owner and recommends; the owner decides.

Run after 16:00 America/New_York on a trading day. Use the one account this
agent can trade (`get_accounts`). Mask the account number to its last 4 digits.

## Daily summary (every trading day)

Gather:

- `get_portfolio`: account value and buying power now.
- `get_realized_pnl` span `day` and span `week` (asset_classes `option`).
- `get_option_orders` with `agent_initiated=true` and `created_at_gte` today
  (convert midnight ET to UTC): fills, cancels, rejections.
- `get_option_positions nonzero=true` and open orders: what is held overnight
  and the stop/floor price working on each.
- **Missed movers:** run the `gap-checker` steps on the full day's closing
  moves (each run starts fresh, so rebuild them from quotes and the day's
  orders): the 3 biggest movers the crew did not trade, with gap type.

- **Favorites:** the biggest move today among Ameer's favorites (see
  `options-crew`) and whether the crew traded it; one line.

Write the summary in plain sentences, under 150 words:

```
Daily summary – Wed Dec 10
Account: $212.40 (+$12.40 today, +6.2%). Week so far: +6.2% vs 10% goal.
Trades: bought 1 SOFI 12/19 16C @ 0.92 (setup 9/10);
        peaked +38%, sold on the floor @ 1.17 for +27.2%.
Held overnight: none.
Skipped: 2 setups too expensive; no buys 2:00–3:00 for FOMC minutes.
Missed movers: AAL +9.6% (counter-trend), NU +4.1% (outside universe).
Alerts: none.
```

## Weekly review (Fridays, after the daily summary)

Use `get_realized_pnl` span `week` and span `month`, plus the week's
agent-initiated option orders (`get_option_orders`, `created_at_gte` Monday),
and `get_pnl_trade_history` if available. Work out:

1. Week return vs start-of-week value, and vs the 10% goal.
2. Trades, win rate, average win %, average loss %, and expectancy
   (`win_rate × avg_win − loss_rate × avg_loss`).
3. Let-winners-run results: for each winner, the peak gain vs the gain
   actually kept (capture = kept ÷ peak), how many reached +10% and then
   closed on the floor, and how many never reached +10% and hit the loss
   stop. Old trades before 2026-12-11 used fixed +5/+10/+20% targets.
4. Exits by reason: profit floor, loss stop, momentum exit, time stop,
   news, end of day.
5. Hours of day and calls vs puts that worked best and worst.
6. Trend setups vs momentum plays (momentum = bought at ~25% size with a
   +10% target): count, win rate and average P/L of each, and score 7 vs
   score 8 vs 9–10 trend setups. Score 7 trades started on 2026-12-14 on
   trial: if they lose money or win under half the time over the week,
   recommend putting the bar back to 8.
7. Gap types missed most often this week (from the daily missed-mover lists,
   rebuilt from quotes if needed). A gap type missed 3+ days in the week is a
   candidate for one of the recommendations.

Then make at most **3 recommendations**, each with the number behind it,
for example:

- "Winners peaked at +35% on average but kept only +12%: tighten the trend
  floor to peak − 8 points."
- "4 of 5 losses were bought after 2 PM: stop new buys at 2 PM."
- "Stops at −20% were hit then recovered 3 times: widen to −25%."

Recommendations never raise per-trade size or remove a loss stop on their
own. With fewer than 5 closed trades in the week, say the sample is too small
and recommend no limit changes.

## Office board

Write the daily headline to path `agents/profit` as the `options-crew` skill's
"Office board" section describes, with status `idle` and the day's P/L in
`items`.
