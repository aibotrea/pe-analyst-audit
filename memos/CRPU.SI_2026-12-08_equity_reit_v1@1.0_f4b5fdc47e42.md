# Specialist Memo — CRPU.SI

**Memo ID**: `CRPU.SI_2026-12-08_equity_reit_v1@1.0_f4b5fdc47e42`
**Ticker**: CRPU.SI (Sasseur Real Estate Investment Trust)
**Market**: Singapore
**Sector**: Retail (China outlet malls)
**As of**: 2026-12-08
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
CRPU.SI is a China outlet-mall REIT with low leverage (25.3%, ICR 6.8x), near-full occupancy (98.6%) and a trailing yield of roughly 10%, which is well above the 4.26% T-bill rate. It trades at about 0.74x NAV, and 1H26 DPU grew 10.2% YoY. The OU Monte Carlo gives a 12-month expected return of 7.9% and a PGain of 73.8%. Conviction is cut one notch from 4 to 3 because the 2026-11-24 sponsor letter on EMA payment obligations raises sponsor-quality doubt, the 2028 EMA expiry is approaching, and 2027 lease expiries are heavily concentrated. Beta against IASP.L is very low (0.07) and statistically weak, so the CAPM alpha has limited value.

## Quantitative Chain

- E(R): 0.0800
- Std dev: 0.1244
- P-gain: 0.7385
- CAPM alpha: 0.0434
- Beta: 0.0720
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - The sponsor disputes or fails to fund its EMA top-up and reimbursement obligations, or does not renew the EMA when it expires in March 2028. The 2027 lease renewals (about 73% of revenue) come in at lower rents. DPU falls 10-15%, P/NAV widens to 0.65x, and an RMB depreciation or China consumer slowdown adds to the drop.
- **base**: E(R)=0.0800
  - Central case as built in the chain: yield of about 10%, DPU growth of 2%, and a 4% drag from multiple contraction. Occupancy stays near 98%, leverage stays near 25%, and the sponsor honours the EMA.
- **bull**: E(R)=0.2200
  - The sponsor clarifies the EMA and renews it on the existing terms. 2027 renewals are completed at positive reversions, RMB strengthens, and the discount to NAV narrows from 0.74x towards 0.85x. DPU growth is 5% or more.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
- `sponsor_quality` — status=fail [override_applied=-1]
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `last_price` = 0.605 (Cat A) — CRPU.SI closing price of S$0.605 on 2026-12-08 from stored prices.
- `distribution_yield` = 0.1 (Cat B) — CRPU.SI 2026-08-14 half_yearly_results reported 1H26 DPU of 3.366 cents, up 10.2% YoY. Annualising gives about 6.7 cents, an 11.1% yield on S$0.605. I haircut this to 10% for seasonality and FX (RMB-denominated income). The DPU is Category A; the annualisation and haircut are my Category B derivation.
- `dpu_growth` = 0.02 (Cat C) — Assumed forward DPU growth of 2%. Support: 9M26 EMA rental income grew 3.4% in RMB per the CRPU.SI 2026-11-12 Q3 business update, but 3Q growth slowed to 1.6%. The RMB/SGD appreciation tailwind is not extrapolated. Sensitivity is in the bear and bull scenarios.
- `multiple_change` = -0.04 (Cat C) — Assumed 4% drag from multiple contraction or risk premium. The price is S$0.605 against NAV per unit of S$0.82 (1H26 results), about 0.74x P/NAV. I assume no re-rating, because the 2026-11-24 sponsor letter on EMA payment obligations (top-up and reimbursements) adds governance uncertainty and the price fell to about S$0.59 after it. Only the first part of the body was available, so I have not assessed its full substance.
- `nav_per_unit` = 0.82 (Cat A) — CRPU.SI 2026-08-14 half_yearly_results: NAV per unit S$0.82 at 30 Jun 2026 (age 116 days).
- `aggregate_leverage` = 0.253 (Cat A) — CRPU.SI 2026-11-12 Q3 business update: aggregate leverage 25.3%, interest coverage 6.8x, cost of debt 3.6%, average debt maturity 4.6 years, as at 30 Sep 2026.
- `occupancy_wale` = 0.986 (Cat A) — CRPU.SI 2026-11-12 Q3 business update: 3Q26 occupancy 98.6%, NLA WALE 1.9 years. About 54% of NLA and 72.7% of gross revenue expires in 2027.
- `risk_free_rate` = 0.0426 (Cat A) — DTB3 3-month T-bill rate of 4.26% on 2026-12-07. It is a USD rate used as a proxy for the risk-free rate on an SGD asset.
- `expected_market_return` = -0.041 (Cat B) — Trailing 5y annualised log return of IASP.L (1260 days), a GBP-denominated index, so it absorbs FX noise. The figure came from the calculate_benchmark_return tool.
- `beta_low_correlation` = 0.072 (Cat B) — 252-day beta of 0.072 on only 72 observations, with correlation of 0.045. The relationship is statistically weak, so CAPM alpha is a weak supporting input.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between SGD and GBP. Treated as Category B input. CAPM alpha inherits the same noise. This is a currency-basis disclosure.

## Key Risks
- Sponsor and EMA risk: the sponsor's 2026-11-24 letter on top-up and reimbursement obligations could signal a change in support. The full body was not available, so its substance is unassessed. The EMA expires in March 2028, and renewal is optional.
- Lease expiry concentration: about 54% of NLA and 72.7% of gross revenue expires in 2027, and WALE is only 1.9 years, so renewal rents drive DPU.
- China consumer and RMB exposure: income is in RMB and distributions are in SGD. RMB depreciation or weaker outlet sales (9M26 +4.4%) would hit DPU, and the 1H26 FX tailwind may reverse.
- Data limitations: beta uses only 72 observations (correlation 0.045), the IASP.L currency basis is GBP, and the latest full results are 116 days old. Distribution coverage by AFFO and manager fee details were not verified, and board turnover on 2026-11-12 (director resignations and appointments) warrants monitoring.
- Live-mode caveat: the sponsor top-up payment mechanics are not verified, and the 2026 macro series (FEDFUNDS, spreads) were not used.

## Invalidation Condition
Exit if the sponsor fails to pay or formally disputes its EMA top-up or reimbursement obligations, or declines to renew the EMA beyond March 2028. Also exit if 2027 lease renewals show materially negative rental reversions, or if occupancy falls below 95% for two consecutive quarters. A DPU cut of more than 10% in the next half-year results would also invalidate the thesis.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
