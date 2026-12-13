# Specialist Memo — DCRU.SI

**Memo ID**: `DCRU.SI_2026-12-13_equity_reit_v1@1.1_e1352b9c085d`
**Ticker**: DCRU.SI (Digital Core REIT)
**Market**: Singapore
**Sector**: Data Centres
**As of**: 2026-12-13
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
DCRU.SI is a USD-denominated pure-play data-centre REIT sponsored by Digital Realty. It offers a trailing distribution yield of about 8.6%, 97% occupancy and a 4.3-year WALE, and the unit price is roughly 47% below NAV per unit. Leverage of 39.2% is inside the 50% regulatory limit and within the 35-40% target range, interest cover is 3.2x, and the distribution is fully covered by recurring earnings. The OU Monte Carlo gives a 12-month simulated return of 11.4% with a PGain of about 75%. Conviction is trimmed to 3 for concentration in 11 assets, the unexplained price weakness since July, and the pending related-party portfolio transaction. The beta of 0.28 against IASP.L (currency-basis caveat applies) reflects weak correlation, not low risk.

## Quantitative Chain

- E(R): 0.1150
- Std dev: 0.1665
- P-gain: 0.7536
- CAPM alpha: 0.0960
- Beta: 0.2785
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Linton Hall lease-up slips and the 2027 DPU guidance of 4.15-4.25 cents is missed, so DPU stays near 3.6 cents. Higher-for-longer USD rates (a stagflation-style pathway) lift refinancing costs above the 3.25-3.75% guided range when 30% of debt is floating. Cap rates widen about 50bps and the unit price discount to NAV widens beyond 47%. The unit price falls roughly 20% against an 8.6% yield.
- **base**: E(R)=0.1150
  - Central case as built in the chain: 8.57% yield, 3% DPU growth (a haircut to management guidance), no multiple change. Occupancy stays near 97%, leverage stays in the 35-40% target range, and buy-backs continue.
- **bull**: E(R)=0.2800
  - Full delivery of the 2027 DPU guidance (about 17% growth at the midpoint) after the pending transaction closes. Strong data-centre demand drives mid-single-digit rental reversions. The discount to NAV narrows from about 47% to about 30%, and buy-backs at a discount to NAV add further accretion.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 39.2% at 2026-06-30 (regulatory), test at or below 50% (regulatory limit); filing 16307
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (the filing's distribution statement shows what the distribution is made of; no non-recurring part), pass up to 10%, flag up to 25%; filing 16307
- `asset_quality_concentration` — status=pass [override_applied=-1]
  - override reason: Occupancy of 97.3% and WALE of 4.3 years are healthy. But the portfolio is only 11 data centres, so single-asset and single-tenant-ecosystem exposure is high, and the stored bodies give no top-3 concentration figure. A pending sale of two assets to the sponsor's group adds uncertainty on terms and NAV, so I take one step off conviction.
- `management_alignment` — status=pass

## Fundamentals block
- filing 16307 filed 2026-07-29 (extraction 314, bl179-v4.1)
- filing 30255 filed 2026-10-28 (extraction 246, bl179-v4.1)
- leverage 39.2% (regulatory) at 2026-06-30; limit 50% (regulatory limit), interest cover 3.2 times
- distribution not paid from recurring earnings: 0% (the filing's distribution statement shows what the distribution is made of; no non-recurring part)
- DPU 1.80 US cents (half_year to 2026-06-30)
- trailing yield 8.57% on close 0.41999998688697815 (2026-12-11)

## Key Assumptions
- `distribution_yield` = 0.0857 (Cat A) — Trailing yield from the fundamentals block, filing 16307, 2026-07-29: 1H2026 DPU of 1.80 US cents annualised to 3.6 cents, divided by the 2026-12-11 close of US$0.42.
- `dpu_growth_12m` = 0.03 (Cat C) — Forward DPU growth assumption. Management's 2027 guidance in DCRU.SI 2026-10-28 general_announcement (3Q2026 business update) is 4.15-4.25 US cents against a 3.60 run-rate, about 17% growth. That guidance is company-issued and depends on Linton Hall lease-up and a pending portfolio transaction whose terms are not in the stored bodies. I haircut it to 3% to allow for execution and funding risk. Sensitivity is covered in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The close of US$0.42 is about 47% below the NAV per unit of US$0.79 (fundamentals block, filing 16307, 2026-07-29). I do not underwrite discount closure in the base case. It is upside in the bull case.
- `expected_return_build` = 0.115 (Cat B) — E(R) = yield 8.57% (A) + DPU growth 3.0% (C) + multiple change 0% (C), rounded to 11.5%. This is a total-return estimate in USD.
- `aggregate_leverage` = 0.392 (Cat A) — Fundamentals block, filing 16307, 2026-07-29: aggregate leverage under the Property Funds Appendix was 39.2% at 2026-06-30, against the 50% regulatory limit and the issuer's 35-40% target range. The platform's own borrowings / total assets check gives 31.1%, which differs from the stated figure by 8.1 points. I use the issuer's stated figure. Interest cover is 3.2x against the 1.5x minimum.
- `operating_metrics` = occupancy 97.3%, WALE 4.3y, NAV/unit US$0.79, debt maturity 3.3y, 70% fixed or hedged, cost of debt 3.6% (Cat A) — Fundamentals block, filing 16307, 2026-07-29, as at 2026-06-30. The 3Q2026 update (filing 30255, 2026-10-28) says pro forma for the pending transaction, occupancy is about 99% and WALE about 5 years, with roughly two-thirds of debt hedged.
- `distribution_composition` = 0.0 (Cat A) — Fundamentals block, filing 16307, 2026-07-29: 0.0% of the distribution is not paid from recurring earnings. The distribution statement shows no non-recurring component.
- `risk_free_rate` = 0.0425 (Cat A) — get_tbill_rate, DTB3 = 4.25% on 2026-12-10. This is a USD rate and fits the USD-denominated cash flows.
- `expected_market_return` = -0.042 (Cat B) — Trailing 5-year annualised log return of IASP.L over 1260 days from calculate_benchmark_return. It is GBP-denominated and absorbs FX noise. It is a negative market return, so the CAPM hurdle is low and alpha is flattered.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between USD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `beta_value` = 0.2785 (Cat B) — 252-day beta versus IASP.L with correlation of only 0.13. The low beta mostly reflects weak co-movement with the benchmark, not low risk. Own-volatility of 24.5% is the better risk gauge.

## Key Risks
- Concentrated 11-asset data-centre portfolio with exposure to the sponsor's ecosystem and to a pending sale of two assets to the sponsor's group. Terms, pricing and funding are not visible in the stored filing bodies, and the sale may dilute or change DPU and NAV.
- The 2027 DPU guidance of 4.15-4.25 cents depends on the Linton Hall lease-up and the pending transaction closing. A miss would remove most of the forward growth, and the base case already haircuts it to 3%.
- Rate and refinancing risk. About 30% of debt is unhedged, debt maturity is 3.3 years, and USD rates are elevated (T-bill 4.25%). A higher cost of debt than the guided 3.25-3.75% would cut DPU, and cap-rate widening would pressure NAV.
- Estimation and data noise. IASP.L is GBP-denominated, so beta and Rm carry currency noise. Rm is negative, which flatters CAPM alpha. The platform's borrowings / total assets of 31.1% differs from the issuer's 39.2% aggregate leverage and the reason is not visible in the extracted rows. The price fell from US$0.505 at 30 June to US$0.42, and I found no stored explanation.

## Invalidation Condition
Exit if the pending portfolio transaction closes on terms that cut DPU or NAV materially, or if portfolio occupancy falls below 93% (now 97.3%) with the Linton Hall lease-up stalled. Also exit if aggregate leverage rises above 42% without a deleveraging plan, or if two consecutive distributions fall below 1.80 US cents with a non-recurring share above 10%.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
