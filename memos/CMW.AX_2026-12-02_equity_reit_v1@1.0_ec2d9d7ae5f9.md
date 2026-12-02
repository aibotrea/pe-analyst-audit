# Specialist Memo — CMW.AX

**Memo ID**: `CMW.AX_2026-12-02_equity_reit_v1@1.0_ec2d9d7ae5f9`
**Ticker**: CMW.AX (Cromwell Property Group)
**Market**: Australia
**Sector**: Diversified/Office
**As of**: 2026-12-02
**Framework**: equity_reit_v1@1.0
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
CMW offers a roughly 7% distribution yield, well above the 4.2% T-bill rate. It also has a diversified property and funds-management platform that is shrinking its balance sheet. The OU Monte Carlo gives a 12-month simulated return of 8.9% with 18.6% dispersion, so PGain is 68%. That is a moderate probability of gain that does not justify high conviction. A one-step downward gate override is applied because gearing, AFFO coverage and sponsor/tenant quality could not be verified from filings. The recent 5:1 consolidation also contaminates the standard vol and beta inputs, which makes the quantitative chain less reliable than usual.

## Quantitative Chain

- E(R): 0.0900
- Std dev: 0.1855
- P-gain: 0.6845
- CAPM alpha: 0.1044
- Beta: 0.6640
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1800
  - Property valuations soften and AU cap rates expand 50bps. Gearing rises above 40% as asset sales slip. Refinancing at higher margins forces a DPU cut toward 1.0x AFFO coverage. A stagflation-type rate shock (higher-for-longer RBA/US rates) hits the multiple by about 15%, only partly offset by yield. The post-consolidation liquidity thinness amplifies the drawdown.
- **base**: E(R)=0.0900
  - Central case as built: 7.2% yield, 2% DPU growth, no multiple change, gearing stable, and orderly asset sales and funds-management growth.
- **bull**: E(R)=0.2400
  - Deleveraging via asset sales at or above book value, rate cuts compress cap rates, and funds-management earnings grow. DPU growth of about 5% and a 8-10% re-rating add to a 7%+ yield.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info [override_applied=-1]
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `last_price` = 1.72 (Cat A) — CMW.AX closing price 2026-12-02 (AUD), post 5-for-1 security consolidation. The consolidation was effective around 2026-11-13, when the price moved from about 0.36 to about 1.80.
- `split_adjustment_vol_beta` = pre-consolidation window used (Cat B) — The stored price series is not split-adjusted. Run at as_of 2026-12-02, the tool returned vol 160.5% and beta 0.885 (correlation 0.064), both distorted by the 5:1 consolidation jump. The chain therefore uses vol 27.3% and beta 0.664 computed at as_of 2026-11-12, a clean 252-day pre-consolidation window. Post-consolidation realised moves look larger, so true forward vol may be higher.
- `distribution_yield` = 0.072 (Cat B) — Derived, not filed. A Kalkine article (July 2026) cites a ~6.9% yield at about AUD 0.36 pre-consolidation, which implies roughly 12.5c per post-consolidation unit. Divided by the AUD 1.72 price this gives about 7.2%. No stored filing body for CMW carried a DPU figure, so the number is unverified against an issuer filing.
- `dpu_growth` = 0.02 (Cat C) — Assumed modest DPU/FFO growth. News headlines cite FY26 FFO growth of about 5%, but I have no filing detail on it, so I haircut it for refinancing cost and asset-sale dilution. Sensitivity is covered in the bear and bull cases.
- `multiple_change` = 0.0 (Cat C) — Assumed no re-rating or de-rating over 12 months. The consolidation-adjusted price is broadly flat against pre-consolidation levels. Sensitivity is covered in the scenarios.
- `expected_return_total` = 0.09 (Cat C) — E(R) = 7.2% yield + 2.0% growth + 0.0% multiple change, rounded to 9.0%.
- `risk_free_rate` = 0.0422 (Cat A) — FRED DTB3 3-month T-bill rate of 4.22% on 2026-12-01. It is a USD rate used as the proxy risk-free rate for an AUD asset, so a currency mismatch applies.
- `expected_market_return` = -0.0431 (Cat B) — IASP.L trailing 5.18-year annualised log return of -4.31%. It is GBP-denominated and absorbs FX co-movement.
- `filing_data_gap` = disclosed (Cat B) — The stored CMW.AX filing bodies (2026-11-17 to 2026-12-02) were mis-tagged. They contained other issuers' documents (Cobre, Mammoth, Anagenics, Clime, Count, Power Minerals, Tasmea) and director-interest notices, not CMW's gearing, coverage, WALE or occupancy. These bodies were ignored. Gearing, AFFO coverage, sponsor and tenant gates could not be verified from filings.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise. This is a currency-basis caveat.

## Key Risks
- Data integrity: the 5:1 consolidation around 2026-11-13 corrupted the standard 252-day vol (160%) and beta. The chain uses pre-consolidation proxies, and post-consolidation realised vol appears higher. The ~7.2% yield and DPU are derived from news and a ratio, not filed numbers, and the stored filings were mis-tagged to other issuers.
- Leverage and refinancing: CMW has historically run gearing near or above the 40% Australian convention, and higher-for-longer rates could pressure interest cover, DPU and asset-sale timing. This is unverified here.
- Distribution sustainability: AFFO coverage could not be verified, and a DPU reset is possible if coverage is below 1.0x.
- Valuation and liquidity: cap-rate expansion in office and diversified assets, plus a thinner post-consolidation trading profile and the 14m-share volume spike on 2026-11-30, increase price volatility.
- Calibration limitation: this is a directional signal, not a formal backtest, with no vintage discipline. The benchmark return (-4.3% 5y) and beta share the IASP.L GBP currency-basis noise, and the USD T-bill is a proxy risk-free rate for an AUD asset.

## Invalidation Condition
Exit if reported gearing is confirmed above 40% and rising, or AFFO coverage of the distribution falls below 1.0x for two consecutive reporting periods, or the distribution is cut by more than 15%. Also exit if post-consolidation price falls below about AUD 1.45 (roughly 15% below current) on a deterioration in fundamentals rather than market-wide moves, or if a material asset sale or refinancing is completed at a significant discount to book value.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
