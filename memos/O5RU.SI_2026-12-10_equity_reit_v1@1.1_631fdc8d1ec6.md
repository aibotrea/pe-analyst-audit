# Specialist Memo — O5RU.SI

**Memo ID**: `O5RU.SI_2026-12-10_equity_reit_v1@1.1_631fdc8d1ec6`
**Ticker**: O5RU.SI (AA REIT (formerly AIMS APAC REIT))
**Market**: Singapore
**Sector**: Industrial/Logistics
**As of**: 2026-12-10
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
AA REIT offers a 7.55% trailing distribution yield, covered fully by recurring earnings, with leverage of 37.4% well inside the 50% MAS limit and interest cover of 2.8x. The latest half-year DPU rose 4.0% y-o-y, supported by NPI growth of 11.1%, positive rental reversions of 5.7% and a falling cost of debt (3.9%). The OU Monte Carlo gives a PGain of 77% on a simulated 12-month return of 8.4% with 11.3% standard deviation. CAPM alpha is positive at 7.6%, but beta of 0.40 against IASP.L is noisy because of the currency basis. Shortening WALE and AUD exposure temper the case, so conviction is Above average (4) rather than higher.

## Quantitative Chain

- E(R): 0.0850
- Std dev: 0.1129
- P-gain: 0.7728
- CAPM alpha: 0.0762
- Beta: 0.3974
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0700
  - Rate and stagflation pathway: higher-for-longer rates and a weaker AUD push cost of debt back above 4.5%. Only 70% of debt is fixed, and 31% of income is unhedged. Occupancy slips below 92% as WALE shortens further and tenant retention falls. Cap rates expand by 25-50bps, compressing the price to below NAV. DPU growth turns flat to negative.
- **base**: E(R)=0.0850
  - Central case as built in the chain: yield 7.55%, DPU growth 1.5%, multiple -0.5%. Occupancy stays around 93-94%, reversions stay positive, leverage stays near 37%, and cost of debt is stable at about 3.9%.
- **bull**: E(R)=0.1900
  - Positive rental reversions persist (+5-8%) and occupancy rises toward the 95.1% committed level. Refinancing costs fall further, DPU growth reaches 4%+ as in the latest half, and the price re-rates to a 5-10% premium to NAV.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 37.4% at 2026-09-30 (regulatory), test at or below 50% (regulatory limit); filing 28389
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (the filing's distribution statement shows what the distribution is made of; no non-recurring part), pass up to 10%, flag up to 25%; filing 28389
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 28389 filed 2026-10-15 (extraction 258, bl179-v4.1)
- leverage 37.4% (regulatory) at 2026-09-30; limit 50% (regulatory limit), interest cover 2.8 times
- distribution not paid from recurring earnings: 0% (the filing's distribution statement shows what the distribution is made of; no non-recurring part)
- DPU 4.908 Singapore cents (half_year to 2026-09-30)
- trailing yield 7.55% on close 1.2999999523162842 (2026-12-10)

## Key Assumptions
- `distribution_yield` = 0.0755 (Cat A) — Trailing yield from the fundamentals block, filing 28389, 2026-10-15: half-year DPU of 4.908 cents annualised to 9.816 cents over the 1.30 close on 2026-12-10. This is a simple annualisation.
- `dpu_growth_12m` = 0.015 (Cat C) — Assumed forward DPU/price growth. This is below the 4.0% y-o-y DPU rise reported in O5RU.SI 2026-10-15 results. The haircut reflects WALE shortening from 4.2 to 3.6 years, higher leverage (37.4% vs 35.0% a year earlier), and 30% of the portfolio in Australia with only 69% of AUD income hedged. Sensitivity is covered in the bear and bull cases.
- `multiple_change` = -0.005 (Cat C) — Slight multiple contraction assumed. The close of SGD 1.30 is about 1.6% above reported NAV per unit of 1.28 (fundamentals block, filing 28389, 2026-10-15). Little re-rating is expected, and some mean reversion toward NAV is modelled.
- `expected_return_build` = 0.085 (Cat B) — E(R) = yield 7.55% + growth 1.5% + multiple change -0.5%, rounded to 8.5%. It is a total-return estimate from the components above.
- `leverage` = 0.374 (Cat A) — Aggregate leverage of 37.4% at 2026-09-30, against the 50% MAS limit (fundamentals block, filing 28389, 2026-10-15). Interest cover is 2.8x against a 1.5x minimum. The block could not cross-check the ratio against borrowings and total assets, but the filing states the ratio.
- `portfolio_operating_metrics` = occupancy 93.7%; WALE 3.6y; NAV/unit 1.28 (Cat A) — Fundamentals block, filing 28389, 2026-10-15. Occupancy is 95.1% on committed leases. WALE was 4.2 years a year earlier. Rental reversion was +5.7%.
- `capital_management` = debt maturity 3.8y; 70% fixed; cost of debt 3.9% (Cat A) — O5RU.SI 2026-10-15 half-yearly results (fundamentals block, filing 28389). Cost of debt fell from 4.2%. The filing says there is no significant refinancing risk until FY2030. A 25bp rate rise is estimated to cost 0.08 cents of annual DPU.
- `distribution_composition` = 0.0 (Cat A) — Fundamentals block, filing 28389: 0.0% of the distribution is not paid from recurring earnings. A 0.160 cent capital distribution is a tax classification and is not counted.
- `risk_free_rate` = 0.0426 (Cat A) — Latest 3-month T-bill (DTB3) of 4.26% on 2026-12-09. This is a USD rate used as a proxy for the risk-free rate against an SGD asset.
- `expected_market_return` = -0.042395 (Cat B) — Trailing 5.18-year annualised log return of IASP.L (calculate_benchmark_return). It is negative, so CAPM required return is low. The figure absorbs GBP currency basis.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between SGD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- WALE has shortened to 3.6 years from 4.2 years a year earlier. Tenant retention of 73.6% and occupancy of 93.7% leave re-leasing risk if industrial demand softens.
- Interest rate risk: 30% of borrowings are unhedged, interest cover is 2.8x, and leverage rose to 37.4% from 35.0%. Each 25bp rate rise costs about 0.08 cents of annual DPU.
- Australian assets are about 30% of portfolio value, and 69% of expected AUD income is hedged. A weaker AUD against SGD would reduce SGD distributable income and NAV.
- A new CEO was appointed on 2026-10-01. A management transition adds execution risk, although it is not itself evidence of distress.
- Beta (0.40, correlation 0.28) and the expected market return are measured against a GBP-denominated benchmark, so currency noise affects alpha. The risk-free rate is a USD T-bill proxy. A trailing 5-year return of -4.2% for IASP.L is a weak anchor for market expectations. The 8.5% E(R) rests on Category C assumptions for growth and multiple.

## Invalidation Condition
Exit if portfolio occupancy falls below 91% or WALE falls below 3.0 years for two consecutive reporting periods. Also exit if aggregate leverage rises above 42% with interest cover below 2.0x, if more than 10% of the distribution is paid from non-recurring sources or retained income in two consecutive periods, or if DPU declines year on year for two consecutive halves.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
