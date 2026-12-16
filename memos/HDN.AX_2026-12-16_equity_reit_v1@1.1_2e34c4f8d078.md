# Specialist Memo — HDN.AX

**Memo ID**: `HDN.AX_2026-12-16_equity_reit_v1@1.1_2e34c4f8d078`
**Ticker**: HDN.AX (HomeCo Daily Needs REIT)
**Market**: Australia
**Sector**: Retail/Daily Needs
**As of**: 2026-12-16
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
HDN offers Australian daily-needs retail exposure with 99% occupancy and a 6.94% trailing yield. FFO covers the distribution 1.05 times, and none of the FY26 distribution came from non-recurring sources. The units trade at about a 20% discount to the $1.56 NTA, and pro forma gearing of 35.7% sits inside the issuer's 30-40% target range. The OU Monte Carlo gives a 73% probability of a positive 12-month return, and beta is 0.56 against VAP.AX. That supports above-average conviction. CAPM alpha of 4.3% is only a supporting input, because the Rm of 3.1% is below the Rf of 4.28%, which lowers the CAPM required return and flatters alpha.

## Quantitative Chain

- E(R): 0.0790
- Std dev: 0.1283
- P-gain: 0.7295
- CAPM alpha: 0.0426
- Beta: 0.5596
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0314 (trailing 5-year total return)
- CAPM required return: 0.0364 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0700
  - Stagflation or rate-shock path. Australian rates stay high and cap rates widen by about 50bps, which cuts valuations. NTA falls and the discount to NTA widens. Occupancy slips below 97%. DPU is flat to down 3% as refinancing costs rise on the unhedged 25% of debt. Gearing moves toward the 40% convention.
- **base**: E(R)=0.0790
  - Central case as built in the chain: yield 6.94%, DPU growth about 1%, no change in the discount to NTA, occupancy near 99%, gearing about 36%.
- **bull**: E(R)=0.1900
  - Rate cuts and firmer valuations. Half of the 20% discount to NTA closes. DPU growth reaches 3% from rental reversion and accretive recycling. Occupancy holds at 99%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
  - scored in code: not measurable: only a pro forma ratio is stated
- `sponsor_quality` — status=info
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 37102
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=info

## Fundamentals block
- filing 37102 filed 2026-08-13 (extraction 294, bl179-v4.1)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 8.6 cents (full_year to 2026-06-30)
- trailing yield 6.93% on close 1.2400000095367432 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0694 (Cat A) — Fundamentals block, filing 37102, 2026-08-13: FY26 DPU of 8.6 cents annualised over the 1.24 AUD close on 2026-12-14.
- `dpu_growth` = 0.01 (Cat C) — Forward DPU growth of 1% a year. FY26 DPU rose 8.5 to 8.6 cents (about 1.2%), and FFO per unit rose 8.8 to 9.0 cents (fundamentals block, filing 37102). I assume a slightly lower rate, given 99% occupancy leaves little room for gains from leasing. Tested in the scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The units trade at about a 20% discount to NTA of $1.56 (fundamentals block, 2026-06-30), and I do not assume this closes within 12 months. Upside from closing it appears in the bull case only.
- `expected_return_build` = 0.079 (Cat B) — E(R) = yield 6.94% + growth 1.0% + multiple change 0% = about 7.9%. This is a derived estimate.
- `ffo_coverage` = 1.047 (Cat A) — Fundamentals block, filing 37102, 2026-08-13: FFO per unit of 9.0 cents against DPU of 8.6 cents. 0% of the distribution is paid from non-recurring sources.
- `gearing_pro_forma` = 0.357 (Cat A) — Fundamentals block, filing 37102, 2026-08-13: only a pro forma gearing ratio of 35.7% is stated. The issuer's target range is 30-40%. The 40% test is a house convention, not a regulatory limit.
- `occupancy` = 0.99 (Cat A) — Fundamentals block, filing 37102, at 2026-06-30. The issuer says occupancy has been maintained since IPO.
- `hedged_debt` = 0.75 (Cat A) — Fundamentals block, filing 37102: 75% of debt hedged at 2027-06-30, based on June 2026 drawn debt.
- `risk_free_rate` = 0.0428 (Cat A) — get_tbill_rate DTB3 on 2026-12-15. This is a US 3-month T-bill rate used as the platform's Rf for an AUD asset, so there is a currency mismatch.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 260 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Higher-for-longer rates or cap rate expansion would cut NTA and widen the discount, and a rate-shock or stagflation path is the main bear driver.
- Coverage is thin: FFO of 9.0 cents against DPU of 8.6 cents is 1.05 times. A small FFO shortfall would put part of the distribution outside recurring earnings.
- The leverage gate is 'info', not 'pass', because the filing states only a pro forma gearing figure of 35.7% and no reported ratio. About 25% of debt is unhedged at June 2027, so refinancing costs could rise.
- Occupancy of 99% leaves little room for improvement. Sponsor quality and management alignment were not tested against filing evidence, so those gates are 'info'.
- Beta of 0.56 rests on a correlation of 0.54 and carries estimation noise. Rm (3.1%) is below Rf (4.28%), so alpha is flattered. Rf is a US T-bill rate applied to an AUD asset.

## Invalidation Condition
Exit if FFO per unit falls below DPU for two consecutive reporting periods, so that more than 10% of the distribution is paid from non-recurring sources. Also exit if reported gearing exceeds 40%, or if portfolio occupancy falls below 96% (currently 99%). A material widening of the discount to NTA caused by cap rate expansion, or a sponsor retreat, would also invalidate the thesis.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
