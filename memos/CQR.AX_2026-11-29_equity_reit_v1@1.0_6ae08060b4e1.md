# Specialist Memo — CQR.AX

**Memo ID**: `CQR.AX_2026-11-29_equity_reit_v1@1.0_6ae08060b4e1`
**Ticker**: CQR.AX (Charter Hall Retail REIT)
**Market**: Australia
**Sector**: Retail (Convenience/Neighbourhood)
**As of**: 2026-11-29
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
CQR is a convenience-retail REIT anchored by non-discretionary supermarket tenants and managed by Charter Hall, a sponsor with a deep pipeline and aligned co-investment. At AUD 3.98 and an assumed yield of about 6.5%, it offers a spread of roughly 2.3% over the 4.16% T-bill. The OU Monte Carlo gives a 12-month simulated return of 7.9% with a 13.5% standard deviation and a PGain of 72%. CAPM alpha is large (8.8%), but that is flattered by the negative IASP.L trailing return and a noisy beta of 0.59, so I do not rely on it. The numeric chain scores 4, and I cut it to 3 because CQR-specific filings could not be verified. That leaves a moderate position size.

## Quantitative Chain

- E(R): 0.0800
- Std dev: 0.1355
- P-gain: 0.7210
- CAPM alpha: 0.0881
- Beta: 0.5937
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Stagflation or rate-shock pathway: Australian bond yields rise another 75-100bps, retail cap rates expand 35-50bps, and the multiple drags returns by about 8%. Interest costs rise as hedges roll off, AFFO coverage falls below 1.0x, distribution growth falls to 0%, and gearing moves above 35%.
- **base**: E(R)=0.0800
  - Central case as built in the chain: 6.5% yield, 2% distribution growth, a 0.5% multiple drag, stable occupancy near 98%, flat cap rates, and gearing stable around 30%.
- **bull**: E(R)=0.1900
  - RBA easing and lower bond yields compress cap rates by 25bps for roughly +5% multiple gain. Rent growth is 3.5% on strong supermarket sales, and accretive Charter Hall-sourced acquisitions are done at yields above the cost of capital.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info [override_applied=-1]
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=info

## Key Assumptions
- `price` = 3.98 (Cat A) — Latest close AUD 3.98 on 2026-11-27 (get_price).
- `distribution_yield` = 0.065 (Cat B) — Approximate trailing/forward distribution yield of about 6.5%, from my recollection of CQR's recent annual distribution of roughly 26 cents per security divided by the AUD 3.98 price. I could not verify it against a CQR filing. The stored filing bodies returned for CQR.AX were mis-attributed to unrelated issuers and were ignored. Treat this as an unverified estimate.
- `dpu_growth` = 0.02 (Cat C) — Assumed 2% annual distribution/earnings growth, driven by contractual fixed rent escalators and CPI-linked rent reviews on convenience retail, partly offset by higher interest costs on hedge roll-off. This is above no growth and below any consensus I could source. Sensitivity is shown in the bear and bull scenarios.
- `multiple_change` = -0.005 (Cat C) — Assumed mild 0.5% drag from valuation/cap-rate drift, given a 4.16% US T-bill rate and a still-elevated rate environment. Sensitivity is shown in the bear and bull scenarios.
- `expected_return_build` = 0.08 (Cat C) — E(R) = 6.5% yield + 2.0% growth - 0.5% multiple change = 8.0%. The result depends on unverified yield and growth inputs.
- `risk_free_rate` = 0.0416 (Cat A) — FRED DTB3 3-month T-bill at 4.16% on 2026-11-25. This is a USD rate used as the platform's standard risk-free input, so it does not match the AUD rate environment.
- `expected_market_return` = -0.042141 (Cat B) — Trailing 5.18-year annualised log return of IASP.L over a 1260-day lookback (calculate_benchmark_return). It is a GBP-denominated index and the return absorbs FX noise. A negative market return makes CAPM alpha mechanically large.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `beta_value` = 0.59372 (Cat B) — 252-day beta vs IASP.L over 258 observations, correlation 0.35. The low correlation means the beta is statistically noisy.
- `fundamental_data_gap` = disclosed (Cat C) — No usable CQR-specific filing body was available. ASX body capture is parked for these rows, and the returned bodies concerned other issuers. Gearing, WALE, occupancy and AFFO coverage were not verified from filings. Gate assessments rely on prior knowledge of CQR: gearing roughly 30%, Charter Hall as sponsor and manager, and a high share of non-discretionary supermarket-anchored tenants such as Woolworths and Coles.

## Key Risks
- Unverified fundamentals: yield, gearing, WALE and AFFO coverage rest on prior knowledge, not on a CQR filing, because the stored filings were mis-attributed to other issuers.
- Rates risk: higher-for-longer Australian bond yields could widen cap rates and raise refinancing costs as hedges roll off, which would hit distribution coverage and NAV.
- Currency-basis noise: beta (correlation 0.35) and the market return are measured against a GBP index. Alpha is inflated by the negative 5-year IASP.L return and is not a robust signal.
- Convenience-retail concentration: heavy reliance on Woolworths and Coles as anchors, plus exposure to weaker consumer spending and rising cost-of-doing-business for specialty tenants.
- Calibration is directional only, not a formal backtest, because vintage discipline arrives in Phase 5. Macro series other than DTB3 (FEDFUNDS, T10Y2Y, credit spreads) were not used.

## Invalidation Condition
Exit if reported aggregate gearing rises above 38% or the look-through interest cover falls below 2.5x. Also exit if distribution coverage by operating earnings falls below 1.0x for two consecutive half-year reporting periods, if portfolio occupancy drops below 96%, or if the Charter Hall sponsor materially cuts its co-investment or pipeline support.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
