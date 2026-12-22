# Specialist Memo — GOZ.AX

**Memo ID**: `GOZ.AX_2026-12-22_equity_reit_v1@1.1_28aff6de960f`
**Ticker**: GOZ.AX (Growthpoint Properties Australia)
**Market**: Australia
**Sector**: Office/Industrial
**As of**: 2026-12-22
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
GOZ offers an 8.4% trailing yield on a flat 18.4 cps distribution. FFO covers it 1.28 times and the price is about 28% below NAV per unit. Operating metrics are solid, with 96% occupancy and a 6.1-year WALE. The case is held back by gearing of 41.6%, above the 40% house convention, and by an ongoing capital management review. The OU Monte Carlo gives a PGain of about 75%, and the conviction is reduced one step for leverage to a moderate score.

## Quantitative Chain

- E(R): 0.0940
- Std dev: 0.1369
- P-gain: 0.7524
- CAPM alpha: 0.0564
- Beta: 0.6051
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0340 (trailing 5-year total return)
- CAPM required return: 0.0376 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Higher-for-longer rates or stagflation push office cap rates out by 25-50bps and widen the NAV discount. The capital management review leads to equity raising or a distribution cut. Gearing stays above 41% if asset sales slip. FFO falls to the bottom of or below the 22.6 cps guidance.
- **base**: E(R)=0.0940
  - Central case as built: 8.4% yield, flat DPU at 18.4 cps, 1% re-rating. Occupancy stays near 96% and the Perth Airport sale proceeds repay debt.
- **bull**: E(R)=0.2000
  - Gearing falls to about 37% after the asset sale and the capital management review is resolved without dilution. Rate cuts compress cap rates and the NAV discount narrows to about 15%. DPU is stable and convenience retail acquisitions add to FFO.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=fail [override_applied=-1]
  - scored in code: 41.6% at 2026-06-30 (other), test below 40% (house convention); filing 37053; the text read does not define the ratio
  - override reason: Gearing of 41.6% is above the 40% house convention, which is not a regulatory limit. It is up from 39.7% but inside the issuer's 35-45% target range. The contracted AUD 267.7m sale should cut gearing by about 4%, but the capital management review and the headroom to 45% justify a one-step reduction.
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 37053
  - override reason: FFO covers the distribution 1.28 times and none of it is paid from non-recurring sources, so no override is applied.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 37053 filed 2026-08-17 (extraction 291, bl179-v4.1)
- leverage 41.6% (other) at 2026-06-30; limit 40% (house convention)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 18.4 cps (full_year to 2026-06-30)
- trailing yield 8.40% on close 2.190000057220459 (2026-12-22)

## Key Assumptions
- `distribution_yield` = 0.084 (Cat A) — Trailing yield from the fundamentals block, filing 37053, 2026-08-17: FY26 DPU of 18.4 cps over the 2026-12-22 close of AUD 2.19. The 1H27 distribution of 9.2 cps announced 2026-12-22 is consistent with this run-rate.
- `dpu_growth` = 0.0 (Cat C) — FY27 distribution guidance is 18.4 cps, the same as FY26 (fundamentals block, filing 37053, 2026-08-17). FFO guidance of 22.6-23.5 cps is flat to slightly down on FY26's 23.5 cps. Growth is assumed to be zero. Sensitivity: plus or minus 2% changes E(R) by the same amount.
- `multiple_change` = 0.01 (Cat C) — The price of AUD 2.19 is about 28% below NAV per unit of AUD 3.05 (fundamentals block, filing 37053, 2026-08-17). I assume only 1% re-rating over 12 months. Debt reduction from the contracted AUD 267.7m sale could support this, but the capital management review and the office cap rate (7.14% weighted average) limit it.
- `expected_return_build` = 0.094 (Cat B) — E(R) = 8.4% yield + 0% growth + 1% multiple change = 9.4%. Category B because it is derived from the components above.
- `gearing` = 0.416 (Cat A) — Fundamentals block, filing 37053, 2026-08-17: gearing of 41.6% at 2026-06-30, up from 39.7%. The issuer's target range is 35-45%. The ratio is not defined in the text read.
- `ffo_coverage` = 1.277 (Cat A) — Fundamentals block, filing 37053, 2026-08-17: FFO of 23.5 cps against DPU of 18.4 cps. The payout ratio is 78.2% against a 75-85% target range, and 0% of the distribution is paid from non-recurring sources.
- `occupancy_wale` = 96% / 6.1 yrs (Cat A) — Fundamentals block, filing 37053, 2026-08-17: directly held portfolio occupancy of 96% and WALE of 6.1 years at 2026-06-30.
- `risk_free_rate` = 0.043 (Cat A) — get_tbill_rate failed with a FRED error. The latest stored DTB3 value, 4.30% on 2026-12-18, was used instead (get_stored_macro).
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Gearing of 41.6% exceeds the 40% house convention. A delay or failure in the AUD 267.7m Perth Airport sale, or further valuation falls, could push it towards the top of the 35-45% target range.
- The Board's capital management review (update due with 1H27 results in February 2027) and the suspended distribution reinvestment plan could mean dilutive equity, a lower payout or other changes to the distribution.
- Office exposure with a 7.14% weighted cap rate faces valuation risk if rates stay high. Australian policy rate is 4.85% and the US 3-month T-bill is 4.30%, against a yield of 8.4%.
- Beta of 0.61 and correlation of 0.55 with VAP.AX mean the estimate is noisy. Rm of 3.4% is below Rf of 4.3%, so the CAPM required return is below the risk-free rate and alpha is flattered. It should not be read as a reason to own the name.
- Rf came from stored DTB3 data because the live T-bill call failed. FFO guidance of 22.6-23.5 cps leaves little room for growth.

## Invalidation Condition
Exit if gearing stays above 43% after the Perth Airport sale settles, or the 1H27 results in February 2027 show a capital management outcome that includes a distribution cut or a dilutive equity raise. Also exit if FFO per security falls below the 18.4 cps distribution cover threshold of about 21 cps, or if directly held occupancy drops below 92%.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
