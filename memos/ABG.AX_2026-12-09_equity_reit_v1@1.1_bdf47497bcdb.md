# Specialist Memo — ABG.AX

**Memo ID**: `ABG.AX_2026-12-09_equity_reit_v1@1.1_bdf47497bcdb`
**Ticker**: ABG.AX (Abacus Group)
**Market**: Australia
**Sector**: Office/Commercial (with Retail and Self Storage investment)
**As of**: 2026-12-09
**Framework**: equity_reit_v1@1.1
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
ABG is a Sydney-listed commercial (mainly office) REIT trading at about 47% below its $1.59 NTA, which offers deep-value optionality as the group simplifies into a pure-play commercial REIT. The headline trailing yield of 10.2% is misleading, because FY27 guidance resets the distribution to 6.70c, a forward yield of about 8.0%. Expected return is 8.0%, with a 12-month OU simulated return of 7.9% and PGain of 66%, against 28% historical volatility and a beta of 0.60 (currency-basis caveat applies). Gearing of 36.2% is inside the 40% target, and the ASK stake sale should lower it. The distribution cut, falling FFO, an office-heavy portfolio and senior management turnover limit conviction to Low, with a one-step downward override on distribution_coverage.

## Quantitative Chain

- E(R): 0.0800
- Std dev: 0.1898
- P-gain: 0.6616
- CAPM alpha: 0.0897
- Beta: 0.5994
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1500
  - Office valuations soften with cap rates about 25-50bp wider, and the stock stays at a deep discount to NTA. FFO falls a further 5-8% on tenant downtime and the loss of ASK income. The FY27 payout drifts toward the top of the 80-90% range, or the distribution is cut again. Higher-for-longer rates or a stagflation-type shock lift funding costs, and gearing moves toward the 40% ceiling.
- **base**: E(R)=0.0800
  - Central case as built in the chain: 6.70c FY27 distribution (about 8.0% yield), FFO per security about -1%, cap rates flat, and a small 1% narrowing of the NTA discount. ASK sale proceeds reduce debt and gearing stays below 40%.
- **bull**: E(R)=0.2700
  - The ASK sale proceeds are used for accretive debt reduction or buybacks, and the stock re-rates toward NTA of $1.59 by about 15-20%. Office leasing spreads stay positive and cap rates compress modestly. FFO stabilises, and the distribution yield of about 8% is delivered in full.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 36.2% at 2026-06-30 (other), test below 40% (house convention); filing 36401; the text read does not define the ratio
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info [override_applied=-1]
  - scored in code: not measurable: no FFO figure and DPU for the same period
  - override reason: The block cannot measure coverage, though FY26 payout was 93.6% of FFO. FY27 guidance of 6.70c is a 21% cut and signals that the 8.50c rate was not sustainable. I apply -1 because forward income is resetting lower and FFO is still declining, even though FY27 payout is targeted at 80-90% of FFO.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 36401 filed 2026-08-25 (extraction 275, bl179-v4.1)
- leverage 36.2% (other) at 2026-06-30; limit 40% (house convention)
- DPU 8.50 (full_year to 2026-06-30)
- trailing yield 10.18% on close 0.8349999785423279 (2026-12-09)

## Key Assumptions
- `trailing_distribution_yield` = 0.1018 (Cat A) — Fundamentals block, filing 36401, 2026-08-25: FY26 DPU 8.50c over close A$0.835 on 2026-12-09. Not used directly in E(R), because FY27 guidance resets the distribution lower (see forward_distribution_yield).
- `forward_distribution_yield` = 0.0802 (Cat B) — FY27 distribution guidance of 6.70c per security (ABG.AX 2026-08-25 FY26 Results Announcement, 80-90% payout of FFO) divided by the A$0.835 close. This is a 21% cut from FY26's 8.50c, so it differs from the block's trailing yield. Guidance is issuer-published, but the yield is my derivation.
- `ffo_growth` = -0.01 (Cat C) — Assumed -1% FFO/security drift. FY26 FFO fell 1.9% to $81.2m (ABG.AX 2026-08-25). Office leasing spreads of +5.5% and retail LFL growth of +4.4% are offset by lower surrender fees and the loss of income from the ASK stake sale reported in Sept 2026 news. Sensitivity: each +/-1% moves E(R) by about 1%.
- `multiple_change` = 0.01 (Cat C) — Assumed +1% re-rating. The price of A$0.835 is about 47% below NTA of $1.59 (fundamentals block, filing 36401, 2026-06-30; NTA fell 7.6% on the ASK accounting reclassification). The discount is large, but a catalyst is uncertain, so only a small re-rating is assumed.
- `expected_return_build` = 0.08 (Cat B) — E(R) = 8.0% forward yield - 1.0% growth + 1.0% multiple change = 8.0%. Components are classified B, C and C as listed above.
- `gearing` = 0.362 (Cat A) — Fundamentals block, filing 36401, 2026-08-25: gearing of 36.2% at 2026-06-30, up 170bp on FY25 and inside the issuer's target of up to 40%. The 40% test is a house convention, not a regulatory limit. The ratio definition is not stated, and borrowings and total assets were not both extracted, so the block could not check the ratio.
- `distribution_payout` = 0.936 (Cat A) — Fundamentals block, filing 36401, 2026-08-25: FY26 distribution of 8.50c was a payout of 93.6% of FFO. The block could not measure coverage because it had no FFO per security for the same period, so the gate is info.
- `risk_free_rate` = 0.0426 (Cat A) — FRED DTB3 3-month T-bill rate, 4.26% on 2026-12-08 (get_tbill_rate).
- `wacr_and_occupancy` = WACR 6.70%; retail occupancy 97.4% (Cat A) — ABG.AX 2026-08-25 FY26 Results Announcement: group WACR 6.70% (7bp tighter), retail occupancy 97.4% with WALE 4.8 years, office leasing spreads +5.5%.
- `benchmark_return_assumption` = -0.0447 (Cat B) — Trailing 5.18-year annualised log return of IASP.L, from calculate_benchmark_return. The negative market return makes CAPM alpha look large and positive. Treat alpha as a weak supporting input only.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- The distribution was cut about 21% (8.50c to 6.70c guided for FY27). Further FFO erosion or a payout above the 80-90% target could prompt another reset.
- Office valuation and cap rate risk: WACR is 6.70%, and wider cap rates would lower NTA and push gearing from 36.2% toward the 40% ceiling. A deep NTA discount can persist.
- Management turnover: the Group General Manager, Commercial & Fund Manager is leaving effective 9 March 2027 (ABG.AX 2026-12-09 announcement). The ASK stake sale also changes the earnings mix and execution risk.
- Beta (0.60, correlation 0.25) is computed against GBP-denominated IASP.L and is noisy. The trailing 5-year benchmark return is negative (-4.5%), which inflates CAPM alpha, so alpha is only a supporting input.
- The distribution_coverage gate is info because the block had no FFO per security for the same period. Filing bodies for several recent announcements were not parsed (skipped or pending), and the AGM address was truncated. Headline news only was used for the ASK sale, with no sale terms or use of proceeds.

## Invalidation Condition
Exit if ABG cuts the FY27 distribution below the 6.70c guidance or FFO payout exceeds 100% for a reporting period. Also exit if gearing rises above the 40% target ceiling (36.2% at June 2026) without an announced debt reduction plan, or if office valuations fall enough to push NTA materially below $1.59 with no ASK sale proceeds applied to debt reduction.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
