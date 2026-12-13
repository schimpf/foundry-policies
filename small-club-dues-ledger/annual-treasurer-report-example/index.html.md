# Annual Treasurer Report for a Club: Example and Formulas

> What an annual treasurer report for club dues contains, and how expected, collected, outstanding and percent collected are worked out.

- Web: https://apps.schimpf.es/small-club-dues-ledger/annual-treasurer-report-example/
- App: Dues Ledger: Club Dues Tracker, https://apps.schimpf.es/small-club-dues-ledger/index.md
## What the annual treasurer report for club dues contains

At the annual meeting, the board and members expect the treasurer to show what came in and what is still owed. For membership dues, one table covers it. It has one row per member and the same columns every year:

| Column | Meaning |
|---|---|
| Member | Name, sorted alphabetically |
| Tier | Family, student, honorary or your own tier |
| Due | Dues for the fiscal year in that tier |
| Paid | All payments recorded in that fiscal year |
| Outstanding | Due minus paid, never below 0 |

The last row is a total for Due, Paid and Outstanding. This is also the layout of the annual dues report in Dues Ledger, in both the PDF and the CSV file.

## Who belongs in the report

A report lists every active member. An archived member appears only if they paid something in that fiscal year, so a member who left in March and paid in January still shows with their payment. An archived member who paid nothing stays out of the table. This keeps income complete and keeps old members from showing up as outstanding.

## The formulas

Four numbers summarize the table:

1. Expected is the sum of the Due column.
2. Collected is the sum of the Paid column.
3. Outstanding is the sum of each member's outstanding amount, where each member's amount is due minus paid and at least 0.
4. Collected percent is (expected minus outstanding) times 100, divided by expected, rounded down to a whole number. If expected is 0, the result is 100.

Because outstanding never goes below 0, an overpayment by one member cannot cancel a debt of another. It also cannot push the percent past 100.

## Worked example

Fiscal year 2026, five members. The family tier is 120, the student tier is 40, the honorary tier is 0.

| Member | Tier | Due | Paid | Outstanding |
|---|---|---|---|---|
| Ana | Family | 120 | 120 | 0 |
| Ben | Student | 40 | 20 | 20 |
| Chen | Family | 120 | 0 | 120 |
| Dana | Honorary | 0 | 0 | 0 |
| Eli | Student | 40 | 50 | 0 |
| Total | | 320 | 190 | 140 |

- Expected: 120 + 40 + 120 + 0 + 40 = 320
- Collected: 120 + 20 + 0 + 0 + 50 = 190
- Outstanding: 0 + 20 + 120 + 0 + 0 = 140
- Collected percent: (320 - 140) x 100 / 320 = 56.25, shown as 56

Collected (190) is higher than expected minus outstanding (180) because Eli paid 10 too much. The report states both numbers as they are. Tell the meeting that 56 percent of expected dues arrived and 140 is still open, and name the 10 as an overpayment that the club can credit to next year or return.

## What to say at the meeting

Keep the page to three things: the totals line, the list of members with an outstanding amount, and the percent. Hand the full table to the board as a PDF or CSV file. A CSV opens in any spreadsheet, so an auditor can check each row.

## Produce the report in Dues Ledger

Dues Ledger is a club treasurer app that builds this report in one tap. Open Reports, pick the fiscal year and check the preview on screen. Then export it as PDF (A4, with a title, the totals and one row per member) or as CSV, and share it from the phone with the board. Export needs Pro. Up to 15 active members and the preview work without a purchase.

The old year stays in Reports after you start the next fiscal year, so you can reprint last year's figures later. Money is stored in whole minor units (cents), so the totals add up without rounding errors.

Before you build the report, check that every payment sits in the right year and that statuses are right. [The club dues tracker template](../club-dues-tracker-template/) explains the columns and statuses the report builds on.
