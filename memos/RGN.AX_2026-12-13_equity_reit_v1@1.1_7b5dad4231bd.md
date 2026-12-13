# Specialist Memo — RGN.AX

**Memo ID**: `RGN.AX_2026-12-13_equity_reit_v1@1.1_7b5dad4231bd`
**Ticker**: RGN.AX (Region Group)
**Market**: Australia
**Sector**: Retail (Neighbourhood/Supermarket-anchored)
**As of**: 2026-12-13
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
RGN owns an internally managed, supermarket-anchored neighbourhood retail portfolio with 98.1% occupancy, comparable NOI growth of 3.3% and 4.0% leasing spreads (FY26 results, filing 37283). Derived yield of about 5.8% (AFFO 14.1c on a AUD 2.42 close), plus guided 3% AFFO growth and no re-rating, gives E(R) of 8.8% against a 4.25% T-bill. The OU Monte Carlo gives PGain of about 80% and a simulated standard deviation of 10.5%. Beta of 0.40 against IASP.L (currency-basis caveat applies) points to lower sensitivity than the APAC REIT universe. Debt is 100% hedged at a 4.5% WACD, and the security trades about 6% below NTA. Conviction is 4 with no gate overrides, but both filing-based gates are info because the block has no leverage ratio or DPU.

## Quantitative Chain

- E(R): 0.0880
- Std dev: 0.1048
- P-gain: 0.7982
- CAPM alpha: 0.0795
- Beta: 0.4029
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0600
  - Higher-for-longer rates and an inflation or stagflation shock push cap rates out by 50bps and the discount to NTA widens to about 15%. Supermarket MAT growth slows and FY27 AFFO growth falls to about 1%. Refinancing margins reverse once the hedges roll off.
- **base**: E(R)=0.0880
  - Central case as built in the chain: yield of about 5.8% (derived from AFFO 14.1c), AFFO growth of 3.0% in line with FY27 guidance, occupancy stable near 98%, and no change in the multiple.
- **bull**: E(R)=0.1800
  - AFFO growth reaches 4-5% on turnover rent and 4%+ leasing spreads. Metro Fund growth and portfolio recycling add earnings, and the discount to the AUD 2.57 NTA closes, adding about 6% of re-rating.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
  - scored in code: not measurable: no leverage ratio found
  - override reason: The block found no leverage ratio, so the gate is info and not a failure. The FY26 results text says pro forma gearing is below the midpoint of the 30-40% target, with 100% hedged debt and AUD 200m undrawn capacity, so I apply no override.
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
  - scored in code: not measurable: no DPU found
  - override reason: The block found no usable DPU, so coverage against FFO cannot be measured and the gate is info. The FY26 results say AFFO of 14.1c is 100% distributed. FFO of 16.0c is above AFFO, which suggests recurring earnings cover the distribution. No override is applied.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 37283 filed 2026-08-18 (extraction 288, bl179-v4.1)

## Key Assumptions
- `last_close` = 2.42 (Cat A) — Latest stored close for RGN.AX on 2026-12-11 (AUD 2.42), from get_stored_prices.
- `distribution_yield` = 0.058 (Cat B) — The fundamentals block gives no usable DPU and no trailing yield. I derived the yield from RGN.AX 2026-08-18 FY26 Results Announcement (filing 37283), which reports AFFO of 14.1c per security with 100% distributed. That makes DPU about 14.1c, and 14.1c / AUD 2.42 is about 5.8%. This is my derivation, not an issuer-stated DPU.
- `dpu_growth` = 0.03 (Cat B) — FY27 guidance in RGN.AX 2026-08-18 FY26 results: AFFO growth of 3.0% to 14.5c, with a payout of about 100% of AFFO. I use the guidance as stated, with no uplift. FY26 comparable NOI growth was 3.3% and FFO growth 3.2%. Guidance depends on market conditions staying unchanged.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The security trades at about a 6% discount to the fundamentals block's NTA of AUD 2.57 (30 Jun 2026). I do not underwrite closure of that discount. Sensitivity: closing it fully would add about 6 percentage points to E(R). A widening of 5% would subtract about 5 points.
- `expected_return_build` = 0.088 (Cat B) — E(R) = yield 5.8% (B) + growth 3.0% (B) + multiple change 0% (C) = 8.8%.
- `occupancy` = 0.981 (Cat A) — Fundamentals block, filing 37283, 2026-08-18: portfolio occupancy 98.1% at 2026-06-30, up from 97.5% in FY25.
- `nta_per_security` = 2.57 (Cat A) — Fundamentals block, filing 37283, 2026-08-18: NTA AUD 2.57 per security at 2026-06-30, up 4.0% from FY25.
- `debt_cost_hedging` = 0.045 (Cat A) — Fundamentals block, filing 37283, 2026-08-18: WACD 4.5% pa, 100% of debt hedged or fixed at an average 2.9% before margin. Over AUD 1bn was refinanced at improved margins.
- `leverage_status` = not_stated_in_block (Cat A) — The fundamentals block found no leverage ratio, so the gate is info. The issuer's target range is 30-40%. The FY26 results text (filing 37283, 2026-08-18) says pro forma gearing is below the midpoint of that range and over AUD 200m of debt capacity is undrawn. This is qualitative and no figure is stated. The 40% test is a house convention, not a regulatory limit.
- `risk_free_rate` = 0.0425 (Cat A) — DTB3 3-month T-bill rate 4.25% on 2026-12-10, from get_tbill_rate.
- `expected_market_return` = -0.042 (Cat B) — Trailing 5y annualised log return of IASP.L (1260 trading days, 5.18 years observed), from calculate_benchmark_return. It is GBP-denominated and absorbs FX noise. The negative figure makes CAPM alpha look more favourable, so alpha is treated as a supporting input only.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- The fundamentals block has no leverage ratio and no DPU, so the leverage and distribution-coverage gates are info. Gearing is only described as below the midpoint of the 30-40% target, and the yield is my derivation from AFFO.
- Hedging: 100% of debt is hedged at an average 2.9% before margin, and this protection fades as hedges roll off. Refinancing at higher base rates would pressure AFFO growth and the NTA discount.
- Cap rate expansion if Australian or global rates stay higher for longer, and an inflation or stagflation shock that weakens supermarket-anchored retail spending and tenant sales.
- Beta and market return are measured against GBP-denominated IASP.L (correlation about 0.30). The negative 5y benchmark return (-4.2%) flatters CAPM alpha, so alpha is only a supporting input.
- FY27 guidance assumes no significant change in market conditions. Recent heavy substantial-holder filings (MUFG) and an active buy-back make the register volatile, and I could not read the bodies of those filings.

## Invalidation Condition
Exit if gearing is disclosed above 40%, or above the 30-40% target range, with no deleveraging plan. Exit if portfolio occupancy falls below 96% or comparable NOI growth turns negative for two consecutive reporting periods. Exit if the distribution payout exceeds AFFO, or AFFO guidance is cut materially below the FY27 target of 14.5 cents per security. Exit if the security's discount to NTA widens beyond about 15% on a fundamental deterioration in asset values.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
