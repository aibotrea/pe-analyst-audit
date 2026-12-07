# Specialist Memo — COF.AX

**Memo ID**: `COF.AX_2026-12-07_equity_reit_v1@1.0_4a1dbd2881a0`
**Ticker**: COF.AX (Centuria Office REIT)
**Market**: Australia
**Sector**: Office
**As of**: 2026-12-07
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
COF is Australia's largest listed pure-play office REIT. It offers a guided FY27 distribution yield of about 9.7% at AUD 0.93, a roughly 44% discount to the FY26 NTA of AUD 1.66, and about 1.26x guided FFO coverage of the distribution. Leasing momentum is positive, with 4.1% re-leasing spreads in Q1 FY27 and a lower FY27 expiry profile. The OU Monte Carlo gives a PGain of about 78.5% at a 12-month horizon, with CAPM alpha of about 9% on a low beta of 0.39 (currency-basis caveat applies). Gearing of 43.7% is above the Australian convention of 40%, and the FY27 distribution guidance is a cut from FY26. Conviction is therefore reduced one step from 4 to 3 (Moderate).

## Quantitative Chain

- E(R): 0.1000
- Std dev: 0.1257
- P-gain: 0.7854
- CAPM alpha: 0.0901
- Beta: 0.3866
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Office valuations resume falling, with WACR expanding 50bps or more from 7.04%. Gearing rises toward the 45% level and covenant headroom narrows (LVR is already 44.8%, ICR 2.0x). Occupancy slips below 90%, FFO misses guidance, and a stagflation or higher-for-longer rate shock forces another DPU cut below 9.0 cpu. Units de-rate further against the 44% NTA discount.
- **base**: E(R)=0.1000
  - Central case as built: 9.0 cpu distributions at about a 9.7% yield, 0.5% growth, and no multiple change. Occupancy is stable around 91%, re-leasing spreads stay positive at 4-5%, and WACR is broadly flat.
- **bull**: E(R)=0.2600
  - Office fundamentals recover as guided, with rising tenant demand and constrained supply. Occupancy moves toward 93-94% and cap rates compress. Asset sales at or near book value reduce gearing below 40%. The NTA discount narrows meaningfully, adding a multiple re-rating on top of the yield.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=fail [override_applied=-1]
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `distribution_yield` = 0.0968 (Cat B) — FY27 distribution guidance of 9.0 cpu (COF.AX 2026-10-15 Q1 FY27 operating update, reaffirmed; first published in COF.AX 2026-08-04 FY26 results) divided by the AUD 0.93 close on 2026-12-07 (Category A). The forward guidance is management's own forecast, so the yield is Category B. The quarterly distribution of 2.25 cpu was confirmed in COF.AX 2026-12-01 Distribution Declaration. Guidance is a cut from the FY26 DPU of 10.1 cpu.
- `dpu_growth` = 0.005 (Cat C) — Assumed 0.5% annual growth in distributable value. Re-leasing spreads were positive (4.1% in Q1 FY27 and about 5% in FY26) and the FY27 expiry profile fell to 2.7%. Offsetting this, occupancy is 91% and refinancing costs apply. FY27 FFO guidance is 11.3 cpu against 9.0 cpu of distributions, which leaves a retained buffer. Sensitivity is tested in the scenario analysis.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. Units trade at about AUD 0.93 against FY26 NTA of AUD 1.66 (COF.AX 2026-08-04 FY26 results), a discount of roughly 44%. WACR is 7.04%, up from 6.89%. Any narrowing of the discount is treated as upside in the bull case only. Valuation stabilisation is not assumed.
- `expected_return_build` = 0.1 (Cat C) — E(R) is about 9.7% yield plus 0.5% growth plus 0% multiple change, rounded down to 10.0% as a conservative haircut for distribution-cut and leverage risk.
- `gearing` = 0.437 (Cat A) — Gearing was 43.7% at 30 June 2026, with an LVR of 44.8% and ICR of 2.0x. Debt is 76% hedged, weighted debt expiry is 4.3 years, and there are no maturities until FY29 (COF.AX 2026-08-04 FY26 results). This exceeds the Australian convention of below 40%.
- `fy26_ffo_coverage` = 1.11 (Cat B) — FY26 FFO of 11.2 cpu divided by DPU of 10.1 cpu, per COF.AX 2026-08-04 FY26 results. FY27 guidance implies 11.3/9.0, or about 1.26x.
- `portfolio_quality` = 0.91 (Cat A) — Occupancy was 91% by gross income and WALE 4.0 years across 18 assets valued at AUD 1.84bn (COF.AX 2026-08-04 FY26 results). The Annual Report body (2026-09-23) was not available, so top-3 asset concentration and tenant credit were not verified.
- `risk_free_rate_basis` = 0.0423 (Cat A) — US 3-month T-bill (DTB3) of 4.23% on 2026-12-04. This is a USD rate used as a proxy for the risk-free rate, not an AUD rate.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- Leverage: gearing of 43.7% and LVR of 44.8% exceed the Australian convention of 40%. Further valuation declines could tighten covenant headroom, and ICR is only 2.0x.
- Office sector valuation and cap-rate risk: WACR rose from 6.89% to 7.04%. Occupancy is 91% and WALE 4.0 years, so a stagflation or higher-for-longer rate regime could trigger another DPU cut.
- Distribution reset: FY27 DPU guidance of 9.0 cpu is down from 10.1 cpu in FY26. Guidance is a management forecast (Category B), and the DRP is suspended.
- Data and methodology limits: beta against IASP.L has a correlation of only 0.24 and is affected by currency basis. Rf uses a USD T-bill rather than an AUD rate. The 2026 Annual Report body was unavailable, so concentration and tenant credit are unverified. The IASP.L 5-year return is negative (-4.1%), which flatters CAPM alpha.
- Possible fee and management-alignment issues (Centuria external manager) were not verified from available filings, and the 10,000-iteration OU Monte Carlo is a model output rather than a forecast.

## Invalidation Condition
Exit if occupancy falls below 89% or FFO coverage of the distribution drops below 1.0x for two consecutive reporting periods. Also exit if gearing rises above 45% or LVR and ICR approach covenant limits, if FY27 distribution guidance of 9.0 cpu is cut again, or if forced asset sales are executed materially below book value, crystallising NTA losses.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
