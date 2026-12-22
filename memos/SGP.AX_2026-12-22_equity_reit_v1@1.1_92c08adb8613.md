# Specialist Memo — SGP.AX

**Memo ID**: `SGP.AX_2026-12-22_equity_reit_v1@1.1_92c08adb8613`
**Ticker**: SGP.AX (Stockland)
**Market**: Australia
**Sector**: Diversified (Residential, Retail, Logistics, Workplace)
**As of**: 2026-12-22
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Stockland is a diversified Australian property group with low gearing of 22.7%, inside its 20-30% target range. FY26 FFO of 36.9 cents covers the 25.2 cent distribution 1.46 times, so the trailing yield of 5.49% rests on recurring earnings. The expected return of about 7% is a yield plus modest growth, less a small drag as the 4.6% premium to NAV narrows. A beta of 0.84 against VAP.AX and a positive but modest CAPM alpha of 3.5% support the case. However, Rm of 3.4% is below Rf of 4.34%, so alpha is flattered and is not a reason to own the name. Annual volatility of about 30% limits the PGain to 63%, which supports only moderate conviction.

## Quantitative Chain

- E(R): 0.0700
- Std dev: 0.2063
- P-gain: 0.6310
- CAPM alpha: 0.0345
- Beta: 0.8369
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0340 (trailing 5-year total return)
- CAPM required return: 0.0355 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Higher-for-longer rates or a stagflation pathway: cap rates expand about 50bps and the premium to NAV turns into a discount (-6% multiple change). Residential settlements weaken, FFO growth is about 0%, and refinancing lifts the cost of debt above 5.3%.
- **base**: E(R)=0.0700
  - Central case as built in the chain: 5.49% yield, 2.5% distribution growth and a 1% multiple drag. Gearing stays inside the 20-30% target range and FFO cover stays near 1.4x.
- **bull**: E(R)=0.1700
  - Residential and logistics earnings beat guidance and FFO growth reaches about 4%. Rate cuts hold the multiple flat to slightly higher and the premium to NAV persists. Accretive capital recycling adds to returns.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 22.7% at 2026-06-30 (other), test below 40% (house convention); filing 37356; the text read does not define the ratio
- `sponsor_quality` — status=info
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 37356
- `asset_quality_concentration` — status=info
- `management_alignment` — status=pass

## Fundamentals block
- filing 37356 filed 2026-08-19 (extraction 284, bl179-v4.1)
- leverage 22.7% (other) at 2026-06-30; limit 40% (house convention)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 25.2 cents (full_year to 2026-06-30)
- trailing yield 5.49% on close 4.590000152587891 (2026-12-22)

## Key Assumptions
- `distribution_yield` = 0.0549 (Cat A) — Trailing yield from the fundamentals block, filing 37356, 2026-08-19: FY26 DPU of 25.2 cents over the 2026-12-22 close of AUD 4.59.
- `ffo_coverage` = 1.464 (Cat A) — Fundamentals block, filing 37356, 2026-08-19: FFO per security of 36.9 cents against DPU of 25.2 cents. The issuer reports a 69% payout ratio. None of the distribution is paid from non-recurring sources.
- `gearing` = 0.227 (Cat A) — Fundamentals block, filing 37356, 2026-08-19: gearing of 22.7% at 2026-06-30, inside the issuer's 20-30% target range and below the 40% house convention. The block could not cross-check the ratio against borrowings and total assets.
- `nav_per_unit` = 4.39 (Cat A) — Fundamentals block, filing 37356, 2026-06-30: Net Tangible Assets per security. The AUD 4.59 close is a premium of about 4.6%.
- `debt_profile` = 5.3y WADM; 65% hedged; 5.3% cost of debt (Cat A) — Fundamentals block, filing 37356, 2026-08-19, at 2026-06-30. The hedge ratio is the FY26 average and the cost of debt is the FY26 weighted average.
- `dpu_growth_12m` = 0.025 (Cat C) — Assumed distribution and FFO growth of 2.5%. FFO cover of 1.46x leaves room to grow the payout, offset by a 5.3% cost of debt that stays above the portfolio's running yield on refinancing. Tested in the bear and bull cases at about 0% and 4%.
- `multiple_change` = -0.01 (Cat C) — Assumed 1% drag from partial mean reversion of the roughly 4.6% premium to NAV. Sensitivity: flat in the bull case, -6% in the bear case.
- `expected_return_build` = 0.07 (Cat B) — E(R) = 5.49% yield + 2.5% growth - 1.0% multiple change, rounded to 7.0%. The yield is Category A and the other two components are Category C.
- `risk_free_rate` = 0.0434 (Cat A) — get_tbill_rate DTB3 on 2026-12-21 is 4.34%. This is the US 3-month T-bill and is used as the platform's risk-free rate for an AUD asset, so there is a currency mismatch.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Historical volatility of about 30% is high for a low-geared REIT. It produces a wide simulated return distribution (std dev about 20.6%) and a PGain of only 63%.
- Rm (3.4%) is below Rf (4.34%), so the CAPM required return sits below the risk-free rate and alpha is flattered. The correlation with VAP.AX is only 0.51, so the beta estimate is noisy. Rf is the US T-bill rather than an AUD rate.
- Residential and masterplanned communities earnings depend on housing demand, settlements and planning approvals, and are sensitive to rates and consumer confidence. FFO is exposed to these and is not a pure rental stream.
- The units trade at about a 4.6% premium to NAV per security, which leaves less valuation cushion if cap rates expand or sentiment turns.
- The weighted average cost of debt is 5.3% and only 65% of debt is hedged (FY26 average), so refinancing at higher rates would pressure FFO growth. The gearing ratio could not be cross-checked in the fundamentals block. Sponsor and asset concentration gates are scored info because no data on asset concentration, tenant credit or sponsorship was provided.

## Invalidation Condition
Exit if gearing moves above the 30% top of the target range toward the 40% house limit, or if FFO cover of the distribution falls below 1.0x so that the distribution is paid from capital or reserves. Also exit if the premium to NAV widens materially while FFO guidance is cut, or if residential settlements fall sharply for two consecutive half-years.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
