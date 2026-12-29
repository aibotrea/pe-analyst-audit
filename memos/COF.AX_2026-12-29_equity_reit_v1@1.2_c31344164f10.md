# Specialist Memo — COF.AX

**Memo ID**: `COF.AX_2026-12-29_equity_reit_v1@1.2_c31344164f10`
**Ticker**: COF.AX (Centuria Office REIT)
**Market**: Australia
**Sector**: Office
**As of**: 2026-12-29
**Framework**: equity_reit_v1@1.2
**Conviction score**: 3/5 (Moderate)
**Max position**: 5.0%

## Thesis
COF is a pure-play office REIT with a forward yield of about 9.7% on FY27 distribution guidance of 9.0 cpu (the 10.1 cpu FY26 DPU gives a trailing 10.86%, but the distribution has been cut). Its units trade at about a 44% discount to the A$1.66 NTA. The office market is improving: Sydney CBD vacancy fell to 13.6% and prime rents rose 8.3% [M1], and COF reported +4.1% re-leasing spreads and a lower FY27 expiry profile (Q1 FY27 update, 2026-10-15). Against that, gearing is 43.7% and interest cover 2.0x, so the leverage gate fails and takes one step off conviction. A-REITs fell 13% in nine months to September and investor appetite for the sector is weak [M2][M3]. The 10.18% expected return is a 9.68% yield plus 0.5% growth with no re-rating. Against a 12-month return spread of 16.9% it gives a P-gain of 72.7% and a starting conviction of 4, which the leverage override lowers to 3. Alpha of 6.2% is a supporting input only, and beta of 0.43 is a noisy estimate.

## News, analysts and the market
- **News**: The only dated issuer news in the window is the Q1 FY27 update, which reaffirmed FY27 guidance and showed positive re-leasing spreads [N1]; it is also in the company's own filing. No bids, CEO or CFO changes, financing news or legal matters were found. The sponsor's substantial-holding notices were not read, so what they imply is unknown.
- **Analysts' views**: No analyst view with an argument was found for COF itself, and no broker rating dated after 30 September. Sector views are two-sided: one house says A-REITs trade at material discounts to asset values but that high real bond yields are the main risk [M7], and another expects falling bond yields to lift cap-rate valuations [M8]. These views are not used in E(R). The strongest argument against this memo is that earlier rate cuts would re-rate office REITs sharply. The memo allows no re-rating because the timing is unverified and leverage is high.
- **Market**: Sydney CBD vacancy has fallen for several quarters and prime rents rose 8.3% [M1], which supports modest growth, but that is one city's prime segment and not COF's whole portfolio. Listed A-REITs fell 13% in the nine months to September and trade at a 14.7% weighted discount to NTA [M3]. A new A-REIT listing raised 29% less than its target [M2], which points to weak demand for the sector. This is why er_multiple_change is nil.

Sources cited (8 of the 10 items given; news looked up 2026-12-29, market view of 2026-12-28):
- [N1] Kalkine, 2026-10-15 (unconfirmed): https://kalkine.com.au/stock-analysis/mining/why-centuria-office-reit-asxcof-reported-leasing-across-ten-transactions-and-reaffirmed-fy27-distribution-guidance
- [M1] JLL, 2026-10-12: https://www.jll.com/en-au/newsroom/australian-office-markets-remained-robust-through-q3
- [M2] Mingtiandi, 2026-12-18: https://www.mingtiandi.com/real-estate/finance/charter-halls-bargain-hunting-reit-lists-on-asx-after-missing-ipo-target-by-29
- [M3] Mingtiandi, 2026-12-18: https://www.mingtiandi.com/real-estate/finance/charter-halls-bargain-hunting-reit-lists-on-asx-after-missing-ipo-target-by-29
- [M4] richer.au (James Zhang), 2026-10-03 (unconfirmed): https://richer.au/asx-reits-whats-worth-buying/
- [M5] Trading Economics, 2026-12-24 (unconfirmed): https://tradingeconomics.com/australia/government-bond-yield
- [M7] ASX investor update (SG Hiscock), 2026-08-03: https://www.asx.com.au/blog/investor-update/2026/outlook-for-listed-property-in-fy27-and-beyond
- [M8] FNArena, 2026-12-11: https://fnarena.com/2026/12/11/the-quiet-a-reit-rally-ahead-of-rba-rate-cuts/

## Recent developments
- 2026-10-15 Q1 FY27 operating update: about 6,937 sqm of leasing terms agreed across 10 transactions at +4.1% re-leasing spreads, FY27 expiry profile cut from 4.7% to 2.7%, FY27 FFO guidance of 11.3 cpu and distribution guidance of 9.0 cpu reaffirmed.
  - effect on the view: Supports the small positive er_growth and confirms that the forward yield rests on 9.0 cpu, not the FY26 10.1 cpu. No change to the gates.
  - source: COF.AX 2026-10-15 Q1 FY27 operating update; [N1]
- 2026-12-01 December quarter distribution declared at 2.25 cpu, with the distribution reinvestment plan still suspended (ex-date 30 December 2026, payment 29 January 2027).
  - effect on the view: A quarterly run-rate of 2.25 cpu equals the 9.0 cpu annual guidance, which supports er_yield. The suspended reinvestment plan means no new equity is raised through it.
  - source: COF.AX 2026-12-01 December 2026 Distribution Declaration
- 2026-12-23 Change in substantial holding notice from CNI (the Centuria sponsor group), with a similar notice on 2026-12-03 and another reported by the outside search on 22 Dec. Only the titles were read.
  - effect on the view: The size and direction of the change were not read. It is a watch item for the sponsor_quality gate and gives no number for E(R).
  - source: COF.AX stored filings list, 2026-12-03 and 2026-12-23

Announcements listed for the analyst (stored filings since 2026-07-03 with an event title): 0

## Quantitative Chain

- E(R): 0.1018
- E(R) build, added up in code: yield 0.0968 + growth 0.0050 + multiple change 0.0000 = 0.1018
- Std dev: 0.1690
- P-gain: 0.7266
- CAPM alpha: 0.0619
- Beta: 0.4256
- Beta and Rm benchmark: VAP.AX (own market)
- Rm: 0.0350 (trailing 5-year total return)
- CAPM required return: 0.0399 (below Rf)
- Volatility: 0.1817 (260 daily returns in the last 378 calendar days)
- Spread rule: 0.93 x volatility at 12 months (return_spread v1 (BL-182, 28 Dec 2026)); no simulation
- P-gain floors: 5 at 0.776, 4 at 0.649, 3 at 0.537, 2 at 0.427 (starting score 4, gate steps -1)
- Stress reference, not used in the score: 12 months to 31 March 2020, median REIT in Australia -22.1%, worst one in twenty of all names -43.2%

## Scenarios
- **bear**: E(R)=-0.1200
  - Bond yields rise again (stagflation path with sticky inflation and further RBA hikes). Cap rates expand by about 50bp and book values fall. The units de-rate further as gearing above 43% and interest cover near 2.0x limit refinancing room. Occupancy falls below 90% and the distribution is cut again below 9.0 cpu. The 9.7% yield is offset by a price fall of about 20%.
- **base**: E(R)=0.1018
  - Central case as built: a 9.68% forward yield on the 9.0 cpu guidance, plus 0.5% growth from positive re-leasing spreads and a lower expiry profile, and no change in the multiple.
- **bull**: E(R)=0.2400
  - Bond yields fall and the RBA cuts earlier than expected. Sydney prime rent growth carries into the portfolio, and occupancy and valuations stabilise. Part of the discount to NTA closes, adding about 10% to the price on top of the yield and about 2.5% growth.

## Qualitative Gates
- `leverage_within_regulatory_limit` — status=fail [override_applied=-1]
  - scored in code: 43.7% at 2026-06-30 (net), test below 40% (house convention); filing 36755
  - override reason: Gearing of 43.7% is above the 40% house convention (not a regulatory limit), and interest cover is a thin 2.0x. Mitigants are no debt expiry until FY29, 4.3 years of weighted debt expiry, 76% hedged and A$180m of headroom, so I apply one step rather than two.
- `sponsor_quality` — status=pass
- `distribution_coverage` — status=pass
  - scored in code: 0.0% of the distribution not paid from recurring earnings (FFO per unit / DPU (issuer's measure: ffo)), pass up to 10%, flag up to 25%; filing 36755
  - override reason: FY26 FFO of 11.2 cpu covered the 10.1 cpu distribution 1.11 times, with 0% paid from non-recurring sources, so no override is applied.
- `asset_quality_concentration` — status=pass
- `management_alignment` — status=pass

## Fundamentals block
- filing 36755 filed 2026-08-04 (extraction 303, bl179-v4.1)
- leverage 43.7% (net) at 2026-06-30; limit 40% (house convention), interest cover 2 times
- distribution not paid from recurring earnings: 0% (FFO per unit / DPU (issuer's measure: ffo))
- DPU 10.1 cents (full_year to 2026-06-30)
- trailing yield 10.86% on close 0.9300000071525574 (2026-12-29)

## Key Assumptions
- `er_yield` = 0.0968 (Cat B) — Forward yield, not the trailing 10.86% in the fundamentals block (filing 36755, 2026-08-04). The trailing figure uses the FY26 DPU of 10.1 cpu. FY27 distribution guidance is 9.0 cpu, a cut of about 11%, reaffirmed in the Q1 FY27 update (COF.AX 2026-10-15 operating update) and consistent with the 2.25 cpu quarterly declaration (COF.AX 2026-12-01 distribution declaration, 4 x 2.25 = 9.0). 9.0 cpu divided by the 2026-12-29 close of A$0.93 gives 9.68%. The payout is about 80% of guided FFO of 11.3 cpu.
- `er_growth` = 0.005 (Cat C) — Small positive growth. Re-leasing spreads were +4.1% in Q1 FY27 and about +5% in FY26. The FY27 expiry profile fell to 2.7% (COF.AX 2026-10-15 operating update). Sydney CBD vacancy fell to 13.6% and prime gross effective rents rose 8.3% in the year to Q3 2026 [M1]. Against that, COF's 18-asset portfolio is only 91% occupied, the weighted average cap rate rose from 6.89% to 7.04% and book value fell, so Sydney market rent growth is not carried across to the portfolio. FFO guidance of 11.3 cpu is only 0.9% above FY26's 11.2 cpu. Model assumption; sensitivity is in the scenarios.
- `er_multiple_change` = 0.0 (Cat C) — Nil. The units trade at A$0.93 against NTA of A$1.66 (fundamentals block, filing 36755), a discount of about 44%. The listed A-REIT sector is at a 14.7% weighted discount to NTA [M3]. A-REITs lost 13% in the nine months to September [M3]. A fresh A-REIT listing was 29% short of its raise target, which shows limited investor appetite [M2]. These point opposite ways, and no verified item gives a catalyst or timing for closing the discount. Gearing of 43.7% and interest cover of 2.0x also limit a re-rating. Model assumption.
- `beta_caveat` = disclosed (Cat B) — Beta computed against VAP.AX (Vanguard Australian Property Securities Index ETF), the benchmark blend's REIT ETF for Australia, on 260 daily log returns over one year, the ETF in its own quote currency. Rm is the same ETF's trailing 5-year total return, distributions reinvested on the ex-date, annualised log return. Category B for estimation noise. CAPM alpha inherits the same noise.
- `risk_free_rate` = 0.0436 (Cat A) — get_tbill_rate DTB3 (US 3-month T-bill) 4.36% on 2026-12-28, as the methodology requires. It is a USD rate used for an AUD-quoted name.
- `leverage` = 0.437 (Cat A) — Gearing 43.7% at 2026-06-30, interest cover 2.0x, LVR 44.8%, debt expiry 4.3 years, 76% hedged, no debt expiry until FY29 (fundamentals block, filing 36755, 2026-08-04). This is 147 days old.
- `nta_per_unit` = 1.66 (Cat A) — NTA per unit A$1.66 at 2026-06-30 (fundamentals block, filing 36755, 2026-08-04). Occupancy is 91% by gross income and WALE is 4.0 years.

## Key Risks
- Leverage: gearing of 43.7% is above the 40% house convention and interest cover is 2.0x. The figures are at 2026-06-30 and 147 days old. A further fall in valuations (the weighted average cap rate already rose to 7.04%) would push gearing and the loan-to-value ratio towards covenants.
- Distribution: the DPU is guided down from 10.1 cpu to 9.0 cpu, and the payout is about 80% of FFO. A further cut or weaker FFO would remove the main part of the return, since yield is about 95% of E(R).
- Sector and rates: office REITs are sensitive to bond yields. A-REITs fell 13% in nine months to September [M3] and the sector faces fund outflows (one report on this is unconfirmed [M4]). The ASX-listed Australian 10-year yield and RBA rate path are also unconfirmed [M5]. The units lost a median of 22.1% in the 12 months to 31 March 2020 on the stress reference.
- Evidence gaps: the sponsor's substantial-holding notices (22 and 23 Dec, 3 Dec) were not read, and no broker rating or target dated after 30 September was found. Also not found were news on financing, tenants, M&A or management changes. The office assets are 91% occupied with a 4.0-year WALE, so tenant concentration was not assessed in detail.
- The risk-free rate is a US T-bill rate applied to an AUD asset, and beta of 0.43 (correlation 0.43) is a noisy estimate, so alpha is not a reason to own the name.

## Invalidation Condition
Exit if gearing rises above 45% or interest cover falls below 1.8 times, or a covenant waiver is needed. Also exit if FY27 distribution guidance of 9.0 cpu is cut again, if occupancy falls below 89% for two consecutive reporting periods, or if the sponsor CNI cuts its holding in a way that signals reduced commitment and the units trade below NTA with no re-leasing progress.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
