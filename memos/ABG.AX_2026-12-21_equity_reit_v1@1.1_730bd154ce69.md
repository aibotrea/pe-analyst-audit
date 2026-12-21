# Specialist Memo — ABG.AX

**Memo ID**: `ABG.AX_2026-12-21_equity_reit_v1@1.1_730bd154ce69`
**Ticker**: ABG.AX (Abacus Group)
**Market**: Australia
**Sector**: Office/Commercial
**As of**: 2026-12-21
**Framework**: equity_reit_v1@1.1
**Conviction score**: 2/5 (Low)
**Max position**: 3.0%

## Thesis
ABG offers a 10.1% trailing distribution yield, about 5.8 points above the 4.3% T-bill rate. The price of 0.84 is about 47% below the reported NTA of $1.59, which gives deep-value optionality if book values hold. Gearing of 36.2% is inside the 40% ceiling and the FFO payout is 93.6%, but the thin cover leaves little room for earnings pressure. A PGain of 69.7% on high volatility (28% annualised) and a one-step gate override for asset quality and office exposure support only low conviction. The CEO change announced 2026-12-20 adds uncertainty.

## Quantitative Chain

- E(R): 0.1000
- Std dev: 0.1919
- P-gain: 0.6973
- CAPM alpha: 0.0624
- Beta: 0.6589
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0348 (trailing 5-year total return)
- CAPM required return: 0.0376 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1500
  - Office valuations soften and the NTA is written down. Higher-for-longer rates push cap rates out 50bp and gearing toward the 40% ceiling. FFO and DPU are cut about 10% and the yield becomes unsustainable. The CEO transition adds execution risk, and the discount to NTA widens.
- **base**: E(R)=0.1000
  - Central case as built in the chain: yield 10.1%, DPU drifting down 1%, a 1% re-rating, gearing stable near 36% and the payout near 94% of FFO.
- **bull**: E(R)=0.2700
  - Asset sales are completed near book value and the proceeds cut gearing. Leasing improves, the DPU is held and the new CEO sets out a clear strategy. The discount to NTA narrows from about 47% to about 30%, adding roughly 15% of price return.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 36.2% at 2026-06-30 (other), test below 40% (house convention); filing 36401; the text read does not define the ratio
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
  - scored in code: not measurable: no FFO figure and DPU for the same period
- `asset_quality_concentration` — status=fail [override_applied=-1]
- `management_alignment` — status=info

## Fundamentals block
- filing 36401 filed 2026-08-25 (extraction 275, bl179-v4.1)
- leverage 36.2% (other) at 2026-06-30; limit 40% (house convention)
- DPU 8.50 (full_year to 2026-06-30)
- trailing yield 10.12% on close 0.8399999737739563 (2026-12-21)

## Key Assumptions
- `distribution_yield` = 0.1012 (Cat A) — Trailing yield from the fundamentals block, filing 36401, 2026-08-25: FY26 DPU of 8.50c, flat on FY25, annualised over the 2026-12-21 close of 0.84 AUD.
- `dpu_growth_12m` = -0.01 (Cat C) — Assumed DPU/FFO drift of -1%. The FY26 DPU was flat, and the filing shows a payout of 93.6% of FFO, so there is little retained cash. Gearing rose 170bp to 36.2%. Management is in transition (new CEO announced 2026-12-20). Sensitivity is covered in the bear and bull cases.
- `multiple_change` = 0.01 (Cat C) — Assumed +1% re-rating. The price of 0.84 is about 47% below the FY26 NTA of $1.59 per security (fundamentals block, filing 36401, 2026-08-25). The discount may reflect expected office devaluations, so only a small closure is assumed.
- `leverage` = 0.362 (Cat A) — Gearing 36.2% at 2026-06-30, within the issuer's target range of up to 40% (fundamentals block, filing 36401, 2026-08-25). The ratio is as stated by the issuer. The platform could not cross-check it against borrowings and total assets.
- `nta_per_security` = 1.59 (Cat A) — NTA per security of $1.59 at 2026-06-30, fundamentals block, filing 36401, 2026-08-25.
- `ffo_payout_ratio` = 0.936 (Cat A) — Payout of 93.6% of FFO, quoted in the FY26 Results Announcement (fundamentals block, filing 36401, 2026-08-25). The block could not compute coverage because it holds no FFO figure paired with a DPU for the same period, so the gate is info.
- `risk_free_rate` = 0.043 (Cat A) — 3-month T-bill (DTB3) 4.30% on 2026-12-18 from get_tbill_rate. This is a USD rate and is used as the platform's Rf convention.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Office valuation risk: the large discount to NTA suggests the market expects write-downs. A cap rate expansion would raise gearing, which is already up 170bp year on year, toward the 40% convention.
- Distribution sustainability: the payout is 93.6% of FFO, so the 8.5c DPU has little cushion. The coverage gate is info because the block holds no same-period FFO and DPU pair, so coverage was not independently scored.
- Management transition: a new CEO and Managing Director was announced on 2026-12-20, following the leadership changes announced on 2026-12-08. A strategy reset could change the distribution policy or lead to asset sales at weak prices. Sponsor and management alignment were scored info because the filings read lack evidence on fee structure or insider holdings.
- Market inputs: beta of 0.66 has a correlation of only 0.43 to VAP.AX, so the estimate is noisy. Rm of 3.5% is below Rf of 4.3%, so the CAPM required return is below the risk-free rate and alpha is flattered. It is a supporting input only and not a reason to own the name. Rf is a USD T-bill applied to an AUD asset.
- Liquidity and volatility: spikes in volume on 2026-11-30 (22M shares, price down to 0.78) and 2026-12-16 (14.9M) point to heavy index or block flows. Volatility of 28% is high for a REIT.

## Invalidation Condition
Exit if FFO payout rises above 100% of FFO or the DPU is cut below 8.5 cents per security at the next result, or if gearing rises above 40% (the top of the issuer's target range) after valuation declines. Also exit if NTA per security is written down by more than 10% from $1.59, or if the new CEO announces a strategy change that funds the distribution from capital.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
