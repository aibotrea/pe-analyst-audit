# Specialist Memo — BWP.AX

**Memo ID**: `BWP.AX_2026-12-01_equity_reit_v1@1.0_79c8ae3055fc`
**Ticker**: BWP.AX (BWP Trust)
**Market**: Australia
**Sector**: Retail/Large-format (Bunnings-anchored)
**As of**: 2026-12-01
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
BWP is an Australian large-format retail REIT with a Bunnings-anchored, long-lease, low-geared portfolio, and it offers defensive, inflation-linked rental income. The 12-month expected return of about 7% is built from an estimated 4.8% yield and 2.5% growth with no re-rating. An OU Monte Carlo gives a simulated return of 6.95%, a standard deviation of 10.1% and a PGain of 75.5%. Beta of 0.54 against IASP.L carries a currency-basis caveat. The numeric chain supports conviction 4, but I cut it one step to 3 for single-tenant concentration and for DPU and gearing inputs that I could not verify. The expected return is only about 2.8 points above the 4.21% T-bill proxy.

## Quantitative Chain

- E(R): 0.0700
- Std dev: 0.1006
- P-gain: 0.7552
- CAPM alpha: 0.0741
- Beta: 0.5370
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0700
  - Stagflation or higher-for-longer rate pathway lifts Australian bond yields. Cap rates expand by about 50bps, which cuts valuations by roughly 8%. Income growth slows to 1% as Bunnings rent reviews and development pipeline underdeliver. Yield spread to the 4.2% risk-free rate stays negative.
- **base**: E(R)=0.0700
  - Central case as built in the chain: yield of about 4.8%, income growth of 2.5% from fixed and CPI-linked reviews, flat cap rates, stable occupancy.
- **bull**: E(R)=0.1700
  - RBA easing compresses cap rates by about 25bps. Development completions and rent reviews lift income growth to 4%. Defensive-income demand adds a modest re-rating.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=fail [override_applied=-1]
- `management_alignment` — status=info

## Key Assumptions
- `price` = 3.78 (Cat A) — BWP.AX latest close 2026-12-01 from get_price (AUD).
- `distribution_yield` = 0.048 (Cat B) — Estimated trailing yield of about 4.8%, based on an assumed annual DPU of roughly 18c against the A$3.78 price. The stored ASX filing bodies returned for BWP were mismatched, off-topic documents from other issuers, and the news search gave no DPU figures. The DPU is therefore not verified against the FY26 result, and the yield is classed as a derived estimate rather than observed data.
- `distribution_growth` = 0.025 (Cat C) — Assumed 2.5% annual income growth from Bunnings fixed and CPI-linked rent reviews plus modest development and revaluation-led rent uplift. News coverage of the FY26 result cited higher distributions and lease growth. This is not tied to a specific consensus figure. Sensitivity is covered in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — Assumes flat yield and cap rate over 12 months, with no re-rating. Sensitivity is covered in the scenario analysis.
- `expected_return_build` = 0.07 (Cat B) — E(R) = 4.8% yield + 2.5% growth + 0% multiple change, rounded to 7.0%. It is the sum of the components above and inherits their classifications.
- `risk_free_rate` = 0.0421 (Cat A) — FRED DTB3 3-month T-bill 4.21% on 2026-11-30 via get_tbill_rate. This is a USD rate used as the risk-free proxy for an AUD asset, which is a currency mismatch.
- `expected_market_return` = -0.043982 (Cat B) — IASP.L trailing 5-year annualised log return from calculate_benchmark_return (1260 trading days). The figure is GBP-based and absorbs FX effects.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `leverage_assumption` = low gearing, unverified (Cat B) — BWP is understood to run low gearing, well below the 40% AU convention. This was not confirmed from a filing body in this run. It rests on prior knowledge, and the gate is marked info for that reason.

## Key Risks
- Single-tenant concentration: Bunnings/Wesfarmers is the dominant tenant, so any change in its lease terms or in the portfolio's valuation basis hits income and NAV directly.
- Higher-for-longer Australian and US rates could expand cap rates and compress the thin 2.8-point return spread over the T-bill. A stagflation pathway is modelled in the bear case.
- DPU, gearing and coverage inputs were not verified from issuer filings, because the stored ASX filing bodies were off-topic. The yield and growth assumptions may be mis-specified.
- Beta and market return are measured against a GBP-denominated benchmark, so the CAPM alpha is noisy. The negative 5-year IASP.L return of -4.4% inflates alpha mechanically.
- Revaluation gains drove much of the reported FY26 profit growth, and these may reverse if valuations soften. The risk-free rate is a USD proxy for an AUD asset.

## Invalidation Condition
Exit if distributable income per unit fails to cover the distribution (coverage below 1.0x) for two consecutive half-year periods, if gearing rises above 30% against the current low level, or if Bunnings lease terms or rent-review mechanics weaken materially. Also exit if cap rates expand by more than 75bps, which would push portfolio valuations down by more than 10%.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
