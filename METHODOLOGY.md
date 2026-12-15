# METHODOLOGY.md

Authoritative source for all investment rules. Committed to
`aibotrea/pe-analyst-audit` before any position is logged.

Rules are not amended retrospectively. Changes are logged as new commits
to this file with rationale in the commit message. All prior versions
remain in Git history. The committed version of this file at the time a
position is logged is the methodology under which that position is
governed.

**Provenance.** This repository begins with this commit. An earlier build
of the platform ran a preparatory track from June 2026 under a prior
methodology. That record was retired before any quarterly publication and
its repository is archived and no longer public. No position, decision,
or outcome from that period carries into the record published here, and
no performance figure published here draws on it. The track record begins
at the first position logged under this document.

---

## 1  Platform Identity and Scope

### 1.1  Purpose

The PE Analyst Platform produces investment analysis on public REITs in
the APAC region and operates two parallel simulated portfolios on that
analysis. Both portfolios are auditable in public via the audit
repository and Substack publication. The platform is a personal
research and capability project; it does not place live trades, does not
hold client capital, and is not regulated.

### 1.2  Universe

In scope: equity REITs listed on the Singapore Exchange (SGX), Tokyo
Stock Exchange (TSE), Hong Kong Stock Exchange (HKEX), and Australian
Securities Exchange (ASX). Australian stapled securities are treated as
a distinct instrument type within the equity REIT scope.

Out of scope: REIT credit and bonds (insufficient publicly traded APAC
instruments with free price data); private real estate; non-REIT listed
property companies.

Universe membership is determined by structural filters applied to a
candidate set sourced from each exchange's REIT listing:

- Market capitalisation ≥ USD 300 million (FX-converted at the
  assessment date's spot rate)
- Average daily traded value ≥ USD 750,000 (60-day trailing)
- Trading history ≥ 200 trading days

The filters define the universe; the universe is therefore expected to
change over time as instruments cross thresholds. The universe table in
SQLite is the canonical source of truth.

Benchmarks (§8.7) are not universe members. They are held in their own
table, not in the universe table.

Universe maintenance: monthly drift check (Airflow `universe_maintenance`
DAG, 06:00 SGT on the 1st of each month). The drift check compares
yfinance metadata to the universe table and logs differences to
`universe_drift_log`. Additions and removals to the universe table
between rebuilds are recorded with `added_date` and `removed_date`;
backtests respect `removed_date` so universe state at any historical
`as_of` is recoverable.

Delisting handling: when a ticker is removed from an exchange (suspension
that becomes permanent, takeover completion, voluntary delisting), the
position is exited at the last available market price on that ticker.
The universe row is marked with `removed_date` set to the delisting
date.

### 1.3  Reporting Currency and Capital Base

Each track operates a simulated capital base of USD 10,000,000. All
performance, exposure, and risk metrics are computed in USD. Foreign
currency exposures are translated at the spot rate from the price
server's `get_fx_rate` at the relevant decision or report timestamp.
Historical valuation and attribution read point-in-time rates from the
`fx_history` table through the same interface, so a USD figure computed
for a past date uses the rate that prevailed on that date, not today's.
Distribution income is the single exception: its USD value is fixed at
the rate prevailing when it was posted and is never re-marked (§8.6).

Idle (uninvested) capital accrues daily at the FRED 3-month Treasury
Bill rate (series `DTB3`). The daily rate is `dtb3_annual / 365`,
matching FRED's published bond-equivalent yield convention. Accrual is
applied on each calendar day at the prior business day's published
DTB3.

Idle balance at any `as_of` is computed as:

```
idle = capital_base
        + realised_pnl_lifetime
        + accrued_cash_interest
        + distributions_lifetime
        − Σ value_usd_at_entry over open legs
```

Distributions (§8.6) are received as cash and are not reinvested, so they
enter the idle base and accrue DTB3 from the date of receipt onward.

The market-value term that appears in NAV (§8.5) cancels with the
invested-at-market subtraction in this identity, so idle is independent
of current prices. Every term above is either a constant or a booked USD
cash amount. Historical reconstruction of idle at any `as_of` is therefore
exact without historical price data.

### 1.4  Transaction Costs

25 basis points each way (entry and exit), applied without exception or
waiver, on the local-currency notional value of each trade. Costs are
deducted from cash at the moment of execution and recorded on the
position leg.

---

## 2  Twin-Track System

Two parallel portfolios run on identical inputs and inherit the same
universe, methodology, and reviewed memos. Their decision-making
mechanism differs.

| Aspect | Track A (Portfolio A) | Track B (Portfolio B) |
|---|---|---|
| Decision maker | GP agent — single LLM batch call per cycle | IC (operator) — per memo, with optional LLM challenge mode |
| Memo-flow actions | accept_as_proposed, accept_with_downgrade, reject | + no_action_timeout (Track B only) |
| Rebalance-flow actions | hold, partial_dispose, complete_dispose | + hold_inaction (Track B only) |
| Memo timeout | None | 7 days → no_action_timeout |
| Rebalance window | None (single batch) | 24 hours per position → hold_inaction |
| Vector log collection | gp_predictions | ic_feedback_corpus |
| Learning loop | Outcome-only (predictions vs realised) | Rationale + outcome |
| Override discretion | None | Permitted; logged at entry; auditable |

Track A is fully autonomous. Track B requires operator input on every
position decision and applies operator judgement that may differ from
the reviewed memo's implied action.

The two tracks operate independently in time. Track A's GP batch runs
on its weekly schedule regardless of Track B's queue state or operator
response timing. A Track B memo expiry or a Track B rebalance-window
timeout has no effect on the Track A position book.

### 2.1  Segregation

Track A and Track B share data sources, universe, framework,
reviewer-approved specialist memos, execution layer, and portfolio
accounting. They do not share decision logs.

Reviewer approval is a structural and quality gate — it validates
schema, gate identity, scenario monotonicity, thesis substance, risk
completeness, and invalidation specificity. The Layer 2 (semantic)
reviewer additionally retrieves prior IC feedback for the relevant
market from `ic_feedback_corpus` and includes it as context, so quality
standards calibrate against accumulated IC override patterns over time.
Reviewer approval is not an investment recommendation; investment
judgement is the responsibility of the GP (Track A) and IC (Track B).

From 23 November 2026 the reviewer separates what it draws from prior IC
feedback into two kinds. A gap in the memo that the feedback exposes (a
risk not covered, a scenario not modelled, a claim not explained) is
reported as an issue with the memo, without attribution. The IC's
investment views (whether to own a name, how large a position should be,
which names or sectors it prefers) are listed apart and are never passed
to the analyst. A memo revised under §7.3 can therefore close a gap that
IC feedback exposed. It does not carry the IC's view of the name into the
memo that Track A reads.

Architectural segregation is enforced two ways:

1. Static AST analysis. Track A code (`agents/gp/`) may not import from
   `agents/ic/*` or `memo_queue/*`. Track B code (`agents/ic/`) may not
   import from `agents/gp/*`. Both may import shared modules
   (`decisions`, `execution`, `portfolio`, `llm`, `quant`, `review`,
   `mcp_servers`, `orchestrator`).

2. Runtime instrumentation. A Track A decision log call must increment
   `gp_predictions` count and not `ic_feedback_corpus`. A Track B
   decision log call must do the reverse.

Both checks are part of the platform's continuous integrity suite and
must pass before any deployment that touches the decision path.

### 2.2  Override Discipline

Track B is the only track that may diverge from a reviewed memo's
implied action. Divergence is captured in the decision record at the
moment of entry — `executed_size_pct`, `reason_class`, `reason_text`,
and `binding_constraint` together describe the override. The decision
record is committed to the audit repository alongside the memo it
overrides. Overrides cannot be re-classified or re-explained after the
fact.

Track A does not override. The GP system prompt is the canonical
mandate; the LLM's structured output is parsed and validated against the
schema; any decision that does not match the schema is recorded as a
batch failure for later review and the next batch proceeds.

---

## 3  Quantitative Framework

Three layers computed in deterministic order on every memo.

### 3.1  Monte Carlo Simulation (Ornstein-Uhlenbeck)

Only the Ornstein-Uhlenbeck process is used for memo Monte Carlo.

10,000 iterations per seed; 5 seeds; results averaged across seeds.
Cross-seed mean range is reported alongside the result for stability
diagnosis.

Process: detrended Ornstein-Uhlenbeck on residuals.

```
dx_t = -theta * x_t * dt + sigma * dW_t
final return = base_return * horizon_years + x_T
```

`base_return` supplies the drift; OU adds mean-reverting noise around
zero. Theta is estimated from historical price data where the estimator
returns a stable value; where estimation is unreliable or data is
insufficient, theta defaults to `1.0 / horizon_years` and the use of
the default is recorded on the memo.

Rationale: REIT total returns exhibit mean reversion at investment-
relevant horizons (occupancy mean-reverts; cap-rate moves are bounded by
underlying rent; distributions stabilise around AFFO). A normal random
walk produces horizon variance that grows linearly; the OU asymptote at
`sigma² / (2 * theta)` captures the bounded nature of REIT total-return
dispersion.

Self-audit: the closed-form variance `(sigma² / (2 * theta)) *
(1 - exp(-2 * theta * T))` is computed alongside the simulation. The
simulated standard deviation must fall within 5% of the closed-form
value or the simulation is flagged.

Outputs: simulated mean return, standard deviation, empirical PGain
(fraction of paths with positive return), the closed-form standard
deviation (for self-audit), the cross-seed mean range (for stability
assessment), and the theta value used.

### 3.2  PGain

PGain is the probability of positive return over the simulation horizon.

```
PGain = 1 - Φ(-E(R) / σ)
```

computed from the simulated mean return and standard deviation. PGain
is the platform's primary conviction metric and maps to the conviction
table (§4.1).

Worked example: `E(R) = 21%`, `σ = 20%`. `Z = -0.21 / 0.20 = -1.05`.
`PGain = 1 - Φ(-1.05) ≈ 0.853`. A high `E(R)` with high volatility
can have a lower PGain than a modest `E(R)` with low volatility; PGain
penalises uncertainty regardless of upside potential.

### 3.3  CAPM

`required_return = Rf + β(Rm - Rf)`; `alpha = E(R) - required_return`.

*In force from 15 December 2026 (UTC).* `Rf` is the current FRED DTB3
rate. `β` and `Rm` are computed by the platform, not by the analyst,
against the REIT ETF of the primary benchmark (§8.7) that serves the
name's market: 1343.T for Japan, VAP.AX for Australia and CFA.SI for
Singapore and Hong Kong. `β` is the OLS slope of the name's daily log
returns on the ETF's, on common dates over a trailing 252-trading-day
(approximately 12-month) window, each in its own quote currency. `Rm`
is the same ETF's trailing 5-year (1,260-trading-day) total return, an
annualised log return with distributions reinvested on the ex-date.
§3.4 states when IASP.L is used instead, and the caveat.

The analyst is given both values and copies them. After the memo is
written, the platform sets `β` and `Rm` from its own values, recomputes
alpha from the memo's `E(R)` and `Rf`, and records in the memo the
benchmark used, the basis (own market, fallback or not available) and
any value the analyst wrote differently.

Before 15 December 2026, `β` was measured in the same way against
IASP.L, and this section said that `Rm` was IASP.L's trailing 5-year
return computed by the returns module. In practice the analyst derived
`Rm` itself from IASP.L's stored prices: the latest memos of 90 names,
dated from 15 November to 14 December 2026, carry 22 different values of
`Rm`, from −4.49% to −3.88%, all on price alone. Those memos are not
restated.

CAPM output is supporting context, not the primary conviction driver.
PGain governs sizing; CAPM informs the narrative case. Conviction and
position size do not use `β`, `Rm` or alpha (§4.3).

**A hurdle below the risk-free rate.** On 15 December 2026 the 5-year
total return of each of the four ETFs was below `Rf` (1343.T +0.19%,
VAP.AX +3.33%, CFA.SI −2.53% and IASP.L −0.50%, against 4.26%), so the
required return was below the risk-free rate for every name with a
beta. Alpha measured against such a hurdle is larger than the return
over cash. The mechanical review records a note on each memo where this
holds and does not fail the memo. `Rf` is the US dollar T-bill rate,
while `Rm` and the name's returns are in local currency; this change
does not address that mismatch.

### 3.4  Benchmark Beta and Currency-Basis Caveat

*In force from 15 December 2026 (UTC).* Each name's beta and `Rm` are
measured against its own market's ETF in the primary benchmark (§3.3,
§8.7). **IASP.L** (iShares Asia Property Yield UCITS ETF, LSE-listed,
GBP-denominated) is the fallback.

Treatment:

- **Fallback to IASP.L** when the own-market ETF cannot be used: no ETF
  serves the market; the ETF has no stored close in the seven days
  before the memo date; it has fewer than 30 daily returns in common
  with the name; it has fewer than four years of closes in the `Rm`
  window; or a calendar year in that window has no distribution stored,
  which would leave the total return incomplete. Beta and `Rm` then both
  use IASP.L on the same rules, and the memo states the fallback and
  its reason.
- **Not available** when IASP.L cannot be used either, for example for a
  name listed for fewer than 30 trading days. Beta, `Rm` and alpha are
  then null, and the memo says why.
- Beta is classified as **Category B** (derived estimate; methodology
  disclosed). Every memo carries a `beta_caveat` entry in
  `key_assumptions`, written by the platform, that names the benchmark
  used or says that the inputs are not available. The memo schema
  rejects a memo whose caveat does not, and the mechanical review also
  rejects a memo whose beta or `Rm` differs from the platform's values.
- The ETFs' distributions before the blend's inception (12 July 2026)
  are read from a separate table, loaded once from the data vendor for
  ten years; a distribution repeated within five days at the same
  amount is left out. Later distributions are those the platform books
  for the reports (§8.7). The separate table is used only for `Rm`.

**Currency basis.** A name and its own-market ETF are usually quoted in
the same currency. Where they are not, for example a Hong Kong REIT
against CFA.SI in Singapore dollars, beta also absorbs the co-movement
of the two currencies, and the caveat says so. On the IASP.L fallback, a
REIT's local-currency closes are regressed on IASP.L's GBP-denominated
closes, so beta absorbs both property co-movement and FX co-movement,
and CAPM alpha inherits the FX noise. No series is FX-adjusted, and beta
is computed on prices, not on distribution-adjusted returns.

Before 15 December 2026 IASP.L was the beta benchmark for every name,
under the currency caveat above. Measured on prices to 14 December
2026, the median beta against the own-market ETF was 0.88 in Japan
(0.57 against IASP.L), 0.61 in Australia (0.61), 0.85 in Singapore
(0.36) and 0.99 in Hong Kong (0.61), and the median correlation was
higher in every market.

**Scope.** This section governs beta and `Rm` in the memo. The
performance comparison (§8.7) restates every benchmark to USD and
measures it on total return. The two uses apply different transforms
to the same series, and the caveat above does not carry across to the
published performance comparison.

### 3.5  Input Classification

Every memo input is classified. Pydantic memo schema rejects memos that
omit classification.

| Category | Definition | Examples |
|---|---|---|
| A | Observed public data | Closing price, published DPU, filed leverage ratio |
| B | Derived estimates with disclosed methodology | Beta vs benchmark, NAV from DCF, forward DPU forecast |
| C | Model assumptions requiring disclosed basis and sensitivity | Terminal cap rate, discount rate, growth rate beyond consensus |

Category A inputs are not debatable — they are what the filings or the
market say. Category B inputs are reproducible — anyone applying the
same method to the same observed data should reach the same number.
Category C inputs are where analytical judgement lives.

**Fundamentals block.** *In force from 9 December 2026 (UTC).* Where the
platform holds checked figures from the issuer's latest results filing,
the analyst receives them in a fundamentals block: each figure with its
value, unit, period, basis, source filing and a verbatim quote from that
filing. The platform extracts the figures once for each results filing and
accepts a figure only if the quote is found in the filing and the value is
found in the quote. Figures from the block are Category A. The block also
gives a trailing yield: the latest reported DPU, annualised, divided by
the last stored close (at most 10 days old). It is computed from two
observed figures, is used as Category A, and the block states the formula.

Each Category C input must state, in the memo:

- The specific assumption (e.g. "rental growth of 3% p.a. for years 1-3")
- The basis for the assumption (e.g. "5-year historical average for
  Singapore CBD office is 2.8%; URA planning pipeline suggests
  tightening supply")
- The sensitivity (e.g. "PGain falls from 0.78 to 0.62 if growth is 1%
  for the first three years")

A memo with a high proportion of Category C inputs should carry lower
conviction, captured via the qualitative gates (§3.6).

*Future enhancement.* The current memo schema validates the
classification field on each input but does not enforce per-Cat-C
sensitivity disclosure. Schema-level enforcement of the
assumption / basis / sensitivity triplet is a planned tightening.

### 3.6  Qualitative Gates

Qualitative gates supplement the quantitative chain. Each gate carries
a `status`, an `override` integer in `[-2, 0]` (downward only), and a
`rationale`. Gate identity is checked against
`analysis/equity_reit_framework.json` — a gate id that is not in the
framework registry is rejected at the mechanical reviewer.

*Revised from 9 December 2026 (UTC).* The framework has five gates. A
gate's status is `pass`, `fail` or `info` (evidence missing). A fourth
status, `flag`, applies only to the two gates scored by the platform.

**Gates scored by the platform.** Where the fundamentals block (§3.5) holds
their inputs, the platform sets the status and evidence of two gates, and
the analyst cannot change them.

- *Leverage within limit.* The issuer's stated ratio, quoted from the
  filing, against the limit for its market: Singapore 50% aggregate
  leverage and an interest cover of at least 1.5x (MAS, 28 November 2024);
  Hong Kong 50% gearing (SFC); Japan 55% and Australia 40%, which are
  platform conventions, not regulatory limits. The memo cites the basis of
  each limit. Where a Japanese filing states no ratio, the platform
  computes debt over total assets from the balance sheet and marks the
  result as computed. The platform also recomputes debt over total assets
  as a check, and shows a gap of more than 1 point.
- *Distribution coverage.* The share of the distribution not paid from the
  period's recurring earnings: `pass` at 10% or less, `flag` above 10% up
  to 25%, `fail` above 25%. Australia: 1 − FFO / DPU. Japan: 1 − recurring
  earnings / distribution, where recurring earnings are net income less
  gains on property sales, plus losses on sale and impairments;
  distributions in excess of profit and draws on reserves count as
  non-recurring. Singapore and Hong Kong: one-off gains, income support
  and released retentions, as a share of the distribution, taken from the
  distribution statement. An amount labelled "distribution from capital"
  is shown with the issuer's explanation and not counted, because it is a
  tax classification of overseas income. Where an input fails its check,
  the status is `info`.

Where no block exists for a name, the analyst scores all five gates from
the evidence available, with `pass`, `fail` or `info`.

**Gates scored by the analyst.** Sponsor quality, asset quality and
concentration, and management alignment take `pass`, `fail` or `info`
only.

**Override.** The override on every gate is the analyst's judgement,
including on the two gates scored by the platform. Where one of those two
is at `flag` or `fail`, or an override is applied to it at any status, the
analyst gives a reason of 20 to 1,200 characters (`override_reason`), and
the mechanical reviewer rejects a memo without one. The platform does not
recompute conviction from gate status.

Cumulative override floor is `-4` across all gates; per-gate maximum is
`-2`. Override is downward only — gates can reduce conviction below the
quantitatively-implied score, never raise it above.

---

## 4  Conviction and Sizing

### 4.1  Conviction Score to Target Weight

| Conviction score | Target ticker weight |
|---|---|
| 1 | 1% |
| 2 | 3% |
| 3 | 5% |
| 4 | 8% |
| 5 | 12% |

This mapping is implemented in `quant/scoring.py::get_conviction()` and
referenced (not redefined) by every consumer in the platform.

### 4.2  PGain Floors per Conviction Score

PGain must meet a minimum threshold to support each conviction score:

| Conviction score | PGain floor |
|---|---|
| 5 | ≥ 0.85 |
| 4 | ≥ 0.70 |
| 3 | ≥ 0.55 |
| 2 | ≥ 0.40 |
| 1 | (no floor) |

PGain below 0.40 yields a conviction of 1 by floor, regardless of other
inputs.

### 4.3  Conviction Semantics

Memo conviction expresses a standalone view of instrument merit on
quantitative inputs after qualitative gate overrides. The
conviction-implied target ticker weight is the post-decision target,
not a transaction delta. The GP or IC reconciles the implied target
with the current portfolio state, and the execution layer computes the
implied transaction:

- target > current → acquire delta
- target < current → trim delta
- target = current → no-op

---

## 5  Hard Caps and Floors

Caps are enforced at the input layer. The effective ceiling for a
candidate position is computed at every action prompt as the minimum of
the four binding caps applied to the current portfolio snapshot. The
operator (Track B) and the GP system prompt (Track A) cannot size above
the ceiling. The decision schema additionally records observed
concentration as data — caps are hard at the input layer; the schema
captures shape; periodic calibration reviews analyse any retrospective
breach patterns.

| Constraint | Limit | Source |
|---|---|---|
| Single position | 12% (= conviction-5 ceiling) | `portfolio/cap_arithmetic.py::SINGLE_POSITION_CAP_PCT` |
| Country exposure | 35% | `COUNTRY_CAP_PCT` |
| Sector exposure | 30% | `SECTOR_CAP_PCT` |
| Total invested | 95% (cash floor 5% implied) | `TOTAL_INVESTED_CAP_PCT` |
| Min position | 1% (= conviction-1 floor) | `MIN_POSITION_PCT` |

When a memo's conviction-implied target exceeds the effective ceiling,
the GP or IC has four options:

1. **Downgrade.** Size at or below the ceiling. `accept_with_downgrade`
   with `reason_class = downgrade_concentration` and `binding_constraint`
   naming the binding cap.
2. **Reject.** `reason_class` in the reject family.
3. **Make room.** Trim other holdings to lift the ceiling, then accept
   at conviction-implied target. `dispose_list` entries carry
   `reason_class = make_room`. Track B only — the GP equivalent is the
   Phase A → Phase B → Phase C iterative subtractive flow within the
   batch evaluator. In it, purchases of the cycle are withdrawn or made
   smaller before any holding is sold (§5.2), and a sale of a holding is
   subject to the cost-to-trade test (§5.1).
4. **Defer.** Track B may return the memo to the queue. Track A's batch
   does not defer; it produces a decision per memo or records a
   validation failure.

Below the conviction-1 floor (1%), the action is `reject_capacity`.

### 5.1  Cost-to-Trade Test (Track A)

*In force from 22 November 2026 (UTC). Revised from 3 December 2026 (UTC)
with §5.2.* When the purchases the GP accepts in a cycle would breach a
cap, the batch evaluator restores compliance by withdrawing purchases, by
selling holdings, or both (§5.2). Withdrawing a purchase costs nothing,
because nothing has been bought. A sale of a name held before the cycle,
made so that a new purchase can stand, is a switch: 25 basis points to
sell and 25 to buy (§1.4), 50 basis points of the amount switched.

A switch stands only if it passes a test computed in code. The model
proposes which holding to sell. It does not apply the test and cannot
waive it.

**The test.** Let A be the holding proposed for sale and B the purchase it
would fund.

```
the sale of A stands only if   rel(B) − rel(A)  >  2.5 points a year
```

`rel(x)` is the expected return of x less the median expected return of
its market. Expected return is the 12-month, local-currency figure from
the quantitative chain of the name's latest reviewer-approved memo. The
market median is taken over the latest reviewer-approved memo of every
name in that market at the cycle date; where a market has fewer than three
such names, the median across all markets is used. Names are compared with
their own market first because expected return is a local-currency figure
and its level differs between markets.

**The hurdle.** The general form is

```
hurdle = m + 2c × 365 / H
```

where `2c` is the 0.50% cost of the switch, `H` the planned holding period
in days and `m` an allowance for estimation error, in points a year. `H`
is set at 365 days, the horizon of the memos, and `m` at 2.0 points, which
gives 2.5. The allowance was set against measurement: between successive
memos on the same name the expected-return estimate moved by a median of
0.9 points, and the changes had a standard deviation of 1.5 points (446
pairs, July to November 2026). A gap smaller than the allowance cannot be
told apart from that movement. A gap equal to the hurdle fails.

**No current view of the holding.** If the holding has no
reviewer-approved memo, or its latest is more than 30 days old at the
cycle date, the test fails and the holding is kept.

**Pairing.** A sale is tested after the cycle's withdrawals have been
applied, and only if a cap is still breached (§5.2). Each proposed sale is
tested against the weakest surviving purchase among those that add weight
to a cap the sale would ease: the one with the lowest market-relative
expected return. If the test fails, that purchase is rejected and the test
is repeated against the next weakest. A sale that is still needed for
compliance when no purchase is left to reject stands untested, because the
caps above are hard limits. A proposed sale that compliance does not need
is dropped. That includes a sale which passed the test against a purchase
that was rejected later in the cycle (§5.2).

**Scope.** The test applies to cap-resolution sales only. Disposals in the
weekly rebalance (§9.1) are exits on the thesis and are not tested. Track B
is not subject to the test; the operator decides.

**Recording.** A purchase blocked by the test is recorded as a `reject`
with `reason_class = reject_capacity`. Its reason text states the
comparison, or why none could be made. The outcome of every test is stored
with the cycle in the platform database; it is not published in this
repository.

**What the test is not.** It compares two estimates. It is not a forecast,
and the hurdle is a policy setting. Its effect is read each quarter
against 2026Q3 from three figures the quarterly review already reports
(§13.1): transaction charges as a share of opening NAV, the holding period
of positions sold, and turnover.

*Future enhancement.* The review does not yet report the return on the
holdings the test kept against the purchases it blocked.

### 5.2  Withdrawals and Sales in Cap Resolution (Track A)

*In force from 3 December 2026 (UTC).*

When cap resolution runs, nothing in the cycle has yet been bought. The GP
can do two different things to bring the portfolio back within its caps,
and they are recorded differently.

**Withdrawal.** A purchase accepted in the cycle is made smaller or
cancelled. It costs nothing. A withdrawal reaches only what the cycle
added: it can take a name back to the weight it had before the cycle and
no lower. It is recorded on the purchase itself, not as a sale. A
cancelled purchase becomes a `reject` with `reason_class =
reject_capacity`. A purchase made smaller becomes an
`accept_with_downgrade` with `reason_class = downgrade_concentration` and
the binding cap named. The reason text states the withdrawal and the GP's
reason for it. A purchase left with less than one board lot to buy (§8.3),
or a new name left below the minimum position (§5), is cancelled.

**Sale.** Part or all of a holding that was in the portfolio before the
cycle is sold, to a weight below the one it had before the cycle. It is
recorded as a `cap_resolution_a` decision and is subject to §5.1.

**Order.** Withdrawals are applied first, in the order the GP gives them,
until the caps are met. A sale is considered only if a cap is still
breached. Where the GP proposes to take a holding below its weight before
the cycle, and that holding was topped up in the cycle, the top-up is
withdrawn first and the caps are checked again before the sale is tested.
A name is not bought and sold in one cycle.

**Applied in code.** The GP proposes. The split between withdrawal and
sale is made in code from each name's weight before the cycle, whichever
of the two the GP calls its proposal. No sale can be recorded for a name
that was not held before the cycle.

**No sale without a purpose.** Before the cycle's decisions are recorded,
the portfolio is rebuilt from its state before the cycle and the purchases
that finally stand. A sale stands only if a cap would be breached without
it.

**Check before recording.** Before a sale is recorded and published, the
platform confirms that the position to be sold exists. If it does not, the
decision is not recorded and the run is reported as failed (§10.2). The
same check applies to sales in the weekly rebalance (§9.1) and in Track B.

Before 3 December 2026 a withdrawal was written as a sale of the same name
and cancelled against its purchase afterwards. In two cycles that step
left a sale standing after every purchase in the cycle had been rejected.
See `corrections/2026-12-03-track-a-sales-without-a-purchase.md`.

---

## 6  Decision Vocabulary

The decision schema is the single source of truth tying GP, IC,
rebalance, execution, and quarterly review scoring together. Every
decision across both tracks is recorded as a `DecisionRecord` and
persisted to the `decisions` SQLite table.

### 6.1  Flow Contexts

| Flow context | Track | Source | Notes |
|---|---|---|---|
| memo_triggered_a | A | Specialist memo (reviewer-approved) | Single GP batch over pending memos |
| memo_triggered_b | B | Specialist memo (reviewer-approved) | Per-memo IC decision via queue |
| rebalance_a | A | Weekly Track A rebalance batch | Sunday 19:00 SGT cycle |
| rebalance_b | B | Per-position 24h Track B window | Operator decides each via IC CLI |
| cap_resolution_a | A | GP subtractive iteration during batch | Sale of a holding held before the cycle, to clear caps for new accepts; subject to §5.1 and §5.2. A purchase of the cycle is withdrawn on its own record, not sold (§5.2) |

### 6.2  Actions

| Action | Memo flow | Rebalance flow | Track restriction | executed_size_pct |
|---|---|---|---|---|
| accept_as_proposed | Yes | No | Both | = conviction_implied_pct |
| accept_with_downgrade | Yes | No | Both | < conviction_implied_pct |
| reject | Yes | No | Both | None (no transaction) |
| no_action_timeout | Yes | No | Track B only | None (memo expired) |
| hold | No | Yes | Both | None (position unchanged) |
| hold_inaction | No | Yes | Track B only | None (rebalance window passed) |
| partial_dispose | No | Yes | Both | New target weight, < current |
| complete_dispose | No | Yes | Both | 0.0 (full exit) |

`executed_size_pct` is the post-decision target ticker weight, not the
transaction size.

### 6.3  Reason Classes

Reason class is required on every decision. The vocabulary is fixed:

| Reason class | Used with |
|---|---|
| accept_routine | accept_as_proposed (standard accept within caps) |
| accept_caveated | accept_as_proposed (accept with explicit caveats) |
| downgrade_concentration | accept_with_downgrade (cap-driven; `binding_constraint` required). Includes a purchase made smaller in cap resolution (§5.2) |
| downgrade_judgement | accept_with_downgrade (judgement-driven; `binding_constraint` must be null) |
| reject_thesis_disagreement | reject |
| reject_better_alternative | reject |
| reject_capacity | reject (below conviction-1 floor after ceiling; no capacity can be made for the purchase: §5.1; or the purchase was withdrawn in cap resolution: §5.2) |
| reject_other | reject |
| invalidation_triggered | partial_dispose, complete_dispose (rebalance) |
| thesis_decay | partial_dispose, complete_dispose (rebalance) |
| make_room | dispose_list entries on accept_as_proposed / accept_with_downgrade (IC only) |
| hold_thesis_intact | hold (rebalance) |
| cap_resolution | cap_resolution_a dispose_list entries |

`binding_constraint` is required only when `reason_class =
downgrade_concentration` (names the binding cap) or
`flow_context = cap_resolution_a` (names the cap the dispose was
intended to resolve). For `downgrade_judgement` it must be null.

### 6.4  Dispose List Semantics

- Allowed on `accept_as_proposed` and `accept_with_downgrade` (make-
  room trims that ride alongside a new acquisition; IC only). Each
  entry must use `reason_class = make_room` and cannot reference the
  memo ticker.
- Required exactly one entry on `partial_dispose` and `complete_dispose`.
  The entry ticker must match the decision ticker and the entry mode
  must match the action.
- Empty for all other actions.

### 6.5  Reason Text Minimum

Memo-flow decisions: reason_text ≥ 50 characters.
Dispose-entry reason_text: ≥ 30 characters.

### 6.6  Stable Identifiers

| Identifier | Format |
|---|---|
| memo_id | `{ticker}_{as_of}_{framework_version}_{md5(content)[:12]}` |
| decision_id | `{track}_{flow_context}_{ticker_safe}_{ts}_{hash[:8]}` |
| cycle_id | `A_cycle_{decided_at_iso}_{md5(memo_ids)[:8]}` (Track A batch only) |

Re-running on identical inputs produces identical IDs. ChromaDB upsert
is idempotent on these IDs. Track B records and rebalance records
carry `cycle_id = null` (schema-enforced).

### 6.7  Framework Version

Every memo carries `framework_version` (e.g. `equity_reit_v1@1.1`)
populated from `analysis/framework.py::get_framework_version()`. The
field name in the memo JSON is `framework_slug`. Decisions also carry
the framework version under which the memo was produced. Version 1.1,
from 9 December 2026 (UTC), changed the leverage and coverage gates
(§3.6); memos before it carry 1.0.

---

## 7  Memo Generation Cadence

### 7.1  Trigger Model

Memos are generated on an event-driven basis with time-based ceilings
and a daily cap. Memo generation is not on a fixed batch schedule —
memos enqueue individually as generated.

Triggers (priority order):

1. Filing-event arrival for a held position → ticker queued for the
   next morning's specialist batch.
2. Held position with no reviewer-approved memo in the last **21 days**
   → forced refresh queued. From 22 November 2026 a memo that failed
   review does not count as a refresh; the name is retried once the
   minimum interval (§7.2) allows. Before that date a failed memo reset
   the 21 days, and a held name could go more than a month without a
   usable memo.
3. Filing-event arrival for an unheld universe ticker → queued.
4. Unheld universe ticker with no memo refresh in the last **90 days**
   → forced refresh queued.

### 7.2  Daily Generation Cap

A maximum of **5 memos per day** is generated. When the cap binds,
prioritisation follows the trigger order above. Surplus rolls to the
following day. The 21-day held ceiling ensures the rebalance flows
always operate on a recent thesis view.

**Minimum interval.** From 3 September 2026 a name is not eligible for a
new memo until seven days after its last, whichever trigger applies.
Before that date a new filing could trigger a fresh memo on the same name
on consecutive days, which crowded other names out of the daily cap.

### 7.3  Memo Review and Distribution

Each generated memo passes the two-layer reviewer. The mechanical layer
is deterministic, and a memo that fails it goes no further. The semantic
layer returns one of three verdicts: `approve`, `revise` or `reject`.

*In force from 23 November 2026 (UTC).*

- `approve`: the memo passes.
- `reject`: the memo fails. It is not revised. A verdict that cannot be
  read also fails the memo.
- `revise`: the analyst revises the memo once, with the reviewer's issues
  and suggestions in front of it, and the revised memo is reviewed again.
  On the second review `approve` and `revise` both pass and `reject`
  fails. There is no second revision.

**The revision changes words only.** The analyst may rewrite the thesis,
the risks, the invalidation condition and the wording of its assumptions
and scenarios. It has no tools and no new data. The conviction score, its
label and target weight, every qualitative gate, the quantitative chain
and every number in the assumptions and scenarios are restored in code
from the original memo after the analyst replies, so a revision cannot
change them. Conviction is set once, by the quantitative chain and the
gates (§4.3).

**A revision that cannot be used is discarded.** That is a revision that
breaks the memo schema or fails the mechanical layer, cannot be read,
refers to the review or to the IC, or whose second review cannot be read.
The original memo then stands and passes, carrying the first review's
notes.

**A memo that passes on `revise` carries the reviewer's reservations.**
The reviewer's verdict, scores and issues are stored with the memo in the
platform database and shown to the IC before it decides. They are not
part of the memo and are not published in this repository. The GP is
given the memo, not the notes. Whether a memo's conviction is warranted
by its evidence is a judgement for the GP and the IC (§2.1). The reviewer
records its view and does not decide the question.

**The revised memo replaces the original.** It has its own `memo_id`, is
the memo both tracks receive and is the memo published with any decision.
The original is kept in the platform database, marked as superseded, and
is neither distributed nor published. A revision is not a new memo for
the daily cap or the minimum interval (§7.2).

**"Reviewer-approved"**, wherever this document uses the term, means a
memo that passed review under the rule in force when it was reviewed.

Before 23 November 2026 only `approve` passed, a `revise` verdict failed
the memo, and nothing was returned to the analyst. Of 548 memos stored to
that date, 37 failed review: 8 of 359 from July to September and 29 of
189 from October.

A memo that passes is enqueued to the Track B memo queue. Track A's GP
batch evaluator reads passed memos from the `analyst_outputs` ChromaDB
collection (cross-referenced against the `decisions` table to exclude
already-decided memos) on each cycle.

### 7.4  Memo Expiry (Track B)

A Track B memo enqueued for IC review expires 7 calendar days from
enqueue. Unprocessed expired memos generate a `no_action_timeout`
decision in the Track B log via the queue sweep (daily, 08:00 SGT).

---

## 8  Execution, Position Accounting, and Performance Measurement

### 8.1  Multi-Leg Position Model

A position in a ticker on a track is composed of one or more **legs**.
Each leg corresponds to one acquisition decision and records its own
entry date, entry price, units, cost basis, decision id, and status
(open / closed). The composite uniqueness is `(track, ticker,
entry_date, decision_id)`.

Multiple legs exist when a ticker is acquired more than once on the
same track — for example, an initial conviction-3 acquisition followed
by an upgrade to conviction-4 that triggers an additional acquire delta.
Per-leg cost basis is preserved through partial trims.

### 8.2  Disposal — FIFO

Disposals draw down legs in first-in-first-out order across the legs
open at the time of disposal. A `partial_dispose` that fits inside the
first leg leaves later legs untouched. A larger partial closes earlier
legs in their entirety and reduces a later leg by the remainder. A
`complete_dispose` closes all legs of the ticker on that track.

Realised P&L is recorded **per leg**, not at ticker level. This is the
cost-basis-preserving accounting required for honest attribution.

`realised_pnl_usd` accumulates over the life of the leg. It is null until
the leg's first disposal; each partial trim adds that trim's realised
P&L; the final close adds the closing P&L. The leg's cost basis
(`value_usd_at_entry`) is pro-rated down at each partial trim, so the
units still held carry their proportionate share of the original cost.

A leg that is still **open** can therefore already carry realised P&L,
booked on earlier trims. Any NAV or attribution computation that sums
realised P&L must include open legs. Filtering to closed legs alone
silently drops the entire trim book, and the resulting error is
directional — it flatters a track that trims into strength and penalises
one that does not.

### 8.3  Board-Lot Rounding

Acquisitions and disposals round share counts to each market's minimum
trading lot. Lot sizes are stored as a per-ticker `board_lot` column on
the universe table, with the per-market default as a fallback for any
unspecified ticker:

| Market | Default lot |
|---|---|
| Singapore | 100 |
| HongKong | 1000 |
| Japan | 1 |
| Australia | 1 |

The Japan default was 100 until 5 August 2026. J-REIT investment units
trade singly, so the default was corrected to 1 from that date. Positions
sized before it were rounded to lots of 100.

### 8.4  Price Capture

| Track | Execution price |
|---|---|
| A | Quote at GP decision timestamp via `get_execution_price` (atomic) |
| B | Quote at IC approval timestamp via `get_execution_price` (atomic) |

Track B remote operators decide within a 24-hour window per memo or
rebalance position; the price is captured at the operator's actual
decision timestamp, not the window-open time.

A 3% price staleness gate applies to Track B: if the quote at decision
time differs from the quote at memo-generation time by more than 3%,
the operator is alerted and the memo's quantitative inputs are
re-evaluated before execution.

### 8.5  NAV Computation

```
NAV = capital_base
    + realised_pnl_lifetime
    + unrealised_pnl
    + accrued_cash_interest
    + distributions_lifetime
```

`realised_pnl_lifetime` sums `realised_pnl_usd` across **all** legs, open
and closed (§8.2).

`accrued_cash_interest` accrues daily on idle USD at the simple-interest
daily rate (§1.3). Inter-day compounding arises implicitly through the
NAV→idle path: NAV includes prior accrued interest, so each day's idle
USD opens at a slightly higher base. Accrual is applied on each calendar
day, including weekends and holidays, at the prior business day's
published DTB3 rate.

`unrealised_pnl` is computed at the close of each business day for
reporting and rebalance purposes.

**Stored prices.** A stored closing price is the price at which the
security traded on that day. It is not adjusted for distributions, which
are booked in the ledgers (§8.6, §8.7), and it is not restated when a
later distribution or split occurs. The daily update re-reads the last
five sessions, because the data vendor publishes some closes late; once
a date has left that window its stored close is final. Splits and
consolidations are recorded in their own table. Valuation multiplies
the units held on a date by that date's close and needs no adjustment.
Wherever the prices of two dates are compared (volatility and beta,
the scoring of decisions, the market backdrop of the quarterly review)
the split table is applied, so that a split is not read as a price
move. A split in a held name raises an alert; the position's units are
not adjusted automatically.

`distributions_lifetime` is the gross USD value of every distribution
received, fixed at posting FX (§8.6). It is a term **distinct** from
`accrued_cash_interest`: the former is income received from the holdings,
the latter is interest earned on idle cash — including on distribution
cash, once received.

---

### 8.6  Distribution Accounting

APAC REITs distribute a large share of their total return as income. A
price-only book would understate the return of the strategy it claims to
measure, so distributions are booked explicitly.

**Entitlement.** A distribution is booked to a leg if the leg was held on
the distribution's **ex-date**. Units held on the ex-date determine the
entitlement; units acquired after it do not participate.

**Amount.** Distributions are booked **gross**. Withholding tax is not
modelled. Several APAC jurisdictions levy withholding on REIT
distributions paid to a non-resident holder, so the income recorded here
is larger than the income a real non-resident investor would net. This is
a disclosed simplification, not an oversight: it applies uniformly across
the universe and across both tracks, and it is stated here so that no
published return figure is read as a post-tax figure.

**Currency.** The USD value of a distribution is computed at the spot rate
prevailing when it is posted, stored, and **never re-marked**. A
distribution received is cash received; its USD value does not float with
subsequent FX movement. This is why §1.3's point-in-time FX convention
carries an explicit exception.

**Treatment after receipt.** Distributions are **not reinvested**. They are
received as cash and held as idle capital, where they accrue DTB3 under
§1.3 like any other idle USD. The platform does not model a dividend
reinvestment plan.

**Reporting.** `distributions_lifetime` is a distinct NAV term (§8.5) and
is not folded into realised P&L. Income return and price return are
therefore separable at every point in the record.

---

### 8.7  Performance Measurement and Benchmark Basis

**Primary and secondary benchmark.** From 15 December 2026 the primary
performance benchmark is a blend of three REIT ETFs, one for each part of
the target markets (§1.2):

| ETF | Market | Quote | Weight |
|---|---|---|---|
| NEXT FUNDS REIT INDEX ETF (1343.T) | Japan | JPY | 38.35% |
| Vanguard Australian Property Securities Index ETF (VAP.AX) | Australia | AUD | 31.78% |
| Amova-StraitsTrading Asia ex Japan REIT ETF (CFA.SI; formerly NikkoAM) | Singapore and Hong Kong | SGD | 29.87% |

The weights are the country split of IASP.L's REIT holdings in the
issuer's holdings file of 9 December 2026, with its property companies
that are not REITs, and its New Zealand and Korean holdings, left out.
The ETFs and weights were fixed before any return of the blend was
computed.

IASP.L was the only benchmark until 15 December 2026. About 31% of its
weight (holdings of 9 December 2026) was in listed property companies
that are not REITs, which are outside the universe (§1.2). That is why
it was replaced as the primary benchmark. It remains the secondary
benchmark, shown beside the blend in every report, and the fallback for
beta and `Rm` in the memo (§3.4); the two uses are not the same
measurement, and
§3.4's currency caveat does not carry across to this section. The
change was decided after the operator had seen the blend's return since
inception, which was below IASP.L's; keeping IASP.L beside the blend
keeps the comparison with the former benchmark visible.

The blend is not wholly in scope either. The Singapore and Hong Kong ETF
also holds REITs in India and elsewhere in Asia, about a fifth of that
ETF in the latest holdings report read (December 2024), and gives Hong
Kong a smaller weight than the target. About 6% of the blend lies
outside the target markets.

**How the blend is computed.** Each ETF's value in USD is its close at
the stored exchange rate (§1.3), plus its distributions held as cash at
the USD amount fixed when posted (the convention below). The blend is
rebalanced to its weights at the last weekday of each month and
chain-linked across those dates. It starts at inception, from the closes
of Friday 10 July 2026. The weights are reviewed once a year, in
December; a change of weight or of ETF takes effect from a month end
and does not restate earlier periods. Reports already published against
IASP.L are not changed.

**Fallback.** If any ETF in the blend has no close in the seven days up
to a date a figure needs, or no exchange rate for that date, the figure
uses IASP.L in the blend's place, and the report says so in a note
beside it. The switch is per figure: it changes no stored data and
switches nothing permanently. If IASP.L is not available either, the
figure is `n/a` with a note naming both (see the last paragraph of this
section). Replacement ETFs for each market have been named but are not
in use; a replacement would be a dated change recorded in
`platform_changes.json`.

**Total return, not price.** IASP.L and the three ETFs of the blend all
distribute. Measuring them on raw closing prices would understate their
return and flatter the tracks by construction. Each benchmark is
therefore made total-return by the same operation applied to the book:
an explicit ledger of its distributions, added to its price level.

The platform does **not** use a vendor-adjusted (back-adjusted) close for
this purpose. An adjusted-close series is a *reinvested* total-return
series — it compounds income back into the price. The book does not
reinvest (§8.6); it holds distributions as idle cash. An adjusted-close
benchmark would therefore compound income that the book leaves flat, and
the comparison would be dishonest in a way that grows with time. An
explicit ledger is also inspectable against the ETF's published payment
record, and it is stable: back-adjusted prices are rewritten by the vendor
every time a new distribution is declared, which would silently rewrite
the platform's own history.

**Symmetry of income booking.** Benchmark distributions are booked on the
identical convention to the book's own: ex-date entitlement, gross, USD
value fixed at posting FX and never re-marked. Both ledgers begin empty at
inception and post forward. The distributions of the blend's ETFs from
inception to 15 December 2026 were posted on that date, when the ETFs
were added, at the exchange rate stored for each ex-date.

**Dual currency basis (IASP.L).** IASP.L is quoted in GBp; the tracks
are USD. Two figures are published side by side for every period:

- `benchmark_twr_gbp` — the benchmark's return in its native currency.
- `benchmark_twr_usd` — the benchmark restated to USD at point-in-time
  rates (§1.3), which is the like-for-like comparison against a USD book.

Active return is reported against both benchmarks: the track's return
minus the blend's total return in USD, and minus `benchmark_twr_usd`.
Neither IASP.L figure is suppressed: the native-currency figure is
what the London quote did, and the USD figure is what a USD investor
would have experienced. The difference between the two is the move of GBP against
USD over the window. It is not the currency effect of the fund's
holdings, which are Japanese, Australian, Hong Kong and Singapore
assets, and it is not reported as one.

**Currency and local return.** The weekly reports (§10.3) show each
return with its split into a currency part and a local part. For a
track the split is taken from the records: the currency part is the
value of open positions, sale proceeds and distributions at the
exchange rates that applied, minus their value at each leg's entry
rate. For the blend it is exact: the blend in USD minus the same blend
in each ETF's quote currency, with the same weights and rebalancing
dates. For IASP.L it is an estimate and is labelled as one: the
fund's currency weights, from the issuer's holdings file, times each
currency's move against USD, in weekly steps, each step using the
latest weights dated on or before it. The report states the date of
the weights. A currency for which the platform stores no rate counts
as unchanged, and its weight is stated. The active currency part is
the track's minus the benchmark's.

**The currency term is noisy over short windows.** An endpoint-to-endpoint
return measured over a few weeks can have its FX component change sign on
a shift of a day or two in the start date. Over such windows the currency
contribution is noise, not signal. It is published anyway, with this
caveat attached, on the same principle that governs every thin-sample
metric on this platform (§13.7): the figure is illustrative until the
window is long enough to support inference, and the reader is told which
it is. Suppression would be the greater dishonesty.

**Known divergence: idle cash.** The book earns DTB3 on distribution cash
once received (§1.3, §8.6). The benchmark's distribution income is held
flat and earns nothing. The two sides are therefore **symmetric on
booking** and **asymmetric on treatment after receipt**. This is a
persistent, one-directional tailwind to both tracks, equal to DTB3 on
accumulated distribution cash. It is immaterial over short windows and
grows with the length of the record.

It is disclosed rather than corrected. Accruing interest on a
notional index's income would be inventing a cash-management policy the
index does not have. The asymmetry is intrinsic to comparing a
cash-managed book against an index level, and it is named here so that a
reader assessing the multi-year record knows to discount for it.

**Reporting horizons.** Two windows are reported:

- **Year to date**, clamped to inception. A window that opens before the
  first position was taken reports from inception, not from the calendar
  boundary — otherwise "year to date" is lifetime wearing a shorter label.
  The clamp self-disables from the second year onward.
- **Since inception**, from the first position to the reporting date.

In the first partial year the two are identical by construction. That is
informative, not an error.

**Absent must be visibly absent.** A performance figure that cannot be
computed is reported as `n/a`. It is never rendered as zero. A hardcoded
zero is indistinguishable from a real flat return, and on a platform whose
entire premise is auditability, a plausible false number is worse than a
visible gap. This rule binds every published figure without exception.

---

## 9  Rebalance Cadence

### 9.1  Track A Weekly Rebalance

Track A weekly rebalance runs **Sunday 19:00 SGT** via the
`rebalance_track_a` Airflow DAG. The GP evaluates the open Track A
position book in one batch. Per ticker, the GP issues `hold`,
`partial_dispose`, or `complete_dispose` with the relevant rebalance
reason class (`hold_thesis_intact`, `invalidation_triggered`,
`thesis_decay`). All decisions log to `decisions` and `gp_predictions`
through the Track A two-sink write.

### 9.2  Track B Weekly Rebalance

Track B opens a 24-hour rebalance window per open Track B position at
**Sunday 19:00 SGT**. Operators decide each via the IC CLI within the
window. Windows that expire without a decision sweep to `hold_inaction`
via the `rebalance_b_sweep` DAG (**daily 20:00 SGT**), which records the
hold_inaction decision and links the window to it.

### 9.3  Memo-Queue Sweep

The 7-day memo expiry sweep runs **daily at 08:00 SGT**. Expired memos
generate `no_action_timeout` decisions in the Track B log.

---

## 10  Notification Policy

### 10.1  Track B Operational Notifications (OpenClaw to phone)

- Memo expiry warning: **48 hours** before expiry, then **24 hours**
  before expiry.
- Rebalance window warning: **24 hours** before expiry, then **6 hours**
  before expiry.

No enqueue notification. No cap-breach notification (caps are
structural; no breach is reachable). No Track A operational
notifications.

### 10.2  Email Notifications (immediate)

- HK filing staleness reminder (Monday 09:00 SGT, weekly).
- SGX 403 token expiry (auth-token preflight failure).
- Airflow DAG failure (any DAG, both tracks, ingestion, sweeps,
  rebalance).
- Atomicity reconciliation finds orphan rows.
- Publish-before-log enforcement blocks a log call (methodology
  violation attempt).
- Restic backup failure.

### 10.3  Weekly Status Reports (Sunday 09:00 SGT)

Three separate reports, each addressing one domain. Each report is sent
as an email; Track A and Track B reports additionally trigger a
portfolio-only headline notification via OpenClaw to phone.

| Report | OpenClaw headline (phone) | Email content |
|---|---|---|
| Track A weekly status | NAV; return against the REIT ETF blend and IASP.L in USD, with the active return against each; number of decisions in the week | NAV, invested at market and at cost, cash, distributions received; country and sector exposure at market; return, the total return in USD of the REIT ETF blend and of IASP.L, and the active return against each, each split into currency and local parts (§8.7), with IASP.L in GBP for reference and a note whenever IASP.L stands in for the blend; the week's GP decisions |
| Track B weekly status | Same + queue pending count | Same as Track A + the week's IC decisions + queue ageing + open rebalance windows |
| Platform technical | None — email only | DAG run summary, ingestion freshness per source, atomicity reconciliation result, Restic backup status, SQLite integrity check, disk usage, ChromaDB collection counts |

OpenClaw headlines contain zero technical or DAG content.

**Source and date of the figures.** Every figure in the Track A and
Track B reports is computed from stored records by the method of the
quarterly review (§13.1), at the last close before the report day, and
the report states that date. A report makes no live price or
exchange-rate request, so any figure in it can be computed again later
for its date. A price update at 08:15 SGT on Sunday re-reads the week's
last sessions first, so that Friday's closes and exchange rates are
final values and not the mid-session values stored on Friday evening.
In the first calendar year the reports show the since-inception window
only, because year to date would repeat it (§8.7).

Return figures follow §8.7: windows are clamped to inception, and any
figure that cannot be computed is reported as `n/a`, never as zero.
Before the first position is taken, the reports state that there is no
track record rather than reporting a return on a synthetic base.

---

## 11  Publication Discipline

### 11.1  Audit Repository

`github.com/aibotrea/pe-analyst-audit` (public). Branch protection
active: force push blocked, deletions blocked, no PR requirement (the
agent commits directly to `main`). Errors are corrected by new commits;
history is never rewritten.

Repository structure:

```
METHODOLOGY.md              this file
README.md                   repository title
platform_changes.json       Dated changes to platform behaviour (§11.4)
memos/                      Specialist memo history (twin format: A and B)
outcomes/                   Quarterly scoring with attribution
portfolio_a/                Track A position memos and outcomes
portfolio_b/                Track B position memos with override metadata
```

### 11.2  Twin Memo Format

Every position decision results in a twin memo pair:

- One memo for Track A, recording the GP decision and the underlying
  specialist memo.
- One memo for Track B, recording the IC decision (override or
  acceptance) and the underlying specialist memo.

Both memos in a pair reference the same source specialist memo by
`memo_id`. The pair is committed to `~/pe-analyst-audit/memos/` in a
single commit per position event.

### 11.3  Publish-Before-Log Rule

The twin memo pair must be committed and pushed to the audit repo on
GitHub **before** any position is logged to the `decisions` table or
written to `gp_predictions` / `ic_feedback_corpus`. This rule is
enforced programmatically:

- A pre-log check confirms the twin memo pair exists on `origin/main`
  and the commit is reachable from the audit repo's HEAD before the
  decision is permitted to write.
- If the check fails, the log call raises and the failure is emailed
  (§10.2).
- No exception. No retroactive logging is permitted.

`METHODOLOGY.md` must be committed to `origin/main` before the first
position is logged.

### 11.4  Substack Publication

Substack is the platform's public-facing publication channel. Posts are
published in the following categories:

- **Methodology launch and amendments** — published on commit of
  `METHODOLOGY.md` (initial and any subsequent amendment commit).
- **Twin memo posts** — published as positions are taken; each post
  references the audit-repo commit hash of the twin memo pair.
- **Quarterly review** — published at the close of each quarter (§13).

Every Substack post that references a position, a memo, or a
methodology rule includes the audit-repo commit hash of the referenced
artifact. The Substack post is not the authoritative record; the audit
repo commit is. The Substack post is the narrative wrapper for the
audit-repo record.

Publication is **manual**. No scheduled job publishes to Substack, and
none is planned; the operator reviews every post before it goes out. The
absence of automation here is not a gap — it is the point at which a
human is required to stand behind what is published.

Each quarterly cycle writes its artefacts to the audit repository under
`outcomes/{quarter_id}/`:

- `report.json` — machine-readable canonical record of every decision in
  the period and every computed metric. Every figure in the other
  artefacts is taken from this file.
- `report.md` — the full review, with tables.
- `substack_draft.md` — operator-editable draft of the public post.
- `tables/` — the post's tables as images, because the Substack editor
  has no tables.
- `commentary.md` — optional. The operator's account of the themes of the
  quarter, carried into both rendered files under that heading.

Dated changes to platform behaviour are recorded in
`platform_changes.json` at the repository root. Each quarterly report
lists the changes that fall inside its period and those made between the
period end and the run date.

The quarterly post carries, subject to operator judgement at publication
time: the headline (each track's total return in USD, the REIT ETF
blend in USD and IASP.L on both currency bases, and each track's return
against each); the
themes of the quarter; the market over the period; how each track
invested; what drove the result; the comparison of the two tracks
(§13.4); PGain calibration (§13.3); platform changes; the position since
the period end; and a link to this methodology. The cap-breach audit
(§13.5) is published in `report.json`.

### 11.5  Methodology Amendments

This methodology is not amended retrospectively. Amendments are
committed as new commits to `METHODOLOGY.md` with rationale in the
commit message. A methodology-amendment Substack post accompanies each
amendment commit and announces the change to subscribers.

Positions logged before an amendment continue to be governed by the
version of `METHODOLOGY.md` at the time of their logging — Git history
preserves that version.

---

## 12  Override Rules

Track B overrides — divergence from a reviewed memo's implied action —
are governed by the decision schema and audit discipline.

### 12.1  Permitted Overrides

| Override type | Reason class | Mechanism |
|---|---|---|
| Downgrade size on caps | downgrade_concentration | accept_with_downgrade; binding_constraint required |
| Downgrade size on judgement | downgrade_judgement | accept_with_downgrade; binding_constraint must be null |
| Reject reviewed memo | reject_thesis_disagreement, reject_better_alternative, reject_other | reject |
| Make room and accept | make_room (on dispose entries) | accept with non-empty dispose_list |
| Defer | (no decision) | Return memo to queue |
| Allow expiry | no_action_timeout | (passive — recorded by sweep) |

### 12.2  Override Recording

The override is captured at decision-entry time in the `DecisionRecord`:

- `executed_size_pct` differs from `conviction_implied_pct` (downgrade)
  or `action != accept_as_proposed` (other overrides).
- `reason_class` names the override class.
- `reason_text` (≥ 50 chars) states the operator's reasoning.
- `binding_constraint` names the binding cap (where applicable).

The decision record is committed to the audit repository via the twin
memo pair before being logged to `decisions`.

### 12.3  Override Scoring

The quarterly review (§13) scores override outcomes — was the override
directionally correct in retrospect? Override scoring is published in
the quarterly Substack post alongside attribution. The published
analysis includes cases where the operator's judgement was wrong in
retrospect; selective publication of successful overrides only is not
permitted under §11.5.

---

## 13  Calibration and Review Cadence

*Amended 21 November 2026.* §11.4 and §13.1 to §13.6 were revised when the
quarterly reporting was rebuilt. The first 2026Q3 report, committed to
this repository on 14 October 2026, was produced under the previous text.
It contained figures that were wrong or not comparable and is withdrawn,
and it has been replaced by a report produced under this text. Both
versions of the report, and of this section, remain in the repository
history.

The same amendment brings three statements of fact into line with changes
already made to the platform and recorded in `platform_changes.json`: the
minimum interval between memos (§7.2), the Japan trading unit (§8.3) and
the default model (§13.8).

*Amended for the platform changes of 22 November 2026.* §5.1 is new, and
§5, §6.1, §6.3, §7.1 and §13.6 were revised with it. The changes took
effect on 22 November 2026 (UTC) and are recorded in
`platform_changes.json`. The date this text was committed is in the
repository history.

*Amended for the platform change of 23 November 2026.* §7.3 was rewritten,
and §2.1 and §13.6 were revised with it. The change took effect on
23 November 2026 (UTC) and is recorded in `platform_changes.json`. The
date this text was committed is in the repository history.

*Amended for the platform change of 3 December 2026.* §5.2 is new, and §5,
§5.1, §6.1, §6.3 and §13.6 were revised with it. The change corrects a
fault and took effect on 3 December 2026 (UTC). It is recorded in
`platform_changes.json` and in
`corrections/2026-12-03-track-a-sales-without-a-purchase.md`. The date this
text was committed is in the repository history.

*Amended for the platform change of 9 December 2026.* §3.6 was rewritten,
and §3.5, §6.7 and §13.6 were revised with it. The change corrects a fault
and took effect on 9 December 2026 (UTC). It is recorded in
`platform_changes.json`. Memos stored between that date and the commit of
this text were produced under these rules. The date this text was
committed is in the repository history.

*Amended for the platform change of 11 December 2026.* §8.5, §8.7 and
§10.3 were revised. The change corrects a fault in how closing prices were
stored and took effect on 11 December 2026 (UTC). It is recorded in
`platform_changes.json`. The date this text was committed is in the
repository history.

*Amended for the platform change of 15 December 2026.* §1.2, §3.3, §3.4,
§8.7, §10.3, §11.4, §13.1, §13.2 and A.3 were revised. The change makes a
blend of three REIT ETFs the primary performance benchmark, keeps IASP.L
as the secondary benchmark and fallback, and took effect on 15 December
2026 (UTC). It is recorded in `platform_changes.json`. The date this text
was committed is in the repository history.

*Amended for the second platform change of 15 December 2026.* §3.3 and
§3.4 were rewritten, and §8.7, §13.6 and A.3 were revised with them. The
change measures memo beta and `Rm` against each name's own-market REIT
ETF, with IASP.L as the fallback, and computes `Rm` in code. It took
effect at 08:05 UTC on 15 December 2026 and is recorded in
`platform_changes.json`. Memos stored between that time and the commit
of this text were produced under these rules. The date this text was
committed is in the repository history.

### 13.1  Quarterly Review

**Quarter definition.** Quarters follow the calendar: Q1 (Jan–Mar), Q2
(Apr–Jun), Q3 (Jul–Sep), Q4 (Oct–Dec). The review fires fourteen days
after each quarter-end — late enough for filings and prices to settle,
and aligned with the reporting cadence readers already expect. The review
covers the most recently completed quarter, never the quarter in progress.

Inception is the date of the first position logged under this methodology.
A first quarter that begins mid-quarter has fewer than ninety days of data
at its first review. Thin-sample metrics are caveated, not suppressed
(§13.7).

The review covers the following.

**Measurement date.** Every figure for a period is measured at the period
end: holdings as they stood at the close of the period's last day, valued
at that day's closing prices and FX rates (§1.3). Past holdings are
rebuilt from the portfolio snapshot stored with every decision, so a
closed quarter gives the same figures whenever the review is run. A
decision belongs to the period that contains the UTC date on which it was
made.

**Windows.** Two are reported: the quarter, measured from the previous
period-end NAV (from the capital base at inception for the first
quarter), and since inception. Returns are not annualised. The position
between the period end and the run date is reported separately, marked as
outside the period result, and restated in the next report.

**Portfolio return.** Return is the change in NAV (§8.5) over the window,
net of the costs of §1.4. Neither track takes subscriptions or
redemptions, so the change in NAV is the return. It is decomposed into
realised P&L, unrealised P&L, distributions received and interest on idle
cash.

**Track comparison.** Both tracks are compared against the REIT ETF
blend and against IASP.L on the total-return convention of §8.7, net of
costs; and against
each other, which is the measure of the operator's value-add or
value-detract (§13.4).

**Per-position outcomes.** Each position opened in the period is reported
at the period end with its cost, its P&L after costs and including
distributions, and its disposition (§13.2). P&L is attributed by market,
by sector and by disposition. Position returns are in USD at point-in-time
rates (§1.3). Gross-of-cost and local-currency returns are not reported
per position.

*Future enhancement.* The review does not yet classify a closed position's
thesis as confirmed, invalidated or inconclusive. That needs a judgement
on each memo's thesis which the review does not make; `disposition`
records how the position ended instead.

**How each track invested.** Memos decided and bought; turnover (the
lesser of purchases and sales, divided by the average of opening and
closing NAV, not annualised); transaction charges as a share of opening
NAV; the holding period of positions sold; the number of positions in
profit and the average gain and loss; and concentration and cash at the
period end.

**Market backdrop.** Both benchmarks by month, the price change of the
universe by market and by sector (local currency, before distributions),
currencies against the US dollar, and the macro series the platform
stores. These are reported as observations. The review attributes no cause
to any market move.

**Quantitative model assessment.** PGain calibration — see §13.3.

*Future enhancement.* Two further assessments are not yet produced: Monte
Carlo accuracy (how realised returns compared with the simulated
distribution) and CAPM alpha realisation (whether positions entered with
positive CAPM alpha outperformed those without).

**Track B operational metrics.** Memo coverage: of the memos Track A
decided in the period, how many Track B also decided, how many expired in
its queue undecided (`no_action_timeout`), and how many were still open at
the period end.

*Future enhancement.* Three further metrics are not yet produced: the
`hold_inaction` rate, the price-stale entry rate (§8.4) and the
response-time distribution.

**Platform changes.** The dated changes to platform behaviour that fall in
the period (§11.4), so that a reader can tell a change in the result from
a change in the platform that produced it.

Outputs are written to `~/pe-analyst-audit/outcomes/{quarter_id}/` and
published per §11.4.

### 13.2  Outcome Metrics

The outcomes report scores each decision at the period end (§13.1), on one
of three branches determined by the decision's action.

**Acquire decisions** (`accept_as_proposed`, `accept_with_downgrade`) are
scored from the position legs they opened:

- `total_return_usd` — dollar P&L at the period end: realised plus
  unrealised plus distributions, after costs.
- `total_return_pct` — that P&L as a percentage of the original cost of
  the position, before any pro-rating for trims (§8.2).
- `total_realised_usd` — realised P&L booked up to the period end, across
  trims and close (§8.2). P&L on a trim of a leg still held is valued from
  the snapshot stored with the decision, and the total is reconciled to
  the stored lifetime figure.
- `total_unrealised_usd` — mark-to-market of the legs still open at the
  period end, at that day's close and FX rate, against their cost.
- `total_distributions_usd` — distributions booked to the legs up to the
  period end (§8.6).
- `excess_vs_iaspl_pct` — return less the benchmark's total return in USD
  over each leg's own holding window. The benchmark's return in GBP over
  the same window is recorded beside it (§8.7).
- `excess_vs_primary_pct` — return less the REIT ETF blend's total
  return in USD over the same windows, with `primary_basis` stating
  whether the blend was used or IASP.L stood in for it (§8.7).
- `disposition` — how the position stood at the period end: one of
  `closed_per_thesis`, `reversed`, `forced`, `manual_or_legacy`,
  `still_open`.

An accept that opened no leg is not scored for return. It is recorded as
`no_trade_required` when the name was already held at or above the target
weight, and as `not_executed` when the target was above the weight held
and no purchase was booked.

**Non-acted decisions** (`reject`, `hold`, `hold_inaction`) are scored as
counterfactuals: the price return, in local currency, from `decided_at` to
the period end, against the price return of IASP.L and, separately, of
the REIT ETF blend (each ETF's price in its own currency, at the blend's
weights) over the same window.
A decision with no price within seven days of either date is reported as
having no data. It is never scored as zero (§8.7).

**Dispose decisions** (`partial_dispose`, `complete_dispose`) are not
scored separately. They return `attributed_to_acquire`: the disposal's
P&L is recognised on the leg's `realised_pnl_usd` and surfaces through the
outcome of the acquire that opened it. Scoring a disposal in its own right
would double-count it.

### 13.3  PGain Calibration Methodology

Calibration is measured through three lenses, computed in parallel against
the same paired data set.

**Brier score.** Mean squared error between predicted PGain and the binary
outcome (1 if the return was positive, 0 otherwise). A lower score is
better. Two reference points are reported beside it: 0.25, the score of
always predicting 50%, and the score of always predicting the period's own
hit rate.

The earlier text compared the score with a baseline of 0.263 "established
on the Phase 02 validation set". That figure was a validation-set
prediction error, not a Brier score measured on this basis, and the
comparison is withdrawn. No baseline is claimed until one can be measured
on matured predictions.

**Horizon.** PGain is the probability of a positive return over the
twelve-month simulation horizon (§3.2). A prediction is matured once
twelve months have passed since its decision. Until then its outcome is
read at the period end and the result is marked interim: an early
reading, not a calibration test. The number of matured predictions is
reported.

**Population and outcome.** The predictions scored are the memos Track A
decided in the period. For a memo Track A bought, the outcome is positive
when the position's total return at the period end is above zero (§13.2);
for a memo it rejected, when the counterfactual price return is. Hit rates
are reported separately for the two groups.

**Bucket calibration.** Predictions are partitioned into ten PGain deciles.
For each decile, the realised hit rate is compared against the bucket
midpoint:

```
calibration_gap = realised_hit_rate − bucket_midpoint
```

A **negative** gap is over-confidence: the predictions promised more than
the outcomes delivered.

**Conviction-band hit rate.** Predictions partitioned by
`conviction_implied_pct` band (1%, 3%, 5%, 8%, 12%), with the realised hit
rate reported per band.

**What is being scored.** The PGain under measurement is the
**specialist's** PGain, captured at memo creation. The join runs
`decisions.memo_id → analyst_outputs[memo_id].pgain`. The GP's stored
reasoning does not carry a PGain field; PGain originates upstream, in the
specialist's quantitative chain. This metric therefore measures the
specialist agent's probability calibration, **not the GP's**. The GP's
quality is measured separately, through override analysis (§13.4) and the
cap-breach audit (§13.5).

**Exclusions.** Decisions without a memo (rebalance, cap resolution) carry
no PGain and are skipped. Acted decisions whose position resolved with no
usable market data are skipped, as are accepts that opened no leg (§13.2).
Any prediction record whose `decision_id` has no matching row in the
decisions table is excluded as an orphan, and the excluded count is
reported rather than silently absorbed.

*Future enhancement.* Calibration with vintage discipline — point-in-time
macro and fundamentals locked to the historical `as_of` rather than current
values — is the natural way to distinguish regime-specific from
methodology-systemic over-confidence on a single-vintage sample. This is a
planned addition.

### 13.4  Override Analysis

Override analysis measures the divergence between the GP's autonomous
decisions (Track A) and the IC's decisions (Track B) on the same specialist
memo. Both tracks see the same memo; their independent decisions are paired
by `memo_id`.

Classifications:

- `aligned` — both tracks take the same action at the same executed size
  (within 0.05 percentage points), including where both reject.
- `pure_reject` — A accepts, B rejects.
- `pure_accept_b_only` — A rejects, B accepts.
- `size_reduction` — both accept, B chooses a smaller executed size.
- `size_increase` — both accept, B chooses a larger executed size.

A memo that Track A decided and Track B did not is not a divergence. It is
reported under memo coverage (§13.1): expired in the queue undecided
(§7.4), or still open at the period end.

Each divergence is measured in USD, at the period end, as each track's P&L
on the positions the memo opened (§13.2), with zero for a track that did
not buy. Track B's figure less Track A's is that divergence's contribution
to Track B's relative performance. The report states both figures and
which track came out ahead: by class, by market and in total. A pair is
reported in the period of the later of its two decisions.

Published analysis includes the cases where the operator's judgement was
wrong in retrospect. Selective publication of successful overrides is not
permitted (§11.5, §12.3).

An override class that is consistently additive — or consistently
value-destroying — across a market or sector for four consecutive quarters
is one of the triggers for an agent vintage bump (§13.6).

### 13.5  Cap-Breach Audit

Caps are hard at the input layer (§5); this audit confirms that procedural
enforcement worked, and surfaces whether the constraints bind in a way that
suggests the methodology itself warrants revision.

For the period, the audit reports:

- Total decision count.
- Count carrying a non-null `binding_constraint`.
- Frequency distribution by binding cap (`single_position_cap`,
  `country_cap`, `sector_cap`, `total_invested_cap`, `cash_floor`,
  `lot_indivisibility`).
- Severity: for each binding decision, the gap in percentage points
  between intended size (`conviction_implied_pct`) and executed size
  (`executed_size_pct`).
- `lot_indivisibility_count`, reported as a separate line. These are not
  cap breaches — they are executable-resolution constraints (§8.3), and
  conflating them with genuine capital constraints would overstate how
  often the caps bind.

The audit is published in `report.json` under `cap_audit`. The rendered
report states how many decisions named a binding constraint; the breakdown
is carried in the post at the operator's discretion (§11.4).

### 13.6  Agent Iteration and Prompt Versioning

The platform runs six versioned LLM system prompts across four agent
roles. The Track B main decide flow is human-driven and has no LLM prompt
to version.

| Agent role | Prompt | Env var | Default |
|---|---|---|---|
| GP (per-memo) | `GP_PHASE_A_PROMPT` | `GP_PHASE_A_VERSION` | `v2` |
| GP (cap resolution) | `GP_PHASE_C_PROMPT` | `GP_PHASE_C_VERSION` | `v3` |
| Specialist (equity REIT) | `EQUITY_REIT_SYSTEM_PROMPT` | `SPECIALIST_PROMPT_VERSION` | `v2` |
| Specialist (revision after review) | `REVISION_SYSTEM_PROMPT` | `REVISION_PROMPT_VERSION` | `v1` |
| Memo reviewer | `REVIEWER_SYSTEM_PROMPT` | `REVIEWER_PROMPT_VERSION` | `v2` |
| Track A rebalance | `REBALANCE_A_SYSTEM` | `REBALANCE_PROMPT_VERSION` | `v1` |

GP Phase A and Phase C are versioned independently: a bump to one does not
require a bump to the other. Every decision logged carries the
`prompt_version` active at decision time. Track B decisions carry the
constant `ic_interface_v1` — an interface vintage, not an LLM prompt
vintage, since no LLM sits in the Track B decide loop. The reviewer and
revision prompt versions are stored with each memo's review record in the
platform database. From 15 December 2026 the specialist prompt version
is stored in each memo's market-inputs record (§3.3).

Before 22 November 2026 the field was not stored: a defect left it out of
the database write, so decisions made before that date carry no prompt
version. Only v1 of each prompt existed in that period.

**GP v2, 22 November 2026.** Trigger: the 2026Q3 review, in which Track A
paid 2.33% of opening NAV in transaction charges and sold positions after
a median of 11 days, against research with a 12-month horizon. Change: the
Phase A and Phase C prompts state the cost of trading and describe the
cost-to-trade test (§5.1), and Phase C is shown each holding's
market-relative expected return and the age of its memo. Output formats
are unchanged, and the test itself is applied in code. Expected effect:
fewer cap-resolution switches, lower charges and longer holding periods.
Baseline: v1.

**Reviewer v2 and revision v1, 23 November 2026.** Trigger: memos lost at
review. Review failures rose from 8 of 359 memos in July to September to
29 of 189 from October to 23 November, and each failed memo was discarded
with nothing returned to the analyst. In 77 reviews run on 23 November, on
original and revised memos, the reviewer returned `approve` or `revise`
and never `reject`. Change: the reviewer prompt gains one section, which
separates the points it draws from prior IC feedback (§2.1) and adds a
field for the IC's views to its output. Its criteria, scores and verdict
definitions are unchanged. The revision prompt is new. The single
revision, the restoring of the fixed fields and the pass rule (§7.3) are
applied in code. Expected effect: fewer memos lost at review, and no
change in conviction from the revision. Tested before deployment on ten
memos that had failed review: none failed under the new rule; seven were
revised once, and four of the seven were then approved on both of two
further reviews. Baseline: reviewer v1.

**GP cap resolution v3, 3 December 2026.** Trigger: a fault. In the cycles
of 29 November and 2 December 2026 (UTC) Track A sold a holding although
every purchase in the cycle had been rejected and no cap was breached
(§5.2 and the correction note it cites). The v2 prompt told the GP that a
purchase could be taken back by listing a sale of the same name, and did
not show what each holding weighed before the cycle. Change: the Phase C
prompt has two actions, withdrawal and sale, and its output has a list for
each. Phase C is shown each name's weight before the cycle and what the
cycle added. The split between the two, their order and the final check
(§5.2) are applied in code and do not depend on the prompt. Phase A is
unchanged at v2. Expected effect: no sale of a name bought in the same
cycle; no sale that outlasts the purchases it was for; and some purchases
made smaller that would previously have been rejected in full. Tested
before deployment by replaying both cycles through the changed code, with
the v3 prompt answered by the live model, once each: in both the GP
withdrew purchases and proposed no sale. No holding was sold, and in the
cycle of 2 December one purchase stood at a reduced size. Baseline: v2.

**Specialist v1, revised in place, 9 December 2026.** Trigger: a fault. The
framework's coverage gate tested DPU against AFFO, which Singapore, Hong
Kong and Japanese issuers do not report; its Singapore leverage limit
predated the MAS rule of 28 November 2024; similar ratios were scored
differently across memos; and in November 113 of 123 memos left the
coverage gate at `info`. Change: the prompt gains a section on the
fundamentals block (§3.5). The analyst reads the block's figures as
Category A, does not set the status of the two gates scored by the
platform (§3.6), and decides the override on them with a reason of at most
1,200 characters. A rule added the same day limits the three
analyst-scored gates to `pass`, `fail` or `info`, after a memo in the first
live batch put `flag` on one of them and failed mechanical review. The
version label stays `v1`. Memos from 9 December 2026 (UTC) were produced
under the revised text and carry framework 1.1 (§6.7). Expected effect:
the two gates at `pass`, `flag` or `fail` wherever the filing holds their
inputs; more Category A inputs per memo; conviction set on filed figures.
Tested before deployment on eight names, nothing stored: eight of eight
memos valid; the analyst's status equal to the platform's on sixteen of
sixteen gates; the three reasons required all given; eight of eight passed
mechanical review and were approved by the reviewer, one after a revision.
Baseline: v1 as of 5 December 2026.

**Specialist v2, 15 December 2026.** Trigger: the operator's decision of
15 December 2026 to measure beta and `Rm` against each name's own market
(§3.4), made with the change of primary benchmark (§8.7); and a deviation
found while preparing it: `Rm` was derived by the analyst rather than
computed as §3.3 stated, and it varied between memos. Change: beta, `Rm`
and the text of the beta caveat are computed in code and given to the
analyst with each request. The analyst no longer computes beta or derives
`Rm`. After it replies, the platform sets both, recomputes alpha, writes
the caveat and records what the analyst wrote. The rest of the prompt is
unchanged. Expected effect: one `Rm` per benchmark on any date; beta
measured against the name's own market; no change to conviction or
position size, which do not use alpha. Tested before deployment without
the model: the inputs were computed for all 98 names on the live data,
beta equalled the installed beta function's against the same ETF for
every name, and the platform's tests passed on the host and in the
scheduler. The first two memos under it, written in a batch the operator started at 08:15 UTC on 15 December 2026 (CIP.AX and 8977.T), were valid, each on its own market's ETF; the beta and `Rm` the analyst wrote equalled the platform's, both passed mechanical review with the note that the hurdle is below `Rf`, and both were approved. Baseline: v1 as revised on 9 December 2026.

Vintage bumps are at most quarterly. Each is documented with its trigger,
the change, the expected effect, and the baseline prompt version against
which the change will be measured. **Bumps are not a productivity metric.
The correct outcome of a quarter's review may be zero bumps.** The limit
applies to changes made to improve results. The correction of a fault is
made when the fault is found, and is documented in the same way. GP cap
resolution v3 and the specialist revision of 9 December 2026 are such
corrections.

Bump triggers — any one is sufficient:

- *Suspended.* The Brier trigger referred to the 0.263 baseline withdrawn
  in §13.3. It is suspended until a baseline is measured on matured
  predictions, and will be restated by amendment (§11.5).
- One IC override class is consistently additive across four consecutive
  quarters in the same market or sector.
- A cap binds in more than 80% of weeks in a single market across a
  quarter.
- A material external event: a regulatory or market-regime change
  warranting methodology revision.

A prompt change is a methodology change and is committed as such (§11.5).

### 13.7  Sample-Size Minima and Caveat Discipline

Each metric carries a `caveat` field, and a stated `n`, whenever the
sample falls below its minimum:

| Metric | Caveat threshold |
|---|---|
| Brier score | `n_predictions < 30` |
| Bucket calibration | each bucket with `n < 5` is marked |
| Override patterns | `n_overrides < 10` |
| Cap-breach patterns | `n_binding < 5` |

**The report publishes anyway, with the caveat beside the metric.**
Suppression would be paternalistic; disclosure is the discipline. The
first quarterly review may return all-caveat metrics simply because the
platform has not yet accumulated enough decisions to support inference.
The methodology position is that such metrics are *illustrative* until
their minima are cleared and *inferential* thereafter, and the public post
mirrors that language whenever a caveat fires.

This is the same principle that governs the short-window currency term in
§8.7, and it is the counterpart to the rule in §8.7 that a figure which
cannot be computed is shown as `n/a`. A metric that is weak is published
and labelled weak. A metric that is absent is published as absent. Neither
is quietly dropped, and neither is dressed up as something it is not.

### 13.8  Model Assignment Review

The platform operates one default model across all agents:
`claude-sonnet-5-5` from 11 October 2026, and `claude-sonnet-4-6` before
that date. The `llm_complete` interface supports a per-call `model=`
override.

*Future enhancement.* A model-assignment review evaluates whether
specific agent roles benefit from an alternative model assignment.
Candidates include: semantic reviewer (single-call judgement task;
Opus reasoning advantage may apply); GP batch evaluator Phase A and
Phase C (structured-output judgement across multi-memo batches; Opus
may improve relative-weakness reasoning). The specialist (tool-use-
heavy, multi-round) is expected to remain on Sonnet for cost reasons.

The review records any assignment change as a methodology amendment
under §11.5.

---

## 14  Audit Integrity

### 14.1  Non-Negotiable Rules

- No force push to the audit repo, ever. Branch protection enforces.
- No `git commit --amend`, `git rebase`, or history rewrite, ever.
- No retroactive position logging. Publish-before-log is enforced
  programmatically; bypass is not possible without amending the
  enforcement code itself, which would be a methodology amendment
  audited under §11.5.
- No deletion of memos, decisions, or outcomes from the audit repo.
  Errors are corrected by new commits with rationale.

### 14.2  Atomicity Reconciliation

The decision log path performs sequential writes (SQLite then ChromaDB
for Track A; SQLite, ChromaDB, queue update for Track B) without
transactional rollback. If a later write fails, the system can be in
an inconsistent state until reconciliation.

A daily reconciliation report (Sunday 09:00 SGT, included in the
platform technical weekly email) detects orphan `decisions` rows
without matching ChromaDB entries, and orphan ChromaDB entries without
matching `decisions` rows. Discrepancies are emailed and logged. The
reconciliation report is the operational compensation for sequential-
write semantics.

---

## 15  Reserved

This section is reserved for future methodology additions. Anything
added here is committed as a methodology amendment under §11.5.

---

## Appendix A — Formulas and Data Sources

### A.1  PGain

```python
from scipy.stats import norm

def calculate_pgain(expected_return: float, std_dev: float) -> float:
    """Probability of positive return assuming normal distribution
    of simulated terminal returns."""
    if std_dev <= 0:
        return 1.0 if expected_return > 0 else 0.0
    z = -expected_return / std_dev
    return 1 - norm.cdf(z)
```

### A.2  CAPM Required Return

```python
def calculate_capm_return(risk_free: float, beta: float,
                          market_return: float) -> float:
    """CAPM required return = Rf + β · (Rm - Rf)."""
    return risk_free + beta * (market_return - risk_free)
```

### A.3  Primary Data Sources

| Domain | Source |
|---|---|
| Price data (REITs and benchmarks) | yfinance |
| Distribution data (REITs and benchmarks) | yfinance |
| FX rates (spot and history) | yfinance |
| Risk-free rate | FRED series `DTB3` (3-month US T-bill) |
| Benchmarks | Primary: blend of 1343.T, VAP.AX and CFA.SI (§8.7); each ETF is also the beta and `Rm` benchmark for its markets (§3.4). Secondary and fallback: IASP.L (iShares Asia Property Yield UCITS ETF) |
| US macro series | FRED (`DFF`, `BAMLH0A0HYM2`, `T10Y2Y`, `DTWEXBGS`) |
| APAC central bank rates | Manual input — MAS, BoJ, HKMA, RBA |
| SGX filings | api.sgx.com (auth-token) |
| TSE filings | api.edinet-fsa.go.jp (API key) |
| HKEX filings | hkexnews.hk (manual logging) |
| ASX filings | asx.api.markitdigital.com |
| Filing body parsing | LlamaParse (`llama-cloud-services`) |

---

*FINAL — committed before first position. METHODOLOGY governs every position logged from this commit onward.*
