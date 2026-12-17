# Specialist Memo — DXI.AX

**Memo ID**: `DXI.AX_2026-12-17_equity_reit_v1@1.1_34830bca8934`
**Ticker**: DXI.AX (Dexus Industria REIT)
**Market**: Australia
**Sector**: Industrial/Office
**As of**: 2026-12-17
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
DXI.AX offers a 6.38% trailing yield, with FY26 DPU of 16.6c covered 1.06x by FFO and none of it from non-recurring sources. The portfolio shows 98.8% occupancy, a 5.2-year WALE and look-through gearing of 31.2%. The units trade about 24% below NTA of AUD 3.42, which offers a valuation cushion, though the base case assumes no re-rating. Beta of 0.47 against VAP.AX implies low market sensitivity, and the OU Monte Carlo gives a PGain of 75% with a 7.8% simulated return. Conviction is 4 (above average), with no gate overrides.

## Quantitative Chain

- E(R): 0.0790
- Std dev: 0.1151
- P-gain: 0.7522
- CAPM alpha: 0.0411
- Beta: 0.4671
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0323 (trailing 5-year total return)
- CAPM required return: 0.0379 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0600
  - Cap rates widen by 50bps in a higher-for-longer or stagflation setting, and refinancing costs rise on the 3.6-year debt maturity. FFO cover falls below 1.0x, occupancy falls to about 95%, and the yield is partly offset by NTA marks down.
- **base**: E(R)=0.0790
  - Central case as built in the chain: 6.38% yield, 1.5% growth, no multiple change. Occupancy stays near 98%, gearing stays within 30-40%, and the DPU is maintained at about 16.6c.
- **bull**: E(R)=0.1900
  - Half of the roughly 24% discount to NTA closes as rate cuts help sentiment. Rental growth lifts FFO and DPU by about 3-4%, and occupancy stays near 99%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 31.2% at 2026-06-30 (look_through), test below 40% (house convention); filing 36824
- `sponsor_quality` — status=info
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 36824
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=info

## Fundamentals block
- filing 36824 filed 2026-08-12 (extraction 297, bl179-v4.1)
- leverage 31.2% (look_through) at 2026-06-30; limit 40% (house convention)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 16.6 cents (full_year to 2026-06-30)
- trailing yield 6.38% on close 2.5999999046325684 (2026-12-17)

## Key Assumptions
- `distribution_yield` = 0.0638 (Cat A) — Trailing yield from the fundamentals block, filing 36824, 2026-08-12: FY26 DPU of 16.6 cents annualised over the 2026-12-17 close of AUD 2.60.
- `dpu_growth` = 0.015 (Cat C) — Assumed 12-month growth in value and distributions. FFO of 17.6c already covers the 16.6c DPU 1.06 times, so growth is limited to modest rental reversion, with occupancy at 98.8%. Sensitivity is shown in the scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The price of AUD 2.60 is about 24% below NTA of AUD 3.42 (fundamentals block, filing 36824, 2026-08-12), but I assume no discount closure over 12 months.
- `expected_return` = 0.079 (Cat B) — E(R) = 6.38% yield + 1.5% growth + 0% multiple change, rounded to 7.9%.
- `leverage` = 0.312 (Cat A) — Look-through gearing of 31.2% at 2026-06-30, from the fundamentals block, filing 36824, 2026-08-12. The issuer's target range is 30-40%. The 40% limit is a house convention, not a regulatory limit.
- `ffo_coverage` = 1.06 (Cat A) — FFO per security of 17.6c divided by DPU of 16.6c, from the fundamentals block, filing 36824, 2026-08-12. 0% of the distribution is paid from non-recurring sources.
- `portfolio_quality` = occupancy 98.8%, WALE 5.2 years, debt maturity 3.6 years (Cat A) — Fundamentals block, filing 36824, 2026-08-12, figures at 2026-06-30. Occupancy and WALE are by income.
- `risk_free_rate` = 0.0428 (Cat A) — get_tbill_rate DTB3 reading of 4.28% on 2026-12-16. This is a US T-bill rate applied to an AUD asset, so there is a currency mismatch.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Rate and cap-rate risk: higher-for-longer rates could widen cap rates and mark down NTA, and the yield spread over cash is small.
- FFO cover is thin at 1.06x, so a modest earnings shortfall or higher refinancing costs on the 3.6-year debt maturity could put the DPU at risk.
- Capital and valuation risk: the large discount to NTA may reflect market doubts about asset values or the sponsor. Sponsor quality and management alignment were not evidenced from the tools and are scored 'info'.
- Statistical caveats: beta rests on a correlation of 0.51 against VAP.AX, and Rm of 3.2% is below Rf of 4.28%, so CAPM required return is below the risk-free rate and alpha is flattered. It is a supporting input only. Rf is a US T-bill rate used for an AUD asset.
- Gearing could not be cross-checked because borrowings and total assets at the ratio date were not both extracted. The 40% limit is a house convention.

## Invalidation Condition
Exit if FFO per security falls below DPU for two consecutive reporting periods, or if look-through gearing rises above 40%. Also exit if occupancy falls below 95% or the WALE drops materially below 4 years, or if a DPU cut is announced that is not matched by a corresponding NTA recovery.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
