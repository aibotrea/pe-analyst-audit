# Specialist Memo — ARF.AX

**Memo ID**: `ARF.AX_2026-12-16_equity_reit_v1@1.1_f9b180342d1f`
**Ticker**: ARF.AX (Arena REIT)
**Market**: Australia
**Sector**: Social Infrastructure (Childcare/Early Learning)
**As of**: 2026-12-16
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Arena REIT offers a 6.46% trailing yield backed by a 100% occupied, childcare-focused portfolio with a 17.5-year WALE. Gearing is low at 24.5%, debt is fully hedged, and FFO covers the distribution 1.02x. The 12-month E(R) is about 9.4% from the OU simulation, and the stock trades about 17% below its reported NAV per security. High realised volatility of about 37% limits PGain to 64.5%, which supports only moderate conviction. Beta of 0.54 versus VAP.AX is low, with a correlation of only 0.27. Alpha of 5.8% is a supporting input only, and its noise is large.

## Quantitative Chain

- E(R): 0.0950
- Std dev: 0.2522
- P-gain: 0.6451
- CAPM alpha: 0.0584
- Beta: 0.5396
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0314 (trailing 5-year total return)
- CAPM required return: 0.0366 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Cap rates expand 50bps as Australian bond yields rise, and the NAV discount widens. Childcare rent growth slows and a regulatory or operator-credit shock hits early-learning tenants. DPU growth is flat and equity volatility stays near 37%. Higher-for-longer rates and an inflation shock push the total return negative.
- **base**: E(R)=0.0950
  - Central case as built in the chain: 6.46% yield, 3% DPU/NAV growth, no change in the multiple. Occupancy stays at about 100%, FFO cover stays at about 1.0x, and gearing stays in the mid-20s%.
- **bull**: E(R)=0.2500
  - The discount to the 3.60 NAV narrows substantially (about 10-12% re-rating). Development and acquisition pipeline adds accretive earnings, and DPU growth is 5-6% in line with FY2026. Rates fall, which supports the yield spread.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 24.5% at 2026-06-30 (net), test below 40% (house convention); filing 36482
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: issuer_earnings)), pass up to 10%, flag up to 25%; filing 36482
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 36482 filed 2026-08-21 (extraction 279, bl179-v4.1)
- leverage 24.5% (net) at 2026-06-30; limit 40% (house convention)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: issuer_earnings))
- DPU 19.25 cents (full_year to 2026-06-30)
- trailing yield 6.46% on close 2.9800000190734863 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0646 (Cat A) — Trailing yield from the fundamentals block, filing 36482, 2026-08-21: FY2026 DPU of 19.25 cents annualised over the 2026-12-14 close of AUD 2.98.
- `dpu_growth_12m` = 0.03 (Cat C) — Assumed 3% forward DPU/NAV growth. FY2026 DPU grew 5.5% and operating EPS 5.7% (fundamentals block, filing 36482). I haircut this for slower rent indexation and development contribution. Sensitivity is in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The price of 2.98 is about 17% below the NAV per security of 3.60 (fundamentals block, filing 36482, 2026-06-30). I do not assume the discount closes within 12 months. Closing it would be upside.
- `expected_return_build` = 0.095 (Cat B) — E(R) is about 6.46% yield + 3.0% growth + 0% multiple change, rounded to 9.5%. This is a derived estimate.
- `leverage` = 0.245 (Cat A) — Gearing of 24.5% at 2026-06-30, net of cash (fundamentals block, filing 36482, 2026-08-21). The platform's own borrowings / total assets check gives 25.6%. The gap is because the issuer's ratio is net of cash. This is below the 40% house convention, which is not a regulatory limit.
- `distribution_coverage_ratio` = 1.018 (Cat A) — FFO per unit / DPU is 1.018x, and 0% of the distribution is not paid from recurring earnings (fundamentals block, filing 36482, 2026-08-21).
- `portfolio_metrics` = occupancy 100%, WALE 17.5 years (Cat A) — Occupancy and WALE at 2026-06-30 (fundamentals block, filing 36482, 2026-08-21). Debt is 100% hedged, the weighted average facility term is 4.0 years and the cost of debt is 4.2%.
- `risk_free_rate` = 0.0428 (Cat A) — US 3-month T-bill (DTB3) of 4.28% on 2026-12-15 from get_tbill_rate. It is a USD rate applied to an AUD asset, so there is a currency mismatch.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 260 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Single-sector concentration in childcare/early learning. Government subsidy or regulatory changes, or operator credit stress, would hit rent and valuations.
- Rate and cap-rate risk. Higher Australian or US yields would compress the spread over the risk-free rate (4.28%) and widen the NAV discount. Realised volatility of about 37% is high for this profile.
- Beta is a noisy estimate (correlation 0.27 with VAP.AX), so the CAPM alpha is unreliable. Rm of 3.1% is below Rf of 4.28%, which flatters alpha, so alpha is not a reason to own the name. The risk-free rate is a USD T-bill applied to an AUD asset.
- Distribution cover is thin at 1.018x FFO, so there is little buffer if earnings soften. About 60% of the 12-month return is yield. The 4.0-year debt maturity means refinancing at a different cost of debt than the current 4.2%.
- Valuation and development-pipeline risk. NAV of 3.60 is a reported estimate, and the stock's discount to it may reflect market doubts about valuations. The fundamentals block did not extract cash, so the platform's 25.6% gearing check differs from the issuer's 24.5%.

## Invalidation Condition
Exit if FFO per unit cover of the distribution falls below 1.0x, with more than 10% of the distribution paid from non-recurring sources for two consecutive reporting periods. Also exit if gearing rises above 35% without a matching asset-value or earnings gain, if portfolio occupancy or WALE falls materially (occupancy below 97% or WALE below 14 years), or if an adverse childcare funding or regulatory change impairs tenant rent affordability.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
