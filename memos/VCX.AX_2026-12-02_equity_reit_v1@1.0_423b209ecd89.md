# Specialist Memo — VCX.AX

**Memo ID**: `VCX.AX_2026-12-02_equity_reit_v1@1.0_423b209ecd89`
**Ticker**: VCX.AX (Vicinity Centres)
**Market**: Australia
**Sector**: Retail
**As of**: 2026-12-02
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Claim: Vicinity can grow distributions about 2.5% over the next 12 months from CPI-linked rent escalators, modest comparable NOI growth and some development contribution, while AFFO covers the roughly 4.7% yield at 1.0x or better and gearing stays near 30%, well inside the 40% convention. If that holds, the yield plus growth gives about 7.2% with no re-rating. The claim is testable at the next results: DPS growth near 2.5%, comparable NOI positive, occupancy holding and gearing below 40%. The income spread is thin. The 4.7% yield sits only about 0.5 points above the 4.22% USD T-bill proxy, and no AUD cash rate was retrieved, so the income alone does not clearly pay for the risk. The return therefore depends on the growth assumption holding, and no Vicinity-specific leasing, sales or occupancy data supports it. DPS, gearing and coverage are unverified, which is why the distribution coverage and asset-quality gates stay at info. A rate-driven cap rate move of 25bp (about +/-5% on NAV) would outweigh a year of growth. Conviction is moderate for these reasons. CAPM alpha is not part of the case because the negative GBP benchmark return and the noisy beta (0.64, correlation 0.32) make it unreliable.

## Quantitative Chain

- E(R): 0.0720
- Std dev: 0.1562
- P-gain: 0.6759
- CAPM alpha: 0.0840
- Beta: 0.6358
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0900
  - Stagflation or higher-for-longer AUD rates push cap rates out by 25-50bps and compress P/NTA. Discretionary retail spending weakens and comparable NOI turns flat to negative. Distribution growth stalls near 0%, so the return is carried only by the yield while valuations fall. The David Jones tenancy issue or another anchor-tenant disruption weakens occupancy and income.
- **base**: E(R)=0.0720
  - Central case as built in the chain. Yield is about 4.7%, distribution growth is 2.5% from rent escalators, modest comparable NOI growth and some development contribution, cap rates are flat and gearing stays near 30%. This case holds only if AFFO keeps covering the distribution at 1.0x or better. Coverage is not verified.
- **bull**: E(R)=0.1900
  - RBA easing compresses cap rates by about 25bps and lifts P/NTA. Specialty sales growth drives comparable NOI growth of 4% or more. Development and capital recycling are accretive, giving distribution growth of about 4%. Most of the upside comes from the revaluation, not from income.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `share_price` = 2.54 (Cat A) — VCX.AX latest close of AUD 2.54 on 2026-12-02 from get_price.
- `distribution_yield` = 0.047 (Cat B) — Approx. AUD 0.12 annual distribution per security divided by the AUD 2.54 price. The DPS figure comes from my recollection of recent published guidance. The stored filings returned for VCX.AX belonged to unrelated issuers (Aristocrat, Mirvac, BCI and others), so it is not verified against an issuer filing. Treated as a derived estimate.
- `dpu_growth_12m` = 0.025 (Cat C) — Assumed 2.5% growth in distributions per security. The claim is that CPI-linked rent escalators on the leased base, modest comparable NOI growth and some development contribution are enough to deliver it while AFFO continues to cover the distribution at 1.0x or better. No Vicinity-specific occupancy, leasing spread, specialty sales or AFFO payout figure was retrieved, so this is an assumption and not an evidenced forecast. It is tested in the bear case (growth near 0%) and the bull case (growth of about 4%).
- `multiple_change` = 0.0 (Cat C) — Assumes flat cap rates and flat P/NTA over 12 months. The AUD rate path is uncertain. A 25bp cap rate move implies roughly +/-5% on NAV.
- `expected_return_build` = 0.072 (Cat C) — E(R) = 4.7% yield + 2.5% growth + 0% multiple change = 7.2%. Both the growth and multiple components are Category C, so most of the expected return rests on assumption and not on retrieved evidence.
- `risk_free_rate` = 0.0422 (Cat A) — DTB3 3-month US T-bill 4.22% dated 2026-12-01 from get_tbill_rate. This is a USD rate used as the platform risk-free proxy for an AUD asset, so there is a currency mismatch. No AUD cash or bond rate was retrieved, so the income spread over an AUD risk-free rate cannot be measured here.
- `expected_market_return` = -0.0431 (Cat B) — Trailing 5.18-year annualised log return of IASP.L from calculate_benchmark_return (1260-day lookback). The benchmark is GBP-denominated, so the figure absorbs currency effects. The negative figure lowers the CAPM required return and inflates alpha, so alpha carries no weight in the thesis.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `beta_value` = 0.6358 (Cat B) — 252-day beta vs IASP.L with correlation of only 0.32 across 258 observations. This is a low-confidence estimate.
- `leverage_gate_input` = 0.3 (Cat B) — Approx. 30% look-through gearing, from my recollection of recent Vicinity disclosures. It is not verified against a filing retrieved in this session. The AU convention is below 40%, which leaves about 10 points of headroom if the 30% figure is right.

## Key Risks
- Cap rate expansion from higher-for-longer AUD rates. A 25bp move is roughly 5% of NAV, which is more than the assumed 2.5% annual growth, and the thin spread of the 4.7% yield over the 4.22% risk-free proxy leaves little income cushion against it.
- Anchor-tenant and discretionary-spend risk. The David Jones update (price-sensitive announcement 2026-11-05, not read) and weaker consumer spending could pull specialty sales, occupancy and comparable NOI below what the 2.5% growth assumption needs.
- Distribution coverage and balance-sheet risk. If AFFO covers the distribution by less than 1.0x, or gearing is above the roughly 30% assumed, a distribution cut or equity-funded deleveraging would follow before any re-rating.
- Development and capital-recycling execution. Growth beyond rent escalators depends on projects and disposals that were not assessed here, so the development contribution to the 2.5% is unquantified.
- Data and method limits. DPS, gearing, coverage and occupancy are unverified because the stored filings were unrelated to VCX. Beta uses a GBP benchmark with 0.32 correlation, and the risk-free rate is a USD proxy, so the quantitative chain is a directional guide and not a backtest.

## Invalidation Condition
The thesis is invalidated by any of the following, observed within the 12-month horizon. (1) Look-through gearing above 40% at any reporting date. (2) AFFO coverage of distributions below 1.0x for two consecutive reporting periods, or any announced distribution cut. (3) Comparable NOI negative in a reporting period together with occupancy below 98%, which would break the link between rent growth and the 2.5% DPS growth assumption. The current occupancy figure is not in hand, so this level must be checked against the latest reported occupancy before it is used as a trigger. (4) A disclosed anchor-tenant failure, including the David Jones situation, that causes material income loss. (5) A share price fall of more than 20% within the horizon that is not matched by a fall in reported NTA or earnings, which would signal cap rate repricing or a thesis error that the fundamentals have not yet shown.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
