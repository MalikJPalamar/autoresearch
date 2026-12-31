# SA Portfolio Methodology v1.4

## Report Template

### Header
- Date, methodology version, market status

### Macro Overlay
- S&P 500 / Nasdaq: level, daily change %
- VIX: level, regime (low <15, normal 15-25, elevated 25-35, high >35)
- DXY: level, trend
- US 10Y Yield: level
- Oil (WTI/Brent): level
- Macro summary: 1-2 sentence regime assessment

### Sector Relative Strength Ranking (format-003, v1.3+)

After each sector's per-ticker analysis, include a ranking table:

| Rank | Ticker | N-Day Return | RSI | RS Signal (★) |
|------|--------|-------------|-----|----------------|

- **N-Day Return:** Return since last report (or 25-day for resume runs)
- **RSI:** Current RSI(14) value
- **RS Signal:** 1–5 stars indicating relative momentum (5★ = sector leader)
- Sort by: composite of return + RSI momentum
- Label overbought (RSI >70) and oversold (RSI <30) conditions explicitly

---

### Per-Ticker Analysis (18 tickers)

For each ticker:
- **Price**: Current, daily change %, 52-week range
- **Technicals**:
  - RSI (14): value + overbought/oversold flag
  - MACD: value, signal, histogram, trend direction
  - Moving Averages: SMA 20/50/200, EMA 9/20
  - Above/below key MAs
- **Support/Resistance**: Key levels
- **Signal**: LONG / ACCUMULATE / CONTRARIAN / WATCH / SPECULATIVE / AVOID
- **Timeframe**: Short-term (1-2w) / Medium-term (1-3mo) / Long-term (3-12mo)
- **News Sentiment**: Score from -2.0 (very bearish) to +2.0 (very bullish), with 1-line rationale
- **Risk Factor**: Primary risk for this position
- **Catalyst**: Next expected catalyst or event

### Sector Correlation Table
- Cross-sector movement analysis
- Rotation signals

### Aschenbrenner Thesis Alignment
- Per-sector alignment with AI scaling race thesis
- Thesis-level commentary

### Options Flow / Unusual Activity (format-005, v1.4+)

After alerts, include an options flow section per ticker (where data is available):

| Ticker | Notable Flow | Put/Call Ratio | Unusual Volume | Interpretation |
|--------|-------------|----------------|----------------|----------------|

- **Notable Flow:** Largest or most unusual options trades (strike, expiry, premium)
- **Put/Call Ratio:** Current ratio with directional bias (>1.0 = bearish, <0.7 = bullish)
- **Unusual Volume:** Flag if options volume exceeds 2x 20-day average
- **Interpretation:** 1-line read: institutional hedge, speculative bet, earnings play, etc.
- Source priority: Barchart unusual options activity, Yahoo Finance options, TipRanks
- Only include tickers with actionable options data — skip if no unusual activity found
- This layer completes CV to 15/15 (100%)

### RSI-Threshold Signal Override (format-012) — DISCARDED 2026-08-26

format-011 (Price Verification Protocol) ran its full 3-report evaluation
(2026-08-20 → 2026-08-24) and was DISCARDED: 3-report average CS 76.23 vs.
baseline 76.53 (delta -0.30). Reverted per the auto-evolve rule.

format-012 (RSI-Threshold Signal Override, 2026-08-24 → 2026-08-26) was also
DISCARDED: 3-report average CS 75.95 vs. baseline 76.23 (delta -0.28). The
rule never fired a single override in any of its 3 evaluation reports —
reliable RSI reads were unavailable on the relevant tickers each cycle due
to the ongoing `scripts/prices.sh` outage — so the decision reflects the
concurrent AS decline, not a defect in the override logic itself. See the
2026-08-26 changelog entry for detail. This section is reverted to its
pre-2026-08-24 form (no RSI-threshold override rule). Cross-checking prices
across 2+ sources when `scripts/prices.sh` is unavailable remains informal
report practice even without a dedicated methodology section.

### Correlation Breakdown Alerts (format-013, KEPT 2026-08-31 — now a standing section)

3-report KEEP/DISCARD against baseline CS 75.92 (the 2026-08-25 CS) resolved
2026-08-31: 3-report average CS 75.94 vs. baseline 75.92 (delta +0.02) = KEEP
(marginal — see the 2026-08-31 changelog entry for the caveat that this
margin is thin and the resolving report's own alert layer mostly could not
run due to a severe data-availability gap). Retained permanently as a
standing report section, no longer a scored experiment. Flag a ticker when
its move materially decouples from its sector: >2% divergence from its
sector's aggregate daily move, or a previously-noted cross-sector rotation
pattern (e.g., AI Compute ↔ Semiconductors) visibly breaks down for that
ticker. Log each flagged breakdown under a "Correlation Breakdown Alerts"
subsection: ticker, expected vs. actual move, and a 1-line read on whether
it's idiosyncratic (earnings, contract news) or a genuine regime shift.

### Catalyst Countdown Table (format-014) — DISCARDED 2026-09-02

format-014 ran its full 3-report evaluation (2026-08-31 → 2026-09-02) and
was DISCARDED: 3-report average CS 75.99 vs. baseline 76.00 (delta -0.01).
Reverted per the auto-evolve rule — the Catalyst Countdown Table section is
removed from the report template. With AC and CV both saturated at 100/100
this run, presentation-layer additions like this one cannot move CS except
via AS noise; see the 2026-09-02 changelog entry for detail.

### Same-Session News-Shock Signal Override (format-015) — DISCARDED 2026-09-04

format-015 ran its full 3-report evaluation (2026-09-02 → 2026-09-04) and
was DISCARDED: 3-report average CS 76.00 vs. baseline 76.00 (delta 0.00) =
"same" per program.md's Loop 2 rule. The rule fired once across the 3
reports (the 2026-09-02 PLTR downgrade to WATCH, not yet scored as of this
revert) and was correctly declined on two subsequent candidate moves
(PLTR's Sep 3 unconfirmed technical bounce; AMD's Sep 4 sector-beta-driven
intraday swing) — a precision result, not a defect, but with AC/CV pinned
at 100/100 a rule this rarely exercised cannot move CS within a 3-report
window. See the 2026-09-04 changelog entry for detail. This section is
reverted to its pre-2026-09-02 form (no same-session news-shock override
rule); a confirmed, well-corroborated company-specific catalyst can still
be reflected in that ticker's next-cycle signal via ordinary discretionary
signal changes.

### Cross-Source Price Divergence Flag (format-016, KEPT 2026-09-08 — now a standing section)

3-report KEEP/DISCARD against baseline CS 76.00 (the 2026-09-04 CS)
resolved 2026-09-08: 3-report average CS 76.02 vs. baseline 76.00
(delta +0.02) = KEEP (marginal — same thin-margin caveat as format-013:
report 2/3 landed on a market holiday with no fresh cross-source data,
and the resolving report's own CS delta traces to AS noise from the
Aug 31 signal batch rather than a demonstrated causal effect of the
column itself; see the 2026-09-08 changelog entry for detail). Retained
permanently as a standing report section, no longer a scored experiment.
For each ticker, compute a **Dispute Severity** flag from the spread
between the widest two independently-sourced price/RSI reads found that
session: **LOW** (spread <1%), **MEDIUM** (spread 1-5%), **HIGH**
(spread >5%, or genuinely unresolved direction). Surface this as a
column in the per-sector tables (or an equivalent standing subsection)
so readers can see at a glance which figures are load-bearing vs.
directional-only.

### Golden Cross / Death Cross Signal Confirmation Override (format-017) — DISCARDED 2026-09-11

format-017 ran its full 3-report evaluation (2026-09-08 → 2026-09-11,
with no report on 2026-09-10) and was DISCARDED: 3-report average CS
76.05 vs. baseline 76.06 (delta −0.01). Reverted per the
auto-evolve rule. The rule never fired a single override in any of its
3 evaluation reports — every ticker's cross status each cycle was
either standing/old, genuinely unresolved across sources, or not found
— so the decision reflects the rarity of genuine SMA-cross events
within a 3-report window, not a demonstrated defect in the override
logic itself. See the 2026-09-11 changelog entry for detail. This
section is reverted to its pre-2026-09-08 form (no golden/death-cross
override rule).

### MACD Signal-Line Crossover Confirmation Override (format-018) — DISCARDED 2026-09-15

format-018 ran its full 3-report evaluation (2026-09-11 → 2026-09-15)
and was DISCARDED: 3-report average CS 75.97 vs. baseline 76.03 (delta
−0.06). Reverted per the auto-evolve rule. The rule never fired a
single override in any of its 3 evaluation reports — no source, across
54 ticker-report evaluations via WebSearch, ever dated a MACD/signal-
line crossover specifically to the session being reported — so the
decision reflects the difficulty of sourcing same-session-confirmable
technical-indicator events via WebSearch, not a demonstrated defect in
the override logic itself. This is the third consecutive technical-
crossover-type experiment (RSI-threshold format-012, golden/death-
cross format-017, MACD format-018) to discard on this same zero-fire
basis. See the 2026-09-15 changelog entry for detail. This section is
reverted to its pre-2026-09-11 form (no MACD-crossover override rule).

### Analyst Rating Action Confirmation Override (format-019) — DISCARDED 2026-09-21

format-019 ran its full 3-report evaluation (2026-09-15 → 2026-09-21)
and was DISCARDED: 3-report average CS 75.88 vs. baseline 75.92
(delta −0.04). Reverted per the auto-evolve rule — no analyst-rating-
action override rule applies going forward. Unlike the three prior
technical-crossover experiments (format-012/017/018), this rule did
fire real, well-corroborated overrides: GOOGL and LRCX both
WATCH→ACCUMULATE on 2026-09-18 (Tigress Financial and Berenberg PT
raises, +16.9%/+20%), and MSFT WATCH→ACCUMULATE on 2026-09-21 (Cantor
Fitzgerald PT raise, +16.5%). A fourth qualifying action (META, Wells
Fargo PT raise +24.4% on 2026-09-21) found no WATCH tier to upgrade
from and did not fire. Despite these genuine fires, the rule's effect
(1-2 of 18 tickers per report) was too small to move a CS computed
across the full accuracy-scoring history; the 3-report average was
dominated by AS noise from that window's 5-day-lookback batches (Sep
8, Sep 11, Sep 14), not by the override logic itself. See the
2026-09-21 changelog entry for detail. This section is reverted to
its pre-2026-09-15 form (no analyst-rating-action override rule); the
real signal changes already made under it while active (GOOGL/LRCX on
Sep 18, MSFT on Sep 21) are not retroactively undone — they were based
on genuine, confirmed analyst actions and remain part of the
historical record, consistent with how format-011's discarded
protocol did not unwind prices already verified under it.

### Earnings Beat/Miss Confirmation Override (format-020) — DISCARDED 2026-09-23

format-020 ran its full 3-report evaluation (2026-09-21 → 2026-09-23)
and was DISCARDED: 3-report average CS 75.83 vs. baseline 75.84
(delta −0.01). Reverted per the auto-evolve rule. The rule never
fired a single override in any of its 3 evaluation reports — no
earnings reports were dated to 2026-09-21, 2026-09-22, or 2026-09-23
for any of the 18 tickers, all of which enter their next reporting
window in mid-to-late October — so the decision reflects the
seasonal timing gap, not a demonstrated defect in the override logic
itself. This is the 4th consecutive zero-fire discard among
"confirmed, same-session, dated-catalyst" override experiments
(RSI-threshold format-012, golden/death-cross format-017,
MACD-crossover format-018, now format-020); only format-019
(analyst-rating-action) fired real overrides in this family, and
even those were too small to move CS. See the 2026-09-23 changelog
entry for the full meta-observation on why this experiment family
has run out of statistical power against a saturated AC/CV and a
1,000+ signal cumulative AS denominator. This section is reverted to
its pre-2026-09-21 form (no earnings-beat/miss override rule).

### Same-Session Extreme-Volume Confirmation Override (format-021) — DISCARDED 2026-09-25

format-021 ran its full 3-report evaluation (2026-09-23 → 2026-09-25)
and was DISCARDED: 3-report average CS 75.82 vs. baseline 75.83
(delta −0.01). Reverted per the auto-evolve rule. The rule never
fired a single override in any of its 3 evaluation reports — the
largest same-day movers each session (GOOGL/PLTR/OKLO/SMR on Sep 23;
Sep 24 had no qualifying mover; META/MSFT on Sep 25) either lacked
explicitly-flagged same-session unusual/elevated volume corroboration
or fell outside the rule's WATCH/ACCUMULATE/CONTRARIAN tier
eligibility — so the decision reflects the rarity of a fully-
qualifying same-session setup, not a demonstrated defect in the
override logic itself. This is the 5th consecutive zero-fire discard
among "confirmed, same-session, dated-catalyst" override experiments
(RSI-threshold format-012, golden/death-cross format-017,
MACD-crossover format-018, earnings format-020, now extreme-volume
format-021); only format-019 (analyst-rating-action) fired real
overrides in this family, and even those were too small to move CS.
See the 2026-09-25 changelog entry for detail. This section is
reverted to its pre-2026-09-23 form (no same-session extreme-volume
override rule).

### HIGH-Dispute-Severity Signal Hold Protocol (format-022, KEPT 2026-09-29 — now a standing section)

3-report KEEP/DISCARD against baseline CS 75.81 (the 2026-09-25 CS)
resolved 2026-09-29: 3-report average CS 75.82 vs. baseline 75.81
(delta +0.01) = KEEP (marginal — see the 2026-09-29
changelog entry for the caveat that the resolving report's own CS was
depressed by that session's severe data-access outage, not a clean
causal read on the rule). Retained permanently as a standing report
mechanism, no longer a scored experiment. Rule: when a ticker's
same-session price/technical data carries a HIGH Dispute Severity flag
under the standing format-016 Cross-Source Price Divergence Flag
(either >5% spread across sources, or genuinely unresolved
direction/date/no confirmed print), that ticker's signal is
mechanically held at WATCH for that report, overriding whatever the
discretionary/technical read would otherwise suggest. AVOID/
SPECULATIVE-tier tickers are exempt (their classification already
reflects elevated/binary risk independent of price precision). The
hold automatically lifts the next session the ticker's dispute
severity drops to LOW/MEDIUM. Effective since the 2026-09-25 report.
Report 1/3 (Sep 25) fired on 3 tickers (TSM, LRCX, CEG); report 2/3
(Sep 28) fired on 6 tickers; report 3/3 (Sep 29, the worst
data-quality session of the run) fired on 12 of 18 tickers, including
4 real interventions (NVDA, AMAT, PLTR, LMT held down from ACCUMULATE
to WATCH rather than carried forward on zero confirmed data) —
the clearest demonstration yet of the rule's purpose.

### MEDIUM-Dispute-Severity Position-Sizing Caveat (format-023) — DISCARDED 2026-10-01

format-023 ran its full 3-report evaluation (2026-09-29 → 2026-10-01)
and was DISCARDED: 3-report average CS 75.81 vs. baseline 75.81
(delta 0.00) = DISCARD per program.md's Loop 2 rule and this
project's exact-zero-delta precedent (format-015, 2026-09-04). The
rule fired 0/3 reports — the historic data blackout across all 3
evaluation reports (0-2 of 18 tickers confirmed per session) left
almost no ticker ever landing at the MEDIUM dispute tier the rule
targets, a data-availability artifact rather than a demonstrated
defect in the underlying logic. See the 2026-10-01 changelog entry
for detail. This section is reverted to its pre-2026-09-29 form (no
MEDIUM-dispute position-sizing rule); the standing format-016/
format-022 dispute-severity framework (Cross-Source Price Divergence
Flag, HIGH-Dispute-Severity Signal Hold) is unaffected.

### Stale-Data Mislabel Cross-Check Protocol (format-024, KEPT 2026-10-05 — now a standing section)

3-report KEEP/DISCARD against baseline CS 75.81 (the 2026-10-01 CS)
resolved 2026-10-05: 3-report average CS 75.83 vs. baseline 75.81
(delta +0.02) = KEEP (marginal — consistent with this project's
established practice of keeping thin-margin positive deltas; see the
2026-10-05 changelog entry for detail). Retained permanently as a
standing report mechanism, no longer a scored experiment. Motivated
by two concrete catches in the 2026-10-01 report: a "$587.95" LMT
figure and a "$129.13" BAH figure, both widely surfaced by WebSearch
as "current," were traced to data roughly 7 weeks and roughly a year
stale respectively. Rule: before accepting any WebSearch-sourced
"today" price as a candidate, cross-check its implied day-over-day or
multi-day move against the most recent confirmed-dated anchor
available in the same research pass. If the implied move exceeds
~15% with no corroborating same-day news to explain it, treat the
candidate as a probable stale/mislabeled figure, exclude it from the
confirmed-price candidate set, and fall back to PENDING/UNCONFIRMED
rather than use it. Effective starting the 2026-10-01 report. Across
its 3-report run the protocol made at least 25 distinct catches,
including recurring instances of genuine news events from prior
months or years (Meta's Feb 2024 dividend announcement, AMD-OpenAI's
Oct 2025 deal, GOOGL's Sept 2025 antitrust ruling, NVDA's Sept 2025
OpenAI deal) resurfacing mislabeled as "today," plus at least one
apparently fabricated/ungrounded search-model synthesis (an RTX
"$215.25" figure on 2026-10-02).

**Known-bad source (added 2026-10-07):** investsmart.com.au has
repeatedly surfaced an identical "$587.95" LMT figure across many
non-consecutive sessions since at least early October (now ~7+ weeks
stale), on 2026-10-07 paired with a derived RSI(14)=67.2 that merely
rides the same stale price. Treat any investsmart.com.au LMT figure
matching "$587.95" as a permanently-known-bad cached page, not a
fresh candidate requiring the implied-move check each time.

**Known-bad source generalized (added 2026-10-08):** investsmart.com.au
is now treated as a broadly unreliable/frozen-cache source, not just
for the LMT "$587.95" figure. On 2026-10-08 the same domain showed
internally self-contradictory "current" prices for RTX ($197.55 on
4+ pages vs. $198.81 on another, all labeled "current") and was
confirmed as the specific serial source behind the NVDA/AMD/META
exact-duplicate figures driving the format-026 escalations that
session. Treat any "current price" figure from investsmart.com.au
for any of the 18 tickers with elevated suspicion by default, and
cross-check it against at least one other source before using it —
do not rely on it as a sole source.

### Anchor-Chain Price Confirmation Protocol (format-025) — DISCARDED 2026-10-07

format-025 ran its full 3-report evaluation (2026-10-05 → 2026-10-07)
and was DISCARDED: 3-report average CS 75.857 vs. baseline 75.86
(delta -0.003, effectively zero). Per this project's exact/near-zero-
delta precedent (format-015, format-023), reverted per the auto-evolve
rule. The rule fired twice across its run (CEG and RTX on 2026-10-06),
correctly classifying both HIGH rather than MEDIUM, but with AC/CV
saturated at 100/100 this was too rare to move a cumulative 1000+
decision AS denominator. See the 2026-10-07 changelog entry for
detail. This section is reverted to its pre-2026-10-05 form (no
dedicated anchor-chain scoring rule); the underlying insight — that
tight price-level clustering can mask a mutually inconsistent
%-change chain — remains available as informal good practice within
the standing format-016/format-022 dispute-severity framework, which
is unaffected.

### Duplicate-Session Stale-Feed Detection Protocol (format-026) — DISCARDED 2026-10-09

format-026 ran its full 3-report evaluation (2026-10-07 → 2026-10-09)
and was DISCARDED: 3-report average CS 75.85 vs. baseline 75.86
(delta -0.01). Per this project's near-zero/negative-delta precedent
(format-015, format-021, format-023, format-025), reverted per the
auto-evolve rule. The rule fired repeatedly and correctly — NVDA,
AMD, and META each reached a 4th consecutive session of an
exact-duplicate frozen feed by report 3/3, and AMAT cleanly
demonstrated the escalation flag's "temporary, not permanent"
semantics by breaking its own 3-session streak with a genuinely
fresh price on 2026-10-08 — but with AC/CV saturated at 100/100 this
was too small an effect to move a cumulative 1000+-decision AS
denominator. See the 2026-10-09 changelog entry for detail. This
section is reverted to its pre-2026-10-07 form (no dedicated
duplicate-session tracking/escalation mechanism); exact-duplicate
figures remain informally excludable as a strict subset of the
standing format-024 Stale-Data Mislabel Cross-Check, which is
unaffected.

### Known-Bad-Source Registry & Same-Session Self-Contradiction Flag (format-027) — DISCARDED 2026-10-13

format-027 ran its full 3-report evaluation (2026-10-09 → 2026-10-13)
and was DISCARDED: 3-report average CS 75.843 vs. baseline 75.84
(delta +0.003, rounding to 0.00). Per this project's exact-zero-delta
precedent (format-015, format-023; format-025's -0.003 treated
identically), reverted per the auto-evolve rule. The rule fired
repeatedly and correctly throughout its run — investsmart.com.au's
chronic frozen NVDA/AMD/META/LMT/RTX digits, its AMAT/LRCX
stale-recycling variant, a TSM day-of-week sanity failure, a TSM
same-session self-contradiction (2026-10-12), and a further TSM
stale-recycling catch (2026-10-13) — but with AC/CV saturated at
100/100 this was too small an effect to move a cumulative
1000+-decision AS denominator. See the 2026-10-13 changelog entry
for detail. This section is reverted to its pre-2026-10-09 form (no
dedicated registry/self-contradiction mechanism); investsmart.com.au's
demonstrated unreliability and the self-contradiction check remain
informally live under the standing format-024 Stale-Data Mislabel
Cross-Check Protocol below, which already treats repeat-offender
domains with elevated suspicion by default.

### Correlation-Breakdown Signal Confirmation Override (format-028) — DISCARDED 2026-10-15

format-028 ran its full 3-report evaluation (2026-10-13 → 2026-10-15)
and was DISCARDED: 3-report average CS 75.847 vs. baseline 75.85
(delta -0.003, effectively zero). Per this project's exact/near-zero-
delta precedent (format-015, format-023; format-025's -0.003 and
format-027's +0.003 treated identically), reverted per the auto-evolve
rule. This was the most frequently-firing rule yet in the "confirmed-
same-session-event override" family: 0 candidates fired on report 1/3
(2026-10-13 — AMAT's divergence correctly declined as shared sector
beta, not idiosyncratic), 3 genuine fires on report 2/3 (2026-10-14 —
NVDA/AMD/META bearish-tilt flags on a confirmed CPI-driven divergence
from GOOGL/MSFT, each tied to a dated idiosyncratic catalyst:
AI-infrastructure financing/credit risk for NVDA, the OpenAI revenue-
run-rate dispute for AMD, an above-consensus capex estimate for META),
and 0 fires on report 3/3 (2026-10-15 — not a decline on the merits
but a total data blackout across all 5 AI Compute tickers, leaving no
confirmed same-day move to evaluate at all). Despite the real fires,
the effect was still too small to move a cumulative 1000+-decision AS
denominator with AC/CV saturated at 100/100. See the 2026-10-15
changelog entry for detail. This section is reverted to its
pre-2026-10-13 form (no correlation-breakdown confirmation override
rule); the bearish-tilt flags already logged on NVDA/AMD/META on
2026-10-14 are not retroactively undone — consistent with how
format-019's real fires were treated — and the standing format-013
Correlation Breakdown Alerts mechanism this rule built on top of is
unaffected.

### Pre-Earnings Positioning Signal Dampener (format-029) — DISCARDED 2026-10-19

format-029 ran its full 3-report evaluation (2026-10-15 → 2026-10-19)
and was DISCARDED: 3-report average CS 75.80 vs. baseline 75.85
(delta -0.05). Reverted per the auto-evolve rule. Firing history:
report 1/3 (Oct 15) had 0 eligible tickers in the ±3-trading-day
earnings window at all; report 2/3 (Oct 16) had 2 eligible tickers
(RTX, META) but 0 pending discretionary changes to suppress; report
3/3 (Oct 19) had 3 eligible tickers (RTX, META, LMT) and produced the
rule's one genuine fire of its entire run, suppressing META's
format-022 hold-lift reversion to ACCUMULATE given its Oct 21 earnings
were 2 trading days out. This is a cleaner result than most of the
"confirmed-same-session-event override" family's zero-fire discards
(format-012/017/018/020/021) — the rule did fire once, correctly in
spirit — but one suppression across 54 ticker-report evaluations was
not enough to move a cumulative 1000+-decision AS denominator, and the
3-report CS decline was itself dominated by the historic Oct 12
signal batch (6/18 decisive, 0 correct) scored on the resolution day,
not by the dampener logic. See the 2026-10-19 changelog entry for
detail. This section is reverted to its pre-2026-10-15 form (no
pre-earnings positioning dampener rule); the one real suppression
already logged (META, 2026-10-19) is not retroactively undone —
consistent with how format-019's and format-028's real fires were
treated on their own DISCARDs.

### Confirmed RSI/Trend Momentum Tilt (format-030) — DISCARDED 2026-10-21

format-030 ran its full 3-report evaluation (2026-10-19 → 2026-10-21)
and was DISCARDED: 3-report average CS 75.68 vs. baseline 75.74
(delta -0.06). Reverted per the auto-evolve rule. The rule never
fired a single override in any of its 3 evaluation reports — no
ticker on any of the 3 sessions ever produced a confirmed or
specifically-timestamped-and-uncontradicted same-session RSI(14)
reading at all (not merely a non-qualifying value), a complete
data-availability gap driven by `scripts/prices.sh`'s now-41-session
block plus WebFetch's non-functional state on 2 of the 3 evaluation
days — so the decision reflects the chronic data-access conditions,
not a demonstrated defect in the RSI-threshold logic itself. This is
despite format-030 being deliberately designed to fire more often
than the "confirmed-same-session-event override" family it was meant
to improve on (evaluating every ticker every day rather than gating
behind a rare dated catalyst) — even that structural advantage could
not overcome a run where the underlying RSI data itself was never
once confirmed-available. See the 2026-10-21 changelog entry for
detail. This section is reverted to its pre-2026-10-19 form (no
RSI-threshold momentum-tilt rule).

### Confirmed Multi-Day Trend Momentum Tilt (format-031) — DISCARDED 2026-10-23

format-031 ran its full 3-report evaluation (2026-10-21 → 2026-10-23)
and was DISCARDED: 3-report average CS 75.633 vs. baseline 75.64
(delta -0.01). Per this project's near-zero/negative-delta precedent
(format-015, format-023, format-025, format-027, format-028,
format-029), reverted per the auto-evolve rule. The rule fired once
across its run — LRCX WATCH→CONTRARIAN on 2026-10-23 (its own
resolution day), on a confirmed-anchor-to-specifically-timestamped
cumulative return of approximately -12.6% (Oct 20's confirmed $263.45
close to Oct 23's Finviz-timestamped $230.18) in the STRONGEST-aligned
Semiconductors sector — correctly identifying a thesis-intact,
sector-sympathy-driven drawdown as contrarian value, in the same
"logic worked, CS didn't move" pattern as format-019's, format-028's,
and format-029's real-but-too-small fires. One fire across 54
ticker-report evaluations was not enough to move a cumulative
1000+-decision AS denominator with AC/CV saturated at 100/100. See
the 2026-10-23 changelog entry for detail. This section is reverted
to its pre-2026-10-21 form (no multi-day trend-momentum-tilt rule);
the one real fire (LRCX, 2026-10-23) is not retroactively undone.

### Near-Date Base Substitution Protocol (format-032) — DISCARDED 2026-10-27

format-032 ran its full 3-report evaluation (2026-10-23 → 2026-10-27)
and was DISCARDED: 3-report average CS 75.61 vs. baseline 75.63
(delta -0.02). Reverted per the auto-evolve rule. The protocol
demonstrably worked exactly as designed — report 2/3 (Oct 26)
substituted a near-date (±1 trading day) base for 4 of 8 otherwise-
unusable Oct 19 bases (ASML/SMR via Oct 16, VST/CEG via Oct 20),
converting 2 (ASML, SMR) into decisive scores; report 3/3 (Oct 27)
substituted RTX's Oct 20 "confirmed-direction-only, no price" base
with its confirmed Oct 19 close ($192.11, -1TD), converting what
would otherwise have been PENDING into a CORRECT score (Oct 22's
confirmed $195.54, +1.78% vs. the substituted base, matching the
bullish ACCUMULATE call) — a 3rd genuine substitution success across
the run (TSM/ASML/NRG/BAH/LMT had no ±1TD candidate available on
report 3/3 and stayed PENDING regardless). Despite narrowing the
PENDING rate exactly as intended on 3 separate occasions, this was
still too small an effect to move a cumulative 1000+-decision AS
denominator with AC/CV saturated at 100/100 — the same "logic worked,
CS didn't move" pattern as format-013/016's marginal KEEPs but
falling just short on the sign of the delta. See the 2026-10-27
changelog entry for detail. This section is reverted to its
pre-2026-10-23 form (no near-date base substitution rule); the
substitutions already applied while active (ASML/SMR on 2026-10-26,
RTX on 2026-10-27) are not retroactively undone, consistent with how
prior real-but-insufficient fires (format-019/028/029/031) were
treated on their own DISCARDs.

### Near-Date Base Substitution Protocol v2 — ±2 Trading Day Window (format-033) — DISCARDED 2026-10-29

format-033 ran its full 3-report evaluation (2026-10-27 → 2026-10-29)
and was DISCARDED: 3-report average CS 75.583 vs. baseline 75.59
(delta -0.007, rounds to -0.01). Per this project's near-zero/
negative-delta precedent (format-015, format-023, format-025,
format-027, format-028, format-031, format-032), reverted per the
auto-evolve rule. Reports 1/3 and 2/3 produced 0 fires requiring the
±2TD reach specifically (every substitution used ±1TD, which
format-032 would also have found); report 3/3 finally produced the
protocol's first genuine demonstration of its reason for existing —
AMD's and MSFT's Oct 22 signals each had no usable ±1TD candidate but
a confirmed price exactly at -2TD (Oct 20), converting both from what
would have been PENDING under format-032 into decisive verdicts (AMD
INCORRECT, MSFT CORRECT). Despite this clean capability
demonstration, the 3-report CS was still flat-to-marginally-negative,
dominated by AS noise across a cumulative 1,100+-decision denominator
with AC/CV saturated at 100/100 — the same "logic worked, CS didn't
move" pattern as several prior real-but-insufficient fires
(format-019/028/029/031/032). See the 2026-10-29 changelog entry for
detail. This section is reverted to its pre-2026-10-27 form (no
near-date base substitution rule of any kind, consistent with
format-032's own prior revert); the genuine fires already scored
while either format-032 or format-033 was active (ASML/SMR on
2026-10-26, RTX on 2026-10-27, AMD/MSFT on 2026-10-29) are not
retroactively undone.

### Confirmed Post-Earnings Gap-Reaction Override (format-034) — DISCARDED 2026-11-02

format-034 ran its full 3-report evaluation (2026-10-29 → 2026-11-02,
with no report on the intervening weekend) and was DISCARDED:
3-report average CS 75.58 vs. baseline 75.58 (delta 0.00). Per this
project's exact-zero-delta precedent (format-015, format-023),
reverted per the auto-evolve rule. The rule never fired a single
override in any of its 3 evaluation reports — no ticker's earnings
date ever fell within the prior-1-trading-day eligibility window
during this specific 3-report stretch (AMD's Nov 3 report landed one
day too late; PLTR's ~Nov 2 date was never company-confirmed) — so
the decision reflects earnings-calendar timing, not a demonstrated
defect in the override logic itself, which remains a reasonable idea
(SEC-filed earnings reactions are among the best-evidenced events
this project can score) that a different 3-report window could still
exercise. See the 2026-11-02 changelog entry for detail. This section
is reverted to its pre-2026-10-29 form (no post-earnings gap override
rule).

### Extended Lookback Fallback Protocol (format-035) — DISCARDED 2026-11-04

format-035 ran its full 3-report evaluation (2026-11-02 → 2026-11-04)
and was DISCARDED: 3-report average CS 75.58 vs. baseline 75.58
(delta 0.00). Per this project's exact-zero-delta precedent
(format-015, format-023, format-034), reverted per the auto-evolve
rule. Report 1/3 (Nov 2) was not yet applicable; report 2/3 (Nov 3)
found 5 eligible candidates (AMD, MSFT, VST, CEG, SMR, from the Oct 20
batch) at the new 10-trading-day checkpoint, 0 rescued; report 3/3
(Nov 4) found **zero** eligible candidates at all — the Oct 21 origin
session (whose batch would have reached its 10TD checkpoint today)
was this project's single most severe same-day blackout, with no
ticker clearing even the exact-date origin-side bar, so the
forward-side extension had nothing to work with. This project has now
separately tried and discarded both an origin-side fix (format-032/033,
near-date base substitution) and a forward-side fix (format-035,
extended lookback) for the chronic PENDING problem, with neither
moving CS. See the 2026-11-04 changelog entry for detail. This section
is reverted to its pre-2026-11-02 form (no 10-trading-day forward
checkpoint).

### Specifically-Timestamped Intraday Snapshot Protocol (format-036) — DISCARDED 2026-11-06

format-036 ran its full 3-report evaluation (2026-11-04 → 2026-11-06)
and was DISCARDED: 3-report average CS 75.567 vs. baseline 75.58
(delta -0.01). Per this project's near-zero/negative-delta precedent
(format-015, format-023, format-025, format-027, format-028,
format-031, format-033, format-034, format-035), reverted per the
auto-evolve rule. The rule never fired a single override in any of its
3 evaluation reports — intraday-timestamped quotes did surface during
the run (Nov 4's "$204.09 ... at 11:59am", "$172.28 ... as of 9:44am
EST"), but none ever landed on the specific exact date needed to
resolve an active 5-day-lookback pair within the rule's own 3-report
window; the Nov 6 resolution report's own batch found zero usable
origin-side bases at all for any of the 18 tickers (the most severe
blackout of the run), underscoring that the chronic data-availability
problem has only worsened, not that the rule's logic was defective.
See the 2026-11-06 changelog entry for detail. This section is
reverted to its pre-2026-11-04 form (no specifically-timestamped
intraday-snapshot rule).

### Weekly/Multi-Day Aggregate Return Fallback Protocol (format-037) — DISCARDED 2026-11-10

format-037 ran its full 3-report evaluation (2026-11-06 → 2026-11-10)
and was DISCARDED: 3-report average CS 75.56 vs. baseline 75.56
(delta 0.00). Per this project's exact-zero-delta precedent
(format-015, format-023, format-034, format-035), reverted per the
auto-evolve rule. The rule never found a single qualifying
aggregate-window candidate across its 3 reports — report 2/3 (Nov 9)
surfaced MSFT/GOOGL/META Nov 3→6 cumulative-return figures, but
these did not fully contain either unresolved endpoint (Nov 2 or
Nov 9) under the rule's own "fully contains the unresolved date"
requirement, so they did not qualify; reports 1/3 and 3/3 found no
candidates at all — so the decision reflects the rule's narrow
applicability window given this project's specific mix of unresolved
dates, not a demonstrated defect in the underlying logic. This is the
11th consecutive DISCARD in this project's "data-reliability/
confirmation protocol" and "confirmed-same-session-event override"
experiment families (format-012/017/018/020/021/023/025/026/027/028/
029/030/031/032/033/034/035/036), underscoring that neither an
origin-side fix (near-date substitution, format-032/033), a
forward-side fix (extended lookback, format-035), an intraday-snapshot
angle (format-036), nor now an aggregate-window angle has broken the
chronic exact-date blackout's grip on AS. See the 2026-11-10 changelog
entry for detail. This section is reverted to its pre-2026-11-06 form
(no aggregate-window fallback rule).

### SEC-Filing Primary Confirmation Protocol (format-038) — DISCARDED 2026-11-12

format-038 ran its full 3-report evaluation (2026-11-10 → 2026-11-12)
and was DISCARDED: 3-report average CS 75.56 vs. baseline 75.56 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-035), reverted per the auto-evolve rule.
This was the best-firing experiment yet in the "confirmed-same-session-
event" family: report 1/3 (Nov 10) fired once (TSM's October-revenue
Form 6-K); report 2/3 (Nov 11) fired zero times; report 3/3 (Nov 12)
fired twice — AMAT's confirmed fiscal Q4 FY2026 beat-and-raise (Form
8-K: adjusted EPS $4.16 vs. $4.06 est., revenue $10.41B record +53%
YoY, FY2027 Q1 guide above consensus) and TSM's Form 6-K disclosing an
employee-data exposure traced to a third-party cloud vendor (a
material-event disclosure, not a fundamentals catalyst). Despite 3
genuine fires across 3 reports — the best record of any experiment in
this family — CS could not move: AC and CV have been pinned at 100/100
since format-005 (Jun 22), so CS tracks AS almost exclusively at the
margin, and AS is gated by the chronic exact-date price-confirmation
blackout (57 sessions deep on `scripts/prices.sh` as of Nov 12), which
SEC filings were never designed to fix since they confirm fundamentals/
catalysts, not prices. See the 2026-11-12 changelog entry for detail.
This section is reverted to its pre-2026-11-10 form (no dedicated
SEC-filing scored mechanism); the real fires already logged while it
was active (TSM on Nov 10 and Nov 12, AMAT on Nov 12) are not
retroactively undone, consistent with how prior real-but-insufficient
fires (format-019/028/029/031/032/033) were treated on their own
DISCARDs. Running a targeted SEC EDGAR search via WebSearch alongside
the standing per-ticker news pass remains available as informal good
practice going forward, without a dedicated template section.

### Historical-Table-Priority Price Confirmation Protocol (format-039) — DISCARDED 2026-11-16

format-039 ran its full 3-report evaluation (2026-11-12 → 2026-11-16,
spanning the 2026-11-13 session whose git commit was lost and later
reconstructed from the Supabase mirror — see the 2026-11-16 changelog
entry) and was DISCARDED: 3-report average CS 75.52 vs. baseline 75.56
(delta -0.04). Reverted per the auto-evolve rule. Firing record:
report 1/3 (Nov 12) 0 confirmed applications (the TSM candidate,
$408.08, was retracted the same day after failing its own format-024
cross-check); report 2/3 (Nov 13) **1 confirmed, non-retracted
application** — NVDA's $162.86 close preferred via a
stockanalysis.com/Investing.com historical-data-table match (LOW
dispute), the rule's first clean success; report 3/3 (Nov 16) 0
applications (no same-date conflicting candidate set found for any
ticker). Despite the one genuine, surviving fire — a cleaner result
than most of this project's zero-fire discards — the 3-report CS still
landed marginally negative, in the same "logic worked, CS didn't move
enough" pattern as several prior experiments. See the 2026-11-16
changelog entry for detail. This section is reverted to its
pre-2026-11-12 form (no dedicated historical-table-priority tie-break
rule); the one real application (NVDA, Nov 13) is not retroactively
undone.

### Governance/Leadership-Event Confirmation Override (format-040) — DISCARDED 2026-11-18

format-040 ran its full 3-report evaluation (2026-11-16 → 2026-11-18)
and was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-035, format-038), reverted per the
auto-evolve rule. The rule never fired a single override in any of its
3 evaluation reports — the one real governance event motivating the
experiment (Jensen Huang's Nov 12 resignation) predated format-040's
own 2026-11-16 start date and so could never count toward its tally;
NVDA's board non-reinstatement statement on 2026-11-17 (alongside its
confirmed Q3 FY2027 earnings beat-and-raise) was correctly treated as a
reaffirmation of the existing Nov 12 filing, not a fresh fire; META's
reported Janardhan step-down remained an unconfirmed internal-memo
report rather than a confirmed 8-K throughout the run — so the decision
reflects the rarity of genuine, fresh C-suite-departure filings within
a 3-report window, not a demonstrated defect in the override logic
itself. This is the 9th consecutive zero-fire discard among this
project's "confirmed-same-session-event override" family (RSI-threshold
format-012, golden/death-cross format-017, MACD format-018, earnings
format-020, extreme-volume format-021, momentum-tilt format-030,
gap-reaction format-034, intraday-snapshot format-036, now governance
format-040). See the 2026-11-18 changelog entry for detail. This
section is reverted to its pre-2026-11-16 form (no governance/
leadership-event override rule).

### Confirmed Form-4 Insider Transaction Confirmation Overlay (format-041) — DISCARDED 2026-11-20

format-041 ran its full 3-report evaluation (2026-11-18 → 2026-11-20)
and was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-035, format-038, format-040), reverted
per the auto-evolve rule. The rule never fired a single override in
any of its 3 evaluation reports — a dedicated per-ticker Form
4/insider-transaction search across all 18 tickers each session
(SecForm4, Bullfincher, StockTitan, QuantiSNow, OpenInsider, Fintel,
Quiver Quantitative, Arkolith, and the AFM register for ASML) found no
qualifying buy-cluster or outsized non-routine sale dated to any of the
3 evaluation sessions (Nov 17/18, Nov 18/19, Nov 19/20) — so the
decision reflects the rarity of a fully-qualifying same-session Form 4
setup within this 18-ticker universe, not a demonstrated defect in the
override logic itself. This is the 10th consecutive zero-fire discard
among this project's "confirmed-same-session-event override" family
(RSI-threshold format-012, golden/death-cross format-017, MACD
format-018, earnings format-020, extreme-volume format-021,
momentum-tilt format-030, gap-reaction format-034, intraday-snapshot
format-036, governance format-040, now Form-4 format-041). See the
2026-11-20 changelog entry for detail. This section is reverted to its
pre-2026-11-18 form (no Form-4 insider-transaction override rule).

### Ex-Dividend-Adjusted Move Confirmation Protocol (format-042) — DISCARDED 2026-11-25

format-042 ran its full 3-report evaluation (2026-11-20 → 2026-11-25,
spanning the weekday gap left by the Nov 23 report never making it
into the merged git history — see the 2026-11-24 report's Note 2) and
was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-035, format-038, format-040,
format-041), reverted per the auto-evolve rule. Unlike most of this
project's "confirmed-same-session-event override" discards, this was
not a zero-*fire* result but a zero-*opportunity* one: the rule's live
test candidates were genuine and well-documented throughout its run —
RTX's Nov 20 ex-dividend ($0.73/share, company press release plus 2
trackers) and MSFT's Nov 19 ex-dividend ($0.98/share) — but in all 3
evaluation reports (Nov 20 scoring the Nov 13 batch, Nov 24 scoring
the Nov 17 batch, Nov 25 scoring the Nov 18 batch) the underlying
5-day-lookback batch itself scored zero decisive verdicts for any of
the 18 tickers, so the rule never once had an actual verdict to
adjust. The chronic exact-date origin-price blackout didn't just
limit this rule's effect size, as with most prior discards — it
prevented the rule from being exercised at all. See the 2026-11-25
changelog entry for detail. This section is reverted to its
pre-2026-11-20 form (no ex-div netting rule); informally, netting a
confirmed ex-dividend amount out of a raw price change before
describing a move as "real" buying/selling pressure remains good
practice without a dedicated template section.

### Confirmed 52-Week-Extreme Anchor Protocol (format-043) — DISCARDED 2026-11-27

format-043 ran its full 3-report evaluation (2026-11-25 → 2026-11-27)
and was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-035, format-038, format-040, format-041,
format-042), reverted per the auto-evolve rule. The rule never found a
single qualifying application in any of its 3 evaluation reports — no
dated news item explicitly stating a ticker **closed** (as opposed to
touched intraday) at a new 52-week high or low within the active
5-day-lookback window was ever found, a clean 3-for-3 zero-opportunity
result (not a zero-fire one) despite a dedicated search each session.
This is the 4th consecutive exact-zero-delta DISCARD in a row
(format-040, format-041, format-042, now format-043). See the
2026-11-27 changelog entry for detail. This section is reverted to its
pre-2026-11-25 form (52-week-extreme closes are no longer a recognized
AS-scoring anchor channel; still usable as narrative/catalyst color
without a dedicated scoring mechanism).

### Credit-Rating Action Confirmation Override (format-044) — DISCARDED 2026-12-01

format-044 ran its full 3-report evaluation (2026-11-27 → 2026-12-01)
and was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-038, format-040, format-041), reverted
per the auto-evolve rule. The rule never fired a single application in
any of its 3 evaluation reports — a dedicated S&P/Moody's/Fitch
ratings-action search explicitly naming TSM/ASML/AMAT/LRCX, VST/CEG/NRG,
and LMT/RTX/BAH (the 10 tickers the experiment's own motivation called
out as most capital-intensive/relevant; NVDA/AMD/GOOGL/MSFT/META/OKLO/
SMR/PLTR were not explicitly searched in any of the 3 reports — caught
by an automated PR review, Codex, before this report merged) found
nothing dated within the window on any of the 3 sessions (only an
unrelated Fitch affirmation on Standard Chartered and an unidentified
sovereign S&P action surfaced) — so the decision reflects the rarity of
a qualifying same-session rating action within that searched subset,
not a demonstrated defect in the override logic itself; the 0-fire
outcome and the zero-delta DISCARD math are unaffected by this scope
correction. This is the 11th consecutive zero-fire discard among this
project's "confirmed-same-session-event override" family (RSI-threshold
format-012, golden/death-cross format-017, MACD format-018, earnings
format-020, extreme-volume format-021, momentum-tilt format-030,
gap-reaction format-034, intraday-snapshot format-036, governance
format-040, Form-4 format-041, now credit-rating format-044). See the
2026-12-01 changelog entry for detail. This section is reverted to its
pre-2026-11-27 form (no credit-rating-action override rule).

### Wire-Service Macro-Recap Priority Search Protocol (format-045) — DISCARDED 2026-12-03

format-045 ran its full 3-report evaluation (2026-12-01 → 2026-12-03)
and was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-035, format-038, format-040, format-041,
format-044), reverted per the auto-evolve rule. The protocol genuinely
worked as designed on 2 of its 3 reports — a full, confirmed macro
read on Dec 1 (S&P/Nasdaq/Dow all confirmed via AP/WTOP wire) and a
partial one on Dec 3 (Dow confirmed 2-source, ending a 7-session win
streak; S&P/Nasdaq found but in outright directional dispute between
sources) — and correctly produced nothing on Dec 2's total blackout.
Despite that, with AC/CV pinned at 100/100 since format-005 (Jun 22),
macro-section freshness alone cannot move CS; only AS can, and AS
remains gated entirely by the individual-ticker price blackout this
protocol explicitly did not target (by its own original design). See
the 2026-12-03 changelog entry for detail. This section is reverted to
its pre-2026-12-01 form (no dedicated wire-recap-priority search
rule); running a wire-service-style index-recap query first each
session remains available as informal good practice. The one concrete
byproduct of this experiment — the discovery that market-wrap
live-blogs sometimes name individual tickers with same-session
percentage moves in prose (the Dec 3 NVDA/Huang-testimony catch) — is
not lost: it motivates the format-046 activation immediately below.

### Market-Wrap Live-Blog Ticker-Move Protocol (format-046) — DISCARDED 2026-12-07

format-046 ran its full 3-report evaluation (2026-12-03 → 2026-12-07)
and was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-032, format-034, format-035, format-038,
format-040, format-041, format-044, format-045), reverted per the
auto-evolve rule. The protocol genuinely surfaced named-ticker color
on all 3 reports (NVDA Dec 3; NVDA/AMD Dec 4; NVDA/Tesla Dec 7) but,
by its own explicit design, never adopted any of it as a confirmed
exact-dollar close eligible for AS scoring — so it could not move CS
even in principle while AC/CV remain pinned at 100/100 since format-005
(Jun 22). Its one durable byproduct — Dec 7's discovery that
aggregator/syndication sites can independently corroborate an exact
NVDA close when primary US financial media carry only a percentage —
motivates format-047 immediately below. See the 2026-12-07 changelog
entry for detail. This section is reverted to its pre-2026-12-03 form
(no standing market-wrap-color-logging rule).

### International/Aggregator Closing-Quote Crosscheck Protocol (format-047) — DISCARDED 2026-12-11

format-047 ran its full 3-report evaluation (2026-12-07 → 2026-12-11,
with no report on 2026-12-09 or 2026-12-10 — the scheduled trigger did
not fire on either date, a gap distinct from the chronic data-source
blackout; see the 2026-12-11 changelog entry) and was DISCARDED:
3-report average CS 75.49 vs. baseline 75.49 (delta 0.00). Per this
project's exact-zero-delta precedent (format-015, format-023,
format-034, format-035, format-038, format-040, format-041, format-044,
format-045, format-046), reverted per the auto-evolve rule. The rule
fired once across its run — NVDA's Dec 4 close ($138.81/-7.81%),
confirmed via a German Nasdaq-closing-quote aggregator cross-checked
against a Bitget-sourced newsletter figure, adopted on report 1/3 (Dec
7) and correctly retained through report 2/3 (Dec 8, 0 new
applications — NVDA's Dec 7 close cleared confirmation via the
ordinary 2-source rule before format-047's wider eligibility was even
needed) and report 3/3 (Dec 11, 0 applications — no same-session
dollar-figure gap existed to crosscheck for any of the 18 tickers).
Despite the one genuine, durable fire, the effect was too small to
move a cumulative 1100+-decision AS denominator with AC/CV saturated
at 100/100 — the same "logic worked, CS didn't move" pattern as
several prior experiments in this family. This section is reverted to
its pre-2026-12-07 form (no dedicated aggregator-crosscheck rule); the
one real application (NVDA, Dec 4 close) is not retroactively undone,
consistent with how prior real-but-insufficient fires were treated on
their own DISCARDs.

### Confirmed Material-Disclosure Multi-Session Reaction Window (format-048) — DISCARDED 2026-12-16

format-048 ran its full 3-report evaluation (2026-12-11 → 2026-12-16,
with no report on 2026-12-15 — a scheduler gap, not a chronic-blackout
instance; see the 2026-12-16 changelog entry) and was DISCARDED:
3-report average CS 75.49 vs. baseline 75.49 (delta 0.00). Per this
project's exact-zero-delta precedent (format-015, format-023,
format-034, format-035, format-038, format-040, format-041,
format-044), reverted per the auto-evolve rule. The rule fired once
across its run — NVDA's confirmed Dec 9 Form 10-Q material-weakness
disclosure, reinforcing the standing WATCH classification on report
1/3 — and zero times on reports 2/3 and 3/3 (Jensen Huang's confirmed
Dec 10 classified testimony does not qualify, being testimony rather
than a filing; no other ticker produced a confirmed material SEC
filing in either window). With AC/CV saturated at 100/100 since
format-005 (Jun 22), the one real fire was too small to move a
cumulative 1100+-decision AS denominator — the same "logic worked, CS
didn't move" pattern as several prior experiments in this family. This
section is reverted to its pre-2026-12-11 form (no material-disclosure
multi-session reaction window); the one real application (NVDA, Dec 11
report) is not retroactively undone.

### Year-Tag Mislabel Guard (format-049) — DISCARDED 2026-12-18

format-049 ran its full 3-report evaluation (2026-12-16 → 2026-12-18)
and was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-038, format-040, format-041,
format-044, format-048), reverted per the auto-evolve rule. This was
this project's best-firing data-source-confirmation experiment by a
wide margin: **6 ordinary applications across its 3 reports** — LMT
and RTX (report 1/3, 2026-12-16, both discarded 2025-dated Benzinga
figures); AMD and PLTR (report 2/3, 2026-12-17, same pattern); NRG and
a repeat PLTR sighting (report 3/3, 2026-12-18). Report 3/3 also
surfaced a 7th, more consequential catch that falls outside the rule's
own designed scope: an *already-adopted standing anchor* (VST's
2026-12-16 "Dec 15, $168.25" figure, used to lift the format-022 hold)
was independently confirmed by two sources to be year-tagged 2025, not
2026 — a mislabel the rule never caught because it only screens newly
found candidates before adoption, not anchors already carried forward.
Despite this unusually strong firing record, CS still could not move —
the same "logic worked, CS didn't move" pattern as the rest of this
experiment family, given AC/CV saturation at 100/100 since format-005
(Jun 22). See the 2026-12-18 changelog entry for detail. This section
is reverted to its pre-2026-12-16 form (no year-tag mislabel guard on
newly-found candidates); the six ordinary applications and the VST
correction already made while it was active are not retroactively
undone, consistent with how prior real-but-insufficient fires
(format-019/028/029/031/032/033) were treated on their own DISCARDs.

### Standing-Anchor Retroactive Year-Tag Audit (format-050) — DISCARDED 2026-12-22

format-050 ran its full 3-report evaluation (2026-12-18 → 2026-12-22)
and was DISCARDED: 3-report average CS 75.49 vs. baseline 75.49 (delta
0.00). Per this project's exact-zero-delta precedent (format-015,
format-023, format-034, format-038, format-040, format-041,
format-044, format-048, format-049), reverted per the auto-evolve
rule. The rule made one genuine, consequential catch across its run —
VST's mislabeled "Dec 15, 2025" standing anchor, caught report 1/3
(Dec 18), corrected to a genuinely 2026-dated Dec 14 $127.60 figure
with the format-022 hold mechanically re-engaged the same day — but
reports 2/3 (Dec 21) and 3/3 (Dec 22) found zero further applications,
and even the one genuine catch could not move CS given AC/CV
saturation at 100/100 since format-005 (Jun 22). See the 2026-12-22
changelog entry for detail. This section is reverted to its
pre-2026-12-18 form (no standing-anchor retroactive year-tag audit
rule); the VST correction already applied while it was active is not
retroactively undone.

### Broad-Index Beta-Adjusted Proxy Scoring Protocol (format-051) — DISCARDED 2026-12-28

format-051 ran its full 3-report evaluation (2026-12-22 → 2026-12-28)
and was DISCARDED: 3-report average CS = (75.49 + 75.44 + 75.44) / 3 =
75.46 vs. baseline 75.49, delta −0.03 — still a DISCARD per this
project's near-zero/negative-delta precedent, though the figures have
now been corrected twice. First (2026-12-30): an automated PR review on
PR #97 found the Dec 18 batch's 13 own-price verdicts used stale
pre-Dec-18 origins, invalidating them, leaving only the 4 index-proxy
verdicts (AMAT/BAH/LMT/RTX) decisive (see the 2026-12-28 report's
Note 13). Second (2026-12-31): an automated PR review on PR #99 found
those remaining 4 index-proxy verdicts were *also* invalid — their own
origins (Dec 10/Dec 11) were likewise not genuinely Dec 18, and the
proxy itself was computed from a single day's index change rather than
the full origin-to-forward window return, which when computed properly
showed moves of +5.2% to +7.95%, not the <1% recorded (see the
2026-12-28 report's Note 14 and the 2026-12-31 changelog entry). The
rule's real record is therefore **0 validly-scored applications**, not
6/6: report 1/3 had 0 opportunities; report 2/3's 2 PLTR/RTX
applications (checking same-day index moves against the <1% band on
Dec 22/23, a distinct and still-valid design from the window-return
bug above) remain the only applications not implicated by either
correction; report 3/3's 4 applications are fully invalidated. The CS
decline across the 3-report window is therefore attributable to
ordinary AS noise from WATCH/AVOID tickers with confirmed own prices,
not to any demonstrated index-proxy success. See the 2026-12-28 and
2026-12-31 changelog entries for detail. This section is reverted to
its pre-2026-12-22 form (no broad-index proxy scoring rule); the 2
PLTR/RTX applications from report 2/3 are not retroactively undone,
consistent with how prior real-but-insufficient fires
(format-012/017/018/049/050, etc.) were treated on their own DISCARDs.

### Confirmed Broad-Rally Neutral-Signal Dampener (format-052) — DISCARDED 2026-12-31

format-052 ran its full 3-report evaluation (report 1/3 = 2026-12-29,
report 2/3 = 2026-12-30, report 3/3 = 2026-12-31) and was DISCARDED:
3-report average CS (75.44 + 75.44 + 75.44) / 3 = 75.44 vs. corrected
baseline CS 75.44 (delta 0.00). Per this project's exact-zero-delta
precedent (format-015, -023, -034, -035, -038, -040, -041), reverted
per the auto-evolve rule. The rule never fired a single dampening
application in any of its 3 evaluation reports. Report 3/3
(2026-12-31) initially appeared to produce 2 candidates (AMAT via the
Nasdaq proxy, LMT via the S&P 500 proxy), but a same-session automated
Codex review on this report's own PR (#99) found both used non-Dec-23
origins (Dec 21 and Dec 18 respectively) and corrected them to PENDING
before they ever reached the dampener test — so, as with reports 1/3
and 2/3, there were zero decisive candidates to test it against at
all. Both baseline_cs and the three per-report CS figures used above
are also corrected from this session's second retroactive fix (the
Dec 18 batch's remaining 4 index-proxy verdicts were separately found
invalid — see the 2026-12-28 report's Note 14 and the 2026-12-31
changelog entry): baseline_cs moves from 75.52 to **75.44**, and all
three evaluation reports' CS move from 75.52/75.52/75.50 to a flat
**75.44** throughout, since none of them ever added a valid new
decisive score. This is the 13th consecutive zero-or-near-zero-fire
DISCARD in this project's broader "confirmed-same-session/beta-
adjustment override" experiment family. This section is reverted to
its pre-2026-12-28 form (no broad-rally neutral-signal dampener); the
underlying format-051 sector/index-pairing convention it was built on
remains available as informal context (not a scored mechanism) for
Semiconductors/AI Compute (Nasdaq) and Defense AI (S&P 500).

### Energy-for-AI Index-Proxy Pairing Extension (format-053, ACTIVE since 2026-12-31, report 1/3 begins next session)

3-report KEEP/DISCARD against baseline CS 75.44 (today's twice-corrected
CS — see the format-052 entry above), reverted on DISCARD. Signal-logic
experiment, pre-approved by Malik
2026-08-20 (auto-evolve, no fresh approval needed). Motivated by a
standing gap: format-051/052's index-proxy mechanism was explicitly
scoped to AI Compute/Semiconductors (Nasdaq) and Defense AI (S&P 500)
only, citing "no established index pairing yet" for Energy for AI
(VST, CEG, OKLO, NRG, SMR) — the sector with this project's best
own-price data-recovery record (4-5 source confirmed closes most
sessions) but zero fallback mechanism on the sessions it does go dark.
Rule: when a WATCH-tier Energy-for-AI ticker has no confirmed own
price within the lookback window but a confirmed move in the
**Utilities Select Sector SPDR (XLU)** exists over the same window,
apply the identical format-051 small-move(<1%)="correct"/large-move
(>3%)="incorrect" logic using XLU's move as the proxy. For AVOID-tier
tickers in this sector (currently NRG, SMR), apply the standard
directional-match rule (matches if XLU moves in the bearish-confirming
direction by ≥1%, contradicts if it moves ≥1% the other way) using
XLU as the proxy in place of an own price. ACCUMULATE/SPECULATIVE-tier
tickers (currently VST, CEG, OKLO) are out of scope, consistent with
how format-051/052 never applied outside WATCH/AVOID tiers. Every
application is logged distinctly as "(XLU-proxy)" in the scoring
table, fully auditable and reversible on DISCARD. Effective starting
the 2026-12-31 report. Report 1/3 begins next session.

---

### Alerts
- Overbought/oversold conditions
- Golden cross / death cross
- Unusual volume
- Earnings within 2 weeks

### Self-Scoring
- Actionability Score (AC): X/100
- Coverage Score (CV): X/100
- Composite Score (if AS available): X/100
