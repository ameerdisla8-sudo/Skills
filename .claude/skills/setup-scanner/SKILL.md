---
name: setup-scanner
description: Options crew role that finds the best stock setups (breakouts, pullbacks, breakdowns) for a directional options trade and ranks them. Use within an options-crew cycle or when asked for today's best stock setups.
---

# Setup Scanner

Read-only, except it maintains the Robinhood watchlist `Crew Setups`.

## Universe

Scan Ameer's favorites first (see "Ameer's playbook" in `options-crew`):
IWM, NVDA, TSLA, SPY, QQQ, AAPL, AMZN, META, GOOGL, MSFT, AMD. Then the
other liquid optionable names: AVGO, NFLX, PLTR, COIN, JPM, XOM, plus the
`news-watcher` ideas, the `premarket-mapper` list, and the leaders of the strong (or weak) sectors from
`market-researcher`. Drop anything in `blocked_symbols`.

Optionally build a Robinhood scan with `create_scan` / `run_scan`
(price > $20, avg volume > 2M, % change filter) and add
its top hits.

## Setups (score each 0–10)

Using `get_equity_quotes`, `get_equity_historicals` (5m/15m intraday, daily)
and `get_equity_technical_indicators`:

- **Breakout (call):** price clears prior-day high or a multi-day range high
  on time-adjusted RVOL ≥ 1.5 (see `options-crew`), above VWAP and 9 EMA.
- **Pullback in uptrend (call):** daily trend up (above 20/50-day), intraday
  pullback holds 21 EMA or VWAP and turns up.
- **Breakdown (put):** loses prior-day low or range low on volume, below VWAP.
- **Failed rally in downtrend (put):** daily trend down, bounce rejected at
  21 EMA or VWAP.

### Pre-market level setups (from `premarket-mapper`)

These count as A+ triggers: a setup built on one can score 9–10 when the
rest lines up. Not before 9:45 ET (the opening range must form first).

- **PMH break (call):** state `PMH break` from `premarket-mapper`, price
  above VWAP and the opening-range high, time-adjusted RVOL ≥ 1.5.
  Invalidation: a 5-min close back below PMH.
- **PML break (put):** the mirror. Invalidation: a 5-min close back above
  PML.
- **PML reclaim (call):** state `PML reclaim`: the sellers failed. Invalid
  below the day's low so far (or PML minus 0.5%, whichever is closer).
- **PMH reject (put):** state `PMH reject`. Invalid above the day's high.

Score a pre-market setup like any other, plus: **+2** for the trigger
itself, **+1** if the level is stacked with the prior-day high/low, **+1**
if the stock gapped ≥ 2% the same way with pre-market volume ≥ 5% of a
normal day. Subtract 2 if the state is `extended` (do not chase). The
pre-market levels often make the nearest clean invalidation, which already
earns its point above.

Add points for: alignment with `market_regime`, sector strength agreement,
fresh news catalyst in the same direction, clean nearby invalidation level
(≤ 2% away), relative strength vs SPY today (for calls: up more than SPY, or
holding up on a red day; the reverse for puts), room of at least 2× the
distance to invalidation before the next resistance or support, and
`get_equity_analyst_ratings` or a recent upgrade/downgrade agreeing with the
direction. Subtract for: extended move (> 3 ATR from the 20-day), choppy
intraday structure, conflicting news, a gap of more than 4% that has not
held for the first 30 minutes, and the same symbol stopped out in the last
2 trading days (check `get_option_orders`), and 1 for fading a gap of 1% or
more in the first 30 minutes (buying calls on a gap-down or puts on a gap-up)
unless the trigger is a PML reclaim or PMH reject.

**Favorites:** no score bonus. A favorite is scanned first and, between
equal scores, listed first. Mark it in the output (`fav`).

Only score 9–10 when nearly everything lines up: those setups get the
largest size and can use the full account in small-account mode, so be strict.
A score of 8 is tradable at up to 50% of buying power: give it only to a
setup with a clear trigger, a clean invalidation and no conflicting news.
Since 2026-12-14 a score of 7 is tradable too, at up to 30%: it still needs
a clear trigger and a clean invalidation. Do not inflate a 6 to 7 to get a
trade; say in the output whether a 7's trigger has fired yet (`fired` or
`waiting`).

### Fresh triggers only (2026-12-14)

A breakout or breakdown (prior-day, range or pre-market level) is a live
trigger only while it is **fresh**:

- the first 5-minute close through the level was **60 minutes ago or
  less**, and
- price is still within **0.75%** of the level (or half the stock's 14-day
  ATR, whichever is larger), and
- it is not sitting at a new low of the day for a put (high of the day for
  a call) right after SPY or QQQ made one too; wait for the first bounce
  to fail instead.

Older or farther than that, the setup is `stale`: it can come back only as
a **retest**, when price returns to the broken level (or VWAP), is
rejected there and turns away again on a 5-minute close; the retest is
then the fresh trigger and the invalidation sits just beyond the retest
high (put) or low (call). Mark each trend setup `fresh`, `retest` or
`stale` in the output. A `stale` setup is never bought, whatever its
score.

Strong same-day moves against the trend (e.g. a sharp bounce in a downtrend)
are the `momentum-watcher`'s job; do not stretch these trend scores to fit
them.

## Output

Keep only setups scoring ≥ 7, best first, max 5 (all of 7–10 can be
traded; a 7 only once its trigger has fired):

```
setups:
- NVDA call | breakout over 142.50 (PDH), RVOL 2.1 | invalid < 140.80 | score 8
- AAL  call | PMH break over 12.60 (stacked PDH), gap +4%, RVOL 2.4 | invalid < 12.60 | score 9
- XLE  put  | breakdown under 88.10, broke 11:05 | invalid > 89.00 | score 7 (waiting)
- BAC  put  | breakdown under 45.03, broke 10:30, now −1.6% | invalid > 45.03 | score 7 (stale, wait for retest)
- IWM  put  | failed rally at VWAP 272.40 | invalid > 273.10 | score 8 (fav)
```

Replace the contents of watchlist `Crew Setups` with these symbols
(`get_watchlists`, `add_to_watchlist`, `remove_from_watchlist`).

## Office board

When done, write your status to the office board at path `agents/setups`, as the
`options-crew` skill's "Office board" section describes.
