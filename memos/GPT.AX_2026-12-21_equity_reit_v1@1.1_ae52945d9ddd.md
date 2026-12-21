# Specialist Memo — GPT.AX

**Memo ID**: `GPT.AX_2026-12-21_equity_reit_v1@1.1_ae52945d9ddd`
**Ticker**: GPT.AX (GPT Group)
**Market**: Australia
**Sector**: Diversified (Office/Retail/Logistics)
**As of**: 2026-12-21
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
GPT offers Australian diversified property exposure with low gearing (31.5% net, inside its 25-35% target range) and high occupancy (97.6%). The distribution is well covered, with FFO at 1.445x DPU and none of it paid from non-recurring sources. A trailing yield of about 5.0% and a price roughly 12.5% below NTA of $5.61 support an E(R) of 8.5%. The OU Monte Carlo gives a PGain of 71.5% and CAPM alpha of 4.8% against VAP.AX. Alpha is a supporting input only: Rm (3.5%) is below Rf (4.3%), which flatters it. Conviction is 4 (Above average) with no gate overrides.

## Quantitative Chain

- E(R): 0.0850
- Std dev: 0.1487
- P-gain: 0.7146
- CAPM alpha: 0.0479
- Beta: 0.7173
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0348 (trailing 5-year total return)
- CAPM required return: 0.0371 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Higher-for-longer rates (stagflation-type pathway) push cap rates out by 50bps, and NTA falls. Office and retail valuations decline, occupancy slips to about 94%, and DPU growth is zero. The price discount to NTA widens, and the multiple change is about -8%.
- **base**: E(R)=0.0850
  - Central case as built in the chain: yield 4.99%, 2.5% growth, 1% multiple gain. Occupancy holds near 97%, gearing stays within 25-35%, and cap rates are flat.
- **bull**: E(R)=0.1900
  - RBA easing and lower bond yields compress cap rates. The discount to NTA of about 12.5% closes by roughly half, and development and logistics earnings drive DPU growth of 4-5%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 31.5% at 2026-06-30 (net), test below 40% (house convention); filing 37089
- `sponsor_quality` — status=info
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 37089
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 37089 filed 2026-08-17 (extraction 290, bl179-v4.1)
- leverage 31.5% (net) at 2026-06-30; limit 40% (house convention)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 12.25 cps (half_year to 2026-06-30)
- trailing yield 4.99% on close 4.909999847412109 (2026-12-21)

## Key Assumptions
- `distribution_yield` = 0.0499 (Cat A) — Trailing yield from the fundamentals block, filing 37089, 2026-08-17: simple annualised DPU (12.25 cps x 2 = 24.5 cents) over the 2026-12-21 close of AUD 4.91.
- `dpu_growth` = 0.025 (Cat C) — Forward distribution and NAV growth assumption of 2.5%. It is based on 97.6% occupancy and FFO cover of 1.445x, which leave room for modest rental growth. This is below the AFFO payout headroom. Sensitivity is tested in the bear and bull cases.
- `multiple_change` = 0.01 (Cat C) — Modest 1% rerating. Price of 4.91 is about 12.5% below NTA of $5.61 (fundamentals block, filing 37089, 2026-08-17). Only a small part of the discount is assumed to close. Cap-rate and rate-path sensitivity is in the scenarios.
- `expected_return_build` = 0.085 (Cat B) — E(R) = yield 4.99% + growth 2.5% + multiple change 1.0%, rounded to 8.5%.
- `risk_free_rate` = 0.043 (Cat A) — US 3-month T-bill (DTB3) of 4.30% on 2026-12-18 via get_tbill_rate. It is a USD rate used as the platform's Rf, so there is a currency mismatch against an AUD asset.
- `gearing` = 0.315 (Cat A) — Net gearing 31.5% at 2026-06-30, fundamentals block, filing 37089, 2026-08-17. This is within the issuer's 25-35% range and below the 40% house convention.
- `ffo_coverage` = 1.445 (Cat A) — FFO per unit / DPU of 1.445x, with 0.0% of the distribution not paid from recurring earnings. Fundamentals block, filing 37089, 2026-08-17. AFFO was $263.4m against a distribution of 12.25 cps.
- `occupancy` = 0.976 (Cat A) — Investment portfolio occupancy 97.6% at 2026-06-30, fundamentals block, filing 37089, 2026-08-17. It includes heads of agreement.
- `debt_profile` = 4.4y WADT, 5.0% cost of debt (Cat A) — Fundamentals block, filing 37089, 2026-08-17: weighted average debt term of 4.4 years, including post-balance-date bank facility extensions, and weighted average cost of debt of 5.0%.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Rates may stay higher for longer, which would pressure cap rates and NTA, particularly in office. The cost of debt is already 5.0%, and refinancing at higher rates would erode FFO.
- Valuation and earnings risk in the office segment. The block gives no WALE, tenant concentration or top-3 asset data, so the asset_quality_concentration gate rests on occupancy only.
- The beta of 0.72 has a correlation of only 0.60 with VAP.AX, so the CAPM alpha is noisy. Rm (3.48%) is below Rf (4.30%), which flatters alpha. Rf is a USD T-bill applied to an AUD asset.
- Volatility of 21.9% is high relative to the 5% yield. The 12-month outcome depends on price and NTA moves more than on income.
- GPT is internally managed with no external sponsor, so sponsor_quality is scored info and carries no pipeline-commitment evidence.

## Invalidation Condition
Exit if net gearing rises above 35% (the top of the issuer's range) and heads toward the 40% house convention, or if FFO cover of the distribution falls below 1.0x, or if portfolio occupancy drops below 94% for two consecutive reporting periods. Exit also if a sustained cap-rate expansion cuts NTA materially below $5.61 without a matching fall in price, which would remove the valuation support in the thesis.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
