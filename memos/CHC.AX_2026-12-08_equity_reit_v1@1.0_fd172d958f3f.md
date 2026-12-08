# Specialist Memo — CHC.AX

**Memo ID**: `CHC.AX_2026-12-08_equity_reit_v1@1.0_fd172d958f3f`
**Ticker**: CHC.AX (Charter Hall Group)
**Market**: Australia
**Sector**: Diversified/Funds Management
**As of**: 2026-12-08
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Charter Hall is a leading Australian property funds manager with a co-investment balance sheet. It has low gearing of 14.2%, a conservative payout of about 49% of operating earnings, and 6% distribution growth. The 1H FY27 distribution of 26.31cps is up 6.0%. The trailing yield of about 2.3% is below the 4.26% T-bill rate, so the return relies on earnings growth, not income. The OU Monte Carlo gives a 12-month expected return of about 7.4% with a standard deviation of about 20%. PGain is 64.5% and CAPM alpha is positive, mostly because the benchmark's 5-year return is negative. That supports moderate conviction at a 5% position cap.

## Quantitative Chain

- E(R): 0.0750
- Std dev: 0.1987
- P-gain: 0.6454
- CAPM alpha: 0.1068
- Beta: 0.8900
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1800
  - Stagflation or a rate shock pushes cap rates out by 50bps or more. Transaction volumes and equity inflows fall, and performance fees fall away. Operating earnings growth stalls, and the earnings multiple compresses by about 20%. Distribution growth drops to roughly 0-2%.
- **base**: E(R)=0.0750
  - Central case as built in the chain: yield of about 2.4%, distribution growth of about 5%, no multiple change, occupancy stable near 97-98% and cap rates flat.
- **bull**: E(R)=0.2700
  - Funds under management and equity inflows keep growing, and performance fees are strong. Rate cuts compress cap rates and the multiple re-rates by about 10-12%. Distribution growth is about 8-10%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `price` = 21.68 (Cat A) — CHC.AX closing price on 2026-12-08 from stored prices.
- `distribution_yield` = 0.0234 (Cat A) — FY26 DPS of 50.7cps (CHC.AX 2026-08-21 FY26 Results - Release) divided by a price of A$21.68. The 1H FY27 declared distribution of 26.31cps (CHC.AX 2026-12-08 distribution announcement) annualises to roughly 2.4%.
- `dpu_growth_12m` = 0.05 (Cat B) — 1H FY27 distribution of 26.31cps is 6.0% above 1H FY26 (CHC.AX 2026-12-08). FY26 DPS also grew 6.0%. I haircut this to 5% for the full 12 months because FY27 guidance text was truncated in the filing excerpt. Analyst derivation.
- `multiple_change` = -0.0 (Cat C) — Assumes no net re-rating over 12 months. A gain from lower rates would offset de-rating risk from the funds-management earnings multiple. Sensitivity is in the scenario analysis. E(R) is about 2.4% yield + 5% growth, which is about 7.5% after rounding and a small -0.0 to -0.4% allowance for multiple change.
- `expected_return_build` = 0.075 (Cat C) — Yield 2.4% (A) + distribution/earnings growth 5% (B) + multiple change roughly 0% (C), rounded to 7.5%. This excludes franking credits, which are 9.02c on the 1H FY27 dividend.
- `gearing` = 0.142 (Cat A) — Group balance sheet gearing of 14.2% at 30 June 2026 (CHC.AX 2026-08-21 FY26 Results - Release), well below the AU convention of 40%. Fund-level debt sits in the managed funds, not on the Group balance sheet.
- `occupancy_wale` = 0.978 (Cat A) — Portfolio occupancy of 97.8%, WALE of 8.7 years, and portfolio cap rate of 5.6% (CHC.AX 2026-08-21 FY26 Results - Release).
- `payout_coverage` = 0.49 (Cat B) — FY26 DPS of 50.7cps over operating EPS of 103.2cps gives a payout of about 49% (CHC.AX 2026-08-21 FY26 Results - Release). OEPS is used as a proxy for AFFO. Note that the Group's earnings include performance fees and funds-management income that is not rent.
- `rf_rate` = 0.0426 (Cat A) — 3-month T-bill (DTB3) of 4.26% on 2026-12-07. It is a USD rate used as a proxy, so it carries a currency mismatch with the AUD asset.
- `expected_market_return` = -0.041 (Cat B) — IASP.L trailing 5.18-year annualised log return of -4.1% from calculate_benchmark_return (1260-day lookback). It is GBP-denominated and absorbs FX noise.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- Rate or cap-rate shock: higher-for-longer rates could widen property yields and cut transaction volumes and performance fees, which would hit a fee-driven earnings stream.
- Low yield: the roughly 2.3% yield is below the 4.26% T-bill rate, so the return depends on earnings growth and the multiple. Volatility is high, at 29% historical.
- Currency-basis noise: beta of 0.89 and the correlation of 0.35 against the GBP-denominated IASP.L are low-signal. The market return of -4.1% inflates the CAPM alpha, so alpha is only a supporting input.
- Data and process limits: the FY27 guidance text was truncated, and the Rf is a USD T-bill. The framework's coverage metric is an OEPS proxy, not AFFO. This is a directional signal, not a formal backtest, and macro series beyond DTB3 were not used.
- Earnings quality: operating EPS growth of 26.8% includes performance fees and investment-linked income that may not repeat. Fee-based management alignment and related-party fund activity need monitoring.

## Invalidation Condition
Exit if Charter Hall's distribution growth stalls or the payout rises above about 80% of operating earnings, if group balance sheet gearing rises materially above 25%, or if funds under management and equity inflows contract for two consecutive reporting periods. Also exit if a sustained cap-rate expansion of 50bps or more leads to significant write-downs in the managed funds.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
