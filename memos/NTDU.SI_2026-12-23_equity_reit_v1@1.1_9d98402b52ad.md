# Specialist Memo — NTDU.SI

**Memo ID**: `NTDU.SI_2026-12-23_equity_reit_v1@1.1_9d98402b52ad`
**Ticker**: NTDU.SI (NTT DC REIT)
**Market**: Singapore
**Sector**: Data Centres
**As of**: 2026-12-23
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
NTT DC REIT offers USD data centre exposure with a 9.49% trailing yield, 97.5% occupancy, and conservative leverage of 29.9% against the 50% MAS limit. The latest half-year distribution is fully covered by recurring earnings. The units trade about 19% below NAV per unit. The OU Monte Carlo gives a PGain of 76% on a 12-month horizon, which would support conviction of 4. A one-step override for short WALE (4.0 years), short debt maturity (1.8 years) and likely tenant concentration brings it to 3. CAPM alpha is flattered because Rm of -2.55% is below Rf, so it is only a supporting input.

## Quantitative Chain

- E(R): 0.1000
- Std dev: 0.1409
- P-gain: 0.7596
- CAPM alpha: 0.1110
- Beta: 0.7889
- Beta and Rm benchmark: CFA.SI (own market)
- Rm: -0.0255 (trailing 5-year total return)
- CAPM required return: -0.0110 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Refinancing of the 1.8-year average debt maturity at higher rates, plus a rise in the 31.6% unhedged share of debt, cuts DPU by about 8%. A major tenant is lost or renewals are weak against the 4.0-year WALE. Cap rates widen by 25-50bps and the stock de-rates further. A stagflation or higher-for-longer rate path is the main driver.
- **base**: E(R)=0.1000
  - Central case as built: 9.49% yield, 1% DPU growth, no multiple change, occupancy stable near 97.5%, and leverage near 30%.
- **bull**: E(R)=0.2000
  - The discount to NAV of 1.12 narrows by about half, adding roughly 8-10% of return. DPU growth reaches about 3% from escalators and accretive acquisitions, and the DPU-linked manager fee supports alignment.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 29.9% at 2026-09-30 (regulatory), test at or below 50% (regulatory limit); filing 37873
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (the filing's distribution statement shows what the distribution is made of; no non-recurring part), pass up to 10%, flag up to 25%; filing 37873
- `asset_quality_concentration` — status=pass [override_applied=-1]
  - override reason: Occupancy is high at 97.5%, but WALE is only 4.0 years and debt maturity is 1.8 years. Both leave a short window for re-leasing and refinancing, and data centre tenant concentration is likely high. I apply a one-step override to reflect this.
- `management_alignment` — status=pass

## Fundamentals block
- filing 37873 filed 2026-11-11 (extraction 234, bl179-v4.1)
- leverage 29.9% (regulatory) at 2026-09-30; limit 50% (regulatory limit), interest cover 4.6 times
- distribution not paid from recurring earnings: 0% (the filing's distribution statement shows what the distribution is made of; no non-recurring part)
- DPU 4.32 US cents (half_year to 2026-09-30)
- trailing yield 9.49% on close 0.9100000262260437 (2026-12-23)

## Key Assumptions
- `distribution_yield` = 0.0949 (Cat A) — Trailing yield from the fundamentals block, filing 37873, 2026-11-11: half-year DPU of 4.32 US cents annualised to 8.64 cents, divided by the 0.91 close on 2026-12-23.
- `dpu_growth` = 0.01 (Cat C) — Assumed 1% annual DPU growth from rent escalators and stable 97.5% occupancy, partly offset by refinancing at a higher cost of debt. The 3.80% cost of debt and the 68.4% fixed-rate share are from the fundamentals block, filing 37873. Tested in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The 0.91 price is about 19% below the 1.12 NAV per unit (fundamentals block, filing 37873), but a discount close is not underwritten. Sensitivity is covered in the bull case.
- `expected_return_build` = 0.1 (Cat B) — E(R) is yield 9.49% plus growth 1% plus multiple change 0%, rounded down to 10.0%.
- `leverage` = 0.299 (Cat A) — Aggregate leverage of 29.9% at 2026-09-30 against the 50% MAS limit; interest cover 4.6 times against the 1.5 times minimum. Fundamentals block, filing 37873, 2026-11-11. The platform's own borrowings/total assets check gives 29.6%.
- `portfolio_metrics` = occupancy 97.5%; WALE 4.0 years; debt maturity 1.8 years (Cat A) — Fundamentals block, filing 37873, 2026-11-11, as at 2026-09-30. Occupancy is by IT load and WALE is weighted by base rent. Average debt term to maturity is 1.8 years, with two one-year extension options.
- `risk_free_rate` = 0.0434 (Cat A) — 3-month T-bill (DTB3) of 4.34% on 2026-12-22. It is a USD rate and matches the USD reporting currency.
- `beta_caveat` = disclosed (Cat B) — Beta computed against CFA.SI (NikkoAM-StraitsTrading Asia ex Japan REIT ETF), the benchmark blend's REIT ETF for Singapore, on 258 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. The ETF is quoted in SGD, so the coefficient also absorbs USD/SGD currency co-movement. CAPM alpha inherits the same noise.

## Key Risks
- Refinancing risk: average debt maturity is 1.8 years and 31.6% of borrowings are not on fixed rates, so higher USD rates could squeeze DPU. Cost of debt is currently 3.80%.
- Short WALE of 4.0 years and likely tenant concentration in data centres expose the REIT to renewal risk and to technology or hyperscaler demand shifts.
- Beta of 0.79 rests on a correlation of only 0.33 with CFA.SI, so it is a noisy estimate. The benchmark is SGD-quoted while the REIT reports in USD. Rm is negative (-2.55%), which flatters CAPM alpha.
- Volatility is 20.7%, and the unit price has been weak since listing, so the high yield may reflect a market-implied risk premium. Cap rate expansion or a rise in USD rates could widen the discount to NAV.
- The yield is a simple annualisation of one half-year DPU, so seasonality or one-off effects in the period could overstate it. Sponsor_quality and management_alignment were scored on limited evidence, mainly news headlines about a proposed DPU-linked manager fee.

## Invalidation Condition
Exit if aggregate leverage rises above about 40%, or interest cover falls toward 2.5 times from 4.6 times. Exit if portfolio occupancy drops below 93%, or if the DPU falls more than 10% from the 4.32 cent half-year level. Also exit if refinancing of the 1.8-year average debt maturity is done at materially higher cost, or if more than 10% of the distribution is paid from non-recurring sources.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
