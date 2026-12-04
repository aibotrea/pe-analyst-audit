# Specialist Memo — JYEU.SI

**Memo ID**: `JYEU.SI_2026-12-04_equity_reit_v1@1.0_6b08d3a674ad`
**Ticker**: JYEU.SI (Lendlease Global Commercial REIT)
**Market**: Singapore
**Sector**: Retail/Office (Singapore and Italy)
**As of**: 2026-12-04
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Lendlease Global Commercial REIT offers an estimated 6.6% distribution yield, about 240bps above the 4.22% T-bill rate, backed by Singapore retail and office assets valued at about SGD 4.2B and a global developer sponsor. The OU Monte Carlo gives a 12-month expected return of about 6.9% with a standard deviation of 12.2%, so PGain is 71%. Beta of 0.29 against IASP.L (currency-basis caveat applies) is low, with a correlation of only 0.19, so CAPM alpha of 5.2% is mostly a function of the negative trailing benchmark return. Conviction is cut one step from 4 to 3 because AFFO coverage and gearing could not be verified and part of the distribution is a return of capital.

## Quantitative Chain

- E(R): 0.0700
- Std dev: 0.1225
- P-gain: 0.7146
- CAPM alpha: 0.0517
- Beta: 0.2946
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Stagflation or higher-for-longer rate path: refinancing costs rise and SGD and EUR rates stay high. Retail and office valuations soften by about 3-5%, with cap rates expanding about 25bps. DPU falls about 8% as coverage drops below 1.0x. Yield stays about 6.6% but the multiple de-rates.
- **base**: E(R)=0.0700
  - Central case as built in the chain: about 6.6% distribution yield, 0.5% DPU growth, flat multiple, stable occupancy and valuations around the SGD 4.2B June 2026 mark.
- **bull**: E(R)=0.1700
  - Rate cuts compress cap rates and the P/NAV discount narrows by about 8-10%. DPU grows about 3% on positive rental reversions and lower interest costs. Sponsor-supported asset recycling reduces gearing.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info [override_applied=-1]
- `asset_quality_concentration` — status=info
- `management_alignment` — status=pass

## Key Assumptions
- `price` = 0.555 (Cat A) — SGX closing price SGD 0.555 on 2026-12-04 from get_price.
- `distribution_yield` = 0.066 (Cat B) — JYEU.SI 2026-08-03 Cash Dividend/Distribution filing: 2H FY2026 taxable income distribution of 1.7865 cents per unit. The capital distribution filing of the same date adds a 0.0681 cent return-of-capital component. The 2H total of about 1.85 cents is annualised to about 3.7 cents and divided by SGD 0.555, which gives about 6.6%. The 1H FY2026 DPU was not retrieved, so annualisation is an estimate.
- `dpu_growth_12m` = 0.005 (Cat C) — Assumed 0.5% organic DPU growth from modest rental reversions, offset by elevated SGD and EUR funding costs on refinancing. No consensus forecast was available. Sensitivity is covered in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — Assumes flat yield and P/NAV multiple over 12 months. The latest portfolio valuation was SGD 4,215.6M as at 2026-06-30 (JYEU.SI 2026-08-03 Notice of Valuation). The price-to-NAV discount was not verified.
- `risk_free_rate_source` = 0.0422 (Cat A) — FRED DTB3 3-month T-bill rate of 4.22% on 2026-12-03, from get_tbill_rate.
- `expected_market_return` = -0.038814 (Cat B) — IASP.L trailing 5.18-year annualised log return from calculate_benchmark_return. It is in GBP and absorbs currency noise. The negative market return flatters CAPM alpha mechanically.
- `filing_body_gap` = disclosed (Cat B) — Bodies for the FY2026 results, 1Q FY2027 business update and November 2026 announcements were failed or attachment-only. Gearing, interest cover, AFFO coverage, occupancy and WALE could not be verified. The gates on those items are therefore marked info.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between SGD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- Unverified gearing, interest cover and AFFO coverage: the FY2026 results body was unavailable, and part of the distribution is a capital return component
- Higher-for-longer SGD and EUR rates raising refinancing costs and widening cap rates, which would hit DPU and valuations
- Asset concentration in a few Singapore retail and office assets plus the Italian office asset, with tenant and lease-expiry exposure not verified
- Manager fees paid in units, which is dilutive, and a recent Chairperson and board reconstitution that adds governance transition uncertainty
- Beta and expected market return are measured against a GBP benchmark with low correlation (0.19), so alpha is noisy. The 5-year IASP.L return of -3.9% flatters alpha. This is a live as-of analysis built on a limited set of readable filings; it is a directional signal, not a formal backtest.

## Invalidation Condition
Exit if the next half-year results show DPU coverage by AFFO below 1.0x or a cut of more than 10% in distributions, if aggregate leverage rises above 45% or interest cover falls below 2.0x, or if the sponsor sells down or withdraws support. Also exit if portfolio valuations fall more than 5% from the SGD 4.2B June 2026 mark.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
