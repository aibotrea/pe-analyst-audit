# Specialist Memo — INA.AX

**Memo ID**: `INA.AX_2026-12-15_equity_reit_v1@1.1_46175534a6e2`
**Ticker**: INA.AX (Ingenia Communities Group)
**Market**: Australia
**Sector**: Residential/Land Lease Communities
**As of**: 2026-12-15
**Framework**: equity_reit_v1@1.1
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
INA is a land-lease communities operator trading at about 0.81x NAV (A$3.48 against A$4.28) after a roughly 34% fall in the 7 to 11 December 2026 trading window. I read the fall as takeover interest fading after the AVID/Warburg Pincus process. The trailing 2.76% yield is below the 4.28% T-bill rate, so the return depends on DPU growth and a re-rating. Modelled E(R) is 7.8% against 50% volatility, giving a PGain of about 59% and CAPM alpha of 4.5 points. Alpha is a supporting input only, and Rm of 3.3% is below Rf. Conviction is Low (2/5), with a one-step reduction for management and capital-allocation uncertainty around the Peet acquisition, and leverage and coverage not measurable from the filings.

## Quantitative Chain

- E(R): 0.0780
- Std dev: 0.3416
- P-gain: 0.5885
- CAPM alpha: 0.0453
- Beta: 1.0606
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0333 (trailing 5-year total return)
- CAPM required return: 0.0327 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.3000
  - No re-rating, with the price staying at a 20%+ discount to NAV. The Peet integration and weak residential development conditions (high rates, affordability) pressure earnings. Gearing rises post-completion, and the distribution is cut as part of a stagflation-type rate shock. Valuation marks and cap rates move against the company, and volatility stays near 50%.
- **base**: E(R)=0.0780
  - Central case as built in the chain: yield 2.76%, DPU growth 2%, a 3% partial re-rating toward NAV. The Peet acquisition completes on 2027-01-04 without major disruption.
- **bull**: E(R)=0.3500
  - The discount to NAV of about 19% closes as the Peet integration shows cost and capital-partnership benefits (Flagstone JV). Land-lease earnings keep growing, and takeover interest returns at a premium to the current A$3.48.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
  - scored in code: not measurable: no leverage ratio found
  - override reason: The Appendix 4E gives no leverage ratio, so the gate cannot be scored. The 40% test is a house convention, not a regulatory limit. I treat the missing figure as a data gap rather than a failure and apply no override here.
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
  - scored in code: not measurable: no FFO figure and DPU for the same period
  - override reason: No FFO figure and DPU for the same period are available, so coverage cannot be measured. FY26 underlying profit of A$145.8m is a supporting data point only, and I do not treat it as a coverage figure. No override is applied.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass [override_applied=-1]
  - override reason: The evidence is mixed. Management is moving into the development-heavy Peet acquisition, and the AVID/Warburg Pincus process ended without a binding offer. The FY26 results carried A$6.5m of IT project costs and CAV remediation and penalty payments. One step down is applied for capital-allocation uncertainty.

## Fundamentals block
- filing 37118 filed 2026-08-25 (extraction 274, bl179-v4.1)
- DPU 9.6 (full_year to 2026-06-30)
- trailing yield 2.76% on close 3.4800000190734863 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0276 (Cat A) — Trailing yield from the fundamentals block, filing 37118, 2026-08-25: FY26 DPU of 9.6c divided by the 2026-12-14 close of A$3.48. The yield is high only because the price has fallen. DPU was flat year on year, with the interim cut 8% and the final raised 9%.
- `nav_per_unit` = 4.28 (Cat A) — Fundamentals block, filing 37118, 2026-08-25 (INA.AX Appendix 4E): net tangible assets per security A$4.28 at 2026-06-30, including right-of-use assets. The A$3.48 close is about a 19% discount to that figure.
- `dpu_growth_12m` = 0.02 (Cat C) — Assumed organic distribution growth of 2%. Land-lease rental escalation is partly offset by the Peet acquisition, which adds development earnings and takes in new equity or debt. FY26 DPU was flat and the distribution is not covered by a stated FFO figure. Sensitivity: 0% growth gives E(R) of about 5.8%, and 4% gives about 9.8%.
- `multiple_change` = 0.03 (Cat C) — Assumed partial re-rating of 3% toward NAV from the current ~0.81x price to NAV. It is capped because the price fell from A$5.27 on 2026-12-04 to A$3.48 on 2026-12-14. The fall followed the AVID/Warburg Pincus approach and trading halt of 2026-12-10, and I read it as the takeover premium leaving the price. Sensitivity: no re-rating gives E(R) of about 4.8%, and a full close of the NAV gap adds roughly 20 points.
- `expected_return` = 0.078 (Cat B) — E(R) is the sum of yield 2.76%, DPU growth 2% and multiple change 3%, rounded to 7.8%. This is a derived estimate.
- `risk_free_rate` = 0.0428 (Cat A) — get_tbill_rate DTB3 reading of 4.28% on 2026-12-14. This is the US 3-month T-bill, used as the platform's risk-free rate.
- `leverage_ratio` = not stated (Cat A) — Fundamentals block, filing 37118, 2026-08-25: no leverage ratio was found in the Appendix 4E, so the gate is info. Gearing was not estimated. The Peet acquisition completes on 2027-01-04, and any change in gearing is not visible in the data.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 261 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Leverage and distribution coverage cannot be scored: the Appendix 4E has no gearing ratio and no FFO/DPU pairing. The two filing-based gates are info, not pass. The Peet acquisition (completion 2027-01-04) may raise gearing and development exposure.
- Extreme volatility (50% annualised, with a one-day fall of about 25% on 2026-12-11). The takeover premium has been removed and a further re-pricing is possible. Weak residential development conditions (higher rates, affordability, weak consumer confidence) are flagged by the company in the Peet announcement.
- The trailing yield of 2.76% is below the 4.28% T-bill rate, and FY26 DPU was flat at 9.6c with an interim cut. Beta of 1.06 against VAP.AX has a correlation of only 0.39, so the beta and alpha estimates are noisy. Rm of 3.3% is below Rf, so alpha is flattered and is not a reason to own the name.
- The NAV is net tangible assets including right-of-use assets, dated 2026-06-30 and 112 days old at as_of. Any valuation moves since then are not captured, so the apparent 19% discount may overstate the real one.

## Invalidation Condition
Exit if gearing disclosed after the Peet completion on 4 January 2027 exceeds 40%, if the FY27 interim distribution is cut below 4.8 cents per security, or if there is a further NAV writedown or an equity raise at a price well below the A$4.28 net tangible assets per security. Exit too if the discount to NAV widens beyond 30% without a corporate-action explanation.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
