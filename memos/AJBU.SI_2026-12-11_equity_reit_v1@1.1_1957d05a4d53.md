# Specialist Memo — AJBU.SI

**Memo ID**: `AJBU.SI_2026-12-11_equity_reit_v1@1.1_1957d05a4d53`
**Ticker**: AJBU.SI (Keppel DC REIT)
**Market**: Singapore
**Sector**: Data Centres
**As of**: 2026-12-11
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
Keppel DC REIT offers Singapore-listed data centre exposure with a 5.7% trailing yield. Distributions are fully covered by recurring earnings, with no income support. Aggregate leverage of 36.2% is well inside the 50% MAS limit and the issuer's 40% threshold, interest cover is 6.5x and 70% of debt is fixed. Beta of 0.33 versus IASP.L (currency-basis caveat applies) and 15% volatility give a PGain of about 75% over 12 months from the OU Monte Carlo. The unit trades at a premium to NAV, so returns rely on income and modest growth rather than re-rating, which supports above-average rather than top conviction.

## Quantitative Chain

- E(R): 0.0720
- Std dev: 0.1039
- P-gain: 0.7545
- CAPM alpha: 0.0583
- Beta: 0.3341
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0700
  - Higher-for-longer rates and a stagflation-type shock push cap rates out by 25-50bps. Occupancy slips below 92% and the 4.3-year income WALE shortens on hyperscaler non-renewals. DPU growth turns to about -2% on refinancing at higher cost, and the unit de-rates from about 1.16x NAV.
- **base**: E(R)=0.0720
  - Central case as built in the chain: a 5.7% yield, 1.5% DPU growth, flat multiple, occupancy near 93%, leverage near 36%, and distributions fully covered by recurring earnings.
- **bull**: E(R)=0.1700
  - Sponsor-led accretive acquisitions and strong AI-driven data centre demand lift occupancy toward 95%. DPU growth reaches about 4%, and rate cuts compress yields to give a modest re-rating of about 5%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 36.2% at 2026-09-30 (regulatory), test at or below 50% (regulatory limit); filing 29661
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings ((income support) / distribution, amount, half_year to 2026-06-30), pass up to 10%, flag up to 25%; filing 15537
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 15537 filed 2026-07-23 (extraction 320, bl179-v4.1)
- filing 29661 filed 2026-10-23 (extraction 253, bl179-v4.1)
- leverage 36.2% (regulatory) at 2026-09-30; limit 50% (regulatory limit), interest cover 6.5 times
- distribution not paid from recurring earnings: 0% ((income support) / distribution, amount, half_year to 2026-06-30)
- DPU 5.714 cents (half_year to 2026-06-30)
- trailing yield 5.71% on close 2.0 (2026-12-11)

## Key Assumptions
- `distribution_yield` = 0.0571 (Cat A) — Trailing yield from the fundamentals block, filing 15537, 2026-07-23: half-year DPU of 5.714 cents annualised to 11.43 cents, divided by the last stored close of about SGD 2.00 on 2026-12-11. Simple annualisation, approximate.
- `dpu_growth` = 0.015 (Cat C) — Forward DPU growth assumption of 1.5%. It rests on contracted rental escalations and a stable portfolio, with no acquisitions assumed. Not consensus-sourced. Sensitivity is tested in the bear and bull cases.
- `multiple_change` = 0.0 (Cat C) — No yield or multiple re-rating assumed over 12 months. Price return comes from income and modest growth only.
- `expected_return_build` = 0.072 (Cat B) — E(R) = 5.71% yield + 1.5% growth + 0% multiple change, rounded to 7.2%.
- `leverage` = 0.362 (Cat A) — Aggregate leverage of 36.2% at 2026-09-30 from the fundamentals block, filing 29661, 2026-10-23. The MAS limit is 50% and the issuer's internal threshold is 40%. Interest cover is 6.5x against a 1.5x minimum. The results filing 15537 balance sheet gives borrowings/total assets of 33.8% at 2026-06-30, which differs slightly from the 34% the issuer stated at that date. The block's 36.2% figure is used.
- `distribution_coverage_input` = 0.0 (Cat A) — Fundamentals block, filing 15537, 2026-07-23: 0% of the distribution is paid from non-recurring sources, with no income support. A 0.518 cent capital component is a tax classification and is not counted.
- `occupancy_wale` = 0.93 (Cat A) — Fundamentals block, filing 29661, 2026-10-23: occupancy 93.0% by lettable area at 2026-09-30, excluding Tokyo Data Centre 4 and 5. WALE is 6.5 years by lettable area and 4.3 years by rental income.
- `debt_profile` = 0.696 (Cat A) — Fundamentals block, filing 29661, 2026-10-23: 69.6% of debt is fixed or hedged. Weighted average debt maturity is 3.1 years. Cost of debt is 2.7% in 3Q 2026.
- `nav_per_unit` = 1.73 (Cat A) — Fundamentals block, filing 15537, 2026-07-23: NAV per unit of SGD 1.73 at 2026-06-30. The unit trades at about 1.16x NAV on a close of about SGD 2.00.
- `risk_free_rate` = 0.0425 (Cat A) — FRED DTB3 3-month T-bill at 4.25% on 2026-12-10, via get_tbill_rate. This is a US rate used as the platform's standard risk-free input.
- `expected_market_return` = -0.0436 (Cat B) — Trailing annualised log return of IASP.L over 1260 trading days (5.18 years observed), via calculate_benchmark_return. It is negative and GBP-denominated, so it absorbs currency noise and depresses the CAPM required return.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between SGD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- Valuation: the unit trades at about 1.16x NAV, so a yield or cap rate expansion could hit price returns with little margin of safety.
- Rate risk: the 4.25% T-bill leaves a thin spread over the 5.7% yield. Only 69.6% of debt is fixed, and a 3.1-year average maturity means refinancing at higher cost could pressure DPU.
- Tenant and asset concentration: occupancy is 93.0% and the WALE by income is only 4.3 years, against 6.5 years by area. Hyperscaler non-renewals or power and supply constraints could weaken income. Occupancy excludes Tokyo Data Centre 4 and 5.
- Currency and basis noise: the beta and benchmark return use GBP-denominated IASP.L. The low correlation of 0.25 makes the CAPM alpha unreliable, and the negative Rm flatters it. Foreign-currency assets also add SGD translation risk.
- Live-mode analysis: some inputs, such as the yield denominator close, are rounded. The growth assumption is Category C and not consensus-sourced.

## Invalidation Condition
Exit if portfolio occupancy falls below 90% for two consecutive reporting periods, or if the income-based WALE drops below 3.5 years without offsetting renewals. Also exit if aggregate leverage exceeds 40% without a deleveraging plan, if more than 10% of the distribution is paid from non-recurring sources or capital for two periods, or if Keppel materially reduces its sponsor support and pipeline commitment.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
