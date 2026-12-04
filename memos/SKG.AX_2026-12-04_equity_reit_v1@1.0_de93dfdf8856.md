# Specialist Memo — SKG.AX

**Memo ID**: `SKG.AX_2026-12-04_equity_reit_v1@1.0_de93dfdf8856`
**Ticker**: SKG.AX (Storage King Group)
**Market**: Australia
**Sector**: Self-Storage
**As of**: 2026-12-04
**Framework**: equity_reit_v1@1.0
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
SKG.AX is an ASX-listed self-storage REIT that has just completed its internalisation and restructure. I assume a distribution reset, so the build is a 5.5% forward yield plus 2.5% growth, giving E(R) of about 8%. The OU Monte Carlo returns a mean of 7.9% with a 16.6% standard deviation, so PGain is 68%. The beta of 0.60 is against IASP.L and carries the currency-basis caveat. Annualised volatility of 24.5% is high for a REIT. The numeric chain scores conviction 3, and one step is removed because ABG, the former sponsor, has filed as ceasing to be a substantial holder. Conviction is therefore 2 (Low), with a 3% maximum position.

## Quantitative Chain

- E(R): 0.0800
- Std dev: 0.1662
- P-gain: 0.6832
- CAPM alpha: 0.0868
- Beta: 0.6049
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - This case also covers a stagflation or higher-for-longer rate path. Yield falls to about 4.5% on a deeper distribution cut, and cap rates widen by 50bp, which cuts NAV by roughly 8-10%. Storage demand softens, ABG's exit leaves an overhang, and the stock re-rates to a wider NTA discount.
- **base**: E(R)=0.0800
  - Central case as built: 5.5% forward yield, 2.5% growth, flat multiple. The distribution reset is absorbed, cap rates stay flat and internalisation savings arrive on schedule.
- **bull**: E(R)=0.2200
  - Internalisation savings and development completions lift earnings growth to about 5%. Rates ease, cap rates compress by 25bp, the NTA discount narrows and the yield is held at 6% or higher.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=fail [override_applied=-1]
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=info
- `management_alignment` — status=pass

## Key Assumptions
- `last_close_price` = 1.135 (Cat A) — SKG.AX close on 2026-12-04 from stored prices (AUD).
- `distribution_yield_forward` = 0.055 (Cat C) — I could not extract DPU, payout or gearing from the stored filings. The bodies returned for SKG.AX were off-topic, covering other issuers. The 5.5% forward yield is my own assumption. It rests on an Investing.com headline dated 2026-08-13 (FY26 slides: internalisation complete, distribution cut ahead) and on the AUD 1.135 price. Sensitivity: +/-100bp of yield moves E(R) by the same amount; this is covered in the bear and bull cases.
- `dpu_growth` = 0.025 (Cat C) — Assumed 2.5% annual growth in earnings and distributions. It comes from self-storage rental growth, plus a small contribution from the post-internalisation cost savings and the development pipeline. It is not a consensus figure.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. Price rose from about AUD 1.04 in mid-October to about AUD 1.13-1.17 in November, so the multiple is already off its lows. Flat cap rates and a flat P/NTA are assumed.
- `expected_return_build` = 0.08 (Cat B) — E(R) = 5.5% yield + 2.5% growth + 0% multiple change = 8.0%. The yield and growth inputs are Category C, so the total is a derived estimate.
- `historical_volatility` = 0.2446 (Cat B) — Annualised volatility from stored daily prices over 252 days (262 observations), as of 2026-12-04.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `beta_correlation` = 0.2854 (Cat B) — Correlation with IASP.L over 258 observations is low, so the beta of 0.605 is statistically weak. The IASP.L currency basis and the stock's idiosyncratic internalisation and restructure story both contribute.
- `risk_free_rate` = 0.0422 (Cat A) — FRED DTB3 3-month T-bill rate of 4.22% on 2026-12-03. It is a USD rate used as a proxy, so there is some currency mismatch with an AUD asset.
- `expected_market_return` = -0.0388 (Cat B) — Trailing 5.18-year annualised log return of IASP.L (1260 days) from calculate_benchmark_return. It is GBP-denominated and negative, which inflates CAPM alpha mechanically.
- `filing_data_gap` = disclosed (Cat C) — The stored filings for SKG.AX on 2026-11-12 and earlier were mislabelled or belonged to other issuers (Sarama, BKI, Scorpion, Cobram, Thor and others). I did not use them. Gearing, AFFO coverage, occupancy and WALE are not verified. The related gates are marked 'info'.

## Key Risks
- Distribution cut and payout reset: the forward yield and DPU are assumed, not verified from filings, and any deeper cut would breach the base case.
- Sponsor overhang: ABG ceased to be a substantial holder on 2026-12-04, so the sell-down could pressure the unit price. The earlier stake decision of about AUD 340m was flagged in the news.
- Data gaps: gearing, AFFO coverage, occupancy and WALE could not be verified because the stored filing bodies were off-topic. Real leverage could breach the 40% AU convention.
- High volatility of 24.5% and a low correlation (0.29) with IASP.L make beta and CAPM alpha unreliable. The currency basis and the negative trailing benchmark return both inflate alpha.
- Rates and cap-rate risk: Rf is 4.22% (USD proxy), and higher-for-longer rates or stagflation would widen cap rates and compress self-storage valuations.

## Invalidation Condition
Exit if the next reported distribution or guidance implies a forward yield below roughly 4.5% on the current price, or if reported gearing exceeds 40% or AFFO coverage falls below 1.0x for two consecutive periods. Exit as well if the ABG sell-down pushes the price below about AUD 1.00 without a matching NTA decline, or if self-storage occupancy and rental growth turn negative for two consecutive half-years.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
