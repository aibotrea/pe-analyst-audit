# Specialist Memo — DXS.AX

**Memo ID**: `DXS.AX_2026-12-18_equity_reit_v1@1.1_c8b3e0cd5442`
**Ticker**: DXS.AX (Dexus)
**Market**: Australia
**Sector**: Diversified/Office
**As of**: 2026-12-18
**Framework**: equity_reit_v1@1.1
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
Claim: over the next 12 months Dexus holds its FY26 distribution of 37.0 cents and grows it about 2%, with look-through gearing staying inside the issuer's 30-40% target range. That would deliver a return of about 8%, of which the 5.83% trailing yield is most. Gearing was 33.4% at 2026-06-30, with 4.2 years of debt maturity and 91% hedged, so the balance sheet has room to absorb some valuation pressure without forcing a cut. The reported payout ratio is 82.1%. That is consistent with the above-average conviction, though coverage itself is not measured. The security trades about 29% below its reported NTA of 8.92 AUD. I read that as the market doubting office valuations, and I assume only +0.5% of it closes. What would close it is firmer transaction evidence at or near book value and lower rates, as in the bull case. If the discount stays put, the yield and 2% growth (a Category C assumption) carry the return. The claim fails if the distribution is cut, gearing moves toward 40%, or reported NTA falls. The simulation (8.3% return, PGain 71.8%) uses the same Category C inputs, so I treat it as a consistency check and not as independent support.

## Quantitative Chain

- E(R): 0.0833
- Std dev: 0.1430
- P-gain: 0.7183
- CAPM alpha: 0.0441
- Beta: 0.5912
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0366 (trailing 5-year total return)
- CAPM required return: 0.0392 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Office valuations are written down and cap rates widen about 50bps. Higher-for-longer rates and stagflation lift funding costs. DPU growth is -2% and the NTA discount widens, a -4% multiple effect. Gearing drifts toward the 40% convention and the distribution is cut. The -8% is a scenario input. The listed components (5.83% yield, -2% growth, -4% multiple) sum to far less negative, and the gap stands for the distribution cut and the price effect of the write-downs. I have not sized either, because the memo holds no data to do so.
- **base**: E(R)=0.0833
  - Central case as built in the chain. Yield is 5.83%, DPU growth 2%, a minimal +0.5% re-rating, gearing stable near 33%, and debt about 91% hedged. The NTA discount mostly persists, so the return is largely the distribution.
- **bull**: E(R)=0.1900
  - Rate cuts and firmer transaction evidence narrow the roughly 29% NTA discount, giving +8% from the multiple. DPU growth is 4% from leasing and funds management earnings, and cap rates are stable to tighter. The listed components (5.83% yield, 4% growth, 8% multiple) sum to a little under the stated 19%. The remainder is not itemised.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 33.4% at 2026-06-30 (look_through), test below 40% (house convention); filing 36945
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
  - scored in code: not measurable: no FFO figure and DPU for the same period
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Fundamentals block
- filing 36945 filed 2026-08-20 (extraction 282, bl179-v4.1)
- leverage 33.4% (look_through) at 2026-06-30; limit 40% (house convention)
- DPU 37.0 cents per security (full_year to 2026-06-30)
- trailing yield 5.83% on close 6.349999904632568 (2026-12-18)

## Key Assumptions
- `distribution_yield` = 0.0583 (Cat A) — Trailing yield from the fundamentals block, filing 36945, 2026-08-20: FY26 DPU of 37.0 cents annualised over the 6.35 AUD close on 2026-12-18. This is the largest part of the base-case return.
- `dpu_growth` = 0.02 (Cat C) — Assumed 12-month distribution/earnings growth of 2%: roughly inflation-linked rent reviews, offset by a modest drag from office income. This is my assumption, not consensus, and it is not verified against occupancy, lease expiry or incentive data. The sensitivity is in the bear (-2%) and bull (4%) cases.
- `multiple_change` = 0.005 (Cat C) — Small re-rating assumption of +0.5%. The security trades about 29% below the reported NTA of 8.92 AUD (fundamentals block, filing 36945, 2026-08-20). I read the discount as the market doubting office valuations and cap rates. I assume only a minimal part of it closes in 12 months, because closing it needs transaction evidence or rate relief that I cannot confirm today.
- `expected_return_build` = 0.0833 (Cat B) — E(R) = yield 5.83% + growth 2.0% + multiple change 0.5% = 8.33%. Only the yield is Category A. Growth and multiple change are Category C, so the return rests mainly on the distribution being maintained and growing slightly.
- `gearing` = 0.334 (Cat A) — Look-through gearing of 33.4% at 2026-06-30, including subordinated notes, from the fundamentals block, filing 36945, 2026-08-20. The issuer's target range is 30-40%. The 40% limit is a house convention, not a regulatory limit.
- `payout_ratio` = 0.821 (Cat A) — Distributions of $397.4m, or 37.0 cps, at a payout ratio of 82.1%, per the fundamentals block, filing 36945, 2026-08-20. The block has no FFO figure for the same period, so coverage cannot be measured. The earnings base of the 82.1% is not stated in the block.
- `nta_per_security` = 8.92 (Cat A) — NTA backing per security of 8.92 AUD at 2026-06-30, from the fundamentals block, filing 36945, 2026-08-20.
- `debt_profile` = 4.2y WADM, 91% hedged (Cat A) — Weighted average debt maturity of 4.2 years, and 91% of debt hedged through FY26, at 2026-06-30. Source: fundamentals block, filing 36945, 2026-08-20. The block does not give the refinancing schedule by year.
- `risk_free_rate` = 0.0429 (Cat A) — Latest 3-month US T-bill rate (FRED DTB3) of 4.29% on 2026-12-17. It is a USD rate applied to an AUD asset, so there is a currency mismatch against the Australian cash rate. I have no AUD rate in the memo to replace it, so I do not use the CAPM spread to support the investment case.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Office valuation risk. Cap-rate widening of about 50bps or further write-downs would cut NTA, lift gearing from 33.4% and could widen the NTA discount. The bear case assumes a -4% multiple effect. Annualised volatility is 21%.
- Office income risk. Occupancy, lease expiry profile and incentive levels drive the 2% DPU growth assumption. Tenant concentration also matters. I have not reviewed any of these, and the asset quality, sponsor and management gates are scored 'info' for that reason. Adverse findings would undermine the growth assumption.
- Distribution risk. Coverage could not be measured because the block has no FFO figure for the same period. The 82.1% payout ratio is reported, but its earnings base is unverified. A distribution cut is the main route to a loss in the bear case.
- Refinancing and funding cost. Higher-for-longer rates would raise interest costs as debt rolls. The 91% hedging and 4.2-year maturity cushion this, but the block gives no year-by-year refinancing schedule, so I cannot size the next 12-24 months.
- The NTA discount may not close. It rests on valuation and transaction evidence I cannot see, and if it persists the return is only yield plus modest growth.
- Method caveat. The 5-year Rm (3.66%) is below the Rf (4.29%), a USD T-bill applied to an AUD asset, and beta has a correlation of only 0.52 with VAP.AX. CAPM alpha is therefore flattered and noisy, and I give it no weight in the case for owning the name.

## Invalidation Condition
The thesis is invalidated if any of these is observed within 12 months of 2026-12-18: (1) look-through gearing above 40% at either of the next two reporting dates; (2) FY27 DPU more than 10% below the FY26 level of 37.0 cents, or any interim distribution cut of that size on an annualised basis; (3) the payout ratio rises above 100%, measured on the same earnings basis as the reported 82.1% (FFO is not available, so use the disclosed distributable earnings measure); (4) reported NTA below 8.92 AUD at two consecutive reporting dates on further valuation write-downs; (5) a 12-month total return worse than the bear-case -8%, measured from the 6.35 AUD close on 2026-12-18, with no improvement in the fundamentals to explain it.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
