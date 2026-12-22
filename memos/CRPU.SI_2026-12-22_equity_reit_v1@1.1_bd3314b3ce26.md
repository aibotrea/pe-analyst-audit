# Specialist Memo — CRPU.SI

**Memo ID**: `CRPU.SI_2026-12-22_equity_reit_v1@1.1_bd3314b3ce26`
**Ticker**: CRPU.SI (Sasseur REIT)
**Market**: Singapore
**Sector**: Retail (outlet malls, China)
**As of**: 2026-12-22
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
CRPU.SI offers a trailing yield of about 11.1%, with 25.3% leverage, 6.8x interest cover and distributions paid fully from recurring earnings. Occupancy is 98.6% and the unit trades well below its NAV per unit of 0.82. The OU Monte Carlo gives a 12-month expected return of about 8.9% and a PGain of 75%. CAPM alpha of about 9.9% is only a supporting input, because the 5-year Rm of -2.5% is below Rf and flatters alpha. Conviction is cut one step from 4 to 3 for asset concentration, the short revenue-weighted WALE and China/RMB exposure.

## Quantitative Chain

- E(R): 0.0900
- Std dev: 0.1314
- P-gain: 0.7519
- CAPM alpha: 0.0993
- Beta: 0.7678
- Beta and Rm benchmark: CFA.SI (own market)
- Rm: -0.0253 (trailing 5-year total return)
- CAPM required return: -0.0093 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Chinese consumer weakness and RMB depreciation of about 5-8% cut SGD DPU by 10-15%. Weaker renewals on the short WALE push occupancy toward 94%. A rate shock or stagflation widens the yield premium by about 100bps, which lowers the unit price. Distribution income is only partly offset by the price fall.
- **base**: E(R)=0.0900
  - Central case as built: yield 11.1%, DPU growth 1%, a 3% multiple/FX drag, occupancy near 98%, leverage near 25% and no re-rating.
- **bull**: E(R)=0.2200
  - Rental reversion on renewals and stable RMB support DPU growth of 4-5%. The discount to NAV of 0.82 narrows by about 10%. Yield compression of roughly 50bps adds a capital gain on top of the distribution.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 25.3% at 2026-09-30 (regulatory), test at or below 50% (regulatory limit); filing 38086
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (the filing's distribution statement shows what the distribution is made of; no non-recurring part), pass up to 10%, flag up to 25%; filing 38059
- `asset_quality_concentration` — status=fail [override_applied=-1]
  - override reason: The portfolio is a small set of China outlet malls, so it is concentrated in one country and one consumer segment. The revenue-weighted WALE of 1.1 years means income reprices or rolls within about a year. High occupancy of 98.6% only partly offsets this.
- `management_alignment` — status=pass

## Fundamentals block
- filing 38059 filed 2026-08-14 (extraction 331, bl179-v4.1)
- filing 38086 filed 2026-11-12 (extraction 232, bl179-v4.1)
- leverage 25.3% (regulatory) at 2026-09-30; limit 50% (regulatory limit), interest cover 6.8 times
- distribution not paid from recurring earnings: 0% (the filing's distribution statement shows what the distribution is made of; no non-recurring part)
- DPU 3.366 cents (half_year to 2026-06-30)
- trailing yield 11.13% on close 0.6050000190734863 (2026-12-22)

## Key Assumptions
- `distribution_yield` = 0.1113 (Cat A) — Trailing yield from the fundamentals block, filing 38059, 2026-08-14: the half-year DPU of 3.366 cents, annualised to 6.732 cents, over the 0.605 close on 2026-12-22. It is a simple x2 annualisation, so seasonality between the two halves is not captured.
- `dpu_growth` = 0.01 (Cat C) — Assumed 1% organic DPU growth. Occupancy is high at 98.6% (CRPU.SI 2026-11-12 business update, filing 38086), so there is little room for occupancy gains. Rental reversion is partly offset by the short WALE and RMB translation risk. Tested in the bear and bull scenarios.
- `multiple_change` = -0.03 (Cat C) — Assumed 3% yield-multiple drag over 12 months. The price has drifted down from about 0.635 in early October to 0.605, and the unit trades at a large discount to NAV per unit of 0.82 (fundamentals block, filing 38059, 2026-06-30). The drag also covers likely RMB depreciation against SGD and the chance that the half-year x2 DPU overstates the full year. No re-rating is assumed.
- `expected_return` = 0.09 (Cat B) — E(R) = yield 11.13% + growth 1% + multiple/FX drag -3%, which is about 9.1%. Rounded to 9.0% as a conservative figure.
- `leverage` = 0.253 (Cat A) — Aggregate Leverage of 25.3% at 2026-09-30, fundamentals block, filing 38086, 2026-11-12. This is far below the 50% MAS limit. Interest cover is 6.8x against a 1.5x minimum. Average debt maturity is 4.6 years and cost of debt 3.6%.
- `lease_profile` = WALE 1.9y by NLA, 1.1y by gross revenue (Cat A) — Fundamentals block, filing 38086, 2026-11-12, at 2026-09-30. Occupancy is 98.6%. The short revenue-weighted WALE means leases reprice or roll quickly, which brings renewal risk and also reversion potential.
- `risk_free_rate` = 0.0434 (Cat A) — 3-month US T-bill (DTB3) of 4.34% on 2026-12-21, from get_tbill_rate. It is a USD rate used as a proxy for the SGD investor. This creates a currency-basis mismatch.
- `volatility_window` = 0.1933 (Cat B) — Annualised volatility from calculate_historical_volatility with a 252-day lookback. The tool found only 83 observations, so the estimate is noisy.
- `beta_caveat` = disclosed (Cat B) — Beta computed against CFA.SI (NikkoAM-StraitsTrading Asia ex Japan REIT ETF), the benchmark blend's REIT ETF for Singapore, on 82 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Currency risk: income is earned in RMB and reported in SGD, so RMB depreciation lowers SGD distributions. The USD T-bill used as Rf also creates a currency-basis mismatch.
- Lease renewal and concentration risk: the revenue-weighted WALE is 1.1 years and the portfolio is a few China outlet malls, so a consumer slowdown or tenant turnover would hit DPU quickly.
- The 11.1% yield is a half-year DPU x2 annualisation and may overstate the full year if seasonality is uneven. The persistent discount to NAV may also signal market concern about China exposure or governance.
- Statistical noise: beta uses only 82 observations with correlation 0.37, and volatility uses 83 observations. The CFA.SI 5-year Rm is negative, so alpha is flattered. Live news search returned no results, so recent developments may be missed.
- This is not a backtest. The analysis is a directional signal and not a vintage-controlled calibration.

## Invalidation Condition
Exit if occupancy falls below 94% for two consecutive quarters, or if aggregate leverage rises above 40% or interest cover falls below 3x. Exit also if a distribution is paid from non-recurring sources above 10% for two consecutive periods, or if half-year DPU declines more than 15% on RMB weakness or weaker renewals. A sponsor pipeline withdrawal or a NAV-dilutive asset sale would also trigger an exit.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
