# Specialist Memo — VCX.AX

**Memo ID**: `VCX.AX_2026-12-24_equity_reit_v1@1.1_13ae4a1bf6af`
**Ticker**: VCX.AX (Vicinity Centres)
**Market**: Australia
**Sector**: Retail
**As of**: 2026-12-24
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
VCX offers Australian retail property exposure with low gearing of 26.1% against a 25-35% target range and a 4.88% trailing yield. FFO covers the distribution 1.23x, and occupancy is 99.6%. Beta of 0.56 against VAP.AX, with a correlation of only 0.46, indicates low sensitivity to the Australian REIT sector, though that estimate is noisy. The OU Monte Carlo gives a 12-month expected return of 7.8% and a PGain of 69%, which supports moderate conviction. The yield is only marginally above the 4.34% T-bill rate, and the CAPM alpha is flattered by a low Rm of 3.4%, so I do not treat it as a reason to own the name.

## Quantitative Chain

- E(R): 0.0788
- Std dev: 0.1544
- P-gain: 0.6935
- CAPM alpha: 0.0409
- Beta: 0.5639
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0337 (trailing 5-year total return)
- CAPM required return: 0.0379 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Cap rates widen about 50bps and the stock de-rates 8-10% to a larger NTA discount. Higher-for-longer rates, with Australian consumer weakness in a stagflation-type pathway, hold DPU growth near 0%. Gearing drifts toward the top of the 25-35% range.
- **base**: E(R)=0.0788
  - Central case as built in the chain: 4.88% yield, DPU growth of 2.5%, 0.5% re-rating, gearing stable near 26% and occupancy near 99.6%.
- **bull**: E(R)=0.1900
  - Rate cuts compress cap rates, the NTA discount closes and moves to a premium, DPU growth reaches 4-5% on rental reversion, and accretive development or recycling adds to FFO.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 26.1% at 2026-06-30 (other), test below 40% (house convention); filing 37390; the text read does not define the ratio
- `sponsor_quality` — status=info
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 37390
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Fundamentals block
- filing 37390 filed 2026-08-20 (extraction 280, bl179-v4.1)
- leverage 26.1% (other) at 2026-06-30; limit 40% (house convention)
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 12.4 cents (full_year to 2026-06-30)
- trailing yield 4.88% on close 2.5399999618530273 (2026-12-24)

## Key Assumptions
- `distribution_yield` = 0.0488 (Cat A) — Trailing yield from the fundamentals block, filing 37390, 2026-08-20: FY26 DPU of 12.4 cents over the 2026-12-24 close of AUD 2.54.
- `dpu_growth_12m` = 0.025 (Cat B) — Forward DPU growth estimate of 2.5%. FFO per security rose about 2.8% (15.21 cents vs 14.79 cents) per fundamentals block, filing 37390, 2026-08-20. I assumed growth slightly below that for retail rent escalators and a stable payout ratio.
- `multiple_change` = 0.005 (Cat C) — Modest 0.5% re-rating. The close of 2.54 is about 2% below the NTA of 2.59 per security (fundamentals block, filing 37390, 2026-08-20). I assumed a partial discount closure. Sensitivity: flat gives E(R) of about 7.4%, and a 5% de-rating gives about 2.9%.
- `expected_return` = 0.0788 (Cat B) — E(R) is yield 4.88% + growth 2.5% + multiple change 0.5%.
- `leverage` = 0.261 (Cat A) — Headline gearing of 26.1% at 2026-06-30, from the fundamentals block, filing 37390, 2026-08-20. The issuer's target range is 25-35%. The platform could not cross-check the ratio against borrowings and total assets.
- `ffo_coverage` = 1.227 (Cat A) — FFO per unit / DPU is 1.227x, with 0% of the distribution paid from non-recurring sources, per fundamentals block, filing 37390, 2026-08-20.
- `occupancy` = 0.996 (Cat A) — Occupancy of 99.6% at 2026-06-30, per fundamentals block, filing 37390, 2026-08-20. The filing does not state the basis.
- `debt_profile` = WADM 5.1 years; cost of debt 4.98% (Cat A) — Fundamentals block, filing 37390, 2026-08-20, at 2026-06-30.
- `risk_free_rate` = 0.0434 (Cat A) — 3-month T-bill (DTB3) of 4.34% on 2026-12-22. It is a USD rate, so there is a currency mismatch with an AUD asset.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Rm of 3.37% is below Rf of 4.34%, so the CAPM required return is below the risk-free rate and alpha is flattered. It is a supporting input only. The USD T-bill is also used as the risk-free rate for an AUD asset.
- Higher-for-longer rates and cap rate expansion could compress valuations. Cost of debt is 4.98%, and refinancing at higher rates would erode FFO growth.
- Retail and consumer exposure: weak discretionary spending or tenant failures could reduce rental growth, and 99.6% occupancy leaves little room for further improvement.
- Volatility of 22.7% is high relative to the 7.8% expected return, so the downside is wide even though PGain is about 69%.
- The sponsor, asset concentration and management alignment gates are scored 'info' because I did not review filing evidence on top-asset concentration, lease expiry profile, management fees or asset recycling. The gearing ratio could not be cross-checked by the platform.

## Invalidation Condition
Exit if gearing moves above the top of the 25-35% target range, or above 40%, or if FFO per security no longer covers the distribution (coverage below 1.0x, or more than 10% of the distribution paid from non-recurring sources) for two consecutive reporting periods. Also exit on a sustained fall in occupancy below 97% or material NTA write-downs from cap rate expansion.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
