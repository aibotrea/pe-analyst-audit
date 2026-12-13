# Specialist Memo — C2PU.SI

**Memo ID**: `C2PU.SI_2026-12-13_equity_reit_v1@1.1_42cd76e5806c`
**Ticker**: C2PU.SI (Parkway Life REIT)
**Market**: Singapore
**Sector**: Healthcare
**As of**: 2026-12-13
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
C2PU.SI is a Singapore healthcare REIT whose distribution looks well supported by its balance sheet: the latest half-year DPU of 8.77 cents was fully covered by recurring earnings, leverage is 34.8% against a 50% limit, interest cover is 7.9 times, and about 94% of debt is hedged at a 1.67% cost. The claim to test is that DPU holds at or above 8.77 cents per half-year over the next two reporting periods and grows about 2% a year through contractual rental escalation and modest acquisitions. The 2% is an assumption, not a consensus figure. If that holds, the return is mostly the 4.45% trailing yield, giving an E(R) of about 5.5%, which the 12-month OU Monte Carlo mean of 5.47% matches. Conviction is above average. It is held back by the unit trading at about 1.56x NAV per unit, which leaves it exposed to de-rating, and by the fact that the income drivers behind the growth assumption are not evidenced here. CAPM alpha and PGain are not part of the case for owning the unit.

## Quantitative Chain

- E(R): 0.0550
- Std dev: 0.0726
- P-gain: 0.7743
- CAPM alpha: 0.0343
- Beta: 0.2580
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Stagflation or a higher-for-longer rate path: the yield multiple contracts and the price moves toward a lower premium to NAV (a 10% de-rating). DPU growth falls to 0%, for example if rental escalation is weak and no acquisitions are completed. As the 3.3-year weighted average debt term rolls, refinancing resets the 1.67% cost of debt higher and lifts interest expense, which comes out of distributable income. The weaker price and flat DPU together drive the loss.
- **base**: E(R)=0.0550
  - Central case as built in the chain: 4.45% yield, 2% DPU growth from contractual rental escalation and modest acquisitions, and a 1% multiple drag. Leverage stays near 35%, about 94% of debt stays hedged, and distributions remain fully covered by recurring earnings, so DPU holds at or above the latest half-year level.
- **bull**: E(R)=0.1400
  - Rates fall and the premium to NAV holds or widens. DPU growth reaches 3.5% through accretive acquisitions at a yield above the cost of debt of about 1.7%. The multiple expands by about 3%. Most of the upside comes from the re-rating, not from income.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 34.8% at 2026-09-30 (gross), test at or below 50% (regulatory limit); filing 37902
- `sponsor_quality` — status=info
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (the filing's distribution statement shows what the distribution is made of; no non-recurring part), pass up to 10%, flag up to 25%; filing 37888
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Fundamentals block
- filing 37888 filed 2026-08-04 (extraction 304, bl179-v4.1)
- filing 37902 filed 2026-11-03 (extraction 330, bl179-v4.1)
- leverage 34.8% (gross) at 2026-09-30; limit 50% (regulatory limit), interest cover 7.9 times
- distribution not paid from recurring earnings: 0% (the filing's distribution statement shows what the distribution is made of; no non-recurring part)
- DPU 8.77 (half_year to 2026-06-30)
- trailing yield 4.45% on close 3.940000057220459 (2026-12-11)

## Key Assumptions
- `distribution_yield` = 0.0445 (Cat A) — Trailing yield from the fundamentals block, filing 37888, 2026-08-04: half-year DPU of 8.77 cents annualised to 17.54 cents, over the 3.94 SGD close on 2026-12-11.
- `dpu_growth` = 0.02 (Cat C) — Assumed forward DPU/NAV growth of 2% a year, the main swing factor in the expected return. It rests on contractual rental escalation and modest acquisitions. This memo does not quantify the escalation terms or name an acquisition pipeline, so the 2% is a judgement, not a consensus figure. Support from the balance sheet: a cost of debt of 1.67% and about 94% of debt hedged (fundamentals block, filing 37902, 2026-11-03), which limits interest-cost pressure on DPU in the near term. Tested at 0% in the bear scenario and 3.5% in the bull scenario.
- `multiple_change` = -0.01 (Cat C) — Assumed 1% drag from mild yield-multiple contraction. The 3.94 SGD close compares with NAV per unit of 2.53 at 2026-09-30 (fundamentals block, filing 37902), a price-to-NAV of about 1.56x. The premium to NAV is a valuation risk and a 1% drag may understate it. The figure is a judgement and has not been derived from a model.
- `expected_return_build` = 0.055 (Cat B) — E(R) = 4.45% yield + 2.0% growth - 1.0% multiple change, rounded to 5.5%. The 12-month OU Monte Carlo returned a mean of 5.47%, which agrees with the build. Most of the return is the yield; growth and the multiple change net to about 1%.
- `leverage` = 0.348 (Cat A) — Fundamentals block, filing 37902, 2026-11-03: aggregate leverage 34.8% at 2026-09-30 against the 50% MAS limit. Interest cover is 7.9 times against a 1.5 times minimum. Weighted average debt term to maturity is 3.3 years.
- `distribution_coverage_fact` = 0.0 (Cat A) — Fundamentals block, filing 37888, 2026-08-04: 0.0% of the distribution is not paid from recurring earnings. Distributable income to unitholders is 57,240 after a 1,500 retention for capex. The capital component of 1.29 is a tax classification and is not counted. This is a test of the latest half-year only and says nothing about later periods.
- `risk_free_rate` = 0.0425 (Cat A) — 3-month T-bill (DTB3) of 4.25% on 2026-12-10. The rate is USD while the REIT is SGD-denominated, so there is a currency mismatch in the risk-free rate. The yield spread to this rate is a rough guide only.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between SGD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `expected_market_return` = -0.042 (Cat B) — Trailing 5-year annualised log return of IASP.L over 1260 days. It is GBP-denominated and absorbs currency noise. A negative Rm inflates CAPM alpha for a low-beta name, so the alpha is not used as a reason to own the unit.

## Key Risks
- Valuation: the price is about 1.56x NAV per unit. A rise in rates or yield expansion could cause a de-rating that wipes out the 4.45% yield, and the 10% bear-case de-rating alone is larger than a year of base-case income.
- Operator and sponsor dependence: income from healthcare property typically rests on a small number of operators and a sponsor. A rent default, a renegotiation or a change in sponsor support would hit DPU directly, and this memo holds no tenant concentration data to size it.
- Lease expiry and rent-review reset: the 2% DPU growth assumes contractual escalation continues. If reviews reset lower or a long lease expires and is renewed on weaker terms, growth falls toward the 0% bear case.
- Forward distribution stability: the coverage test covers only the latest half-year. A refinancing reset of the 1.67% cost of debt as the 3.3-year average term rolls, a move in the currency of any non-SGD income, or a regulatory or reimbursement change affecting operators could each lower DPU in later periods.
- Thin spread over the risk-free rate: the 4.45% yield is close to the 4.25% T-bill, so there is little yield cushion. The USD T-bill is not a perfect SGD comparator.
- Refinancing risk: the weighted average debt term is 3.3 years, and the low cost of debt is likely to reset higher on refinancing, even though leverage and interest cover are comfortable today.
- Data and method caveats: the sponsor_quality, asset_quality_concentration and management_alignment gates are scored info, and no evidence was pulled on lease terms, rent-review mechanics, geographic mix or fee structure. Beta of 0.26 is measured against a GBP benchmark and the -4.2% Rm inflates CAPM alpha, so alpha is weak evidence. The memo uses live tools, and the Monte Carlo is a model output, not a forecast.

## Invalidation Condition
Exit on any one of these, each observable on its own: (1) aggregate leverage above 40% at any quarterly update; (2) interest cover below 3 times at any quarterly update; (3) more than 10% of the distribution paid from non-recurring sources in two consecutive half-year reports; (4) DPU down more than 5% half-on-half in any half-year report, or DPU below 8.77 cents in two consecutive half-year reports; (5) price-to-NAV above 1.7x; (6) trailing yield up more than 75bps from the 4.45% in this memo within any 12-month window.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
