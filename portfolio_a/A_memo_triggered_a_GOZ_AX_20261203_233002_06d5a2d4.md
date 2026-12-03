# Track A Decision — GOZ.AX

**Decision ID**: `A_memo_triggered_a_GOZ_AX_20261203_233002_06d5a2d4`
**Flow context**: memo_triggered_a
**Decided at**: 2026-12-03T23:30:02.918240+00:00
**Decided by**: gp
**Source memo**: [`GOZ.AX_2026-12-03_equity_reit_v1@1.0_d99ee2ae665b`](../memos/GOZ.AX_2026-12-03_equity_reit_v1@1.0_d99ee2ae665b.md)
**GP cycle**: `A_cycle_2026-12-03T23:30:02.918240+00:00_4925e354`

## Action

- **Action**: `reject`
- Conviction-implied target: 5.00%

## Reasoning

**Reason class**: `reject_capacity`

Expected return of 7.5% is the strongest in the batch on a risk-adjusted basis, with PGain of about 71% and 13.6% volatility. However, the yield, coverage and gearing are unverified Category C inputs, and the distribution coverage gate carries a -1 override. Australia is already the largest country exposure at about 33%, and Diversified (the sector this ticker is classified under) is about 27%. Both are heavy, so I size at 3% instead of the 5% target. If the book is capacity-constrained, the displacement test should decide whether this earns a place against held Australian names. [Cap resolution: the purchase of this name at 3.0% was withdrawn before anything was bought, which costs nothing. It eases the Australia country cap, the Diversified sector cap, the total invested cap. Reason given: Cancel the new GOZ.AX purchase in full (3.0%). Withdrawing it cures all three breaches at no cost: Australia 36.16% to 33.16%, Diversified 30.19% to 27.19%, and total invested 97.23% to 94.23%. A partial cut cannot work, since the total-invested excess of 2.23% would leave a target under the 1% minimum for a new name. Its expected return of 0.0 pts is no better than the holdings it would crowd, so no existing holding is worth selling for it.]

## Post-Decision Exposures

- Total invested: 94.23%
- Country: `{"Singapore": 28.06, "Australia": 33.16, "HongKong": 7.96, "Japan": 25.04}`
- Sector: `{"Healthcare": 3.0, "Diversified": 27.19, "Data Centre": 2.9, "Industrial/Logistics": 21.94, "Retail": 19.83, "Hospitality": 4.63, "Residential": 8.75, "Office": 5.98}`

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
