# Specialist Memo — NTDU.SI

**Memo ID**: `NTDU.SI_2026-12-05_equity_reit_v1@1.0_39ae30738e08`
**Ticker**: NTDU.SI (NTT DC REIT)
**Market**: Singapore
**Sector**: Data Centres
**As of**: 2026-12-05
**Framework**: equity_reit_v1@1.0
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
NTT DC REIT offers Singapore-listed exposure to hyperscale and colocation data centres backed by the NTT group sponsor. The assumed yield of about 6.5% sits roughly 2.3 points above the 4.22% T-bill, but that yield is an unverified Category C input. The 12-month OU Monte Carlo gives a simulated return of about 6.9% with a 13.9% standard deviation, which implies a PGain of about 69%. The beta of 0.30 against IASP.L is weak, with correlation of 0.17, and carries currency-basis noise. Conviction is capped at Low because filings for leverage, coverage and WALE could not be verified.

## Quantitative Chain

- E(R): 0.0700
- Std dev: 0.1392
- P-gain: 0.6909
- CAPM alpha: 0.0519
- Beta: 0.2973
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Rate-hike pathway (stagflation-type): SGD and USD rates rise further and the REIT's yield multiple widens by about 100bp. Refinancing costs squeeze DPU, which falls about 5%. Data-centre cap rates expand by 25-50bp. Hyperscaler lease renewals are weaker, and coverage falls below 1.0x AFFO.
- **base**: E(R)=0.0700
  - Central case as built in the chain: yield of about 6.5%, DPU growth of 1.5%, and a 1% multiple contraction. Occupancy and rents are stable and leverage stays within the 50% cap.
- **bull**: E(R)=0.2000
  - Rates stabilise and AI/cloud demand drives accretive acquisitions from the sponsor pipeline. DPU growth reaches 4-5% and the yield multiple compresses by about 1-2%, giving a re-rating toward peer data-centre REIT valuations.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info [override_applied=-1]
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `price` = 0.91 (Cat A) — Latest close of USD 0.91 on 2026-12-04 from get_price. The units are USD-denominated on SGX.
- `distribution_yield` = 0.065 (Cat C) — No stored filings or SGX announcements could be retrieved for NTDU.SI. The announcements lookup failed and the filings store was empty. The yield is therefore an unverified assumption of about 6.5%, based on the REIT's IPO-era forecast range and the current price. It should be replaced with the published trailing DPU yield when a filing is available.
- `dpu_growth_12m` = 0.015 (Cat C) — Assumed organic growth of 1.5% from contractual rent escalators and the AI/cloud demand backdrop. No acquisitions are assumed. It is tested in the bear and bull scenarios.
- `multiple_change` = -0.01 (Cat C) — A modest 1% yield-multiple contraction is assumed, because news in Sep–Dec 2026 points to renewed rate-hike uncertainty for S-REITs. E(R) = 6.5% + 1.5% - 1.0% = 7.0%.
- `risk_free_rate` = 0.0422 (Cat A) — DTB3 3-month T-bill at 4.22%, observed 2026-12-03.
- `expected_market_return` = -0.0388 (Cat B) — IASP.L trailing 5.18-year annualised log return from calculate_benchmark_return. The benchmark is GBP-denominated, so the figure carries currency-basis noise.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between USD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `beta_value` = 0.2973 (Cat B) — 252-day beta against IASP.L. Correlation is only 0.17, so the estimate is statistically weak and the resulting CAPM alpha is unreliable.
- `fundamental_data_gap` = disclosed (Cat C) — Leverage, AFFO coverage, occupancy, WALE, and sponsor commitments could not be verified from filings. The qualitative gates are scored 'info' and a one-step conviction reduction is applied for the data gap.

## Key Risks
- Renewed rate-hike uncertainty for S-REITs, which would widen yield spreads and raise refinancing costs; the 4.22% T-bill rate already offers a competing yield
- Unverified fundamentals: no filings or announcements were retrievable, so yield, leverage, AFFO coverage and WALE are assumptions
- Tenant and asset concentration typical of a young data-centre REIT, with hyperscaler lease renewal and power or supply constraints
- Beta of 0.30 has a correlation of only 0.17 with IASP.L (GBP-denominated), so CAPM alpha is statistically unreliable. Annualised volatility of about 20% is also high for a REIT
- Live-mode analysis: the stored macro and calibration history is limited, and the Phase 2 calibration is a directional signal rather than a formal backtest

## Invalidation Condition
Exit if the first retrievable filing shows aggregate leverage above 45%, DPU coverage below 1.0x AFFO for two consecutive quarters, or the sponsor reducing its commitment or pipeline support. Also exit if hyperscaler lease non-renewals push occupancy materially lower, or if the unit price falls below about USD 0.78 on a sustained basis with a widening yield spread.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
