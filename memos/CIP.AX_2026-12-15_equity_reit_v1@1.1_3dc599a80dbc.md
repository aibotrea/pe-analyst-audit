# Specialist Memo — CIP.AX

**Memo ID**: `CIP.AX_2026-12-15_equity_reit_v1@1.1_3dc599a80dbc`
**Ticker**: CIP.AX (Centuria Industrial REIT)
**Market**: Australia
**Sector**: Industrial
**As of**: 2026-12-15
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
CIP is a pure-play Australian industrial REIT with a 5.75% trailing yield, 95.2% occupancy and a 7.0-year WALE by income. FY26 FFO of 18.2 cpu covers the 16.8 cpu DPU 1.08x, with no non-recurring component. Beta of 0.56 against VAP.AX, together with 76% PGain from the OU Monte Carlo and a trading discount of about 27% to NTA, supports above-average conviction. The base case underwrites no re-rating, so the discount is upside rather than a requirement. Alpha of 4.5% is a supporting input only; Rm of 3.3% is below Rf, which flatters CAPM alpha.

## Quantitative Chain

- E(R): 0.0825
- Std dev: 0.1151
- P-gain: 0.7618
- CAPM alpha: 0.0451
- Beta: 0.5622
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0333 (trailing 5-year total return)
- CAPM required return: 0.0374 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0600
  - Higher-for-longer rates and a stagflation-type shock push cap rates out by 50bp or more, which cuts NAV. Interest cover falls below 2.2x as the 46% unhedged debt reprices, gearing rises above 38%, and DPU growth stalls at 0%. Occupancy drops to about 92% and the unit price discount to NTA widens.
- **base**: E(R)=0.0825
  - Central case as built in the chain: 5.75% yield, 2.5% DPU growth, no change in the multiple, occupancy near 95% and WALE around 7 years, cap rates flat.
- **bull**: E(R)=0.1900
  - Rate cuts compress cap rates and the discount to the 4.01 NTA narrows by about 8 to 10 percentage points. Rental growth lifts DPU growth to about 4%, and gearing returns to about 33% or below.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 34.9% at 2026-06-30 (gross), test below 40% (house convention); filing 36586
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 36586
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 36586 filed 2026-08-11 (extraction 298, bl179-v4.1)
- leverage 34.9% (gross) at 2026-06-30; limit 40% (house convention), interest cover 2.4 times
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 16.8 (full_year to 2026-06-30)
- trailing yield 5.75% on close 2.9200000762939453 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0575 (Cat A) — Trailing yield from fundamentals block, filing 36586, 2026-08-11: FY26 DPU 16.8 cpu annualised over the 2026-12-14 close of AUD 2.92.
- `dpu_growth` = 0.025 (Cat C) — Forward distribution growth assumption of 2.5%. FY26 DPU rose from 16.3 to 16.8 cpu (about 3%) and FFO per unit rose from 17.5 to 18.2 cpu (fundamentals block, filing 36586). A haircut is applied because interest cover is 2.4x and only 54% of debt is hedged. Sensitivity is covered in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The 2.92 close is about 27% below the NTA per unit of 4.01 (fundamentals block, filing 36586, 2026-06-30). Closing that discount is upside only and is not underwritten in the base case.
- `expected_return_build` = 0.0825 (Cat B) — E(R) = 5.75% yield + 2.5% growth + 0% multiple change = 8.25%.
- `leverage` = 0.349 (Cat A) — Gearing of 34.9% at 2026-06-30 (up from 33.2%), from the fundamentals block, filing 36586, 2026-08-11. Interest cover is 2.4x, weighted average debt expiry 3.6 years and hedged debt 54%.
- `distribution_coverage` = 1.083 (Cat A) — FFO per unit divided by DPU is 1.083x, and 0% of the distribution is paid from non-recurring sources (fundamentals block, filing 36586, 2026-08-11).
- `portfolio_quality` = 0.952 (Cat A) — Occupancy by income is 95.2% and WALE by income is 7.0 years at 2026-06-30 (fundamentals block, filing 36586, 2026-08-11).
- `risk_free_rate` = 0.0426 (Cat A) — get_tbill_rate DTB3 is 4.26% on 2026-12-11. This is a US 3-month T-bill, used as the platform's standard Rf for an AUD asset, so the currency basis is mismatched.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 261 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Interest cover of 2.4x is thin and only 54% of debt is hedged. Refinancing or repricing at higher rates would cut FFO and DPU, and weighted average debt expiry is 3.6 years.
- Gearing rose from 33.2% to 34.9%, against a 40% house convention that is not a regulatory limit. A cap rate expansion or valuation write-down would reduce headroom.
- Rm of 3.3% is below Rf of 4.26%, so CAPM required return is below the risk-free rate and alpha is flattered. Rf is a US T-bill used for an AUD asset. Beta of 0.56 rests on a correlation of 0.61 and carries estimation noise.
- Industrial and logistics valuations are sensitive to cap rates. The 27% discount to NTA suggests the market doubts the stated NAV, and the discount may persist or widen.
- Sponsor, asset and management gates were scored from general knowledge of Centuria Capital and the fundamentals block. No filing text on top-3 asset concentration, tenant credit or fee structure was reviewed, which limits confidence in those three gates.

## Invalidation Condition
Exit if interest cover falls below 2.0x or gearing rises above 40% without a credible deleveraging plan. Exit if FFO per unit no longer covers DPU (coverage below 1.0x) for two consecutive reporting periods, or if occupancy by income drops below 92% with WALE falling under 6 years. Any of these would break the stable-income thesis.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
