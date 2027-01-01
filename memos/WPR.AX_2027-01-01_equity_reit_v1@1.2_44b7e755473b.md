# Specialist Memo — WPR.AX

**Memo ID**: `WPR.AX_2027-01-01_equity_reit_v1@1.2_44b7e755473b`
**Ticker**: WPR.AX (Waypoint REIT)
**Market**: Australia
**Sector**: Retail
**As of**: 2027-01-01
**Framework**: equity_reit_v1@1.2
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
Waypoint REIT is the listed fuel and convenience retail landlord, with 394 assets, 99.9% occupancy, a 5.9-year WALE, gearing of 32.4% in its 30-40% target range and 90% of debt hedged (fundamentals block, filing 37426, 2026-08-27). The units trade at 2.29 against NTA of 2.92. The December-quarter distribution of 4.32c was declared on 2026-12-10, supporting a forward yield of about 7.5%. The 9.0% expected return is a 7.5% yield plus 1.5% growth plus no change in the multiple. It rests on the guided 3% earnings growth, moderated for hedge costs, and on the view that the sector discount is wide [M4] but the lack of new capital [M3] and the rate path give no verified re-rating catalyst. Against a 12-month spread of 16.0%, this gives a P-gain of 71.3% and a starting conviction of 4. I apply one step down for concentration: a single fuel tenant supplies most of the income and the portfolio is one sub-sector, so the score is 3. The strongest argument against the view is that sector pricing is a bond-yield trade that could still deteriorate. The answer is that a 7.5% yield with a long WALE and low gearing pays the holder while waiting, but the base case gives no credit for a re-rating. The beta of 0.48 is a noisy estimate, and alpha is a supporting input only.

## News, analysts and the market
- **News**: No new information on bids, deals, management changes, guidance, financing or the main tenant was found in the last 90 days. The only news item, [N1], is an unconfirmed recap of the 1H26 result that names a single tenant as the source of 94.1% of rent. It supports no number, but it agrees with the concentration risk in the gate. The FY26 result and 2027 guidance have not been released.
- **Analysts' views**: No analyst arguments were found, only ratings and price targets without reasons, with a consensus of about A$2.54 to A$2.67, above the A$2.29 price. I use targets only as a range and never as input. My view is a 9% total return that relies on the yield rather than on a re-rating, so it is more cautious than a consensus that implies price upside. The strongest argument against my view is that falling bond yields could re-rate the sector; I give this no credit in the base case but show it in the bull scenario.
- **Market**: Retail rents and vacancy are supportive: Melbourne vacancy is tight and rents rose across sub-sectors [M1], and Q3 face rents rose in every asset class [M2]. These figures do not cover fuel and convenience sites specifically, so they lift growth only slightly. Listed A-REITs lost 13% in the nine months to September and traded at a 14.7% weighted discount to NTA [M4]. A new A-REIT vehicle raised 29% less than its target, pointing to limited investor appetite [M3]. That is why I put nothing into er_multiple_change.

Sources cited (5 of the 11 items given; news looked up 2027-01-02, market view of 2026-12-28):
- [N1] Kalkine, 2026-10-16 (unconfirmed): https://kalkine.com.au/stock-analysis/real-estate/why-does-waypoint-reit-asxwpr-rely-so-heavily-on-viva-energy-for-its-rental-income
- [M1] JLL, 2026-11-16: https://www.jll.com/en-au/insights/market-dynamics/melbourne-retail
- [M2] CBRE, 2026-10-20: https://www.cbre.com.au/insights/figures/australia-retail-figures-q3-2026
- [M3] Mingtiandi, 2026-12-18: https://www.mingtiandi.com/real-estate/finance/charter-halls-bargain-hunting-reit-lists-on-asx-after-missing-ipo-target-by-29
- [M4] Mingtiandi, 2026-12-18: https://www.mingtiandi.com/real-estate/finance/charter-halls-bargain-hunting-reit-lists-on-asx-after-missing-ipo-target-by-29

## Recent developments
- 2026-12-10 Declared a distribution of 4.32c per security for the quarter to 2026-12-31 (ex-date 2026-12-30, record 2026-12-31, payment 2027-03-10).
  - effect on the view: This is above the 4.25c paid for the June quarter, so the yield is supported at about 7.5%. It also suggests that the December quarter is on track for the 17.14c 2026 guidance. The ex-date has passed, so it does not count in the next 12 months.
  - source: ASX Appendix 3A.1, filing 03177514, 2026-12-10
- 2026-08-27 1H26 results: distributable earnings per security of 8.59c (up 3.4%), NTA of $2.92, gearing of 32.4%, and a 2026 guidance of 17.14c (3% growth) confirmed.
  - effect on the view: This supports the yield and growth parts of E(R) and the leverage gate. The 10bp rise in the cap rate to 5.71% is a reminder that valuations are sensitive to rates.
  - source: 1H2026 Results, filing 37426
- 2026-12-22 Kalkine published commentary on whether long fuel-site leases support growth. Only the headline was seen in the news search, so the article was not read.
  - effect on the view: No effect on the view, because the content was not read and the source is not verified.
  - source: news search headline

Announcements listed for the analyst (stored filings since 2026-07-06 with an event title): 0

## Quantitative Chain

- E(R): 0.0900
- E(R) build, added up in code: yield 0.0750 + growth 0.0150 + multiple change 0.0000 = 0.0900
- Std dev: 0.1603
- P-gain: 0.7127
- CAPM alpha: 0.0508
- Beta: 0.4771
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0349 (trailing 5-year total return)
- CAPM required return: 0.0392 (below Rf)
- Volatility: 0.1724 (259 daily returns in the last 378 calendar days)
- Spread rule: 0.93 x volatility at 12 months (return_spread v1 (BL-182, 28 Dec 2026)); no simulation
- P-gain floors: 5 at 0.776, 4 at 0.649, 3 at 0.537, 2 at 0.427 (starting score 4, gate steps -1)
- Stress reference, not used in the score: 12 months to 31 March 2020, median REIT in Australia -22.1%, worst one in twenty of all names -43.2%

## Scenarios
- **bear**: E(R)=-0.0900
  - Sticky inflation keeps bond yields high, or the RBA hikes again. The sector de-rates a further 10% and the NTA discount widens. Cap rates expand by 25bp or more, and hedge roll-off holds distribution growth near zero. Concentration on one tenant and weak flows into listed property add pressure. Yield of 7.3% plus growth of 0% less a de-rating of about 10%, plus allowance for a weak tail.
- **base**: E(R)=0.0900
  - Central case as built: a 7.5% yield, 1.5% distribution growth and no change in the multiple. Occupancy stays near 100%, gearing stays in the 30-40% range, and the NTA discount is unchanged.
- **bull**: E(R)=0.2000
  - Rate cuts arrive and long bond yields fall. The NTA discount narrows from about 22% to about 12%, adding about 10% to the price. Distribution growth reaches 3% (in line with guidance) and the yield is 7.5%.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=pass
  - scored in code: 32.4% at 2026-06-30 (other), test below 40% (house convention); filing 37426; the text read does not define the ratio
- `sponsor_quality` — status=info
- `distribution_coverage` — status=info
  - scored in code: not measurable: no FFO figure and DPU for the same period
- `asset_quality_concentration` — status=pass [override_applied=-1]
- `management_alignment` — status=pass

## Fundamentals block
- filing 37426 filed 2026-08-27 (extraction 267, bl179-v4.1)
- leverage 32.4% (other) at 2026-06-30; limit 40% (house convention)
- DPU 4.25 cents per security (quarter to 2026-06-30)
- trailing yield 7.42% on close 2.2899999618530273 (2026-12-31)

## Key Assumptions
- `er_yield` = 0.075 (Cat B) — The trailing yield is 7.42% (fundamentals block, filing 37426, 2026-08-27: annualised 17c DPU over the 2.29 close on 2026-12-31). I use 7.5%, which is slightly higher. The 2026-12-10 ASX distribution notice (filing 03177514) declares 4.32c for the December quarter, up from 4.25c. That quarter goes ex on 2026-12-30, so it falls outside the next 12 months. I assume the four following quarters pay about 17.2c in total, in line with the 17.14c 2026 distributable earnings guidance, for a yield of about 7.5% on 2.29. The 2027 guidance has not been released. This is a forward DPU estimate, so Category B.
- `er_growth` = 0.015 (Cat C) — Management guided to 2026 distributable earnings of 17.14c, 3% above 2025 (1H26 results, filing 37426, 2026-08-27). I assume slower growth of about 1.5% over 12 months, because hedges roll onto higher rates and the cap rate rose 10bp to 5.71%. Market rents are rising across retail sub-sectors [M1][M2], but those figures cover Melbourne or general asset classes, not fuel and convenience sites, so they move the figure only slightly upward. No verified news on 2027 lease reviews or guidance was found. Model assumption; sensitivity is shown in the scenarios.
- `er_multiple_change` = 0.0 (Cat C) — Nil. Units trade at about 2.29 against NTA of 2.92 (fundamentals block), a discount of about 22%. The A-REIT sector traded at a weighted discount of 14.7% to NTA at end-September [M4], so a wide discount exists. Against it, a new A-REIT vehicle raised 29% less than its target, which points to limited investor appetite for the sector [M3]. The 10-year yield path is uncertain. I see no verified catalyst for a re-rating within 12 months, so the part is nil. It is a model assumption.
- `risk_free_rate` = 0.0432 (Cat A) — 3-month T-bill rate (DTB3) of 4.32% on 2026-12-30 from get_tbill_rate. It is a US rate used per methodology for an AUD name.
- `occupancy_wale` = 99.9% occupancy; WALE 5.9 years (Cat A) — Fundamentals block, filing 37426, 2026-08-27 (at 2026-06-30).
- `gearing` = 0.324 (Cat A) — Fundamentals block, filing 37426, 2026-08-27: gearing of 32.4% at 2026-06-30, in the issuer's 30-40% target range. Debt maturity is 3.8 years and 90% of debt is hedged.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 259 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.

## Key Risks
- Tenant concentration: one fuel retailer is the dominant tenant in a single-sub-sector portfolio. A credit event, a lease renegotiation, or a weak lease renewal around 2030 would hit income directly. The share (94.1%) comes from an unconfirmed item [N1], and the tenant is not named in the filings read.
- Rate and bond-yield risk: the sector fell in 2026 as yields rose [M4], the cap rate already widened 10bp to 5.71%, and 10% of debt is unhedged. Hedge roll-off can hold back distribution growth. A further rise in yields could widen the NTA discount of about 22% and push valuations down.
- Distribution coverage is not measured (gate info): the filing gave no FFO figure for the same period as the DPU. The 2026 guidance of 17.14c is a distributable earnings measure, not the FFO test in the framework.
- Evidence gaps: the FY26 result and 2027 guidance are not released, no analyst arguments were found, and no in-window news on financing costs or the main tenant was found. Weak flows into listed property [M3] may keep the discount wide. Rf is the US 3-month T-bill (4.32%), which is above Rm (3.49%), so CAPM alpha is flattered and is only a supporting input. Volatility rests on 259 daily returns, slightly less than a full year. For reference, the median REIT in this market returned -22.1% in the 12 months to 31 March 2020. The sponsor_quality gate is scored info because no sponsor evidence was found.

## Invalidation Condition
Exit if the main tenant's credit quality deteriorates, or it fails to renew or cuts rent on a material share of leases. Exit if the 2027 guidance implies distributable earnings per security below the 2026 level of 17.14c while the December-quarter 4.32c rate is not held. Exit if gearing rises above 40% or the NTA falls materially because the cap rate widens beyond about 6.0%, from 5.71% at June 2026.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
