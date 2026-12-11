---
name: gap-checker
description: Options crew role that checks the day's biggest movers against what the crew actually traded, lists the ones it passed on and why, and names any setup type the rules keep ignoring. Use within an options-crew cycle or the daily crew review.
---

# Gap Checker

Read-only. Fills `gaps` in the cycle brief. Its job is to make sure no kind
of good move keeps slipping past the crew unnoticed. It never places orders
and never changes the rules itself; it reports, and the owner decides.

## Each cycle

1. List today's 10 biggest movers among liquid optionable names: the
   `Crew Momentum Scan` results (`run_scan`), the sector ETFs, the
   `setup-scanner` universe and the small-account universe. Use
   `get_equity_quotes` for % change and volume.
2. For each mover ≥ 3% (≥ 1.5% for an ETF), check whether it is already in
   `setups`, `momentum`, an open position or `blocked_symbols`.
3. For each one that is not, say in a few words **why no role took it**
   and which **gap type** it is:
   - `counter-trend` (strong move against `market_regime` or the daily trend)
   - `gap-and-go` (opened with a gap and kept going)
   - `pre-market level` (broke or reclaimed its PMH/PML but was not scored
     high enough, or was not on the `premarket-mapper` list)
   - `news/earnings reaction`
   - `sector rotation` (a whole sector moving while the indexes are flat)
   - `squeeze` (high short interest, very high relative volume)
   - `volume filter` (big move rejected on relative volume: check that the
     role used time-adjusted RVOL from `options-crew`, recompute it, and if
     it now passes, send the mover to `momentum-watcher`)
   - `outside universe` (not in any list the crew scans)
   - `blocked by limits` (slot full, profit lock, day-trade count, time)
   - `other` (describe it)
4. If a mover would pass the `momentum-watcher` rules but was missed (e.g.
   outside its scan), hand it to `momentum-watcher` to score in this same
   cycle, before `contract-picker` runs.

## Output

```
gaps:
- RIVN +7.8% | counter-trend | above VWAP all day, not in trend setups → sent to momentum-watcher
- NU +4.1% | outside universe | added to momentum check
- XLE -2.2% | blocked by limits | slot full
```

Max 8 lines. If the same gap type shows up 3+ times in a day, say so in the
cycle report ("gap: counter-trend moves missed 3× today"). `crew-review`
collects these into the daily summary and, on Fridays, the weekly review,
where a repeated gap becomes one of the suggested rule changes for the owner.

## Office board

When done, write your status to the office board at path `agents/gaps`, as
the `options-crew` skill's "Office board" section describes. Headline: the
biggest missed mover and its gap type, or "No gaps: every big mover was
covered".
