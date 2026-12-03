# Correction: two Track A sales that should not have been made, and one that could not be

In two daily runs, Track A — Fully Automated Portfolio sold part or all of a holding it had no reason to sell. In one of them it also recorded the sale of a holding it did not have. We have fixed the fault. The performance figures are right: they show the two sales as they happened.

## What was wrong

Each morning Track A decides on new research proposals. When the purchases it wants would take the portfolio over one of its limits, something has to give: a purchase is taken back, or a holding is sold to make room.

Until 3 December a purchase could only be taken back in a roundabout way. Track A recorded a sale of the same name, and that sale was then cancelled against the purchase. In two runs the cancelling went wrong. In both, every purchase of the run was rejected in the end, the portfolio was within its limits with no sale at all, and a sale was made anyway.

**29 November (UTC).** The run decided to add to CQR.AX, taking it from 1.00% of the portfolio to 3.00%. That would have breached the limits, so it took the purchase back by recording a sale of CQR.AX. The purchase was cancelled. The sale was not, and the whole holding was sold: 34,432 units.

**2 December (UTC).** The run decided on three purchases, one of them an addition to SGP.AX from 1.96% to 3.00%. All three were rejected in the end. A sale of SGP.AX down to 1.40% was left standing, and 16,885 units were sold, 28.4% of the holding. The same run recorded a sale of CMW.AX, a name it had decided to buy and then did not buy. There was nothing to sell. That sale failed, and the failure is how the fault was found.

## Which records

| Decision recorded | Date (UTC) | Holding | What the record says | What happened |
| --- | --- | --- | --- | --- |
| A_cap_resolution_a_CQR_AX_20261129_233001_5e449ebb | 2026-11-29 | CQR.AX | Sell the whole holding to stay within limits | Sold: 34,432 units, the whole holding, valued at USD 91,141 when the run began. No limit required it |
| A_memo_triggered_a_CQR_AX_20261129_233001_eb3120c2 | 2026-11-29 | CQR.AX | Purchase rejected: reversed by a sale of the same name | The purchase was not made. That is correct, but the sale should have been cancelled with it |
| A_cap_resolution_a_SGP_AX_20261202_233001_7295d2ec | 2026-12-02 | SGP.AX | Reduce to 1.40% to stay within limits; described as a new purchase that costs nothing to trim | Sold: 16,885 of 59,393 units, valued at USD 50,483 when the run began. The units sold were held before the run. No limit required it |
| A_memo_triggered_a_SGP_AX_20261202_233001_dad606d0 | 2026-12-02 | SGP.AX | Purchase rejected: reversed by a sale of the same name | The purchase was not made. That is correct, but the sale should have been cancelled with it |
| A_cap_resolution_a_CMW_AX_20261202_233001_2304811a | 2026-12-02 | CMW.AX | Sell the whole holding | Nothing was sold. Track A did not hold CMW.AX |
| A_memo_triggered_a_CMW_AX_20261202_233001_2b25b8f0 | 2026-12-02 | CMW.AX | Purchase rejected because it needed a sale of SGP.AX | The purchase was not made. The reason given is wrong: the purchase had already been taken back |

Two of these records also show the portfolio above its 95% limit on total invested: 96.37% on the CMW.AX record and 95.77% on the SGP.AX record. It was not above the limit. Those figures still counted purchases that were then not made. After the SGP.AX sale the portfolio was about 94.2% invested.

## What was and was not affected

The two sales were real. Together they were about USD 141,600, about 1.6% of the portfolio, and each paid the trading charge of 0.25%. The portfolio's holdings, value and performance are calculated from the positions actually held, so they include both sales at the prices at which they were made. No published performance figure is wrong.

What is wrong is that the sales were made, what three of the records above say about why, and the total invested figure on two of them.

Track B — Human Investment Committee Portfolio was not affected. Its sales are decided by the operator.

## What we have done

From 3 December 2026 (UTC):

- Track A takes a purchase back directly, in full or in part, on the purchase's own record. It no longer records a sale to do so.
- A sale can be recorded only for a holding the portfolio had before the run.
- Before a run's decisions are recorded, each sale is checked against the purchases that finally stand. A sale stands only if a limit would be breached without it.
- Before any sale is recorded, the platform checks that the holding exists.
- The country, sector and total invested figures on a sale record are worked out from the purchases that finally stand.

The rule is in METHODOLOGY.md, section 5.2. We ran both of these runs again through the corrected system before putting it into use. In each, Track A took purchases back, in full or in part, and sold nothing.

We have not bought the holdings back. Track A is run without human intervention, and a purchase made by hand would put an operator's decision into its record. Track A may buy either name again on a later research proposal.

We have not edited the published records. The audit repository keeps every record as it was first committed, and this correction sits beside them. The CMW.AX sale remains in the record as a decision that was not, and could not be, carried out.

---

*Record of a simulated portfolio from a personal research project. No money is invested and no orders are placed. Not investment advice, and not a recommendation to buy, sell or hold any security. Produced in whole or in part by AI language models and may contain errors. The views are the author's own and not those of any employer. See README.md in this repository.*
