# Specialist Memo — BWP.AX

**Memo ID**: `BWP.AX_2026-12-16_equity_reit_v1@1.1_a9f18c8bdc2d`
**Ticker**: BWP.AX (BWP Trust)
**Market**: Australia
**Sector**: Retail/Large-format (Bunnings warehouse net lease)
**As of**: 2026-12-16
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
BWP is an Australian net-lease REIT with a long-WALE portfolio (7.3 years) of large-format Bunnings warehouses. The sponsor and main tenant is the Wesfarmers group, which gives strong tenant credit. A 5.05% trailing yield, about 2.5% growth from rent reviews and a roughly 6.6% discount to NTA give a 7.55% expected return. The OU Monte Carlo gives a PGain of about 77% and a modest CAPM alpha. Beta against VAP.AX is low at 0.42, though the correlation is only 0.50, so the estimate is noisy. Conviction is above average, but the case is a yield-plus-inflation-linked-growth one. The 3.14% Rm is below Rf, so alpha should not be read as the reason to own the name.

## Quantitative Chain

- E(R): 0.0755
- Std dev: 0.1027
- P-gain: 0.7676
- CAPM alpha: 0.0374
- Beta: 0.4163
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0314 (trailing 5-year total return)
- CAPM required return: 0.0381 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0600
  - Australian bond yields rise or a stagflation shock hits, and cap rates widen by about 50bps, so NTA falls and the price de-rates by about 10%. DPU growth slows to 1% as rent reviews lag. Wesfarmers/Bunnings-related tenant or lease-renewal concerns add pressure. The 5% yield only partly offsets the capital loss.
- **base**: E(R)=0.0755
  - Central case as built in the chain: 5.05% yield, 2.5% DPU growth from rent reviews, no change in the price-to-NTA discount, WALE stable at around 7 years, FFO covering the distribution.
- **bull**: E(R)=0.1700
  - Falling Australian rates tighten cap rates and the roughly 6.6% discount to NTA closes. Valuation uplifts and development or acquisition activity add to growth, so DPU growth reaches about 4%, in line with FY26's 4.1% rise.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
  - scored in code: not measurable: no leverage ratio found
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.6% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 36527
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 36527 filed 2026-08-19 (extraction 286, bl179-v4.1)
- distribution not paid from recurring earnings: 0.62% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 19.41 cents (full_year to 2026-06-30)
- trailing yield 5.05% on close 3.8399999141693115 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0505 (Cat A) — Trailing yield from the fundamentals block, filing 36527, 2026-08-19: FY26 DPU of 19.41 cents divided by the 3.84 AUD close on 2026-12-14.
- `dpu_growth_12m` = 0.025 (Cat B) — Forward DPU/NAV growth estimate. FY26 FFO per security rose 2.1% and DPU rose 4.1% (fundamentals block, filing 36527, 2026-08-19). I assume 2.5%, close to FFO growth, because rent reviews on long Bunnings leases drive growth and I do not extrapolate the 4.1% DPU rise.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. NTA per security is 4.11 at 2026-06-30 (fundamentals block, filing 36527), so the 3.84 close is about 6.6% below NTA. I take no credit for closing the discount. A 2026-12-15 valuation update announcement exists, but I did not read its body. Sensitivity is covered in the bear and bull cases.
- `expected_return_build` = 0.0755 (Cat B) — E(R) = 5.05% yield + 2.5% growth + 0% multiple change = 7.55%.
- `risk_free_rate` = 0.0428 (Cat A) — FRED DTB3 3-month T-bill rate of 4.28% on 2026-12-15, via get_tbill_rate. It is a USD rate used as the platform risk-free rate for an AUD asset.
- `wale` = 7.3 (Cat A) — Portfolio WALE of 7.3 years at 2026-06-30, fundamentals block, filing 36527, 2026-08-19.
- `nav_per_unit` = 4.11 (Cat A) — Net tangible assets per security of 4.11 AUD at 2026-06-30, fundamentals block, filing 36527, 2026-08-19.
- `ffo_coverage` = 0.994 (Cat A) — FFO per unit divided by DPU is 0.994x, so 0.6% of the distribution is not paid from recurring earnings. FFO per security was 19.29 cents against DPU of 19.41 cents (fundamentals block, filing 36527, 2026-08-19).
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 260 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Rm of 3.14% is below Rf of 4.28%, so the CAPM required return is below the risk-free rate and alpha is flattered. Alpha is a supporting input only. Beta of 0.42 rests on a correlation of 0.50, so it carries estimation noise.
- Higher Australian bond yields could widen cap rates and compress valuations. The yield spread to the 4.28% T-bill is thin: expected return is about 3.3 percentage points above Rf with 15% volatility.
- Tenant and sponsor concentration in Bunnings/Wesfarmers, and renewal risk on specific leases. The 2026-12-15 valuation-update announcement on the Geraldton Bunnings sale was not read in detail and may signal asset recycling at a price different from book value.
- The leverage gate is scored 'info' because the filing states no leverage ratio, so the 40% house-convention test could not be checked. Distribution coverage is thin: FFO covers DPU 0.994x, leaving little retained cash.
- The H1 FY27 results briefing is imminent and could change the DPU, valuation or gearing picture. The 12-month forward growth and multiple assumptions are Category B/C estimates.

## Invalidation Condition
Exit if FFO per unit covers less than 90% of the distribution for two consecutive reporting periods, or if reported gearing rises above the 40% house convention without a credible deleveraging plan. Also exit on a material portfolio revaluation decline (more than about 5% of NTA) with cap-rate widening, or on lease non-renewals or sponsor/tenant changes that cut WALE well below 6 years.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
