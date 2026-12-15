# Specialist Memo — CQE.AX

**Memo ID**: `CQE.AX_2026-12-15_equity_reit_v1@1.1_7f8c966062e9`
**Ticker**: CQE.AX (Charter Hall Social Infrastructure REIT)
**Market**: Australia
**Sector**: Social Infrastructure (Early Learning, Government-leased)
**As of**: 2026-12-15
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
CQE.AX offers long-lease social infrastructure exposure (WALE 11.4 years, occupancy 99.7%) at a 6.34% trailing yield that is fully covered by recurring earnings (FFO/DPU 1.018x). The units trade at a wide discount to the 30 June 2026 NTA of $3.93 per unit, which provides valuation support but is not assumed to close in the base case. Beta of 0.69 against VAP.AX and positive CAPM alpha of 4.7% are supporting inputs only. Rm of 3.3% is below the risk-free rate of 4.28%, which flatters alpha. Annualised volatility of 24.6% limits PGain to 69% and conviction to moderate.

## Quantitative Chain

- E(R): 0.0830
- Std dev: 0.1669
- P-gain: 0.6889
- CAPM alpha: 0.0468
- Beta: 0.6907
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0333 (trailing 5-year total return)
- CAPM required return: 0.0362 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Cap rates widen about 50bps on a higher-for-longer rate or stagflation path, NTA is marked down, and the discount to NTA widens. Divestment of the held-for-sale early learning centres slips or is done below book value. DPU growth is flat and the refinancing cost on the 27% unhedged debt rises. Valuation losses push gearing toward the 40% ceiling.
- **base**: E(R)=0.0830
  - Central case as built in the chain: 6.34% yield, 2.0% growth from indexation and fixed escalators, no change in the multiple, occupancy near 99.7%, gearing within the 30-40% target.
- **bull**: E(R)=0.2200
  - Rate cuts compress cap rates, and part of the roughly 32% discount to NTA of $3.93 closes. DPU growth is about 4-5% from accretive recycling and rent reviews, with 100% coverage maintained.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
  - scored in code: not measurable: only a pro forma ratio is stated
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: issuer_earnings)), pass up to 10%, flag up to 25%; filing 36772
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 36772 filed 2026-08-04 (extraction 302, bl179-v4.1)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: issuer_earnings))
- DPU 17.0 cpu (full_year to 2026-06-30)
- trailing yield 6.34% on close 2.680000066757202 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0634 (Cat A) — Trailing yield from the fundamentals block, filing 36772, 2026-08-04: FY26 DPU of 17.0 cpu over the 2.68 AUD close on 2026-12-14.
- `dpu_growth_12m` = 0.02 (Cat C) — Forward distribution and price growth assumption of 2.0%. FY26 DPU growth was 11.8%, but this is assumed to slow to roughly rent indexation and fixed escalators, given WALE of 11.4 years and occupancy of 99.7% (fundamentals block, filing 36772, 2026-08-04). Tested in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The units trade at a large discount to NTA of $3.93 per unit (30 June 2026), but closing that gap is not in the base case. Re-rating is only in the bull case.
- `expected_return` = 0.083 (Cat B) — E(R) = yield 6.34% + growth 2.0% + multiple change 0.0%, rounded to 8.3%.
- `leverage_pro_forma` = 0.337 (Cat A) — Fundamentals block, filing 36772, 2026-08-04: the issuer states only a pro forma gearing figure, after the divestment of 5 early learning centres held for sale. Target range 30-40%. The 40% test is a house convention, not a regulatory limit. Gate is info because no reported (non-pro-forma) ratio is stated.
- `ffo_coverage` = 1.018 (Cat A) — Fundamentals block, filing 36772, 2026-08-04: operating earnings 17.3 cpu against DPU 17.0 cpu (FFO/DPU 1.018x); 0.0% of the distribution is not paid from recurring earnings.
- `nta_per_unit` = 3.93 (Cat A) — Fundamentals block, filing 36772, 2026-08-04: net tangible assets per unit at 2026-06-30.
- `debt_profile` = WADM 3.8 years; 73% hedged across FY27 (Cat A) — Fundamentals block, filing 36772, 2026-08-04.
- `risk_free_rate` = 0.0428 (Cat A) — get_tbill_rate DTB3 on 2026-12-14. This is the US 3-month T-bill, used per platform methodology although the asset is AUD-denominated.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 261 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Cap rate expansion and NTA write-downs if rates stay high. Rm of 3.3% is below Rf of 4.28%, so CAPM alpha is flattered and should not be read as a reason to own the name.
- Leverage is stated only on a pro forma basis (33.7%, after the divestment of 5 early learning centres held for sale). Any delay or discount on the sale would raise gearing toward the 40% house limit, and the gate is info for that reason. 27% of debt is unhedged for FY27 and weighted average debt maturity is 3.8 years.
- Tenant and sector concentration in early learning centres and government-linked leases, with exposure to childcare policy and operator credit. Occupancy of 99.7% and WALE of 11.4 years are the latest filed figures at 30 June 2026, now about 5.5 months old.
- Beta against VAP.AX rests on a correlation of only 0.52, so estimation noise is high. Rf is the US T-bill and Rm is the AUD ETF return, which mixes currency bases.
- Forward growth of 2.0% is a Category C assumption. FY26 DPU growth of 11.8% is unlikely to repeat, and the 12-month return forecast has wide dispersion (simulated std dev of 16.7%).

## Invalidation Condition
Exit if reported gearing, not pro forma, rises above 40% or the held-for-sale centres are sold materially below book value, or if FFO per unit falls below DPU so more than 10% of the distribution is no longer covered by recurring earnings for two consecutive reporting periods. Also exit if occupancy drops below 97% or a major tenant defaults.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
