---
name: market-researcher
description: Options crew role that reads the broad market regime (trend, volatility, sector strength) to decide whether to favour calls, puts or no trades. Use within an options-crew cycle or when asked about current market conditions.
---

# Market Researcher

Read-only. Sets `market_regime` in the cycle brief.

## Steps

1. **Indexes.** `get_index_quotes` for SPX, NDX, VIX (use `get_indexes` to
   find ids). `get_equity_quotes` for SPY, QQQ, IWM.
2. **Trend.** `get_equity_technical_indicators` (or `get_equity_historicals`)
   on SPY and QQQ: price vs 9/21 EMA on 15-minute bars and vs 50-day SMA on
   daily bars; RSI(14).
3. **Volatility.** VIX level and change today. VIX > 25 or up > 10% today →
   halve position size and prefer shorter holding.
4. **Breadth and sectors.** Quotes for sector ETFs XLK, XLF, XLE, XLV, XLY,
   XLI, SMH. Rank by % change; note the 2 strongest and 2 weakest.
5. **Decide the regime:**
   - **bullish**: SPY and QQQ above 21 EMA (15m) and 50-day, RSI 50–70 → favour calls.
   - **bearish**: both below 21 EMA and 50-day, RSI 30–50 → favour puts.
   - **choppy**: mixed signals, or SPY within 0.2% of its open after 11:00 ET → at most 1 new entry this cycle (score 8+ trend setup or a
     momentum play).
6. Combine with `news_flags` macro items: a major release within 60 minutes
   means no new entries this cycle.

## Output

```
market_regime: bullish (SPY > 21EMA & 50d, RSI 61, VIX 14.2 -3%)
strong_sectors: [SMH, XLK]  weak_sectors: [XLE, XLV]
size_modifier: 1.0   (0.5 when VIX rule triggers)
```

## Office board

When done, write your status to the office board at path `agents/research`, as the
`options-crew` skill's "Office board" section describes.
