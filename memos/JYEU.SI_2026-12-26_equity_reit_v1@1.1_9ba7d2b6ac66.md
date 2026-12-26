# Specialist Memo — JYEU.SI

**Memo ID**: `JYEU.SI_2026-12-26_equity_reit_v1@1.1_9ba7d2b6ac66`
**Ticker**: JYEU.SI (Lippo Malls Indonesia Retail Trust successor / JYEU (Javelin-style Asia-Pacific REIT) — name per universe listing)
**Market**: Singapore
**Sector**: Diversified/Retail
**As of**: 2026-12-26
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
JYEU.SI offers a 6.22% trailing yield that is fully covered by recurring earnings. Gearing is 38.7%, comfortably inside the 50% MAS limit, and the units trade at about 0.85x NAV. The OU Monte Carlo gives an expected 12-month return of 6.6% with a PGain of about 70%. The one-step conviction cut for thin interest-cover headroom (2.1x against a 2.0x covenant) puts conviction at moderate. Alpha of 7.7% is flattered because Rm (-2.4%) is below Rf (4.3%), so it is a supporting input only and not a reason to own the name.

## Quantitative Chain

- E(R): 0.0670
- Std dev: 0.1249
- P-gain: 0.7025
- CAPM alpha: 0.0768
- Beta: 0.7876
- Beta and Rm benchmark: CFA.SI (own market)
- Rm: -0.0242 (trailing 5-year total return)
- CAPM required return: -0.0098 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Stagflation or higher-for-longer rates path: refinancing of the 32% unhedged debt lifts the cost of debt above 2.5%, and interest cover falls toward the 2.0x covenant. Occupancy slips below 92%, DPU falls about 5%, and the valuation discount widens to roughly 0.75x NAV.
- **base**: E(R)=0.0670
  - Central case as built in the chain: 6.22% yield, 0.5% DPU growth, no multiple change, occupancy stable near 94.4%, and interest cover around 2.1x.
- **bull**: E(R)=0.1700
  - Rates ease and refinancing costs fall, interest cover rises above 2.5x, and occupancy improves to 96%. DPU growth reaches about 3%, and the discount to NAV narrows toward 0.95x.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass [override_applied=-1]
  - scored in code: 38.7% at 2026-09-30 (other), test at or below 50% (regulatory limit); filing 30951; the text read does not define the ratio
  - override reason: Gearing of 38.7% is well inside the 50% MAS limit. Interest cover of 2.1x is only 0.1x above the issuer's 2.0x loan covenant, and debt maturity is short at 2.6 years with 32% of debt unhedged. I apply a one-step override for the thin covenant headroom.
- `sponsor_quality` — status=info
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (the filing's distribution statement shows what the distribution is made of; no non-recurring part), pass up to 10%, flag up to 25%; filing 17188
  - override reason: None of the distribution is paid from non-recurring sources, since the filing's distribution statement shows no non-recurring part. The 0.0681 cents capital component is a tax classification and is not counted, so no override is applied.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=info

## Fundamentals block
- filing 17188 filed 2026-08-03 (extraction 306, bl179-v4.1)
- filing 30951 filed 2026-10-30 (extraction 237, bl179-v4.1)
- leverage 38.7% (other) at 2026-09-30; limit 50% (regulatory limit), interest cover 2.1 times
- distribution not paid from recurring earnings: 0% (the filing's distribution statement shows what the distribution is made of; no non-recurring part)
- DPU 3.70 cents (full_year to 2026-06-30)
- trailing yield 6.22% on close 0.5950000286102295 (2026-12-24)

## Key Assumptions
- `distribution_yield` = 0.0622 (Cat A) — Trailing yield from the fundamentals block, filing 17188, 2026-08-03: simple annualised full-year DPU of 3.70 cents over the 0.595 close on 2026-12-24.
- `dpu_growth` = 0.005 (Cat C) — Assumed 0.5% DPU growth: flat occupancy near 94.4%, WALE of 3.4 years by GRI, and 2.5% cost of debt with 68% fixed, so refinancing drag is modest. Sensitivity is covered in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. The units trade at about 0.85x NAV per unit of S$0.70 (fundamentals block, filing 30951, 2026-10-30), but there is no catalyst for closing the discount, so none is underwritten.
- `leverage` = 0.387 (Cat A) — Fundamentals block, filing 30951, 2026-10-30: gearing of 38.7% at 2026-09-30, against the MAS 50% limit. The platform check from borrowings and total assets (filing 17188) gave 38.9% at 2026-06-30, which matches the issuer's figure.
- `interest_cover` = 2.1 (Cat A) — Fundamentals block, filing 30951, 2026-10-30: 2.1x at 2026-09-30. The MAS minimum is 1.5x and the issuer's loan covenant is 2.0x.
- `occupancy_wale` = 0.944 (Cat A) — Fundamentals block, filing 30951, 2026-10-30: committed occupancy 94.4%, WALE 4.4 years by NLA and 3.4 years by GRI, debt maturity 2.6 years.
- `risk_free_rate` = 0.0434 (Cat A) — get_tbill_rate DTB3 3-month T-bill, 2026-12-22.
- `beta_caveat` = disclosed (Cat B) — Beta computed against CFA.SI (NikkoAM-StraitsTrading Asia ex Japan REIT ETF), the benchmark blend's REIT ETF for Singapore, on 257 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Interest cover of 2.1x is close to the issuer's 2.0x covenant. A rise in refinancing costs on the unhedged 32% of debt, or an earnings dip, could breach it and restrict distributions.
- Debt maturity is short at 2.6 years, so refinancing risk is concentrated in the next few years.
- Rm (-2.4%) is below Rf (4.3%), so CAPM alpha is flattered. Beta correlation with CFA.SI is only 0.37, so the beta estimate is noisy.
- WALE by GRI is only 3.4 years, which leaves rental reversion and occupancy exposed.
- Sponsor_quality and management_alignment are scored 'info' because the stored filings I used did not give clear evidence on them. The 70% PGain also rests on an assumed 0.5% growth and no re-rating, which are Category C assumptions.

## Invalidation Condition
Exit if interest cover falls to or below 2.0x, the issuer's loan covenant level, or if aggregate leverage rises above 42%. Also exit if committed occupancy drops below 92% for two consecutive quarters, or if more than 10% of the distribution is paid from non-recurring sources or capital rather than recurring earnings.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
