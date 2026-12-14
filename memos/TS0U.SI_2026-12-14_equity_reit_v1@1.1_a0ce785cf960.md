# Specialist Memo — TS0U.SI

**Memo ID**: `TS0U.SI_2026-12-14_equity_reit_v1@1.1_a0ce785cf960`
**Ticker**: TS0U.SI (OUE Real Estate Investment Trust)
**Market**: Singapore
**Sector**: Diversified (Commercial/Hospitality)
**As of**: 2026-12-14
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
OUE REIT offers a 7.6% trailing yield against a 4.26% T-bill rate, with the units trading about 40% below NAV per unit of S$0.55. The 1H 2026 distribution was fully covered by recurring earnings (0% non-recurring). Leverage of 42.1% is within the 50% MAS limit, and interest cover is 2.9x. The OU Monte Carlo gives a 12-month PGain of about 70% with high volatility (22%), which supports moderate conviction. A short WALE of 2.1 years, tenant transitions at Downtown Office and the debt-funded Sydney stake acquisition limit upside to conviction. Beta of 0.25 against IASP.L (correlation 0.13) is low and the currency-basis caveat applies.

## Quantitative Chain

- E(R): 0.0800
- Std dev: 0.1519
- P-gain: 0.6992
- CAPM alpha: 0.0580
- Beta: 0.2484
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Stagflation or higher-for-longer rate path: SGD rates and cap rates rise and the price-to-NAV discount widens. OUE Downtown Office downtime extends, so DPU falls about 8%. Debt-funded acquisitions (the Salesforce Tower stake) push leverage above 45% and interest cover toward 2.5x.
- **base**: E(R)=0.0800
  - Central case as built: 7.64% yield, DPU growth of -0.5%, 1pp multiple re-rating. Leverage stays near 42%, and Crowne Plaza proceeds and hospitality growth offset the office tenant transition.
- **bull**: E(R)=0.2000
  - Office rent reversion of about 5% and a faster re-leasing of Downtown Office. Capital recycling is accretive, leverage falls toward 37%, and the price-to-NAV gap narrows meaningfully (multiple change of about +8pp), lifting DPU and price.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 42.1% at 2026-09-30 (regulatory), test at or below 50% (regulatory limit); filing 29207
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (the filing's distribution statement shows what the distribution is made of; no non-recurring part), pass up to 10%, flag up to 25%; filing 15322
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 15322 filed 2026-07-22 (extraction 321, bl179-v4.1)
- filing 29207 filed 2026-10-21 (extraction 257, bl179-v4.1)
- leverage 42.1% (regulatory) at 2026-09-30; limit 50% (regulatory limit), interest cover 2.9 times
- distribution not paid from recurring earnings: 0% (the filing's distribution statement shows what the distribution is made of; no non-recurring part)
- DPU 1.26 (half_year to 2026-06-30)
- trailing yield 7.64% on close 0.33000001311302185 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0764 (Cat A) — Trailing yield from the fundamentals block, filing 15322, 2026-07-22: 1H 2026 DPU of 1.26 cents annualised to 2.52 cents, divided by the 2026-12-14 close of S$0.33.
- `dpu_growth_12m` = -0.005 (Cat C) — Assumption. The Q3 2026 business update (filing 29207, 2026-10-21) flags occupancy moderation over the next 12-15 months from planned tenant transitions at OUE Downtown Office. Q3 NPI was S$32.0m, down from S$32.5m. This is partly offset by hospitality NPI growth of about 12% and 4.7% Singapore office rent reversion. Sensitivity is shown in the bear and bull scenarios.
- `multiple_change` = 0.01 (Cat C) — Assumption of a small re-rating. The close of S$0.33 is about 40% below NAV per unit of S$0.55 (fundamentals block, filing 29207, 2026-09-30). Management targets closing the price-to-book gap. Only 1pp is assumed because the catalysts (Crowne Plaza divestment, Salesforce Tower stake) are not yet proven accretive.
- `expected_return` = 0.08 (Cat B) — E(R) = 7.64% yield - 0.5% DPU growth + 1.0% multiple change, rounded to 8.0%. A derived estimate.
- `leverage` = 0.421 (Cat A) — Fundamentals block, filing 29207, 2026-10-21: aggregate leverage 42.1% at 2026-09-30, against the 50% MAS limit. Interest cover is 2.9x against the 1.5x minimum. The platform's borrowings/total assets check was 34.7% at 2026-06-30 because the issuer's ratio includes a share of JV debt; the issuer's figure is used. The Q3 update gives a pro forma leverage of 37.1% if Crowne Plaza proceeds repay debt.
- `wale` = 2.1 (Cat A) — Fundamentals block, filing 29207, 2026-09-30: portfolio WALE of 2.1 years by gross rental income. This is short. Debt maturity is 2.9 years, 69.4% of debt is fixed or hedged, and cost of debt is 3.6%.
- `risk_free_rate` = 0.0426 (Cat A) — get_tbill_rate DTB3 3-month T-bill, 4.26% observed on 2026-12-11. This is a USD rate and is used as the platform's standard Rf.
- `expected_market_return` = -0.0403 (Cat B) — Trailing annualised log return of IASP.L over 1260 trading days (about 5.2 years), from calculate_benchmark_return. GBP-denominated, so it absorbs FX noise.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between SGD and GBP. Treated as Category B input. CAPM alpha inherits the same currency noise.

## Key Risks
- Short WALE (2.1 years) with the Q3 update flagging occupancy moderation over the next 12-15 months at OUE Downtown Office. DPU could fall if re-leasing is slower or at weaker rents.
- The Salesforce Tower stake acquisition (about A$864m per press reports) could raise leverage above the current 42.1% and weigh on interest cover (2.9x), depending on funding. Pro forma leverage depends on completion and use of the Crowne Plaza proceeds.
- Elevated volatility (22%) and a wide discount to NAV, which may persist. Higher rates or cap-rate expansion would hurt unit price and refinancing costs (2.9-year debt maturity, 30.6% unhedged).
- Beta (0.25, correlation 0.13) and CAPM alpha are computed against a GBP-denominated benchmark and are noisy. The 5-year IASP.L return is negative, which mechanically inflates alpha. Live-mode analysis uses a simple annualised half-year DPU (1H DPU x2) for the yield, which may differ from the true full-year DPU.

## Invalidation Condition
Exit if the next reported distribution shows DPU falling more than 10% half-on-half, or a rising share paid from non-recurring sources. Also exit if aggregate leverage rises above 45% or interest cover falls below 2.0x after the Sydney stake acquisition. A further fall in portfolio WALE below 1.5 years without replacement leases at Downtown Office would also invalidate the thesis.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
