# Specialist Memo — MGR.AX

**Memo ID**: `MGR.AX_2026-12-03_equity_reit_v1@1.0_c60db71e7b12`
**Ticker**: MGR.AX (Mirvac Group)
**Market**: Australia
**Sector**: Diversified (Office/Industrial/Residential/Build-to-Rent)
**As of**: 2026-12-03
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Mirvac is a diversified Australian property group with a trailing yield of about 5.6%, which is above the AU cash rate but only modestly above the 4.22% US T-bill used as Rf. Recent news reports about 7% operating profit growth, reaffirmed FY27 guidance and lower gearing, which support a stable income base. Beta of 0.78 against IASP.L (currency-basis caveat applies) and 23.6% volatility give a 12-month OU Monte Carlo PGain of about 68%. That is moderate rather than high conviction, since expected return of 7.6% is only about 0.47 standard deviations above zero. The earnings mix includes development and residential, which adds cyclicality.

## Quantitative Chain

- E(R): 0.0760
- Std dev: 0.1604
- P-gain: 0.6805
- CAPM alpha: 0.0974
- Beta: 0.7788
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Higher-for-longer rates (stagflation-type pathway) push cap rates out 25-50bps, and office valuations fall. Residential settlements and development margins disappoint. Distribution is held flat or cut slightly, and the multiple de-rates about 10%.
- **base**: E(R)=0.0760
  - Central case as built in the chain: 5.6% yield, 2% growth, flat multiple. FY27 guidance is delivered, gearing stays low and cap rates are stable.
- **bull**: E(R)=0.1900
  - RBA easing and tighter cap rates drive a 5-8% re-rating. Capital recycling and build-to-rent/industrial development add earnings, and distribution growth reaches about 4%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `price` = 1.92 (Cat A) — MGR.AX latest close 2026-12-03 from get_price (AUD).
- `distribution_yield` = 0.056 (Cat B) — Approx. 10.8 cents per security of annual distributions on a 1.92 price. This is my estimate from recalled FY26 distribution and FY27 guidance, which news says was reaffirmed at the 2026 AGM. The stored filings returned for this ticker contained other issuers' text, so I could not confirm the distribution figure from an issuer document.
- `dpu_growth_12m` = 0.02 (Cat C) — Assumed distribution/earnings growth in line with reported ~7% operating profit growth, discounted for development and residential earnings volatility and refinancing costs. Sensitivity is covered in bear/bull scenarios.
- `multiple_change` = 0.0 (Cat C) — Assumes flat P/AFFO and cap rates over 12 months, with no re-rating. A +/-5% re-rating moves E(R) by about +/-5 points.
- `expected_return_build` = 0.076 (Cat C) — E(R) = 5.6% yield + 2.0% growth + 0.0% multiple change = 7.6%.
- `risk_free_rate` = 0.0422 (Cat A) — FRED DTB3 3-month US T-bill 4.22% on 2026-12-02. This is a USD rate used as the platform's standard Rf, not an AUD rate.
- `expected_market_return` = -0.0395 (Cat B) — IASP.L trailing 5.18y annualised log return from calculate_benchmark_return (1260 trading days). The GBP-denominated benchmark return is negative, so CAPM required return is below Rf-implied levels.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `gearing` = below 40% convention (unverified figure) (Cat B) — News headline (Kalkine, Sep 2026) reports lower gearing at the start of FY27. I could not confirm the exact ratio from a filing body, so I treat it as likely inside the AU <40% convention.
- `filing_body_gap` = disclosed (Cat B) — get_stored_filings for MGR.AX returned filing bodies that mostly belonged to other issuers (Tasmea, Kalamazoo, Dexus Industria and others). These were ignored as off-topic. No MGR-specific body was available for coverage, WALE or occupancy.

## Key Risks
- Higher-for-longer rates or cap-rate expansion, especially in office, could cut NAV and the multiple
- Development and residential earnings are cyclical, with settlement and margin risk
- Distribution yield and gearing inputs are not confirmed from MGR-specific filing bodies, because the stored filings were mismatched
- Beta and Rm are measured against a GBP benchmark, so the CAPM alpha is noisy. The negative 5-year benchmark return inflates alpha
- Volatility of 23.6% is high for a REIT, and PGain of 68% leaves a meaningful chance of loss over 12 months

## Invalidation Condition
Exit if gearing rises above 40% or distribution coverage by operating earnings falls below 1.0x for two consecutive half-years. Also exit if FY27 distribution guidance is cut or withdrawn, or if office and portfolio valuations decline by more than 5% in a half-year revaluation. Any of these would break the stable income and low-leverage thesis.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
