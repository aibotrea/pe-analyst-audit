# Correction: three Track A sale decisions that were recorded but not carried out

Three decisions in Track A — Fully Automated Portfolio recorded the sale of a holding that was not sold at the time. We have fixed the fault. The performance figures were not affected.

## What was wrong

Once a week Track A reviews every holding and decides to keep it, or to sell part or all of it. Each decision is published in this repository.

The weekly review recorded and published its decisions but did not carry out the sales. Of 549 weekly review decisions recorded before the fix, 546 were to keep the holding and 3 were to sell the whole holding. Those three sales were not made. Each holding stayed in the portfolio until a later daily run sold it for a different reason: to keep the portfolio within its limits after new purchases.

## What was not affected

Holdings, their values, the portfolio's value and its performance are calculated from the positions actually held. They were right throughout: they show the three holdings for as long as the portfolio really held them. Each was sold in full between 1 and 13 days after its decision, so no holding in the portfolio today is affected. Track B — Human Investment Committee Portfolio was not affected: its sales are carried out when they are decided.

## Which records

The table gives each decision, the date the holding was actually sold and the decision it was sold under. Share of portfolio is the holding's weight when the decision to sell was recorded. The prices are the last closing price before the decision and the price at which the holding was sold, before the trading charge.

| Decision recorded | Date (UTC) | Holding | Share of portfolio | Sold (UTC) | Days later | Sold under decision | Price at decision | Price when sold |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A_rebalance_a_2979_T_20260830_110402_4446f6ce | 2026-08-30 | 2979.T | 0.08% | 2026-09-12 | 13 | A_cap_resolution_a_2979_T_20260912_233002_3f0191bd | JPY 101,000 | JPY 98,800 |
| A_rebalance_a_DCRU_SI_20260927_110322_5db715f5 | 2026-09-27 | DCRU.SI | 0.49% | 2026-09-28 | 1 | A_cap_resolution_a_DCRU_SI_20260928_233001_dfcfffe9 | USD 0.460 | USD 0.455 |
| A_rebalance_a_8976_T_20261004_110140_3d8abe6d | 2026-10-04 | 8976.T | 1.50% | 2026-10-14 | 10 | A_cap_resolution_a_8976_T_20261014_233002_62c19099 | JPY 295,400 | JPY 293,900 |

Between the decision and the sale, the record also shows:

- 2979.T: the weekly review of 2026-09-06 recorded a decision to keep the holding.
- 8976.T: the daily run of 2026-10-07 recorded a decision to reject a research proposal on the holding.
- 8976.T: part of the holding was sold on 2026-10-13 and the rest on 2026-10-14, each time to keep the portfolio within its limits.

In each case the price was lower when the holding was sold than when the decision was recorded.

## What we have done

The weekly review now carries out each sale as soon as it is recorded, and a test checks that it does. Before it records a sale it checks that a price and, for a holding not priced in US dollars, an exchange rate are available; if either is missing, the decision is not recorded. This applies to weekly reviews from 2026-11-29 (UTC) onwards.

We have not edited the published records. The audit repository keeps every record as it was first committed, and this correction sits beside them. The three decisions above remain in the record as decisions that were not carried out.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
