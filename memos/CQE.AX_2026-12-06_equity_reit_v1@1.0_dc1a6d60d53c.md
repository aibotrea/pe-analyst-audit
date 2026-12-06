# Specialist Memo — CQE.AX

**Memo ID**: `CQE.AX_2026-12-06_equity_reit_v1@1.0_dc1a6d60d53c`
**Ticker**: CQE.AX (Charter Hall Social Infrastructure REIT)
**Market**: Australia
**Sector**: Social Infrastructure
**As of**: 2026-12-06
**Framework**: equity_reit_v1@1.0
**Conviction score**: 4/5 (Above average)
**Max position**: 8.0%

## Thesis
CQE offers defensive social infrastructure exposure (childcare, healthcare and similar) with an 11.4-year WALE, 99.7% occupancy and 33.7% gearing, managed by Charter Hall. The trailing distribution yield of about 6.3% and FY27 guidance of 18.0 cpu (+5.9%) support a 10% expected return with no re-rating assumed. Units trade at about a 31% discount to the reported NTA of AUD 3.93, which gives optional upside but may also signal market scepticism about valuations. The OU Monte Carlo gives a PGain of 72.5% and a conviction of 4, with no gate overrides. Beta of 0.69 against IASP.L is subject to the currency-basis caveat and the correlation is low (0.32).

## Quantitative Chain

- E(R): 0.1000
- Std dev: 0.1659
- P-gain: 0.7251
- CAPM alpha: 0.1134
- Beta: 0.6861
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Stagflation or higher-for-longer rate pathway lifts AU cap rates by 50bps or more and widens the NTA discount further. Operating earnings growth stalls near 0% and distribution coverage falls below 1.0x. Early learning tenant stress and a weaker AUD add to the pressure.
- **base**: E(R)=0.1000
  - Central case as built in the chain. Yield of about 6.3%, DPU growth of about 4% in line with FY27 guidance, no change in the multiple, gearing stable at 30-35%, and occupancy near 99.7%.
- **bull**: E(R)=0.2400
  - Half of the NTA discount closes through rate cuts or capital recycling at or above book value. Accretive acquisitions at about 6.2% yield are funded within the gearing range, and rent reviews of 3.8% or more lift earnings growth above 6%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `price` = 2.71 (Cat A) — CQE.AX closing price AUD 2.71 on 2026-12-04 (get_price).
- `distribution_yield` = 0.0627 (Cat A) — FY26 distributions paid of 17.0 cpu (CQE.AX 2026-08-04 FY26 Results Announcement) divided by AUD 2.71 price. FY27 guidance of 18.0 cpu implies about 6.6% forward yield.
- `dpu_growth` = 0.04 (Cat B) — Derived from FY27 guidance in CQE.AX 2026-08-04 FY26 Results Announcement: operating earnings of at least 18.1 cpu (+4.6%) and distributions of 18.0 cpu (+5.9%). Haircut to 4.0% for execution risk and to reflect that guidance is a floor on earnings.
- `multiple_change` = 0.0 (Cat C) — No re-rating assumed. Units trade at about a 31% discount to the reported NTA of AUD 3.93 (CQE.AX 2026-08-04). Closing the discount is treated as upside only (bull case). Sensitivity: each 5% of discount closure adds about 5% to return.
- `expected_return_build` = 0.1 (Cat B) — E(R) = yield 6.3% + growth 4.0% + multiple change 0% = about 10.3%, rounded down to 10.0% for fees and cost-of-debt drag.
- `gearing` = 0.337 (Cat A) — Balance sheet gearing of 33.7% at 30 June 2026, within the 30-40% target range and below the AU 40% convention. Source: CQE.AX 2026-08-04 FY26 Results Announcement. Debt maturity is 3.8 years with no expiries before June 2029. Hedging is 73% for FY27.
- `portfolio_quality` = WALE 11.4y, occupancy 99.7% (Cat A) — CQE.AX 2026-08-04 FY26 Results Announcement: AUD 2.3bn portfolio, weighted average rent review 3.8%, market rent reviews +6.4%.
- `distribution_coverage` = 1.02 (Cat B) — Operating earnings of 17.3 cpu divided by distributions of 17.0 cpu, from CQE.AX 2026-08-04 FY26 Results Announcement. Coverage is thin. FY27 guidance of 18.0 cpu distribution against at least 18.1 cpu operating earnings implies about 1.0x.
- `risk_free_rate` = 0.0422 (Cat A) — US 3-month T-bill (DTB3) of 4.22% on 2026-12-03. This is a US rate, not an AUD rate, and is used per the methodology.
- `expected_market_return` = -0.0388 (Cat B) — Trailing 5.18y annualised log return of IASP.L (calculate_benchmark_return, 1260 days). It is GBP-denominated, so it absorbs FX noise.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `alpha_negative_market_note` = disclosed (Cat C) — The trailing 5-year benchmark return is negative (-3.9%), so the CAPM required return is below zero and alpha is inflated. Alpha is a supporting input only. The primary metric is PGain from the OU Monte Carlo.

## Key Risks
- Thin distribution coverage of about 1.02x operating earnings leaves little buffer if earnings growth or rental income disappoints
- Cap rate expansion if Australian or global rates stay high or rise, which would hit NTA and unit price. This includes a stagflation scenario
- Sector and tenant concentration in early learning and social infrastructure, with regulatory and funding exposure, and asset recycling at 4.4% yields below the acquisition yield
- The wide discount to NTA (AUD 2.71 vs 3.93) may reflect valuation scepticism, and the NTA may be marked down
- Beta and market return use a GBP-denominated benchmark (currency-basis noise, low correlation). The 5-year benchmark return is negative, which inflates alpha. The US T-bill is used as a proxy risk-free rate, and the annual report and other bodies were not parsed (pending or skipped), so the data is limited to the FY26 results excerpt.

## Invalidation Condition
Exit if distribution coverage by operating earnings falls below 1.0x for two consecutive reporting periods, or if gearing rises above 40% (the top of the target range), or if portfolio occupancy drops below 97% or the WALE shortens materially below 10 years. Also exit if a revaluation cuts NTA by more than 10% or if Charter Hall reduces its commitment to the fund.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
