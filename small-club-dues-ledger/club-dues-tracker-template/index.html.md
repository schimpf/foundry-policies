# Club Dues Tracker Template: Columns and Statuses

> How to set up a club dues tracker and ledger: the columns to keep, the four member statuses, and a worked example with full and partial payments.

- Web: https://apps.schimpf.es/small-club-dues-ledger/club-dues-tracker-template/
- App: Dues Ledger: Club Dues Tracker, https://apps.schimpf.es/small-club-dues-ledger/index.md
## What a club dues tracker needs to record

A club dues tracker answers one question for the treasurer: who has paid, and how much is still open. A sheet or notebook can do that if it holds the same few facts for every member. Keep these columns for each member and each fiscal year:

| Column | What it holds | Example |
|---|---|---|
| Member | Full name | Ana Torres |
| Tier | The dues group the member belongs to | Family |
| Due | The dues for the year in that tier | 120.00 |
| Paid | The sum of all payments in the year | 120.00 |
| Outstanding | Due minus paid, never below 0 | 0.00 |
| Last paid on | Date of the latest payment | 3 March |
| Status | Paid, partial, overdue or due | Paid |

Add a second table for the payments themselves: member, date, amount, method (cash, transfer, card, check) and a note. The Paid column is always the sum of this table for one member and one year. If you type a total into Paid by hand, the two will drift apart within a year.

## Set up dues tiers

Most small clubs charge more than one rate. Dues Ledger ships with three tiers you can edit or extend: family, student and honorary. Each tier has an amount per year. Honorary members have a due amount of 0, so they always show as paid and never as overdue.

Each fiscal year also has a due date. Dues count as late only after that date. You choose the start and end of the fiscal year yourself, so a club that runs from September to August works as well as a calendar-year club.

## The four member statuses

The status follows from three numbers: what the member owes, what the member has paid, and whether today is after the due date. The app applies these rules in this order:

1. Paid: the member has paid the full amount or more (paid is at least due).
2. Partial: the member has paid something, but less than the full amount.
3. Overdue: the member has paid nothing and today is after the due date.
4. Due: the member has paid nothing and the due date has not passed yet.

A member with a partial payment stays partial after the due date. The status becomes overdue only when nothing has been paid. The outstanding amount still shows what is missing.

## Worked example

A club has five members, a due date of 31 January, and today is 15 February.

| Member | Tier | Due | Paid | Outstanding | Status |
|---|---|---|---|---|---|
| Ana | Family | 120 | 120 | 0 | Paid |
| Ben | Student | 40 | 20 | 20 | Partial |
| Chen | Family | 120 | 0 | 120 | Overdue |
| Dana | Honorary | 0 | 0 | 0 | Paid |
| Eli | Student | 40 | 50 | 0 | Paid |

Eli paid 10 more than the student rate. Outstanding is due minus paid with a floor of 0, so Eli shows 0 and the extra 10 does not reduce what anyone else owes. The total outstanding is 20 + 120 = 140. Chen has been overdue for 15 days, counted from the due date.

If Ben pays another 20 on 16 February, the sum becomes 40, which is at least the due amount, and Ben changes to paid.

## Keep each year separate

Every fiscal year starts at zero. A payment belongs to one year, and last year's payments never count toward this year's dues. When a new year begins, copy the dates forward by exactly one year and keep the old table for the annual report. Dues Ledger does this with one tap: the next fiscal year gets the start, end and due date of the current one, shifted by one year, and the old year stays available in Reports.

## Use the same rules in Dues Ledger

Dues Ledger is a club dues tracker for Android that applies the rules above on your phone. You add members, give each a tier, and record full or partial payments with date, method and note. Before you save a payment, the screen shows how much of the member's dues stays open. The member list filters by status and searches by name, so finding who paid dues takes a few seconds.

Everything stays on the device. The app has no account and no internet permission. Up to 15 active members work without a purchase, and archived members do not count toward that limit. Pro adds unlimited members, PDF and CSV export and a backup file.

To turn the ledger into a report for the board, read [the annual treasurer report example](../annual-treasurer-report-example/). To chase unpaid dues, see [the overdue dues reminder message](../overdue-dues-reminder-message/).
