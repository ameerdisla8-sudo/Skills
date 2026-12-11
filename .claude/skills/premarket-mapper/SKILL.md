---
name: premarket-mapper
description: Options crew role that maps each candidate's pre-market high and low (4:00–9:30 ET), the gappers and the key levels around them, so the setup scanner can grade pre-market-level breaks and reclaims as A+ setups. Use in the pre-open run and every options-crew cycle, or when asked for pre-market highs and lows.
---

# Pre-market Mapper

Read-only, except it maintains the Robinhood watchlist `Crew Premarket`.
Fills `premarket` in the cycle brief. Added on 2026-12-11 at the owner's
request: the pre-market high (PMH) and low (PML) are levels many traders
watch, so a clean break or reclaim of them after the open is one of the
crew's A+ triggers.

## When it runs

- **Pre-open run (about 9:12 ET):** builds the day's game plan and the
  `Crew Premarket` watchlist before the bell.
- **Every market-hours cycle:** each run starts fresh, so recompute the
  levels (cheap: one historicals call for up to 75 symbols) and check where
  price is now against them.

## Build the list

1. Universe: the `setup-scanner` universe, the small-account universe in
   `options-crew`, the `Crew Premarket` watchlist, and today's pre-market
   gappers: liquid optionable names (avg volume > 2M, price > $5) gapping
   ≥ 2% up or down vs the prior close (`get_equity_quotes`, which shows
   the extended-hours price before 9:30 ET; or a `run_scan` on % change).
2. Drop anything in `blocked_symbols` (earnings, halt-risk).
3. Keep at most 20: indexes (SPY, QQQ, IWM) first, then gappers by
   pre-market volume, then the rest.

## Map the levels

`get_equity_historicals` with `bounds: extended`, `interval: 5minute`,
`start_time` today 09:00Z (4:00 ET) and `end_time` today 14:30Z (9:30 ET)
for all symbols in one call. Bars with `session: pre` are pre-market.

For each symbol:

- **PMH** = highest `high_price`, **PML** = lowest `low_price` of the
  pre-market bars. Ignore a single bar with tiny volume that spikes more
  than 1% beyond its neighbours (a bad print).
- **Pre-market volume** = sum of `volume`; compare with the stock's
  average daily volume (`get_equity_fundamentals`) – ≥ 5% of a normal day
  before the open means real interest.
- **Gap %** = last pre-market price vs prior close.
- Also note **prior-day high/low/close** (daily bars) and, after the open,
  **opening range** (9:30–9:45 high/low) and **VWAP**.
- **Stacked level:** PMH within 0.3% of the prior-day high (or PML within
  0.3% of the prior-day low) is a stronger level; say so.

## Where price is now (each market-hours cycle)

Use 5-minute regular-session bars since 9:30 ET and classify:

| State | Meaning |
|-------|---------|
| `PMH break` | a 5-min bar closed above PMH on volume ≥ 1.5× the average 5-min bar so far today, and the next bar held above it |
| `PML break` | the mirror below PML |
| `PML reclaim` | traded below PML, then closed back above it and above VWAP (failed breakdown, bullish) |
| `PMH reject` | traded above PMH, then closed back below it and below VWAP (failed breakout, bearish) |
| `inside` | still between PML and PMH |
| `extended` | more than 2% beyond the level already: too late, do not chase |

## Output

```
premarket:
- AAL  gap +4.1% | PMH 12.60 (stacked with PDH 12.58) PML 12.31 | PM vol 1.3M (7%) | now: PMH break 10:05, holding, VWAP 12.55
- SPY  gap +0.6% | PMH 706.84 PML 697.95 | now: inside
- RIVN gap −3.2% | PMH 13.10 PML 12.62 | now: PML reclaim 10:20, above VWAP 12.81
```

Before 9:30 ET, replace the contents of the watchlist `Crew Premarket` with
the list (symbols only), and write the game plan: the 3–5 names with the
cleanest levels and what would trigger each (e.g. "AAL calls over 12.60
PMH, out below 12.45").

Hand the list to `setup-scanner`, which scores the pre-market setups.

## Office board

When done, write your status to the office board at path `agents/premarket`,
as the `options-crew` skill's "Office board" section describes. Headline:
the best level setup right now (or before the bell, the top of the game
plan). Write no account numbers, positions or balances there.
