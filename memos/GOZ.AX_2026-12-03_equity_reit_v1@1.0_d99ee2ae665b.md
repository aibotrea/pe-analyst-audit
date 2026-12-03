# Specialist Memo — GOZ.AX

**Memo ID**: `GOZ.AX_2026-12-03_equity_reit_v1@1.0_d99ee2ae665b`
**Ticker**: GOZ.AX (Growthpoint Properties Australia)
**Market**: Australia
**Sector**: Office/Industrial
**As of**: 2026-12-03
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
GOZ offers Australian office and industrial exposure at an estimated 7.5% distribution yield, which is a wide spread over the 4.22% T-bill rate. The sponsor is Growthpoint Properties Ltd, the large South African parent and cornerstone holder. The OU Monte Carlo gives a 12-month expected return of 7.4% with a standard deviation of 13.6% and a PGain of 70.8%. The CAPM alpha of 8.4% is flattered by the negative IASP.L trailing return and the currency-basis noise in beta (0.63), so it is only a supporting input. Raw conviction of 4 is cut one step to 3 because distribution coverage and gearing could not be verified from filings, so position size is capped at 5%.

## Quantitative Chain

- E(R): 0.0750
- Std dev: 0.1360
- P-gain: 0.7078
- CAPM alpha: 0.0841
- Beta: 0.6282
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Stagflation or higher-for-longer rate pathway: AUD funding costs rise and cap rates expand by 50bps or more. Office valuations are marked down and gearing moves toward or above 40%. AFFO coverage falls below 1.0x and DPS is cut about 10%. The yield widens further and the unit price falls, leaving a 12-month return of about -12%.
- **base**: E(R)=0.0750
  - Central case as built in the chain: about 7.5% distribution yield, flat DPS, no multiple change, stable occupancy and WALE, and cap rates flat. The OU Monte Carlo gives a mean of 7.4% and a PGain of about 71%.
- **bull**: E(R)=0.1900
  - RBA easing and lower bond yields compress cap rates by 25bps and narrow the NAV discount. DPS grows about 2-3% on indexation and leasing, and the retail acquisition is accretive. The yield is about 7.5% plus 3% growth plus about 8% re-rating, giving a return of about 19%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info [override_applied=-1]
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `last_price` = 2.08 (Cat A) — GOZ.AX closing price of A$2.08 on 2026-12-03 from the live price feed. The 60-day stored price range is about A$1.85-2.10.
- `distribution_yield` = 0.075 (Cat C) — Forward distribution yield of about 7.5%, which implies roughly 15.6c per security on a A$2.08 price. This is NOT confirmed from a filing. The stored ASX filing bodies returned for GOZ.AX were mismatched, off-topic documents from other issuers, so I ignored them. It is a model assumption based on my recollection of recent guidance. Sensitivity: each 1c change in DPS moves the yield by about 0.5pp.
- `dpu_growth_12m` = 0.0 (Cat C) — Assumed flat distributions over 12 months. Office and industrial rental growth is offset by higher funding costs and office incentives. The 2026-11-19 A$54m direct retail acquisition (ASX headline only, no usable body) is treated as immaterial to DPS.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The price rose from about A$1.85 in early October to A$2.08 in December, and no further compression or expansion of the yield or NAV discount is underwritten. Sensitivity is covered in the bear and bull scenarios.
- `expected_return_build` = 0.075 (Cat C) — E(R) = 7.5% yield + 0.0% growth + 0.0% multiple change = 7.5%. It is dominated by Category C inputs.
- `risk_free_rate` = 0.0422 (Cat A) — FRED DTB3 3-month US T-bill rate of 4.22% on 2026-12-02, from get_tbill_rate. It is a USD rate used as the platform's standard risk-free input, not an AUD rate.
- `expected_market_return` = -0.0395 (Cat B) — IASP.L trailing 5.18-year annualised log return of -3.95% from calculate_benchmark_return (1,260-day lookback). It is GBP-denominated and absorbs FX noise. A negative Rm inflates CAPM alpha mechanically.
- `gearing_assumption` = unverified (Cat C) — Gearing was not retrievable from tools. The Australian convention cap is below 40%. I assume GOZ gearing is in the high-30s percent but could not confirm it from a filing. The gate is marked info.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise. Currency basis: IASP.L is GBP, GOZ trades in AUD. Computed beta is 0.628 with a correlation of only 0.36.

## Key Risks
- Fundamental inputs (DPS, AFFO coverage, gearing, occupancy) are not verified from filings because the stored ASX bodies were mismatched. E(R) rests on Category C assumptions.
- Higher-for-longer rates or a stagflation pathway could expand cap rates, mark down office valuations, push gearing toward the 40% convention and pressure DPS.
- Office-sector exposure carries leasing, incentive and tenant-credit risk, and top-tenant concentration was not verified.
- Currency-basis noise: beta and Rm are measured against the GBP-denominated IASP.L, correlation is only 0.36, and the negative Rm mechanically inflates alpha.
- Live-mode analysis: the risk-free rate is the USD T-bill rather than an AUD rate, and the OU Monte Carlo mean-reversion assumptions may understate tail risk.

## Invalidation Condition
Exit if GOZ announces a distribution cut greater than 10% or AFFO coverage falls below 1.0x for two consecutive reporting periods. Also exit if look-through gearing rises above 40%, if portfolio occupancy drops materially below 95%, or if the Growthpoint Properties Ltd parent sharply reduces its holding or support. A sustained close below roughly A$1.80 with widening cap rates would also invalidate the thesis.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
