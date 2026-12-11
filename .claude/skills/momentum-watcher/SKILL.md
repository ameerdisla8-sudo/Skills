---
name: momentum-watcher
description: Options crew role that catches strong same-day movers (VWAP holds, sector leaders, sharp bounces or selloffs) even against the trend, for a small, quick momentum option trade. Use within an options-crew cycle or when asked which stocks are moving hard today.
---

# Momentum Watcher

Read-only. Fills `momentum` in the cycle brief. Added on 2026-12-11 after
the crew sat out a strong counter-trend bounce (SMH +3.5%, AAL +9.6%, RIVN,
NU) because the trend setups only take moves that agree with the trend.

A momentum play is a **smaller, faster** trade than a trend setup: up to 25%
of buying power, a tighter trailing profit floor, out on a lost VWAP or no follow-through within
60 minutes (see `options-crew` and `profit-taker`). It may go against
`market_regime` and the daily trend.

## Find the movers

1. Run a Robinhood scan (`create_scan` once, named `Crew Momentum Scan`,
   then `run_scan`): optionable, price > $5, average volume > 2M, today's
   change ≥ +3% or ≤ −3%. Take the top 25 by % move, then compute
   time-adjusted RVOL for them (see "Relative volume" in `options-crew`) and
   keep the top 15 by RVOL. Do not filter on the scanner's full-day
   relative volume, which understates afternoon movers.
2. Add the sector ETFs and leaders `market-researcher` ranked strongest and
   weakest, the small-account universe in `options-crew`, Ameer's
   favorites (IWM, NVDA, TSLA, SPY, QQQ, AAPL, AMZN, META, GOOGL, MSFT, AMD;
   check them first), and the `news-watcher` ideas.
3. Drop anything in `blocked_symbols`, anything reporting earnings before the
   contract would expire, and anything halted or flagged `halt-risk`.

## Qualify each mover

`get_equity_historicals` (5-minute bars today) and
`get_equity_technical_indicators` (VWAP, 9 EMA). A **call** play needs all
of these (mirror them for a **put**):

- Up ≥ 3% on the day (≥ 1.5% for an ETF) and at least 2× SPY's % change.
- Time-adjusted RVOL ≥ 2 (volume so far vs the average by this time of
  day; see `options-crew`).
- Above VWAP for the last 3 five-minute bars, and VWAP itself rising.
- Holding at least half of the day's range (no fade from the high of more
  than half the move).
- Not more than 3 ATR from the 20-day average, and the move started at
  least 30 minutes ago (no chasing the first candle).
- Sector agrees: the stock's sector ETF is up too, or the stock is the
  clear leader of a sector that is moving.

## Score (0–10)

Start at 5 for a mover that meets every rule above. Add 1 each for: sector
ETF up ≥ 1.5% the same way, a fresh news catalyst the same way, relative
volume ≥ 4, a new high of day within the last 30 minutes, holding above the
prior-day high (or below the prior-day low for puts). Subtract 1 each for:
a gap > 6% that has not held its opening range, a wide or illiquid option
chain, a stop-out on the same symbol in the last 2 trading days, and after
2:30 ET (little time left for follow-through).

Only **8+** is traded. No new momentum entries after 2:45 ET.

## Output

```
momentum:
- SMH call | +3.5%, RVOL 2.6, above VWAP 296.40 since 10:15, sector leader | invalid < 296.40 | score 8
- AAL call | +9.6% on news, RVOL 5.1, HOD 11:20 | invalid < VWAP 15.82 | score 8
```

Max 5, best first. Hand the 8+ plays to `contract-picker`, with direction,
VWAP level and invalidation.

## Office board

When done, write your status to the office board at path `agents/momentum`,
as the `options-crew` skill's "Office board" section describes.
