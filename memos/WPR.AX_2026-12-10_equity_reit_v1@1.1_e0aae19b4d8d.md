# Specialist Memo — WPR.AX

**Memo ID**: `WPR.AX_2026-12-10_equity_reit_v1@1.1_e0aae19b4d8d`
**Ticker**: WPR.AX (Waypoint REIT)
**Market**: Australia
**Sector**: Retail/Convenience (fuel and convenience net lease)
**As of**: 2026-12-10
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
WPR.AX is an Australian net-lease REIT with 99.9% occupancy, a 5.9-year WALE and 32.4% gearing, inside the 30-40% target range and below the 40% house convention. The trailing yield of 7.42% on the AUD 2.29 close is a wide spread over the 4.26% T-bill, and the price is about 22% below the NTA per security of AUD 2.92. The 12-month OU Monte Carlo gives an expected return of 9.3% with a 11.6% standard deviation and a PGain of 79%. The numeric chain supports conviction 4. I reduce it one step to 3 because of tenant and asset concentration. Beta of 0.50 against IASP.L carries the currency-basis caveat, and the large positive CAPM alpha is inflated by a negative trailing benchmark return.

## Quantitative Chain

- E(R): 0.0940
- Std dev: 0.1160
- P-gain: 0.7898
- CAPM alpha: 0.0936
- Beta: 0.4968
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Stagflation or higher-for-longer rates push Australian cap rates out by 50bps and the NTA discount widens. The 10% of unhedged debt and refinancing within the 3.8-year maturity profile raise funding costs and cut DPU growth to 0%. Distributions are only partly covered by FFO. The dominant fuel tenant is stressed, which raises re-leasing concern. Yield of about 7.4% is offset by a roughly 15% price decline.
- **base**: E(R)=0.0940
  - Central case as built in the chain: 7.42% yield, 2% DPU growth from rent reviews, no multiple change, occupancy stays near 99.9%, gearing stays within 30-40%, and WALE stays near 5.9 years.
- **bull**: E(R)=0.2200
  - Rate cuts and lower bond yields narrow part of the roughly 22% NTA discount, giving about 10% multiple expansion. Rent reviews and accretive recycling lift DPU growth to about 3.5%, and gearing stays at or below 33%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 32.4% at 2026-06-30 (other), test below 40% (house convention); filing 37426; the text read does not define the ratio
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
  - scored in code: not measurable: no FFO figure and DPU for the same period
  - override reason: The filing gives no FFO figure alongside the DPU for the same period, so coverage cannot be measured and the gate is info, not a failure. I apply no override because there is no evidence of a shortfall. Occupancy of 99.9% and a 5.9-year WALE point to stable recurring income, but I could not verify coverage.
- `asset_quality_concentration` — status=fail [override_applied=-1]
  - override reason: Income is concentrated in a single dominant fuel-retail tenant and in single-purpose convenience and fuel sites with limited alternative-use flexibility. High occupancy and a 5.9-year WALE offset this partly, but tenant credit and re-leasing risk are concentrated, so I apply a one-step reduction.
- `management_alignment` — status=pass

## Fundamentals block
- filing 37426 filed 2026-08-27 (extraction 267, bl179-v4.1)
- leverage 32.4% (other) at 2026-06-30; limit 40% (house convention)
- DPU 4.25 cents per security (quarter to 2026-06-30)
- trailing yield 7.42% on close 2.2899999618530273 (2026-12-10)

## Key Assumptions
- `distribution_yield` = 0.0742 (Cat A) — Trailing yield from the fundamentals block, filing 37426, 2026-08-27: simple annualised DPU (4.25c quarterly x 4 = 17c) over the 2026-12-10 close of AUD 2.29. This is approximate because it annualises one quarter.
- `dpu_growth` = 0.02 (Cat C) — Forward DPU growth assumption of 2% a year. It rests on contractual and CPI-linked rent reviews on a portfolio with 99.9% occupancy and 5.9-year WALE (fundamentals block, filing 37426, 2026-08-27), less some drag from higher funding costs on the unhedged 10% of debt. Sensitivity is covered in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The price of 2.29 is about 22% below the NTA per security of AUD 2.92 at 2026-06-30 (fundamentals block, filing 37426). I give no credit for the discount closing because the catalyst and timing are uncertain. Upside from narrowing is shown in the bull case.
- `expected_return_build` = 0.094 (Cat B) — E(R) = yield 7.42% + growth 2.0% + multiple change 0.0%, rounded to 9.4%. The yield is Category A and the other two components are Category C.
- `leverage` = 0.324 (Cat A) — Gearing of 32.4% at 2026-06-30, fundamentals block, filing 37426, 2026-08-27. This is below the 40% house convention and inside the issuer's own 30-40% target range. Weighted average debt maturity is 3.8 years and 90% of debt is hedged.
- `nav_per_unit` = 2.92 (Cat A) — Net tangible assets per security of AUD 2.92 at 2026-06-30, fundamentals block, filing 37426, 2026-08-27.
- `risk_free_rate` = 0.0426 (Cat A) — Live 3-month T-bill (DTB3) of 4.26% on 2026-12-09 from get_tbill_rate.
- `expected_market_return` = -0.0424 (Cat B) — Trailing 5.18-year annualised log return of IASP.L from calculate_benchmark_return, using a 1260-day lookback. It is a GBP-denominated series, so it includes currency effects. A negative trailing return makes CAPM alpha mechanically large.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `tenant_concentration` = high (Cat C) — My understanding is that WPR's income is heavily concentrated in one fuel-retail tenant, Viva Energy, with many single-site assets. This is not in the fundamentals block or any tool output I retrieved. The gate treats it as a qualitative judgement and the exact share should be verified.

## Key Risks
- Tenant and asset concentration: reliance on one dominant fuel-retail tenant and single-purpose sites, with energy-transition risk to long-term fuel demand and re-leasing
- Rate and refinancing risk: higher-for-longer Australian rates could widen cap rates and raise funding costs when debt matures, given 3.8-year weighted maturity and 10% of debt unhedged
- Distribution coverage could not be measured because the filing gives no FFO figure beside the DPU, so the sustainability of the 17c annualised distribution is unverified; the yield also annualises a single quarter
- Benchmark and currency noise: IASP.L is GBP-denominated, so beta (0.50, correlation 0.34) and the CAPM alpha are noisy, and a negative 5-year benchmark return inflates alpha
- The NTA discount of about 22% may persist or reflect valuation risk in appraised property values, so the assumed zero multiple change could prove optimistic

## Invalidation Condition
Exit if gearing rises above the 40% house convention or the issuer's 30-40% target range without a credible reduction plan, or if occupancy falls materially below about 97% or WALE falls well below 5 years. Exit also if the dominant fuel tenant shows credit stress or non-renewal, if reported FFO shows the distribution is not covered by recurring earnings for two consecutive periods, or if the DPU is cut.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
