# Specialist Memo — RFF.AX

**Memo ID**: `RFF.AX_2026-12-16_equity_reit_v1@1.1_4b11a9fada3e`
**Ticker**: RFF.AX (Rural Funds Group)
**Market**: Australia
**Sector**: Agriculture/Diversified
**As of**: 2026-12-16
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
RFF is an Australian agricultural REIT trading at about 1.93 against an adjusted NAV of $3.22 per unit, a discount of about 40%, with a 6.1% trailing DPU yield. The FY26 DPU of 11.73 cents was in line with forecast, and pro forma gearing of 31.8% after contracted divestments sits within the issuer's 30-35% target. The OU Monte Carlo gives a 12-month expected return of about 8.4% with a PGain of 73.7%, and alpha is positive at 4.6% against a low beta of 0.34. Conviction is held at Moderate because actual gearing and distribution coverage cannot be confirmed from the filing, and the NAV discount may persist.

## Quantitative Chain

- E(R): 0.0850
- Std dev: 0.1321
- P-gain: 0.7373
- CAPM alpha: 0.0461
- Beta: 0.3447
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0314 (trailing 5-year total return)
- CAPM required return: 0.0389 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Asset divestments are delayed or completed below book value, so NAV is marked down. Rates stay higher for longer, or inflation rises with an AUD rate shock (a stagflation path), and agricultural cap rates widen. The discount to NAV widens, DPU is held flat, and the total return is negative.
- **base**: E(R)=0.0850
  - Central case as built: 6.08% yield, 1% growth and 1.5% narrowing of the NAV discount. Divestments complete and gearing settles near 31.8%.
- **bull**: E(R)=0.2000
  - Divestments are completed at or above book value and proceeds are used to cut debt or buy back units. The discount to the $3.22 NAV narrows sharply, with rent reviews supporting DPU growth of 2-3%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info [override_applied=-1]
  - scored in code: not measurable: only a pro forma ratio is stated
  - override reason: The filing states only pro forma gearing of 31.8%, after contracted divestments, so actual period-end gearing is not confirmed. The figure is inside the 30-35% target range and below the 40% house convention, but it depends on the sales completing. I apply one step down for that uncertainty.
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
  - scored in code: not measurable: no FFO figure and DPU for the same period
  - override reason: The filing gives no FFO figure for the same period as the DPU, so coverage cannot be measured. I do not estimate it and apply no override. The DPU of 11.73 cents was in line with forecast.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 36381 filed 2026-08-21 (extraction 277, bl179-v4.1)
- DPU 11.73 cents (full_year to 2026-06-30)
- trailing yield 6.08% on close 1.9299999475479126 (2026-12-14)

## Key Assumptions
- `distribution_yield` = 0.0608 (Cat A) — Trailing yield from the fundamentals block, filing 36381, 2026-08-21: full-year FY26 DPU of 11.73 cents divided by the 1.93 close on 2026-12-14.
- `dpu_growth` = 0.01 (Cat C) — Assumed 1% annual DPU/NAV growth from rent reviews, with an inflation-linked and fixed-escalator lease mix. Asset divestments are assumed to be dilutive, which keeps growth low. This is not a consensus figure. Sensitivity is covered in the bear and bull scenarios.
- `multiple_change` = 0.015 (Cat C) — Assumed partial narrowing of the discount to NAV over 12 months. Adjusted NAV is $3.22 per unit at 2026-06-30 (fundamentals block, filing 36381, 2026-08-21) against a 1.93 price, a discount of about 40%. Only about 1.5% of re-rating is assumed because the discount has persisted. It is a model assumption and could be zero or negative.
- `expected_return` = 0.085 (Cat B) — Yield 6.08% + growth 1.0% + multiple change 1.5%, rounded to 8.5%.
- `nav_per_unit` = 3.22 (Cat A) — Adjusted NAV per unit of $3.22 at 2026-06-30, fundamentals block, filing 36381, 2026-08-21.
- `gearing_pro_forma` = 0.318 (Cat A) — Pro forma gearing of 31.8% after contracted asset divestments, fundamentals block, filing 36381, 2026-08-21. This is not a reported actual gearing. The issuer's target range is 30-35%. The 40% test is a house convention, not a regulatory limit.
- `risk_free_rate` = 0.0428 (Cat A) — 3-month T-bill (DTB3) 4.28% on 2026-12-15 from get_tbill_rate. It is a USD rate applied to an AUD asset, so there is a currency-basis mismatch.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 260 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Gearing is stated only on a pro forma basis, after contracted divestments. Failure or repricing of the sales would leave gearing higher and could force further NAV write-downs.
- Distribution coverage is not measurable because the filing gives no FFO figure for the same period. DPU may rely on non-recurring or capital sources.
- The discount to NAV of about 40% may persist if the market doubts the book valuations of agricultural assets. Rising Australian rates could widen cap rates.
- The beta of 0.34 has a correlation of only 0.32 with VAP.AX and the Rm of 3.14% is below Rf of 4.28%. Alpha is therefore flattered and noisy and is not a reason to own the name. Rf is a USD T-bill applied to an AUD asset.
- The two filing-based gates have status info, so the leverage and coverage evidence is incomplete. Valuation of single-sector agricultural assets, such as water and farmland, may be concentrated and illiquid. The search news was limited to headlines from Kalkine.

## Invalidation Condition
Exit if the contracted divestments fail to complete or settle materially below book value, if reported actual gearing rises above 35% (the top of the issuer's target range) or above the 40% house convention, if FFO per unit does not cover DPU in the next results, or if the DPU is cut. Also exit if the discount to NAV persists alongside a lower reported NAV per unit than the $3.22 stated at 2026-06-30.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
