# Specialist Memo — SCG.AX

**Memo ID**: `SCG.AX_2026-12-20_equity_reit_v1@1.1_6859ad416f78`
**Ticker**: SCG.AX (Scentre Group)
**Market**: Australia
**Sector**: Retail
**As of**: 2026-12-20
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
Scentre Group owns a portfolio of flagship Westfield centres in Australia and New Zealand, with 99.8% occupancy. The trailing yield is 5.18%, and FFO covers the distribution 1.27x with none of it paid from non-recurring sources. Gearing of 35.5% is under the 40% house convention, interest cover is 3.6x, 95% of debt is hedged and debt maturity is 4.4 years. Units trade about 4-5% below NTA. The OU Monte Carlo gives a 12-month PGain of 70% on a 7.1% simulated return. Beta against VAP.AX is 0.64. Rm of 3.66% is below Rf of 4.29%, so alpha of 3.3% is flattered and is only a supporting input; conviction rests on yield, coverage and balance-sheet strength.

## Quantitative Chain

- E(R): 0.0720
- Std dev: 0.1342
- P-gain: 0.7027
- CAPM alpha: 0.0331
- Beta: 0.6387
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0366 (trailing 5-year total return)
- CAPM required return: 0.0389 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Higher-for-longer rates and a slowdown in consumer spending. Cap rates widen by about 50bps, which cuts NTA and the unit price by around 8-10%. FFO growth is 0% and refinancing is at a higher cost of debt than the current 5.4%. Occupancy slips below 98%.
- **base**: E(R)=0.0720
  - Central case as built in the chain: yield 5.18%, DPU/FFO growth about 2%, no multiple change, occupancy stable near 99.8%, gearing at or below 36%.
- **bull**: E(R)=0.1700
  - Rate cuts compress cap rates by 25bps. The unit price discount to NTA closes, and FFO growth is about 3.5% on strong specialty rent reversions and development income.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 35.5% at 2026-06-30 (other), test below 40% (house convention); filing 37337; the text read does not define the ratio
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 37337
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 37337 filed 2026-08-25 (extraction 273, bl179-v4.1)
- leverage 35.5% (other) at 2026-06-30; limit 40% (house convention), interest cover 3.6 times
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 9.215 cents (half_year to 2026-06-30)
- trailing yield 5.18% on close 3.559999942779541 (2026-12-18)

## Key Assumptions
- `distribution_yield` = 0.0518 (Cat A) — Trailing yield from the fundamentals block, filing 37337, 2026-08-25: half-year DPU of 9.215c annualised to 18.43c, divided by the 3.56 close on 2026-12-18.
- `dpu_growth` = 0.02 (Cat C) — Assumed FFO and DPU growth of about 2% a year. This rests on 99.8% occupancy, contractual rent escalators and FFO cover of 1.27x the DPU. It is not a consensus figure. Scenario analysis tests it at 0% in the bear case and 3.5% in the bull case.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The 3.56 close sits about 4-5% below NTA of $3.71 and economic NTA of $3.74 (fundamentals block, filing 37337, 2026-08-25). Any narrowing of that discount is treated as upside, and no cap-rate move is assumed.
- `expected_return_build` = 0.072 (Cat B) — E(R) is the sum of yield 5.18%, growth 2.0% and multiple change 0%, about 7.2%. It is a derived estimate that depends on the Category C growth and multiple inputs.
- `leverage` = 0.355 (Cat A) — Gearing of 35.5% at 2026-06-30, which includes equity treatment of subordinated notes (fundamentals block, filing 37337, 2026-08-25). The platform's borrowings / total assets check gives 35.8%. The limit is a house convention of 40%, not a regulatory limit. Interest cover is 3.6x, weighted debt maturity 4.4 years, 95% hedged, and cost of debt 5.4%.
- `distribution_coverage_ratio` = 1.273 (Cat A) — FFO per unit (11.73c) divided by DPU, per the fundamentals block, filing 37337, 2026-08-25. 0% of the distribution is paid from non-recurring sources.
- `occupancy` = 0.998 (Cat A) — Portfolio occupancy of 99.8% at 2026-06-30, fundamentals block, filing 37337, 2026-08-25.
- `risk_free_rate` = 0.0429 (Cat A) — Latest 3-month T-bill (DTB3) of 4.29% on 2026-12-17 from get_tbill_rate. It is a US rate used as the platform's Rf for an AUD-denominated name.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Higher-for-longer rates could widen cap rates and hurt NTA and the unit price. Cost of debt is 5.4%, and refinancing could add pressure to FFO growth.
- Retail and consumer-spending risk, including online substitution and tenant failures. Occupancy of 99.8% leaves little room to improve, and the portfolio is concentrated in flagship Australian and New Zealand malls.
- Beta (0.64, correlation 0.59) is estimated over one year, so it carries estimation noise. Rm (3.66%) is below Rf (4.29%), which flatters CAPM alpha. Rf is a US T-bill rate applied to an AUD asset, which leaves a currency-basis mismatch.
- The 12-month volatility of 19.7% is high relative to the 5.2% yield, and the Monte Carlo PGain is only about 70%. The 2% growth and zero multiple change are Category C assumptions.

## Invalidation Condition
Exit if gearing rises above 40% (it is 35.5% now) or interest cover falls below 2.5x (it is 3.6x now). Also exit if FFO cover of the distribution falls below 1.0x, or if more than 10% of the distribution is paid from non-recurring sources for two consecutive periods. Exit as well if occupancy falls below 97% for two consecutive reporting periods, or if valuations are written down enough to push NTA well below $3.50 per security.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
