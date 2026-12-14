# Specialist Memo — APZ.AX

**Memo ID**: `APZ.AX_2026-12-14_equity_reit_v1@1.1_dc57a2305e1b`
**Ticker**: APZ.AX (Aspen Group)
**Market**: Australia
**Sector**: Residential/Affordable Housing (Land Lease & Parks)
**As of**: 2026-12-14
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Aspen Group owns affordable land-lease, lifestyle and park housing assets. FY26 delivered 10% DPS growth to 11.0 cents, NAV per security up 13% to AUD 2.88, and ICR of 6.2x, with management guiding to 12.0 cents for FY27. The trailing yield is only 2.38%, below the 4.26% T-bill rate, so returns depend on capital growth, and the stock trades at about 1.6x NAV. The OU Monte Carlo gives a 12-month return of about 5.3% with a 22% standard deviation and PGain of 59.5%, which supports moderate conviction. Beta of 0.93 against IASP.L carries the currency-basis caveat, and the large CAPM alpha of 8.9% mainly reflects the negative trailing benchmark return.

## Quantitative Chain

- E(R): 0.0540
- Std dev: 0.2210
- P-gain: 0.5947
- CAPM alpha: 0.0885
- Beta: 0.9306
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.2200
  - Higher-for-longer rates or an Australian downturn lead to P/NAV compression from about 1.6x towards 1.2-1.3x. Development profit and EPS guidance are missed, short-stay occupancy weakens, and the cost of debt rises while LTV climbs above 22% to fund development. A stagflation path with rising bond yields would add to this, and distribution growth stalls at about 2.4%.
- **base**: E(R)=0.0540
  - Central case as built: 2.38% trailing yield, 5% price growth (against 12.0c DPS guidance and strong NAV growth), and 2pts of multiple compression. LTV stays below 30% and ICR stays above 4x.
- **bull**: E(R)=0.2200
  - FY27 guidance is met or beaten (DPS 12.0c or higher, pre-tax EPS 26c+) and NAV keeps growing at 10%+. The premium to NAV holds or widens, rents keep rising 4-6% a year, and the development pipeline delivers at accretive yields.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
  - scored in code: not measurable: no leverage ratio found
  - override reason: The fundamentals block found no leverage ratio that passed its check, so the gate is info and not a failure. The filing body shows LTV of 22% and interest cover of 6.2x, well inside the 40% house convention, so I apply no override.
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
  - scored in code: not measurable: no FFO figure and DPU for the same period
  - override reason: Coverage is not measurable because the block has no FFO figure and DPU for the same period, so the gate is info and not a failure. The filing shows DPS of 11.0 cents against post-tax underlying EPS of 21.6 cents, a payout of about 51%, so I apply no override. The EPS includes development profit.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 36440 filed 2026-08-18 (extraction 289, bl179-v4.1)
- DPU 11.0 (full_year to 2026-06-30)
- trailing yield 2.38% on close 4.619999885559082 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0238 (Cat A) — Trailing yield from the fundamentals block, filing 36440, 2026-08-18: full-year FY26 DPU of 11.0 cents annualised over the 2026-12-14 close of AUD 4.62. Used unchanged as the yield component of E(R).
- `dpu_growth_guidance` = 0.09 (Cat B) — APZ.AX 2026-08-18 results filing: management FY27 DPS outlook of 12.0 cents versus 11.0 cents in FY26 (about +9%). Guidance, not a delivered figure. It is not added to E(R) separately, and is partly captured in the 5% growth assumption below.
- `price_growth_assumption` = 0.05 (Cat C) — 12-month capital growth assumption. Management guides FY27 pre-tax EPS of 26.1 cents versus 21.8 cents (about +20%) and NAV rose about 13-14% in FY26 (APZ.AX 2026-08-18 results). I haircut this heavily because development profit is not recurring and a tax rate of 10-15% starts in FY27. Sensitivity: each 1pt change in growth moves E(R) by 1pt (see bear and bull).
- `multiple_change` = -0.02 (Cat C) — Price AUD 4.62 against NAV per unit AUD 2.88 (fundamentals block, filing 36440, 30 June 2026, excluding DTL) is about 1.60x P/NAV. I assume 2pts of multiple compression over 12 months as the premium partly mean-reverts. There is no peer-based derivation. Sensitivity: full reversion to 1.3x NAV would be roughly -19%.
- `expected_return_build` = 0.054 (Cat C) — E(R) = yield 2.38% + growth 5.0% + multiple change -2.0%, rounded to 5.4%. Components are A, C and C respectively.
- `gearing_from_filing` = 0.22 (Cat A) — LTV of 22% at 2026-06-30 (up from 17%) from the APZ.AX 2026-08-18 results filing body. The fundamentals block found no leverage ratio that passed its check, so the leverage gate is info. The 22% figure is shown for context, is not used to score the gate, and sits well below the 40% house convention.
- `interest_cover` = 6.2 (Cat A) — Fundamentals block, filing 36440, 2026-08-18: ICR 6.2x at 2026-06-30, as defined in debt facility covenants (4.6x prior year).
- `interim_distribution` = 0.06 (Cat A) — APZ.AX 2026-12-14 ASX Appendix 3A.1: AUD 0.06 per security for the six months ending 2026-12-31, ex-date 2026-12-30, payment 2027-02-26. Body truncated, so the funding source of the distribution is not visible.
- `risk_free_rate` = 0.0426 (Cat A) — 3-month T-bill (DTB3) 4.26% on 2026-12-11 from get_tbill_rate. A USD rate is used as the platform convention for an AUD asset.
- `expected_market_return` = -0.0403 (Cat B) — Trailing 5y (1260-day) annualised log return of IASP.L, from calculate_benchmark_return as at 2026-12-14. GBP-denominated, so it absorbs FX co-movement. A negative trailing market return makes CAPM alpha mechanically large.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `beta_value` = 0.9306 (Cat B) — 252-day beta versus IASP.L with correlation of only 0.33, so the estimate is noisy. Currency-basis caveat applies.
- `coverage_data_gap` = not_measurable (Cat A) — Fundamentals block: no FFO figure and DPU for the same period were available, so distribution coverage is info. I do not estimate it. The filing reports underlying EPS of 21.6 cents post-tax against DPS of 11.0 cents, but this includes realised development profit of $33m, which is not recurring rental income.

## Key Risks
- Valuation: about 1.6x P/NAV and a 2.4% yield below the risk-free rate leave the stock exposed to multiple compression if rates stay high or growth disappoints.
- Earnings quality: FY26 underlying EPS includes $33m of realised development profit, which is not recurring. A slower development cycle or lower land-lease sales would hit EPS and DPS growth, and a 10-15% effective tax rate starts in FY27.
- Leverage is rising (LTV 17% to 22%) to fund acquisitions and development. The leverage and coverage gates were scored info because the block has no usable ratio or FFO figure, so these are not confirmed from the block. The 22% LTV is only a filing-body figure.
- Volatility is high at 32.5% annualised, and beta is statistically weak (correlation 0.33 with a GBP-denominated benchmark). The currency basis makes alpha and expected market return unreliable, and the negative trailing market return (-4.0%) inflates alpha.
- Short-stay occupancy was mixed in FY26 because of refurbishments and higher rent pushes, and the Dec 2026 interim distribution body was truncated, so the funding source is not verified. Most recent filings had no parsed body (7 of 9 pending or skipped), so the sponsor-quality gate is info.

## Invalidation Condition
Exit if FY27 interim results show DPS tracking clearly below the 12.0 cent guidance or underlying earnings falling materially short of guidance, if LTV rises above 35-40% or interest cover falls below 3x, or if P/NAV compresses sharply with NAV per security declining. Any of these would undermine the case for capital growth that the 2.4% yield cannot support on its own.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
