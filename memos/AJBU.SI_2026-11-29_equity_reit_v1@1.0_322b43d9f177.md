# Specialist Memo — AJBU.SI

**Memo ID**: `AJBU.SI_2026-11-29_equity_reit_v1@1.0_322b43d9f177`
**Ticker**: AJBU.SI (Keppel DC REIT)
**Market**: Singapore
**Sector**: Data Centres
**As of**: 2026-11-29
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Keppel DC REIT offers Singapore-listed data-centre exposure with a Keppel sponsor and an estimated yield of about 5.9% (unverified DPU). Headlines point to rising 1H 2026 income, but occupancy has slipped. The OU Monte Carlo gives 12-month E(R) of about 7.5% with 10.5% standard deviation and a PGain of 76%. Beta of 0.32 against IASP.L (currency-basis caveat applies) is low, and CAPM alpha of about 6% is inflated by the negative trailing benchmark return. The numeric chain supports a conviction of 4. I cut it by one step to 3 because of the occupancy slide, tenant concentration risk in data centres, and key inputs (DPU, gearing, coverage) that I could not verify from filings.

## Quantitative Chain

- E(R): 0.0750
- Std dev: 0.1050
- P-gain: 0.7610
- CAPM alpha: 0.0600
- Beta: 0.3173
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0600
  - Data-centre occupancy keeps sliding, with non-renewal by a large hyperscale or colocation tenant. Refinancing at higher SGD rates cuts DPU by about 5%. Cap rates widen by 25-50bps, and a stagflation-type rate shock lifts yields and compresses the unit price.
- **base**: E(R)=0.0750
  - Central case as built in the chain: yield of about 5.9%, DPU growth of 2%, slight multiple drag, occupancy stabilising and gearing stable.
- **bull**: E(R)=0.1700
  - Occupancy recovers and rental reversions are positive. Accretive acquisitions or sponsor pipeline injections are funded at low cost. SGD rates fall, DPU growth reaches 5%, and the yield spread over T-bills compresses.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=fail [override_applied=-1]
- `management_alignment` — status=pass

## Key Assumptions
- `share_price` = 2.08 (Cat A) — Latest SGD close on 2026-11-27 from get_price.
- `distribution_yield` = 0.059 (Cat B) — Trailing DPU of roughly 12.3 cents divided by the 2.08 close. The DPU figure is my estimate from memory of prior reporting, not read from a filing. The retrieved filings (AJBU.SI 2026-10-23 3Q operational update, body is only a cover note with a PDF attachment) gave no DPU figure. Headlines (reitsweek 2026-07-23) report 1H 2026 income rising. The yield should be checked against the latest published DPU.
- `dpu_growth` = 0.02 (Cat C) — Assumed forward DPU growth: contracted rental escalations and modest organic growth, partly offset by higher refinancing costs and the reported 1H 2026 occupancy slide. Tested in the bear and bull scenarios.
- `multiple_change` = -0.004 (Cat C) — Assumed slight yield-multiple drag of about 0.4%, because the T-bill rate is high at 4.16% and the REIT's yield spread over it is narrow. This gives E(R) of about 7.5% (5.9% yield + 2.0% growth - 0.4% multiple). Sensitivity: +/-1% of multiple change moves E(R) by about 1pt.
- `risk_free_rate` = 0.0416 (Cat A) — FRED DTB3 3-month T-bill rate on 2026-11-25 (4.16%). It is a USD rate, used as the platform-standard Rf for an SGD asset.
- `expected_market_return` = -0.0421 (Cat B) — Trailing 5.18-year annualised log return of IASP.L (1260 trading days). The benchmark is GBP-denominated and the figure absorbs FX effects. The negative value makes CAPM alpha large relative to the market.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between SGD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `gearing_assumption` = not_verified (Cat B) — No filing body with a gearing figure was retrievable. Recent headlines show new loan facilities on 2026-11-18 and 2026-11-20, but their bodies failed to capture. I treat gearing as likely mid/high-30s%, below the 45% MAS limit, from prior knowledge. This is unverified.
- `filing_body_gap` = disclosed (Cat B) — 6 of 8 retrieved AJBU.SI filings had body_unavailable. The 2 with bodies (2026-10-23 general announcement and 2026-10-19 substantial unitholder notice) hold no financial metrics. Coverage, WALE and occupancy are therefore not sourced from filings.

## Key Risks
- Occupancy slide reported for 1H 2026 could persist or deepen, and data-centre tenant concentration makes any non-renewal material to DPU.
- High rates (US 3M T-bill at 4.16%) leave a narrow yield spread; refinancing of debt at higher cost (new loan facilities in Nov 2026) could squeeze DPU and compress valuation.
- Key inputs (DPU, gearing, AFFO coverage, WALE) were not verified from filing bodies, so the yield and E(R) carry estimation error.
- Beta is derived against a GBP benchmark with a correlation of only 0.24, and the trailing 5-year benchmark return is negative. Both make CAPM alpha an unreliable signal.
- Data-centre sector risks include power-cost and supply constraints, AI-demand cyclicality, and overseas assets exposed to FX and regulatory changes.

## Invalidation Condition
Exit if reported portfolio occupancy falls further for two consecutive quarters, if distribution coverage by AFFO drops below 1.0x, or if aggregate leverage approaches the 45% MAS limit, forcing equity raising or DPU cuts. Also exit if a major hyperscale tenant announces non-renewal, or if the unit price falls enough that the 12-month PGain drops below 55%.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
