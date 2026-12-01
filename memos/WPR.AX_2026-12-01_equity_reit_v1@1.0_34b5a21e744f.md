# Specialist Memo — WPR.AX

**Memo ID**: `WPR.AX_2026-12-01_equity_reit_v1@1.0_34b5a21e744f`
**Ticker**: WPR.AX (Waypoint REIT)
**Market**: Australia
**Sector**: Retail/Convenience Fuel Net Lease
**As of**: 2026-12-01
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
WPR is an Australian net-lease convenience and fuel retail REIT with long-WALE, CPI- or fixed-escalator-linked rents. It offers an estimated forward yield of about 7.1%, well above the 4.17% T-bill rate. The OU Monte Carlo gives an expected 12-month return of 8.0% with a PGain of about 76%, and beta of 0.50 against IASP.L (currency-basis caveat applies) points to defensive behaviour. Tenant concentration and the 2027 lease renewal agenda cap conviction, and we lowered it by one step to 3. The yield and gearing inputs rest on unverified recollection, because the stored filing bodies were unrelated issuers' content.

## Quantitative Chain

- E(R): 0.0810
- Std dev: 0.1158
- P-gain: 0.7565
- CAPM alpha: 0.0820
- Beta: 0.4984
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Stagflation or higher-for-longer rates push cap rates out by 50bps. The Ampol lease renewal in 2027 resets rents lower or shortens WALE, and the asset-weighted valuation falls about 6-8%. Distribution growth is flat to negative and the P/NAV discount widens.
- **base**: E(R)=0.0810
  - Central case as built in the chain: yield of about 7.1%, distribution growth of 1% from rent escalators, flat cap rates and flat multiple, and gearing stable in the low-to-mid 30s.
- **bull**: E(R)=0.1900
  - RBA easing compresses cap rates by 25bps, the Ampol renewal is completed on favourable terms with a long WALE extension, and the discount to NAV narrows. Distribution growth reaches 2-3% with modest accretive recycling.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=fail [override_applied=-1]
- `management_alignment` — status=info

## Key Assumptions
- `price` = 2.3 (Cat A) — Latest close AUD 2.30 on 2026-12-01 from get_price.
- `distribution_yield` = 0.0713 (Cat B) — Estimated forward DPS of about AUD 0.164 divided by the AUD 2.30 price. The DPS comes from my recollection of recent published guidance and was NOT verified against a WPR filing. The stored filing bodies returned for this ticker were from unrelated issuers and could not be used.
- `dpu_growth` = 0.01 (Cat C) — Assumed distribution and NAV growth of about 1%, from fixed 2.5-3% annual rent escalators (WPR leases are mostly CPI or fixed-review) offset by interest cost drag on refinancing. Tested in scenario analysis.
- `multiple_change` = 0.0 (Cat C) — Assumes flat cap rates and a flat P/NAV multiple over 12 months. Sensitivity: +/-25bps cap rate is roughly -/+5% to +/-6% on value, and is captured in the bear and bull cases.
- `risk_free_rate` = 0.0417 (Cat A) — FRED DTB3 3-month T-bill from get_stored_macro, 4.17% on 2026-11-27. The live get_tbill_rate call failed, so the stored series was used.
- `expected_market_return` = -0.044 (Cat B) — IASP.L trailing 5.18-year annualised log return of -4.40% from calculate_benchmark_return. It is GBP-based and absorbs FX noise.
- `historical_volatility` = 0.1703 (Cat A) — 252-day annualised volatility from stored prices (262 observations).
- `gearing_assumption` = 0.33 (Cat C) — Assumed gearing of about 30-35%, from my recollection of recent WPR disclosures. It is below the 40% Australian convention but was not verified from a filing in this run.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- Tenant concentration, mainly Ampol, and the 2027 lease renewal agenda, which could reset rents or WALE
- Cap rate expansion or higher-for-longer Australian rates compressing valuations and raising refinancing costs
- Yield, DPS and gearing inputs were not verified from WPR filings, because stored filing bodies returned content from other issuers, so gate statuses other than concentration are informational only
- Low correlation of 0.34 with IASP.L means beta and CAPM alpha are noisy because of AUD/GBP currency basis
- Long-term structural shift in fuel demand (EV adoption) affecting the value of fuel-retail sites at re-leasing

## Invalidation Condition
Exit if the Ampol lease renewals are concluded at materially lower rents or a shorter WALE, if reported gearing rises above 40% or distribution coverage by AFFO falls below 1.0x for two consecutive reporting periods, or if the DPS is cut. Also exit if the price falls below about AUD 2.00 with deteriorating fundamentals.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
