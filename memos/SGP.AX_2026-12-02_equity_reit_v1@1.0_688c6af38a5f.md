# Specialist Memo — SGP.AX

**Memo ID**: `SGP.AX_2026-12-02_equity_reit_v1@1.0_688c6af38a5f`
**Ticker**: SGP.AX (Stockland Corporation)
**Market**: Australia
**Sector**: Diversified (Retail/Logistics/Residential Communities)
**As of**: 2026-12-02
**Framework**: equity_reit_v1@1.0
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Stockland is a diversified Australian REIT with retail, logistics and residential community exposure. It offers an estimated yield of about 5.9% plus modest growth, which gives a base-case E(R) of 8.4%. The OU Monte Carlo gives a PGain of 65.8% on 20.5% simulated standard deviation, which supports moderate conviction. Beta of 0.92 versus IASP.L is subject to the currency-basis caveat and the correlation is low at 0.35. The high CAPM alpha comes mainly from a negative trailing benchmark return and should be discounted. Fundamentals such as DPS, gearing and AFFO cover could not be verified from retrievable filings, so conviction is capped at 3.

## Quantitative Chain

- E(R): 0.0840
- Std dev: 0.2046
- P-gain: 0.6576
- CAPM alpha: 0.1202
- Beta: 0.9188
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1200
  - Higher-for-longer rates, with Australian and US yields rising. Cap rates widen 50bp, so P/NTA contracts. Residential settlements slow and FFO growth turns to -3%. Stagflation pathway: sticky inflation lifts construction costs and squeezes development margins. Distribution cover falls toward 1.0x.
- **base**: E(R)=0.0840
  - Central case as built in the chain: yield of about 5.9%, 2.5% distribution growth in line with reaffirmed FY27 guidance, and no multiple change.
- **bull**: E(R)=0.2000
  - Rate cuts drive cap-rate compression of 25bp and P/NTA re-rating. Record residential settlements and logistics development completions lift FFO growth to 5-6%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=info
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
- `asset_quality_concentration` — status=info
- `management_alignment` — status=pass

## Key Assumptions
- `price` = 4.47 (Cat A) — SGP.AX latest close 2026-12-02 in AUD from get_price.
- `distribution_yield` = 0.059 (Cat B) — Approximate trailing distribution of about 26 cents per security divided by the 4.47 AUD price. The stored filing bodies returned for SGP.AX were unrelated to Stockland (other issuers' announcements), so the DPS was not verified against a Stockland filing. It is treated as a derived estimate.
- `dpu_growth` = 0.025 (Cat C) — Assumed forward distribution/FFO growth of 2.5%. It rests on the FY27 guidance reaffirmation reported in news on 2026-11-19 (Kalkine, headline only) and on residential community settlements. Sensitivity is tested in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — Assumes no re-rating of yield or P/NTA over 12 months, as a neutral assumption. Sensitivity: a 25bp cap-rate or yield move is roughly a 4-5% price effect.
- `expected_return_build` = 0.084 (Cat C) — E(R) = 5.9% yield + 2.5% growth + 0% multiple change = 8.4%. Input categories: yield B, growth C, multiple C.
- `risk_free_rate_source` = 0.0422 (Cat A) — FRED DTB3 3-month US T-bill 4.22% on 2026-12-01. It is a USD rate used as the platform Rf proxy for an AUD asset, so there is a basis mismatch.
- `expected_market_return` = -0.0431 (Cat B) — IASP.L trailing 5.18-year annualised log return from calculate_benchmark_return (1260-day lookback). It is GBP-denominated, so it includes FX noise. Rf exceeds Rm, so CAPM alpha is mechanically inflated.
- `leverage_data` = not_verified (Cat B) — No Stockland balance-sheet filing was retrievable. Gearing is assumed to be within the AU <40% convention, based on the long-run range for this issuer, and is flagged as unverified.
- `beta_caveat` = disclosed (Cat B) — Beta computed against IASP.L (GBP-denominated benchmark). Coefficient absorbs both property-market co-movement and FX co-movement between AUD and GBP. Treated as Category B input. CAPM alpha inherits the same noise.

## Key Risks
- Rates staying higher for longer, widening cap rates and compressing the yield spread versus the 4.22% T-bill and AU bond yields
- High realised volatility of 30%, which keeps the downside tail wide (simulated standard deviation 20.5% against E(R) of 8.4%)
- Residential and development earnings cyclicality, from settlement timing, construction cost inflation and housing demand
- Fundamental data gap: the stored filing bodies were unrelated to SGP, so DPS, gearing, AFFO cover and tenant concentration are unverified estimates
- Alpha is inflated because the IASP.L trailing 5-year return is negative and below Rf, and the benchmark is GBP-denominated, so CAPM-based signals are noisy
- This is a directional signal rather than a formal backtest, and the USD T-bill is used as Rf for an AUD asset

## Invalidation Condition
Exit if Stockland cuts or guides below its FY27 distribution and FFO guidance, if aggregate gearing moves above 40% with distribution cover under 1.0x AFFO for two consecutive reporting periods, or if retail and logistics occupancy falls materially (below about 96%) alongside a widening of cap rates of 50bp or more that cuts NTA sharply.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
