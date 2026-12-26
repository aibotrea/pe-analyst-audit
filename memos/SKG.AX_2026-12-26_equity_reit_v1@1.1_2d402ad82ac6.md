# Specialist Memo — SKG.AX

**Memo ID**: `SKG.AX_2026-12-26_equity_reit_v1@1.1_2d402ad82ac6`
**Ticker**: SKG.AX (Storage King Group)
**Market**: Australia
**Sector**: Industrial/Logistics
**As of**: 2026-12-26
**Framework**: equity_reit_v1@1.1
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
Storage King Group is a self-storage stapled security trading at about a 35% discount to its $1.77 NTA, with gearing of 33.7% inside its 25-40% target range and internalisation of management completed on 30 June 2026. The 5.37% trailing yield overstates income, because FY27 guidance of 4.50c cuts the forward yield to about 3.9%. It is below the 4.34% T-bill rate, so the return depends on growth and a narrowing of the NTA discount. The E(R) of 7.4%, with a PGain of 68% and low beta of 0.51 against VAP.AX, supports only low conviction. Alpha of 3.6% is a supporting input only. The 4.34% T-bill rate is above the 3.26% Rm, so CAPM required return is below the risk-free rate and alpha is flattered.

## Quantitative Chain

- E(R): 0.0740
- Std dev: 0.1539
- P-gain: 0.6831
- CAPM alpha: 0.0361
- Beta: 0.5126
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0326 (trailing 5-year total return)
- CAPM required return: 0.0379 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Occupancy slips below 88% on sector discounting and a weak New Zealand economy. Rolling-off hedges push debt costs above guidance and DPU falls below the 4.5c guidance. The NTA discount widens as cap rates expand by about 25bp from a higher-for-longer rate regime, and stagflation pressure on consumer demand adds to this.
- **base**: E(R)=0.0740
  - Central case as built: 3.9% forward yield on 4.5c guidance, 2% growth, and 1.5% from a partial narrowing of the NTA discount. Occupancy is stable near 90% and gearing stays within the 25-40% range.
- **bull**: E(R)=0.2000
  - Occupancy recovers toward 92% and New Zealand earnings recover after the completed capital works. Internalisation savings and development-pipeline yields exceed expectations, and the discount to NTA of about 35% narrows materially, to about 20%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 33.7% at 2026-06-30 (other), test below 40% (house convention); filing 37434; the text read does not define the ratio
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info [override_applied=-1]
  - scored in code: not measurable: no FFO figure and DPU for the same period
  - override reason: The block cannot measure coverage because no FFO figure is available for the same period as the DPU. The filing guides FY27 DPU down to 4.50c from 6.20c, about a 27% cut, and widens the payout range to 80-100%, so the margin of safety is thinner. I apply a one-step override.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 37434 filed 2026-08-14 (extraction 292, bl179-v4.1)
- leverage 33.7% (other) at 2026-06-30; limit 40% (house convention)
- DPU 6.20 cents per security (full_year to 2026-06-30)
- trailing yield 5.37% on close 1.1549999713897705 (2026-12-24)

## Key Assumptions
- `trailing_distribution_yield` = 0.0537 (Cat A) — Fundamentals block, filing 37434, 2026-08-14: FY26 DPU of 6.20c over the 2026-12-24 close of AUD 1.155. It is not used as the yield input, because FY27 guidance is much lower.
- `forward_distribution_yield` = 0.039 (Cat B) — FY27 distribution guidance of 4.50c per security (SKG.AX 2026-08-14 FY26 Results Announcement) over the AUD 1.155 close. The 2026-12-09 Appendix 3A.1 declares a 2.25c half-year distribution, which is consistent with 4.5c a year. This replaces the trailing 5.37% yield in E(R).
- `growth_component` = 0.02 (Cat C) — Assumed 2% a year of NTA and earnings growth. It rests on RevPAM growth of 2.7% in Australia, a $78m reinvestment pipeline and cost savings from internalisation, offset by a weak New Zealand economy and sector discounting. A retained-earnings payout of 80-100% supports some NTA growth. Sensitivity is shown in the scenarios.
- `multiple_change_component` = 0.015 (Cat C) — Assumed partial narrowing of the price discount to NTA. NTA is $1.77 per security (fundamentals block, filing 37434, 2026-06-30) against a close of 1.155, a discount of about 35%. Only about 1.5% of return is assumed because the cut in distributions and the fall in occupancy justify some of the discount.
- `expected_return_build` = 0.074 (Cat B) — E(R) = 3.9% forward yield + 2.0% growth + 1.5% multiple change = 7.4%.
- `occupancy` = 0.902 (Cat A) — Fundamentals block, filing 37434, 2026-08-14: Total Established portfolio occupancy at 2026-06-30. The FY26 results text says this is down 100bp on FY25.
- `gearing` = 0.337 (Cat A) — Fundamentals block, filing 37434, 2026-08-14: gearing of 33.7% at 2026-06-30, within the issuer's 25%-40% target range. The block says the ratio definition is not stated and a cross-check was not possible. The 40% test is a house convention, not a regulatory limit.
- `cost_of_debt` = 0.031 (Cat A) — Fundamentals block, filing 37434, 2026-08-14: FY26 average cost of debt of 3.1%, or 4.2% including capitalised interest. The filing attributes the low figure to favourable historical hedges that are now rolling off, so the cost of debt is expected to rise.
- `risk_free_rate` = 0.0434 (Cat A) — 3-month T-bill (DTB3) at 4.34% on 2026-12-22 from get_tbill_rate. It is a USD rate used as the platform's risk-free proxy for an AUD security.
- `backtest_rf_note` = live (Cat A) — Run is live (backtest_mode=False), so the live DTB3 value is used with no backtest assumption.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 261 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Distribution reset: FY27 guidance of 4.50c is about 27% below FY26's 6.20c on interest headwinds and a payout ratio range widened to 80-100%. The 3.1% average cost of debt benefited from hedges that are now rolling off, so further earnings pressure is possible.
- Operating softness: occupancy fell 100bp to 90.2%, New Zealand RevPAM fell 11.7% and the filing cites elevated discounting and more competition across the sector.
- Coverage could not be measured because the fundamentals block has no FFO figure for the same period as the DPU. Gearing of 33.7% could not be cross-checked against borrowings and total assets. The 40% test is a house convention, not a regulatory limit.
- Sponsor and governance transition: Abacus Group, the former manager, ceased to be a substantial holder on 2026-12-04, and internalisation is new, so cost savings are unproven.
- Market-input noise: beta of 0.51 rests on a correlation of only 0.42, and Rm of 3.26% is below Rf, which flatters alpha. Only recent ASX filings were available and a news search for the past 90 days returned nothing.

## Invalidation Condition
Exit if total established occupancy falls below 88% or New Zealand RevPAM keeps declining for two consecutive reporting periods. Exit if the declared distribution falls below the 4.50c FY27 guidance or the payout ratio exceeds 100% of recurring earnings. Exit if gearing rises above the 40% top of the target range without a funded deleveraging plan.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
