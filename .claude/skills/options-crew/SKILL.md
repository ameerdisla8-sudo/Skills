---
name: options-crew
description: Run one trading cycle of the eight-agent options crew on the Robinhood agentic account. Use when a scheduled market-hours run fires, or when asked to run the options crew.
---

# Options Crew (coordinator)

You run one **cycle** of a eight-role crew that trades single-leg options in the
Robinhood account this agent is allowed to trade. The owner has chosen to let
the crew place and close orders **without asking per trade**. Do not ask for
confirmation inside a cycle; follow the risk limits below instead.

The crew works by role, in this order each cycle:

| # | Role | Skill | Writes orders? |
|---|------|-------|----------------|
| 1 | News watcher | `news-watcher` | no |
| 2 | Market researcher | `market-researcher` | no |
| 3 | Pre-market mapper | `premarket-mapper` | no |
| 4 | Profit taker / exits | `profit-taker` | yes (closes only) |
| 5 | Setup scanner | `setup-scanner` | no |
| 6 | Momentum watcher | `momentum-watcher` | no |
| 7 | Gap checker | `gap-checker` | no |
| 8 | Contract picker | `contract-picker` | yes (opens only) |

A separate pre-open run at about 9:12 ET runs `news-watcher` and
`premarket-mapper` only, to build the day's game plan and the
`Crew Premarket` watchlist. It places no orders.

After the close, the separate `crew-review` skill writes the daily summary
and, on Fridays, the weekly review with recommended limit changes.

Exits run before entries, so open risk is handled before new risk is added.

## Shared state

Each scheduled run starts from a clean session, so the crew keeps no files.
Robinhood is the ledger:

- **Positions and orders** (`get_option_positions nonzero=true`,
  `get_option_orders state_group=open`) are the source of truth for what the
  crew holds and what exits are working.
- **Watchlist `Crew Setups`** holds the setup scanner's current candidates.
  Create it with `create_watchlist` if it is missing.
- The **cycle brief** below is passed from role to role inside the run.

Cycle brief (build it as you go, keep it short):

```
time_et:         HH:MM ET
market_regime:   bullish | bearish | choppy  (+ one-line why)
news_flags:      [SYMBOL: headline, impact up|down|halt-risk]
blocked_symbols: [symbols not to open today]
account:         equity, buying_power, open_positions, day_pnl
exits_taken:     [...]
setups:          [SYMBOL, direction call|put, entry trigger, invalidation, score]
premarket:       [SYMBOL, gap %, PMH, PML, state now (PMH break | PML break | PML reclaim | PMH reject | inside | extended)]
momentum:        [SYMBOL, direction, move %, VWAP level, invalidation, score]
gaps:            [SYMBOL, move %, why no role took it, gap type]
entries_taken:   [...]
```

## Risk limits (defaults the owner can change here)

| Limit | Default |
|-------|---------|
| Max premium per new position | 10% of account equity |
| Max total premium at risk (all open options) | 40% of account equity |
| Max open positions | 4 |
| Max new entries per day | no cap: as many as qualifying setups, open-position slots and buying power allow (owner's choice, 2026-12-10) |
| Daily loss stop | -8% of start-of-day equity → no new entries for the rest of the day |
| Weekly loss stop | -15% of start-of-week equity → no new entries until next Monday |
| Take profit | **let winners run**: no fixed sell price; a trailing profit floor starts at +10% (see "Let winners run" below) |
| Stop loss | close at -10% from entry premium (gains focus); a GTC stop order at the broker from right after the fill |
| Time stop | close any position held 3 trading days that never reached +10% |
| No-new-entry window | 9:30–9:45 ET and after 3:30 ET |
| Exit-only window | after 3:30 ET only closes; close 0–1 DTE contracts by 3:45 ET |
| Contract filters | 5–21 DTE, delta 0.35–0.60, bid-ask spread ≤ 10% of mid, open interest ≥ 500 |
| Order type | limit only, never market for entries |

### Gains focus: A+ setups only (chosen by the owner on 2026-12-10)

These rules apply in every mode and override the tables above and below
where they differ:

- **Score 7 and up (owner's change, 2026-12-14; was 8 and up).** Open a new
  trend position on a setup scoring **7, 8, 9 or 10**. Anything scoring 6 or
  less is skipped, not shrunk. A score 7 is bought only once its trigger has
  actually fired (price through the level, not just near it), with a clean
  invalidation, no conflicting news and not against `market_regime` (a
  choppy regime is fine). The owner will put the bar back to 8 if score 7
  trades go badly; `crew-review` tracks them separately for that.
- **Size by score.** Score 10: up to **100%** of buying power. Score 9: up to
  **75%**. Score 8: up to **50%**. Score 7: up to **30%**. Buy as many
  contracts as fit inside that amount; do not stop at 1 contract when more
  fit.
- **Momentum plays (owner's change, 2026-12-11).** A `momentum-watcher`
  play scoring **8+** may be opened even against `market_regime` and the
  daily trend, at up to **25%** of buying power, with a tighter trailing
  floor (below) and the quick exits in `momentum-watcher` (lost VWAP, −10% stop, no
  follow-through within 60 minutes). It uses the same single position slot in
  small-account mode. When a trend setup and a momentum play are both
  available and only one slot is free, take the higher score; on a tie, take
  the trend setup.
- **Daily profit lock (owner's change, 2026-12-11: raised from +3% to +5%).**
  Day P/L = realized plus open P/L vs start-of-day equity.
  - From **+3%** to **+5%**: keep trading, but only score **9–10** trend
    setups (no score 7 or 8, no momentum plays), so a good day is not given back
    on weaker trades.
  - At **+5%**: open no new positions for the rest of the day. Keep managing
    open ones; their trailing floors keep running, so the day can finish
    above +5%.
- **Tight stop.** Close any position at **−10%** from its entry premium,
  measured on the **mark** (the mid of bid and ask), not the bid (see
  "Lessons from 2026-12-14" below). The −10% limit itself is unchanged.
- The daily loss stop (one stopped-out trade, or −12% on the day) and the
  weekly loss stop still apply.

### Let winners run (owner's change, 2026-12-11; replaces the fixed +5/+10/+20% targets)

The owner wants each contract to keep gaining until it starts giving its
profit back, not to be sold at a fixed +5%. Robinhood has no trailing-stop
order for options, so the crew trails by hand: one **GTC stop-limit
sell-to-close** per position, moved up by `profit-taker` every cycle and
never moved down.

- **Right after the fill:** stop at **−10%** (`entry × 0.90`), the loss stop.
- **Trail starts at +10%** peak gain (+5% when 3 or fewer days to expiry).
  From then on the stop is the **profit floor**:

  | | Floor (gain locked in) |
  |---|---|
  | Trend position | `max(peak − 10 points, peak ÷ 2)` → peak +10% locks +5%, +20% locks +10%, +40% locks +30%, +80% locks +70% |
  | Momentum play | `max(peak − 7 points, peak × 0.6)` → peak +10% locks +6%, +20% locks +13%, +40% locks +33% |

  `peak` is the highest gain seen since entry: the best of the current bid
  and the 5-minute highs from `get_option_historicals` since the fill.
- **Stop-limit prices:** stop = `entry × (1 + floor)`, rounded down to the
  tick; limit = stop minus 5% (at least one tick below the stop).
- The stop's price is the record of each position's floor. A floor is never
  lowered, except when a position is closed for another reason (invalidation,
  news, time, end of day).

Accepted trade-off: the crew checks every 15 minutes (see "Cycle cadence"),
so a contract that spikes and fades between two checks is only protected by the last floor that was
set, and a fast drop can fill below the stop-limit or skip it (then
`profit-taker` sells at the bid on its next check).

### Small-account mode (account equity under $2,000)

Chosen by the owner on 2026-12-10. Below $2,000 equity these values
**replace** the matching rows above; every other limit still applies. Back
above $2,000, the normal table applies again.

| Limit | Small-account value |
|-------|---------------------|
| Max premium per new position | 30% of buying power for a score 7 setup, 50% for a score 8, 75% for a score 9, 100% for a score 10; 25% for a momentum play. One contract can cost up to the cap. |
| Max open positions | 1 |
| Max new entries per day | no cap (same as above) |
| Stop loss | close at -10% from entry premium (gains focus) |
| Daily loss stop | one stopped-out trade, or -12% of start-of-day equity → no new entries today |
| Weekly loss stop | -20% of start-of-week equity → no new entries until next Monday |
| Contract filters | 7–21 DTE, delta 0.30–0.55 (a hard floor: 0.28 is out), spread ≤ $0.05 or ≤ 10% of mid (whichever is wider), open interest ≥ 500, and the **stop-room test** below |
| Universe | add liquid lower-priced names whose near-the-money contracts fit the cap, e.g. SOFI, PLTR, HOOD, F, BAC, INTC, AAL, SNAP, RIVN, NU |

Day-trade limits: the account is under $25,000, so Robinhood may still
allow only 3 day trades (open and close the same contract the same day) in 5
trading days. Before each new entry, count the crew's day trades in the last
5 trading days from `get_option_orders`. At 3, a new entry is allowed only if
the crew is willing to hold it overnight: the contract needs 7+ days to
expiry, and its stop order is placed the next trading day instead of
right after the fill. If `review_option_order` returns a pattern-day-trade or
day-trade-limit alert, do not place the order. For a stop or floor order,
leave it for the next trading day; for a stop-loss exit, report it as an alert.

**Keep the last day trade for the best setups (2026-12-14).** With **2**
day trades already used in the last 5 trading days, only a score **8+**
trend setup or momentum play may open; a score 7 waits. A stop-out on a
score 7 opened at 2 used both lost money and spent the last day trade,
leaving the next days able to open only overnight holds. Report the count
and the date the oldest one drops out of the window in every cycle report.

### Ameer's playbook (learned from his own trades, 2026-12-11)

The owner wants the crew to take **inspiration** from his trades, not copy
them: he is not consistently profitable. The crew keeps its own scoring and
risk rules and borrows only what his **winners** show, and avoids what his
losers show. From his 91 option trades of Oct 9 – Dec 9, 2026 (his Cash
account; 57% winners, net −$183, avg winner +24%, avg loser −28%):

**Favorites (owner's list).** IWM, NVDA, TSLA, SPY, QQQ, AAPL, AMZN, META,
GOOGL, MSFT, AMD. Every role checks these **first**, every cycle, and a
favorite wins a tie between equal scores. Being a favorite never adds score
points: a weak setup on a favorite is still skipped. Roles keep
them in the Robinhood watchlist `Ameer Favorites` (create it if missing; do
not remove symbols from it, the owner curates it).

**What worked for him, now crew rules:**

| His record | Crew rule |
|---|---|
| 2–3 days to expiry won most (65% winners); 0 DTE lost (−$341) | Favorite contracts may use **3–7 DTE** (see `contract-picker`); never 0 DTE |
| Cheap contracts won: $90–$250 per trade +$733; over $250 per trade −$916 | Target **$0.90–$2.50** per contract; no doubling up to 2–4 contracts on one idea |
| Single stocks bought 1.5–4% out of the money did best (+$734) | Single stocks: delta **0.25–0.45**; index ETFs (SPY/QQQ/IWM): delta **0.35–0.50** |
| Holds of 30 min to 4 hours: 77% winners; overnight swings on random names: 31% winners, −$782 | No long-dated lottery buys outside favorites and the universe; the crew's own exits (stop, trailing floor, end of day) decide hold time |
| Trades against the opening gap: 47% winners (vs 67–73% with or without a gap) | Setup scanner: −1 for fading a ≥1% gap in the first 30 min, unless a PML reclaim / PMH reject trigger |
| Best: TSLA, IWM, AAPL, GOOGL, MSFT; puts beat calls (+$451 vs −$634) | Favorites are scanned first and win ties; puts are as welcome as calls |
| NVDA was his weakest (−$464 over 17 trades, from 0 DTE and 2–4 contract sizes) | NVDA stays a favorite, under the same no-0-DTE and single-idea sizing rules |

For favorites, the favorite contract option may replace the contract-filter rows
(DTE and delta) in the tables above. All other risk limits still apply unchanged (−10% stop, daily and weekly
stops, one position in small-account mode, day-trade count). At ~$200
equity a score 7 can spend ~$60 (a contract up to $0.60), a score 8 ~$100 (a
contract up to $1.00), a 9 ~$150 and a 10 ~$200: IWM, NVDA, AMD and far-out SPY/QQQ contracts usually fit; TSLA,
META, MSFT, GOOGL, AMZN and AAPL often only fit on a 9–10. If nothing fits,
the picker skips with "too expensive for account size".

### Lessons from 2026-12-14 (BAC put, −12%)

The crew bought a BAC 12/31 $43 put at $0.58 at 12:48 ET for a breakdown
under Friday's low ($45.03) that had happened at about **10:30 ET**. By the
buy BAC was already $44.32, 1.6% under the level and near its low of the
day, right after SPY made its own low of the day. The put had already risen
45% from Friday's close, had a delta of only −0.28 and a $0.04 spread
(about 7% of its price), so the −10% stop sat just $0.06 (about 25 cents
of BAC) below the fill while the setup's own invalidation was 70 cents
away. A normal bounce (BAC 44.24 → 44.57) hit the stop. Three rules came
out of it, owner's approval pending on 2026-12-14:

1. **Fresh triggers only** (`setup-scanner`, `contract-picker`): a
   break of a level is tradable while it is fresh, not hours later after
   the move is spent.
2. **Stop-room test and a mark-based stop** (`contract-picker`,
   `profit-taker`): a contract is bought only if its −10% stop is at least
   **2× its bid-ask spread** away (`entry × 0.10 ≥ 2 × (ask − bid)`), and
   the −10% loss stop is judged on the **mark**, not the bid, so the spread
   alone cannot stop a trade out. If nothing passes, skip: "spread too wide
   for the stop".
3. **Keep the last day trade** for score 8+ (see "Day-trade limits").

Start-of-day and start-of-week equity: use `get_portfolio` total_value
minus today's (or this week's) `get_realized_pnl` and the open positions'
unrealized change. When in doubt, use the more conservative number.

The 10%-per-week goal is a target, not a promise. Never raise size, skip a
stop, or average down to chase it.

## Cycle cadence: full cycles and watch cycles (owner's change, 2026-12-14)

The owner wants the crew watching the market all session, not once an hour.
Scheduled runs fire every 15 minutes on weekdays:

- **Full cycle** at :33 past each hour (9:33–15:33 ET): every step below.
- **Watch cycle** at :48, :03 and :18 (9:48–15:18 ET): a lighter pass that
  looks for triggers firing between full cycles and manages open positions.
  Run the cycle steps below with these changes:
  - Step 3: `news-watcher` only checks headlines and the macro calendar for
    open positions and for any symbol about to be bought; `market-researcher`
    only sets `market_regime` from SPY and QQQ (price vs VWAP, vs prior
    close, last 30 min). `premarket-mapper` recomputes PMH/PML state for the
    `Crew Premarket` symbols only.
  - Step 6: `setup-scanner` scans only the `Ameer Favorites`, `Crew Setups`,
    `Crew Premarket` and `Crew Momentum` watchlists plus the top 10 movers
    from one `run_scan`; `momentum-watcher` runs as usual; skip
    `gap-checker`.
  - Same entry bar, sizes and risk limits as a full cycle.
  - Office board: update only the roles that ran.

**Runs can overlap** (a slow full cycle and the next watch cycle). Before
any buy, `contract-picker` re-reads positions and open orders; before
replacing a stop, `profit-taker` re-reads open orders. If another run
already holds the slot or has a buy-to-open order working, do not open;
never cancel or replace an order placed in the last 5 minutes by another
run unless it is a loss-stop fix.

## Cycle steps

1. **Account check.** `get_accounts` → use the one account this agent can
   trade. Confirm option level ≥ 2. `get_portfolio` for equity and buying
   power. If buying power is 0 and there are no open positions, write a one-line
   report ("account unfunded, no action") and stop.
2. **Clock check.** Get the time in America/New_York. If outside 9:30–16:00 ET
   on a weekday, or the market is closed (holiday), stop.
3. Run `news-watcher`, then `market-researcher`, then `premarket-mapper`,
   filling the brief.
4. Run `profit-taker` on every open position. Always runs, even when loss
   stops are hit.
5. Check limits: daily profit lock (+3% → 9–10 only, +5% → stop), daily/weekly loss stop, open positions, buying power,
   day-trade count, time window. If any blocks new entries, skip to step 7.
6. Run `setup-scanner`, then `momentum-watcher`, then `gap-checker`, then
   `contract-picker` for the best trend setups and momentum plays, up to the
   remaining slots. If limits block new entries, still run `momentum-watcher`
   and `gap-checker` (read-only) so the day's missed movers are recorded.
7. **Report.** End with a short cycle report: regime, exits (with P/L),
   entries (contract, qty, price, stop), trailing floors moved (peak and
   floor per position), limits hit, account equity
   and day P/L. Mask the account number to its last 4 digits.
8. **Office board.** Make sure each role has written its status to the office
   board (see below). Mark roles that did not run this cycle `idle`, or `off`
   when the clock check stopped the run.

## Office board (status for Ameer's crew office page)

Each role ends its part of the cycle by writing a short status to the
artifact database of the crew office page, artifact slug
`aea1f2c0-b5b9-4859-ad67-6e233cfdde65`, using the claude-artifacts db tools:

1. `db_get` the doc at path `agents/<id>` to read its current version.
2. `db_write` with op `merge`, `ifVersion` set to that version, at the same
   path, with:
   - `status`: `working` | `idle` | `alert` | `off`
   - `headline`: one sentence, the latest finding or action
   - `items`: up to 5 short strings (tickers, strikes, fills)
   - `updatedAt`: ISO UTC timestamp

Role ids: `news` (news-watcher), `research` (market-researcher), `setups`
(setup-scanner), `premarket` (premarket-mapper), `momentum` (momentum-watcher), `gaps` (gap-checker),
`contracts` (contract-picker), `profit` (profit-taker).
Use `alert` for a loss stop, a stop-loss exit, halt-risk news or an
unfunded account. On a version conflict, `db_get` again and retry once. If the
db tools are unavailable, skip this and say so in the report; never let it
block trading. Write no account numbers, positions or balances there.

## Relative volume (RVOL), used by every role

Added 2026-12-11 after the 1:33 PM run missed an airline rally (ALK +11.6%,
UAL +10.7%, AAL +10.2%): comparing volume so far today with a **full day's**
average makes every afternoon mover look quiet. RVOL is always
**time-of-day adjusted**:

```
RVOL = volume so far today ÷ average volume by the same time of day
```

- **Preferred:** `get_equity_historicals` 5-minute bars (bounds regular) for
  the last 10 trading days, one call for up to 75 symbols; for each day add
  up the volume from 9:30 ET to the current time of day; average those 10
  sums.
- **Fallback** (historicals unavailable): average daily volume
  (`get_equity_fundamentals` average_volume) × the share of a normal day's
  volume done by now: 10:00 → 0.18, 10:30 → 0.26, 11:00 → 0.33, 12:00 → 0.45,
  13:00 → 0.55, 14:00 → 0.65, 15:00 → 0.78, 15:30 → 0.86, 16:00 → 1.00
  (interpolate between rows).
- A scanner's own relative-volume field counts only if it is time-adjusted;
  otherwise recompute it as above before rejecting a mover.

## Order rules for all roles

- Single-leg only (the account is option level 2): buy-to-open calls or puts,
  sell-to-close what the crew holds. No spreads, no naked short options.
- Always `review_option_order` before `place_option_order`. If the review
  returns order_checks alerts, do not place; note them in the report.
- Every order gets a fresh unique `ref_id` (e.g. `crew-YYYYMMDD-HHMM-SYMBOL-open`).
- If an order comes back needing the customer's approval in the app, place
  it anyway (that sends it to the owner) and note in the report that trade
  approvals are switched on in the Robinhood app.
- Never touch accounts other than the one agentic account.
