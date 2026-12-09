# Specialist Memo — ME8U.SI

**Memo ID**: `ME8U.SI_2026-12-09_equity_reit_v1@1.1_d920cdc1a699`
**Ticker**: ME8U.SI (Mapletree Industrial Trust)
**Market**: Singapore
**Sector**: Industrial/Data Centres
**As of**: 2026-12-09
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
ME8U.SI offers a 7.6% trailing yield, well above the 4.26% T-bill, and it trades near NAV (SGD 1.60 against SGD 1.62). The latest half-year distribution of 6.08 cents is fully covered by recurring earnings. Aggregate leverage of 37.7% sits well inside the 50% MAS limit, with 4.0x interest cover and 72.7% of debt hedged. Beta of 0.37 against IASP.L (currency-basis caveat applies) and 13.7% volatility give an OU Monte Carlo PGain of about 81% at a 12-month horizon. Conviction is held at 4 rather than 5 because occupancy of 89.7% is soft and the expected return is mostly income, with little capital growth.

## Quantitative Chain

- E(R): 0.0810
- Std dev: 0.0933
- P-gain: 0.8060
- CAPM alpha: 0.0704
- Beta: 0.3706
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0600
  - Occupancy slips below 88% and data-centre or industrial rents reset lower. Refinancing at higher SGD rates lifts the 3.3% cost of debt, which pressures DPU. A higher-for-longer rates or stagflation path expands cap rates by 25-50bps, so P/NAV falls to about 0.90x and DPU growth turns negative.
- **base**: E(R)=0.0810
  - Central case as built in the chain: 7.6% trailing yield, 0.5% DPU growth, flat multiple near 0.99x P/NAV. Occupancy is stable near 90%, leverage stays near 37.7%, and 72.7% of debt remains hedged.
- **bull**: E(R)=0.1900
  - Occupancy recovers toward 93-94% and rental reversions turn positive. SGD rate cuts compress yield spreads and the multiple re-rates to about 1.08x P/NAV. DPU growth reaches about 3%, plus the 7.6% yield.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 37.7% at 2026-09-30 (regulatory), test at or below 50% (regulatory limit); filing 30300
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (the filing's distribution statement shows what the distribution is made of; no non-recurring part), pass up to 10%, flag up to 25%; filing 30300
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Fundamentals block
- filing 30300 filed 2026-10-27 (extraction 248, bl179-v4.1)
- leverage 37.7% (regulatory) at 2026-09-30; limit 50% (regulatory limit), interest cover 4 times
- distribution not paid from recurring earnings: 0% (the filing's distribution statement shows what the distribution is made of; no non-recurring part)
- DPU 6.08 cents (half_year to 2026-09-30)
- trailing yield 7.60% on close 1.600000023841858 (2026-12-08)

## Key Assumptions
- `distribution_yield` = 0.076 (Cat A) — Trailing yield from the fundamentals block, filing 30300, 2026-10-27: half-year DPU of 6.08 cents annualised to 12.16 cents over the SGD 1.60 close on 2026-12-08. Simple annualisation, approximate.
- `dpu_growth_12m` = 0.005 (Cat C) — Assumed 0.5% forward DPU/NAV growth. Rests on a 3.3% cost of debt with 72.7% of debt fixed or hedged (fundamentals block, filing 30300, 2026-10-27), offset by average occupancy of only 89.7%. Not consensus-derived. Tested in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. Price of SGD 1.60 against NAV per unit of SGD 1.62 (fundamentals block, filing 30300, 2026-10-27) gives roughly 0.99x P/NAV. Cap-rate and multiple movement is a scenario driver, not a base-case driver.
- `expected_return_build` = 0.081 (Cat B) — E(R) = yield 7.6% (A) + growth 0.5% (C) + multiple change 0.0% (C). Total is 8.1%, a Category B derived estimate.
- `leverage` = 0.377 (Cat A) — Aggregate leverage 37.7% at 2026-09-30 against the 50% MAS limit (fundamentals block, filing 30300, 2026-10-27). Interest cover 4.0x against the 1.5x minimum. Debt tenor 3.5 years. The block could not cross-check the ratio against borrowings and total assets, because both were not extracted.
- `distribution_coverage_basis` = 0.0 (Cat A) — Fundamentals block, filing 30300, 2026-10-27: 0.0% of the distribution is not paid from recurring earnings. The 0.45 cent per unit capital component is a tax classification, shown but not counted.
- `occupancy_wale` = 0.897 (Cat A) — Average overall portfolio occupancy 89.7% and WALE 4.4 years at 2026-09-30 (fundamentals block, filing 30300, 2026-10-27).
- `risk_free_rate` = 0.0426 (Cat A) — Live 3-month T-bill (DTB3) 4.26% on 2026-12-07.
- `expected_market_return` = -0.0438 (Cat B) — Trailing 5-year annualised log return of IASP.L over 1260 trading days (calculate_benchmark_return). The benchmark is GBP-denominated, so the figure absorbs currency noise. Negative Rm inflates CAPM alpha mechanically.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between SGD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- Soft occupancy of 89.7% could erode rents and DPU if leasing demand weakens, particularly in non-data-centre industrial space.
- Refinancing risk: debt tenor is 3.5 years and 27.3% of borrowings are unhedged. Higher SGD rates or wider spreads would lift the 3.3% cost of debt and cut distributable income.
- Cap-rate expansion or a global rates shock would compress P/NAV from about 0.99x. The yield spread over the 4.26% T-bill is only about 3.3 percentage points.
- Beta of 0.37 and Rm of -4.4% come from a GBP benchmark, so currency basis noise inflates CAPM alpha. Alpha of 7.0% should be read as a supporting input only.
- The asset-concentration and management-alignment gates were scored 'info' because top-3 asset concentration, tenant credit and fee structure were not examined in this run. The leverage ratio could also not be cross-checked against borrowings and total assets.

## Invalidation Condition
Exit if average portfolio occupancy falls below 87% for two consecutive reporting periods, or if aggregate leverage rises above 42% or interest cover falls below 3.0x. Also exit if more than 10% of a distribution is paid from non-recurring sources, or if DPU is cut by more than 5% half-on-half without an offsetting NAV or asset-recycling rationale.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
