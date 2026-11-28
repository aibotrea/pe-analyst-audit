# Specialist Memo — SCG.AX

**Memo ID**: `SCG.AX_2026-11-28_equity_reit_v1@1.0_5dbd3af283a8`
**Ticker**: SCG.AX (Scentre Group)
**Market**: Australia
**Sector**: Retail (Regional Shopping Centres)
**As of**: 2026-11-28
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Scentre Group owns the Westfield flagship regional centre portfolio in Australia and New Zealand. It has high occupancy and contractual rent escalators, and management raised FY26 guidance in November 2026. The build of 4.8% yield, 3% growth and a 1% de-rating gives E(R) of 6.8%. The OU Monte Carlo gives a 12-month simulated return of 6.7% with a standard deviation of 13.0%, and PGain is 69.7%. Beta of 0.61 against IASP.L (currency-basis caveat applies) and positive CAPM alpha support moderate conviction, but the alpha is helped by the negative trailing benchmark return. Conviction is held at 3 with no gate overrides, since leverage and coverage figures were not confirmed from filings in this session.

## Quantitative Chain

- E(R): 0.0680
- Std dev: 0.1304
- P-gain: 0.6974
- CAPM alpha: 0.0777
- Beta: 0.6135
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.0800
  - Stagflation or rate-shock path. AUD and US long rates rise another 75-100bps and cap rates expand 25-50bps, so P/FFO de-rates by 10%. Retail sales weaken and occupancy slips below 98%. FFO growth falls to 0-1%, and gearing rises toward 38-40% on valuation declines.
- **base**: E(R)=0.0680
  - Central case as built in the chain: yield 4.8%, FFO/distribution growth 3%, P/FFO de-rating of 1%, occupancy stable near 99%, cap rates flat, and refinancing done at slightly higher cost.
- **bull**: E(R)=0.1700
  - Rate cuts compress cap rates 25bps and P/FFO re-rates by 5%. Specialty rent growth and development income push FFO growth to 5%, and capital recycling is accretive.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Key Assumptions
- `share_price` = 3.59 (Cat A) — SCG.AX last close AUD 3.59 on 2026-11-27 (get_price).
- `distribution_yield` = 0.048 (Cat B) — Forward distribution of about 17.2c per security against a 3.59 price. The distribution figure is my recollection of company guidance, not a figure I verified in this session. The stored filing bodies returned for SCG.AX were mismatched, covering other issuers. I therefore did not use them, and the yield carries estimation error. News on 2026-11-06 and 2026-11-11 reports that FY26 guidance was raised.
- `dpu_growth` = 0.03 (Cat C) — Forward FFO/distribution growth of about 3% a year, from contractual rent escalators, high occupancy and development contribution. It is an assumption, not consensus. The scenario analysis tests it.
- `multiple_change` = -0.01 (Cat C) — Modest 1% P/FFO de-rating allowance. It reflects a 4.16% US T-bill and AUD long rates that stay elevated. The bear case widens it and the bull case reverses it.
- `expected_return_build` = 0.068 (Cat B) — E(R) = yield 4.8% + growth 3.0% + multiple change -1.0% = 6.8%. This is a derived estimate.
- `risk_free_rate` = 0.0416 (Cat A) — FRED DTB3 3-month T-bill at 4.16% on 2026-11-25. It is a USD rate used as the risk-free proxy for an AUD asset, which is a further basis mismatch.
- `expected_market_return` = -0.0421 (Cat B) — IASP.L trailing 5.18-year annualised log return of -4.21%, from calculate_benchmark_return. It is GBP-denominated and sits over a weak REIT period, so CAPM alpha is flattered by the negative market return.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `leverage_assumption` = below 40% convention (Cat B) — Look-through gearing is believed to be in the low-to-mid 30s%, inside the AU convention of under 40%. It is not verified from a filing in this session. The company priced US$750m of senior notes on 2026-10-08, which suggests continued access to the debt market.

## Key Risks
- Rates stay high or rise (AUD and USD), which would widen cap rates, compress P/FFO and raise refinancing costs, including on the USD notes
- Weaker consumer spending or retailer insolvencies would hurt specialty rents and occupancy in the flagship centres
- Leverage, FFO payout and distribution figures were not verified from filings, because the stored filing bodies were mismatched with other issuers. The fundamental inputs therefore rest on recollection of guidance and carry estimation risk
- Beta and expected market return use a GBP-denominated benchmark with a low correlation of 0.37. The risk-free rate is a USD T-bill, so CAPM alpha is noisy and flattered by the negative 5-year benchmark return
- Development and capital-recycling execution risk, and valuation write-downs that could lift gearing

## Invalidation Condition
Exit if look-through gearing rises above 40% or FFO payout cover falls below 1.0x on a reported basis. Also exit if portfolio occupancy drops below 97% for two consecutive reporting periods, or if management cuts distribution guidance, since any of these would break the yield-plus-growth thesis and the E(R) of roughly 6.8%.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
