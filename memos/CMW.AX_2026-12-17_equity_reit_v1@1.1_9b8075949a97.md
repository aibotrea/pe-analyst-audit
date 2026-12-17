# Specialist Memo — CMW.AX

**Memo ID**: `CMW.AX_2026-12-17_equity_reit_v1@1.1_9b8075949a97`
**Ticker**: CMW.AX (Cromwell Property Group)
**Market**: Australia
**Sector**: Diversified/Office (Investment Management plus Co-investment)
**As of**: 2026-12-17
**Framework**: equity_reit_v1@1.1
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Cromwell offers a trailing-equivalent distribution yield of about 7.8% (3.875c quarterly, annualised) on a security trading at about 0.69x NTA, with modest gearing of 31.6%, 4.3x interest cover and 95.6% occupancy. FFO of 4.2c per pre-consolidation security grew 5.0% in FY26, and the 5-for-1 consolidation is complete. The OU Monte Carlo gives a PGain of about 67% on an expected return of 8.7%, with a high standard deviation of about 19.7% from 29% historical volatility. Beta of 0.56 against VAP.AX has a low correlation of 0.36, so alpha is a weak supporting input. Rm (3.2%) is below Rf (4.3%), which flatters alpha. Conviction is moderate and a 5% maximum position follows from it. A recent 16% price rebound limits the room for re-rating in the base case.

## Quantitative Chain

- E(R): 0.0880
- Std dev: 0.1974
- P-gain: 0.6704
- CAPM alpha: 0.0511
- Beta: 0.5627
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0323 (trailing 5-year total return)
- CAPM required return: 0.0369 (below Rf)
- MC model: `ou`

## Scenarios
- **bear**: E(R)=-0.1800
  - Office valuations fall and cap rates widen by 50bps or more. Occupancy drops below 92% and WALE shortens. Gearing moves toward 38-40% and the distribution is cut. The discount to NTA widens. A rate-shock or stagflation path with higher AUD yields drives the multiple compression.
- **base**: E(R)=0.0880
  - Central case as built in the chain: yield of 7.8% on a flat 15.5c distribution, 1% growth, no re-rating, occupancy around 95%, gearing near 32%.
- **bull**: E(R)=0.2500
  - Investment Management AUM keeps growing, with new institutional mandates adding fee income. Asset sales at or near book value reduce gearing. The discount to NTA narrows from about 0.69x to about 0.85x, and the distribution is raised.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 31.6% at 2026-06-30 (other), test below 40% (house convention); filing 36642; the text read does not define the ratio
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=info
  - scored in code: not measurable: no DPU found
  - override reason: The platform found no DPU in the results filing, so coverage is not measurable and I do not treat that as a failure. My own check shows an annualised distribution of 15.5c against FFO of about 21c post-consolidation, a payout of about 74%, so I apply no override.
- `asset_quality_concentration` — status=info
- `management_alignment` — status=info

## Fundamentals block
- filing 36642 filed 2026-08-27 (extraction 269, bl179-v4.1)
- leverage 31.6% (other) at 2026-06-30; limit 40% (house convention), interest cover 4.3 times

## Key Assumptions
- `distribution_yield` = 0.078 (Cat B) — The fundamentals block has no usable DPU and no trailing yield. I took the quarterly distribution of AUD 0.03875 from the CMW.AX 2026-12-17 Appendix 3A.1 distribution notice (Category A) and annualised it to 15.5c. That matches the FY27 guidance in the FY26 Results Announcement of 2026-08-27 (3.1c per annum pre-consolidation, which is 15.5c after the 5-for-1 consolidation). I divided 15.5c by the 2026-12-17 close of 1.99 to get about 7.8%. The annualisation is my derivation, so the yield is Category B.
- `dpu_growth_12m` = 0.01 (Cat C) — Management guides a flat distribution in FY27. I assume 1% total growth to reflect FFO growth of 5.0% in FY26 (CMW.AX 2026-08-27 FY26 Results Announcement) and Investment Management AUM growth of 11.4%, partly offset by a flat payout. Sensitivity is covered in the bear and bull scenarios.
- `multiple_change` = 0.0 (Cat C) — I assume no re-rating. The price of 1.99 is about 0.69x NTA (57.5c pre-consolidation, which is 287.5c post-consolidation; fundamentals block, filing 36642, 2026-08-27). The 0.69x P/NTA discount could narrow, but I do not count it in the base case. The price is already up about 16% from the 2026-11-30 close of 1.71.
- `expected_return_build` = 0.088 (Cat B) — E(R) = yield 7.8% + growth 1.0% + multiple change 0.0% = 8.8%. This is a derived estimate.
- `risk_free_rate` = 0.0428 (Cat A) — The 3-month T-bill rate (DTB3, 2026-12-16) is 4.28%. It is a USD rate applied to an AUD security, so there is a currency mismatch in the CAPM hurdle.
- `gearing` = 0.316 (Cat A) — Fundamentals block, filing 36642, 2026-08-27: headline gearing of 31.6% at 2026-06-30. The issuer's covenant LVR was 36.8% against a 60% covenant. The text read does not define the ratio, and the platform could not cross-check it because borrowings and total assets were not both extracted.
- `interest_cover` = 4.3 (Cat A) — Fundamentals block, filing 36642, 2026-08-27: ICR of 4.3 times against a 2.0 times covenant minimum, at 2026-06-30.
- `occupancy_wale` = 95.6% / 4.6 years (Cat A) — Fundamentals block, filing 36642, 2026-08-27: Investment Portfolio occupancy of 95.6% and WALE of 4.6 years at 2026-06-30.
- `ffo_payout` = 0.74 (Cat B) — FFO was 4.2c per security in FY26 (CMW.AX 2026-08-27 FY26 Results Announcement), which is 21c after the 1-for-5 consolidation. The annualised distribution of 15.5c is about 74% of that FFO. This is my own derivation. The platform could not score coverage because it found no DPU, so the gate is info.
- `share_consolidation` = 5-for-1 (Cat A) — CMW.AX 2026-11-24 announcement: the 5-for-1 stapled security consolidation is complete, leaving 523.8m quoted securities. The stored price series shows the split on 2026-11-19. Volatility, beta and Rm allow for it in code.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 262 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- The own-market basis applies, with VAP.AX as the benchmark. Beta of 0.56 rests on a correlation of only 0.36 and is noisy. Rm of 3.2% is below Rf of 4.3%, so CAPM alpha is flattered and should not be read as a reason to own the name. Rf is a USD T-bill rate applied to an AUD security.
- Office valuation and cap-rate risk, and re-leasing risk on a WALE of 4.6 years. Gearing of 31.6% (LVR 36.8%) and ICR of 4.3x are comfortable today, but there is little buffer if values fall materially.
- Distribution coverage could not be scored by the platform, because the results filing yielded no DPU. FY27 guidance is for a flat distribution, and the 74% payout rests on my own derivation from FFO.
- High volatility of about 29% and a recent price run-up of about 16% since 2026-11-30 leave a wide outcome range. A post-consolidation price series (split on 2026-11-19) and thin top-3 asset, tenant and fee data leave the asset-quality and management-alignment gates at info.
- Complexity of the stapled group (Investment Management and Co-investment alongside the property portfolio), with fee income sensitive to institutional capital raising and to fund performance.

## Invalidation Condition
Exit if Cromwell cuts the distribution below the guided 15.5c per annum (post-consolidation) or if FFO payout exceeds 100%. Also exit if headline gearing rises above 40% or interest cover falls toward the 2.0x covenant. A further trigger is portfolio occupancy below 92% with WALE below 4 years, or asset sales well below book value that destroy NTA.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
