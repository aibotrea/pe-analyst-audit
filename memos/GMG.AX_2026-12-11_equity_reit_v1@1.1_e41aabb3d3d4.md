# Specialist Memo — GMG.AX

**Memo ID**: `GMG.AX_2026-12-11_equity_reit_v1@1.1_e41aabb3d3d4`
**Ticker**: GMG.AX (Goodman Group)
**Market**: Australia
**Sector**: Industrial/Logistics
**As of**: 2026-12-11
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Goodman is a high-quality, internally managed industrial and logistics platform with very low gearing (6.5%), 9.5x look-through interest cover and 95.6% occupancy. Operating EPS grew 10.1% in FY26 and the 30.0 cent distribution is covered 4.33 times by FFO, so the coverage gate passes cleanly. The trailing yield is only 1.1%, so returns depend on earnings growth and on the rating, with the stock at about 21x operating EPS and about 2.3x NTA. The OU Monte Carlo gives a simulated return of 6.0% on 20.5% standard deviation, a PGain of 61.5%, and the chain scores moderate conviction of 3. The beta of 0.75 is against a GBP benchmark, and the currency-basis caveat applies. The negative IASP.L 5-year return flatters CAPM alpha.

## Quantitative Chain

- E(R): 0.0610
- Std dev: 0.2053
- P-gain: 0.6151
- CAPM alpha: 0.0833
- Beta: 0.7530
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1800
  - Rates stay higher for longer, or an inflation and rate shock hits. Cap rates widen by 50bps or more and development and data-centre valuations are marked down. The premium rating compresses from about 21x to about 16x operating earnings, and earnings growth falls to about 2%. Occupancy drops below 94%, and the recent equity issue dilutes holders.
- **base**: E(R)=0.0610
  - Central case as built in the chain: 1.1% yield, 7% earnings growth, 2% multiple contraction, occupancy stable near 95.6%, gearing low at about 6.5%.
- **bull**: E(R)=0.2500
  - Data-centre and logistics development completions and power-secured pipeline conversion keep operating EPS growth near 12%. Cap rates are stable or tighter and the multiple holds or expands. Partnership fee income and revaluation gains add to returns.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 6.5% at 2026-06-30 (net), test below 40% (house convention); filing 37018
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: issuer_earnings)), pass up to 10%, flag up to 25%; filing 37018
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 37018 filed 2026-08-20 (extraction 281, bl179-v4.1)
- leverage 6.5% (net) at 2026-06-30; limit 40% (house convention), interest cover 9.5 times
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: issuer_earnings))
- DPU 30.0 cents (full_year to 2026-06-30)
- trailing yield 1.10% on close 27.270000457763672 (2026-12-11)

## Key Assumptions
- `distribution_yield` = 0.011 (Cat A) — Trailing yield from the fundamentals block, filing 37018, 2026-08-20: FY26 DPU of 30.0 cents annualised over the 2026-12-11 close of AUD 27.27. The yield is very low because Goodman pays out only about a quarter of operating earnings.
- `operating_eps_fy26` = 1.299 (Cat A) — Fundamentals block, filing 37018, 2026-08-20: operating EPS of 129.9 cents, up 10.1% on FY25. FFO covers the DPU 4.33 times.
- `earnings_growth_12m` = 0.07 (Cat C) — Assumed growth in operating earnings and retained value over 12 months. It is set below the 10.1% FY26 operating EPS growth to allow for slower development and data-centre work-in-progress conversion and for higher-for-longer rates. Sensitivity is covered in the bear and bull cases (roughly 2% to 12%).
- `multiple_change` = -0.02 (Cat C) — Modest multiple contraction assumed. The close of 27.27 is about 21x FY26 operating EPS and about 2.3x net tangible assets of $11.79 per security (fundamentals block, filing 37018). This is a premium rating with de-rating risk. It is an analyst assumption and is not observed.
- `expected_return_build` = 0.061 (Cat B) — E(R) = 1.1% yield + 7.0% growth - 2.0% multiple change = 6.1%. The components are classified A, C and C respectively, so the sum is a Category B derived estimate.
- `leverage` = 0.065 (Cat A) — Fundamentals block, filing 37018, 2026-08-20: gearing of 6.5% at 2026-06-30 (4.3% a year earlier), against the 40% house convention. This is not a regulatory limit. Look-through interest cover is 9.5x. The code check against borrowings and total assets was not possible, so the figure rests on the issuer's stated ratio.
- `occupancy` = 0.956 (Cat A) — Fundamentals block, filing 37018, 2026-08-20: portfolio occupancy of 95.6% at 2026-06-30 for Partnership industrial and warehouse assets.
- `risk_free_rate` = 0.0425 (Cat A) — Latest 3-month T-bill rate (DTB3) of 4.25% on 2026-12-10. It is a USD rate used as the risk-free proxy for an AUD asset.
- `expected_market_return` = -0.0436 (Cat B) — Trailing 5.18-year annualised log return of IASP.L over a 1260-day lookback. It is GBP-denominated and negative, so CAPM required return is below Rf and alpha is flattered.
- `recent_capital_raising` = noted (Cat A) — ASX announcements of 2026-12-02 to 2026-12-07 show a proposed issue of securities, an application for quotation and a cleansing notice. The terms were not reviewed, and any dilution is not in E(R).
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- Valuation and de-rating risk: the stock trades at about 21x operating EPS and about 2.3x NTA while the yield is only 1.1%. Higher-for-longer rates or cap-rate expansion could compress the rating sharply, and realised volatility is 30%.
- Development and data-centre exposure: earnings growth depends on completing and converting the development pipeline, including power-constrained data-centre projects. Delays, cost overruns or weaker demand would cut growth and revaluation gains.
- Capital raising and dilution: ASX filings from 2026-12-02 to 2026-12-07 show a proposed issue of securities with a cleansing notice. Terms were not reviewed and any dilution is not in E(R).
- Benchmark and currency-basis noise: beta (0.75, correlation 0.29) and the 5-year market return (-4.4%) are measured against GBP-denominated IASP.L. This inflates CAPM alpha and makes it an unreliable supporting input. The risk-free rate is a USD T-bill used for an AUD asset.
- Gearing is not independently verified: the code check against borrowings and total assets was not possible, and the 6.5% rests on the issuer's stated ratio. Gearing is also net of cash and derivatives and look-through leverage in the partnerships is not captured.

## Invalidation Condition
Exit if portfolio occupancy falls below 92% (currently 95.6%) or look-through interest cover falls below 5x (currently 9.5x). Also exit if operating EPS growth turns negative in a half-year result, if FFO coverage of the distribution falls below 1.0x, or if gearing rises above 20% because of development funding. A discounted or large equity raising that materially dilutes operating EPS per security, or a sharp write-down of data-centre or development assets, would also invalidate the thesis.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
