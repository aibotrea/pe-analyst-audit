# Specialist Memo — ABG.AX

**Memo ID**: `ABG.AX_2026-11-30_equity_reit_v1@1.0_bdfcd8cb8d09`
**Ticker**: ABG.AX (Abacus Group)
**Market**: Australia
**Sector**: Diversified/Office (Commercial)
**As of**: 2026-11-30
**Framework**: equity_reit_v1@1.0
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
ABG is repositioning as a focused commercial REIT after agreeing to sell its Storage King stake (about A$284m). It trades at a reported discount to NTA, and an on-market buy-back is under way. The assumed 7.5% E(R) is mostly carried by a 6.5% yield, which is only modestly above the 4.17% US T-bill rate. Annualised volatility is high at 27%, and the OU Monte Carlo gives PGain of about 66% on a standard deviation of 18.4%. The FY27 distribution reset and unverified coverage and gearing data led to a one-step conviction downgrade, to Low (2), at a maximum 3% position. Beta of 0.57 against IASP.L carries a currency-basis caveat, and the correlation is only 0.24.

## Quantitative Chain

- E(R): 0.0750
- Std dev: 0.1837
- P-gain: 0.6568
- CAPM alpha: 0.0815
- Beta: 0.5690
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1400
  - The FY27 distribution reset goes deeper and AFFO coverage falls below 1.0x. Office valuations fall another 5-8% (cap rates widen 25-50bps). A stagflation-type rate shock keeps AUD yields high, gearing rises above 40%, and the discount to NTA widens.
- **base**: E(R)=0.0750
  - Central case as built: 6.5% yield, -1% growth drift, and 2% multiple re-rating. The Storage King proceeds cut debt, the buy-back continues, and office occupancy is stable.
- **bull**: E(R)=0.2400
  - RBA easing and tighter cap rates lift office values. The discount to NTA closes by 10-15% through the buy-back and capital recycling. The distribution proves sustainable, with coverage above 1.0x.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=info
- `distribution_coverage` — status=fail [override_applied=-1]
- `asset_quality_concentration` — status=info
- `management_alignment` — status=pass

## Key Assumptions
- `share_price` = 0.78 (Cat A) — Latest ASX close on 2026-11-30 of A$0.78 from get_price.
- `distribution_yield` = 0.065 (Cat C) — Forward cash yield assumption. News headlines (Kalkine, Sep 2026) refer to an 'FY27 distribution reset' and to the distribution being held in FY26. I could not verify the FY27 DPS guidance or the payout ratio from a filing body. 6.5% is a conservative placeholder. Sensitivity: each 1pt change in yield moves E(R) by 1pt, and the bear case assumes a deeper reset.
- `growth_component` = -0.01 (Cat C) — Assumes -1% per year of DPU/NTA drift. Office valuations are soft, the Storage King stake sale (reported at about A$284m, Capital Brief, Sep 2026) is dilutive to earnings, and cost cuts are partly offsetting. No consensus figure was available.
- `multiple_change` = 0.02 (Cat C) — Assumes 2% re-rating as the discount to NTA narrows, helped by the on-market buy-back (Appendix 3C lodged Oct 2026), proceeds from the Storage King sale used to reduce debt, and the pivot to a focused commercial REIT. Discount size not verified from a filing.
- `expected_return_build` = 0.075 (Cat B) — E(R) = yield 6.5% + growth -1.0% + multiple change +2.0% = 7.5%. Derived estimate whose components are mostly Category C.
- `risk_free_rate` = 0.0417 (Cat A) — FRED DTB3 3-month T-bill rate of 4.17% on 2026-11-27 via get_tbill_rate.
- `expected_market_return` = -0.043006 (Cat B) — Trailing 5.18-year annualised log return of IASP.L (1260 trading days) from calculate_benchmark_return. GBP-denominated, so it absorbs FX noise.
- `filing_data_gap` = disclosed (Cat B) — The stored ASX filing rows tagged ABG.AX on 2026-10/11 contain bodies from unrelated issuers (e.g., Atlantic Lithium, MPR Australia, Antilles Gold, IVE Group). They were ignored. Gearing, AFFO coverage, WALE and occupancy could not be sourced from issuer documents. The gates below are therefore based on headlines only.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- The FY27 distribution reset could be deeper than assumed, or AFFO coverage could fall below 1.0x. I could not verify DPS guidance or the payout ratio.
- Office valuation and cap-rate risk, and the high 27% volatility that goes with it. Higher-for-longer rates in Australia and the US could widen the discount to NTA.
- Gearing, WALE, occupancy and tenant concentration could not be verified because the stored filing bodies belong to unrelated issuers. Leverage could be near the 40% convention, or higher.
- Execution risk on the Storage King sale (earnings dilution, use of proceeds) and on the capital recycling and buy-back program.
- The currency-basis noise in beta and in the IASP.L market return (-4.3% annualised over 5 years) makes the CAPM alpha of 8.15% unreliable as a signal.

## Invalidation Condition
Exit if the FY27 distribution guidance is cut below the roughly 6.5% assumed yield or AFFO coverage falls below 1.0x for two consecutive reporting periods. Also exit if gearing rises above 40% after the Storage King proceeds, if office occupancy or valuations fall materially (cap rates widening by 50bps or more), or if the Storage King sale fails to complete.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
