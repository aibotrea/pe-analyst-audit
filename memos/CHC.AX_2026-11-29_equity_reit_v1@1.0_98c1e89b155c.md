# Specialist Memo — CHC.AX

**Memo ID**: `CHC.AX_2026-11-29_equity_reit_v1@1.0_98c1e89b155c`
**Ticker**: CHC.AX (Charter Hall Group)
**Market**: Australia
**Sector**: Diversified/Property Funds Management
**As of**: 2026-11-29
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Charter Hall Group is an ASX-listed property funds manager and co-investor with exposure to Australian office, industrial, retail and long-WALE assets. Earnings come mainly from fees, so they are more cyclical than a pure-rental REIT. Press coverage in August and November 2026 points to a raised earnings outlook backed by strong fund inflows. My E(R) of 7.5% is built from a thin 2.5% yield, 6% growth and a 1% multiple de-rating, and it rests on Category C inputs. The OU Monte Carlo gives a simulated return of 7.4% with a 20.4% standard deviation. That produces a PGain of 64%, which supports moderate conviction. The CAPM alpha of 10.5% is flattered by the negative IASP.L 5-year return and carries currency-basis noise, so I give it little weight.

## Quantitative Chain

- E(R): 0.0750
- Std dev: 0.2040
- P-gain: 0.6417
- CAPM alpha: 0.1054
- Beta: 0.8598
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1800
  - Higher-for-longer rates and an inflation or stagflation shock widen cap rates by 50bps or more. Fund inflows and transaction and performance fees fall, and earnings growth drops to about 0%. The multiple de-rates by 15%, with volatility around 30%.
- **base**: E(R)=0.0750
  - Central case as built in the chain: a 2.5% yield, 6% earnings and DPS growth, and a 1% multiple contraction. Cap rates are broadly flat and fund inflows are steady.
- **bull**: E(R)=0.2500
  - Rate cuts compress cap rates. Record equity inflows and performance fees lift earnings growth to about 12%, and the multiple expands by 8-10%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Key Assumptions
- `share_price` = 22.06 (Cat A) — Latest close of AUD 22.06 on 2026-11-27 from get_price.
- `distribution_yield` = 0.025 (Cat C) — Approximate forward distribution yield on the AUD 22.06 price. This is my estimate from recalled FY25/FY26 DPS levels. I could not verify the DPS in the stored filings, because the returned filing bodies were for unrelated issuers. Sensitivity: each 0.5pt of yield moves E(R) by 0.5pt.
- `earnings_growth` = 0.06 (Cat C) — Assumed annual growth in operating earnings and DPS, driven by funds-management AUM and performance fees. Recent press (Kalkine, Aug and Nov 2026) points to a raised earnings outlook and strong FY26 inflows, but I could not verify the figures. Growth is not set from consensus, and the bear and bull scenarios test it.
- `multiple_change` = -0.01 (Cat C) — Modest multiple contraction. The stock is trading at a strong level relative to its history, and the benchmark's 5-year return is negative. This is a judgemental assumption.
- `expected_return_build` = 0.075 (Cat C) — E(R) = 2.5% yield + 6.0% growth - 1.0% multiple change = 7.5%. It is built from Category C components.
- `risk_free_rate` = 0.0416 (Cat A) — FRED DTB3 3-month T-bill rate of 4.16% observed on 2026-11-25. This is a US rate and is used as the platform's standard Rf for AUD assets.
- `historical_volatility` = 0.300178 (Cat B) — 252-day annualised volatility from stored daily prices (262 observations).
- `expected_market_return` = -0.042141 (Cat B) — IASP.L trailing 5.18-year annualised log return, from calculate_benchmark_return with a 1260-day lookback. It is GBP-denominated, so it absorbs FX noise. The negative figure makes CAPM alpha look mechanically large.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.
- `filing_body_gap` = disclosed (Cat B) — The ASX filings returned for CHC.AX (2026-10-26 to 2026-11-17) had bodies about unrelated issuers (ETF distributions, miners, Qantas). I ignored them as off-topic. Leverage, coverage and WALE are therefore not sourced from a CHC filing. Gate statuses are 'info' and rest on general knowledge.

## Key Risks
- Rates stay higher for longer or an inflation shock widens Australian cap rates. That would cut asset values, fund flows and transaction and performance fees.
- Earnings are fee-driven and cyclical, and the stock has high volatility (30% annualised). The 12-month return distribution is therefore wide.
- The yield is thin at about 2.5%, so returns depend on earnings growth and multiple stability, both Category C assumptions.
- Data gaps: the stored CHC filing bodies were off-topic, so gearing, coverage and WALE were not verified from issuer documents. The IASP.L GBP currency basis also distorts beta and alpha.
- The negative IASP.L 5-year return makes CAPM alpha look mechanically large. This is a live-market analysis with no vintage discipline, so it is only a directional signal.

## Invalidation Condition
Exit if Charter Hall reports a material decline in funds-under-management inflows or a guidance downgrade, such as operating EPS guidance cut materially below the current outlook, for two consecutive reporting periods. Also exit if look-through gearing rises above about 40% or the share price falls through the 12-month low with cap rates widening.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
