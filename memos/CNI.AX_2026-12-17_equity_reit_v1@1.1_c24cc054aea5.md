# Specialist Memo — CNI.AX

**Memo ID**: `CNI.AX_2026-12-17_equity_reit_v1@1.1_c24cc054aea5`
**Ticker**: CNI.AX (Centuria Capital Group)
**Market**: Australia
**Sector**: Diversified / Property fund manager
**As of**: 2026-12-17
**Framework**: equity_reit_v1@1.1
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
CNI trades at a 9.0% trailing distribution yield and about a 34% discount to its reported NAV of AUD 1.76. Operating earnings cover the distribution 1.3 times and balance sheet gearing is only 5.1%. The 12-month OU Monte Carlo gives an expected return of about 9.9%. That is offset by 38.8% historical volatility, which gives a PGain of only 64.6%. The CAPM alpha of 6.6% is a supporting input only. It rests on a 0.85 beta with a 0.40 correlation against VAP.AX, so it is noisy. Conviction is reduced one step to 2 (Low) because of the business-mix and earnings-quality uncertainty, the high and mostly floating debt cost, and the possibility that reported gearing excludes look-through debt.

## Quantitative Chain

- E(R): 0.1000
- Std dev: 0.2635
- P-gain: 0.6461
- CAPM alpha: 0.0661
- Beta: 0.8473
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0323 (trailing 5-year total return)
- CAPM required return: 0.0339 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.2500
  - Higher-for-longer rates and a risk-off market. With only 14% of debt fixed and a 7.8% cost of debt, earnings fall. Fund-management earnings weaken, cap rates widen by 25-50bps, and the NAV discount widens. Distributions are cut about 10-15% and the multiple de-rates. Stagflation risk sits in this case.
- **base**: E(R)=0.1000
  - Central case as built in the chain: 9.0% yield, 1% distribution growth, no change in the multiple. Operating earnings continue to cover the 10.4c distribution about 1.3 times.
- **bull**: E(R)=0.3500
  - Rate cuts and a recovery in transaction volumes lift funds-management earnings. Part of the ~34% discount to NAV closes (a re-rating of about 15-20%), and the distribution rises toward 11c.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 5.1% at 2026-06-30 (net), test below 40% (house convention); filing 36709
- `sponsor_quality` — status=info
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: issuer_earnings)), pass up to 10%, flag up to 25%; filing 36709
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info [override_applied=-1]

## Fundamentals block
- filing 36709 filed 2026-08-27 (extraction 268, bl179-v4.1)
- leverage 5.1% (net) at 2026-06-30; limit 40% (house convention)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: issuer_earnings))
- DPU 10.4 cents (full_year to 2026-06-30)
- trailing yield 9.00% on close 1.1549999713897705 (2026-12-17)

## Key Assumptions
- `distribution_yield` = 0.09 (Cat A) — Trailing yield from the fundamentals block, filing 36709, 2026-08-27: full-year FY26 DPU of 10.4 cents over the 2026-12-17 close of AUD 1.155.
- `dpu_growth_12m` = 0.01 (Cat C) — Assumed 1% growth in distributions. Operating earnings per security were 13.6c against a 10.4c DPU (fundamentals block, filing 36709, 2026-08-27), so there is room for retention. A 7.8% cost of debt with only 14% of debt fixed limits upside. Sensitivity is shown in the bear and bull cases.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. NAV per unit is AUD 1.76 (fundamentals block, filing 36709, 2026-06-30) against a price of 1.155, a discount of about 34%. That discount is not assumed to close within 12 months. Closing it is the bull-case driver.
- `expected_return_total` = 0.1 (Cat B) — E(R) = yield 9.0% (A) + growth 1.0% (C) + multiple change 0% (C) = 10.0%.
- `leverage` = 0.051 (Cat A) — Balance sheet gearing of 5.1% at 2026-06-30 (fundamentals block, filing 36709, 2026-08-27). The issuer defines it as operating borrowings less operating cash over adjusted operating total assets. The code could not check it against total assets and borrowings. It may exclude look-through debt in managed funds and co-investments.
- `debt_profile` = WADM 3.1y; 14% fixed; WACD 7.8% (Cat A) — Fundamentals block, filing 36709, 2026-08-27, at 2026-06-30.
- `distribution_coverage_ratio` = 1.308 (Cat A) — Operating earnings (FFO) per unit divided by DPU is 1.308 times, with 0% of the distribution not paid from recurring earnings (fundamentals block, filing 36709, 2026-08-27). The issuer's own earnings measure is used.
- `risk_free_rate` = 0.0428 (Cat A) — 3-month T-bill (DTB3) at 2026-12-16.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Earnings and the share price are sensitive to funds-management and transaction cycles. The 38.8% volatility is far above that of a typical REIT, and PGain is only about 65%.
- Debt cost is high at 7.8% and only 14% of debt is fixed. Further rate pressure would reduce earnings and the room to cover the distribution.
- Reported gearing of 5.1% is the issuer's operating measure, and the code could not check it against total assets. It may understate look-through leverage in managed funds and co-investments. The sponsor, asset-quality and management-alignment gates were scored as info because the fundamentals block holds no evidence on them.
- Beta is estimated against VAP.AX with a correlation of only 0.40, so it is a noisy estimate. Rm of 3.2% is below Rf of 4.28%, so the CAPM required return is below the risk-free rate and alpha is flattered. Alpha should not be read as a reason to own the name.
- The NAV discount may persist if the market doubts the carrying values of the underlying assets or the earnings quality.

## Invalidation Condition
Exit if operating earnings per security no longer cover the distribution at least 1.0 times, or if more than 10% of the distribution is paid from non-recurring sources, in any reporting period. Exit also if look-through gearing, including managed-fund and co-investment debt, is shown to be well above the stated 5.1% and above 40%. Exit as well if the discount to NAV widens materially because of asset write-downs.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
