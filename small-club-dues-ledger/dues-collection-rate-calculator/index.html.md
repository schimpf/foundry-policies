# Club Dues Collection Rate Calculator

> Work out how much of your club dues you have collected, what is still outstanding and the collected percent, per tier, the way a club dues tracker does.

- Web: https://apps.schimpf.es/small-club-dues-ledger/dues-collection-rate-calculator/
- App: Dues Ledger: Club Dues Tracker, https://apps.schimpf.es/small-club-dues-ledger/index.md
## How the answer is worked out

The calculator follows the same rules as the annual treasurer report in Dues Ledger. Each tier has a number of members and an amount per member. Expected dues are members times amount, added up over all tiers.

A member who paid in full owes nothing. A member who paid part still owes the rest. The calculator takes the open amount of the members who have not paid in full (their dues minus the partial payments entered) and never lets it go below zero. An overpayment does not reduce what other members owe.

The collected percent is the expected dues minus the outstanding amount, divided by the expected dues, times 100, rounded down to a whole number. If nothing is expected, for example when every member is honorary, the result is 100 percent.

## Worked example

A chess club has 12 family members at 120.00, 8 student members at 60.00 and 3 honorary members at 0.00.

| Tier | Expected | Paid in full | Partial payments | Outstanding |
|---|---|---|---|---|
| Family | 1,440.00 | 9 | 40.00 | 320.00 |
| Student | 480.00 | 6 | 20.00 | 100.00 |
| Honorary | 0.00 | 3 | 0.00 | 0.00 |

Expected is 1,920.00 and outstanding is 420.00, so 1,500.00 is collected. (1,920 minus 420) times 100 divided by 1,920 is 78.125, which the app shows as 78 percent.

## What the calculator leaves out

The calculator works with totals per tier. Dues Ledger keeps every payment with its date, method and note, so the club dues tracker shows who paid, who is partial and who is overdue by name. It adds the fiscal year you choose, the archived members who paid during the year, and the report as PDF and CSV for the board.

An interactive calculator is on the web page: https://apps.schimpf.es/small-club-dues-ledger/dues-collection-rate-calculator/
