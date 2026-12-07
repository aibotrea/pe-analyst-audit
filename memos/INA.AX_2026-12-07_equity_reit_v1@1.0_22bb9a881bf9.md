# Specialist Memo — INA.AX

**Memo ID**: `INA.AX_2026-12-07_equity_reit_v1@1.0_22bb9a881bf9`
**Ticker**: INA.AX (Ingenia Communities Group)
**Market**: Australia
**Sector**: Residential/Lifestyle Communities & Holiday Parks
**As of**: 2026-12-07
**Framework**: equity_reit_v1@1.0
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
Ingenia is an Australian lifestyle communities and holiday parks operator with strong FY26 results: underlying profit up 16% and NTA up 9% to A$4.28. The stock fell about 17% on 7 Dec 2026 to A$4.35 after Warburg Pincus withdrew its A$5.60 proposal. AVID's A$5.60 proposal remains live with a binding offer deadline of 9 Dec, so the investment case is a binary takeover event layered on a standalone value near NTA. Cash yield is only about 2.2% against a 4.23% T-bill, so the return depends on bid optionality and not on income. The OU Monte Carlo gives a 12-month expected return of 7.9% with 27.6% standard deviation, a PGain of 61%, and low conviction after a one-step gate reduction.

## Quantitative Chain

- E(R): 0.0800
- Std dev: 0.2760
- P-gain: 0.6123
- CAPM alpha: 0.0894
- Beta: 0.6174
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.2000
  - AVID does not submit a binding offer by 9 Dec (or lapses). The stock de-rates to a standalone multiple of about 0.85x NTA (roughly A$3.60-3.70) and fully removes the takeover premium. Other bidders do not emerge. Higher-for-longer rates and a Peet acquisition integration stumble add pressure, with DPU flat at 9.6c. Stagflation-type rate shock is a further downside driver.
- **base**: E(R)=0.0800
  - Central case as built: 2.2% yield, about 3% DPU growth, and a small probability-weighted re-rating. The stock trades around NTA of A$4.3-4.6 with continued takeover optionality but no certainty. High volatility of about 40% persists.
- **bull**: E(R)=0.3000
  - AVID submits a binding offer at A$5.60 (or higher after a competing bid), and the board recommends it. The price converges to about A$5.50-5.60 plus the 5c permitted dividend and 9.6c of distributions.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info [override_applied=-1]
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Key Assumptions
- `last_price` = 4.35 (Cat A) — INA.AX close 2026-12-07 (A$4.35). The stock fell from A$5.27 on 2026-12-04 after Warburg Pincus withdrew.
- `distribution_yield` = 0.022 (Cat A) — FY26 total distributions of 9.6c per security (4.8c interim plus 4.8c final) over the A$4.35 price. Source: INA.AX 2026-08-25 Appendix 4E (age 104 days).
- `nav_per_security` = 4.28 (Cat A) — NTA per security of A$4.28 at 30 June 2026, up 9% from A$3.91. Includes right-of-use assets. Source: INA.AX 2026-08-25 Appendix 4E. The price is about 1.02x NTA.
- `underlying_profit_growth` = 0.16 (Cat A) — FY26 underlying profit of A$145.8m versus A$126.1m, up 16%. Excludes A$6.5m of non-recurring IT and CAV remediation costs. Source: INA.AX 2026-08-25 Appendix 4E.
- `dpu_growth_12m` = 0.03 (Cat C) — Distribution growth assumption. FY26 DPU was flat at 9.6c (interim fell 8%, final rose 9%), but earnings growth was 16% and the payout appears low. A 3% growth haircut is assumed. Sensitivity is covered in the scenario analysis.
- `multiple_change_event_optionality` = 0.03 (Cat C) — Probability-weighted re-rating from the AVID Property Group non-exclusive proposal at A$5.60 (including a 5c permitted dividend). Warburg Pincus withdrew on 2026-12-07 (INA.AX ASX release of that date). The AVID binding offer deadline is 2026-12-09, and any offer must stay open to 2026-12-14. Roughly 25-30% weight on a bid at +29% is assumed, with the remainder at standalone value near NTA with some de-rating risk. The result is netted down to +3% because the standalone price is uncertain. Highly sensitive.
- `expected_return_build` = 0.08 (Cat B) — E(R) is approximately 2.2% yield plus 3% growth plus 3% event-driven multiple change, rounded up to 8%. Derived estimate, not observed.
- `risk_free_rate` = 0.0423 (Cat A) — DTB3 3-month T-bill at 4.23% on 2026-12-04. It is a USD rate, so it is a proxy for an AUD investor.
- `expected_market_return` = -0.0415 (Cat B) — IASP.L trailing 5.18-year annualised log return of -4.15% from calculate_benchmark_return. It is GBP-denominated and absorbs FX co-movement. A negative Rm makes CAPM alpha mechanically flattering.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `beta_quality` = 0.617 (Cat B) — 252-day beta of 0.617 with a correlation of only 0.175 to IASP.L. The estimate is weak and is also distorted by takeover-driven price moves.
- `gearing_data_gap` = not_captured (Cat C) — Gearing, interest cover and AFFO coverage were not in the retrieved Appendix 4E excerpt. Only the NTA figure was extracted. The leverage and coverage gates are therefore assessed on a data-gap basis (conservative assumption).

## Key Risks
- Binary event risk: AVID may not submit a binding offer by 9 Dec, or the board may reject it. The price could then fall toward or below NTA, which is roughly 15-20% downside.
- Elevated volatility of about 40% annualised and a weak beta (correlation 0.18 to IASP.L). Takeover-driven jumps make the statistics unreliable, and the Monte Carlo standard deviation of 27.6% is wide relative to the 7.9% expected return.
- Low cash yield of about 2.2% sits below the 4.23% T-bill rate and DPU was flat at 9.6c in FY26. Total return depends on capital appreciation.
- Data gaps: gearing, interest cover and AFFO coverage were not extracted from the Appendix 4E excerpt (which is 104 days old). The leverage and coverage gates are therefore unverified, and the leverage gate carries a one-step conservative reduction. The Peet acquisition adds integration and funding risk.
- Currency-basis noise: IASP.L is GBP-denominated, so beta, Rm (negative at -4.15%) and CAPM alpha are noisy and alpha is overstated. The Rf uses a USD T-bill as an AUD proxy. This is a live (non-backtest) directional analysis.

## Invalidation Condition
Exit if AVID withdraws or lets its non-exclusive proposal lapse after the 9 December 2026 binding offer deadline, with no replacement bidder, and INA trades below NTA of A$4.28. Also exit if filings show gearing above 40% or distribution coverage below 1.0x AFFO, or if Peet integration needs unplanned equity funding.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
