# Overdue Dues Calculator: Days Late and Status

> Check if a club member counts as paid, partial, due or overdue, how many days late the dues are and what is still owed. Use it before an overdue dues reminder.

- Web: https://apps.schimpf.es/small-club-dues-ledger/overdue-dues-days-late-calculator/
- App: Dues Ledger: Club Dues Tracker, https://apps.schimpf.es/small-club-dues-ledger/index.md
## How the answer is worked out

The calculator uses the status rules of Dues Ledger, checked in this order:

1. Paid: the amount paid is equal to or higher than the dues. Honorary members with dues of 0 are always paid.
2. Partial: something is paid, but less than the dues.
3. Overdue: nothing is paid and today is after the due date.
4. Due: nothing is paid and today is on or before the due date.

Days late are the days between the due date and today. Before the due date, and on it, the result is 0. The amount still open is the dues minus the amount paid, and never below zero.

## Worked example

A family member owes 120.00 for 2026. The due date is 31 January 2026 and nothing is paid. On 15 February 2026 the calendar shows 15 days after the due date, so the member is overdue, 15 days late, with 120.00 open.

If the member had paid 40.00 by then, the status would be partial with 80.00 open. The days late still count, because the due date has passed. If the member paid 120.00 or more, the status would be paid with 0.00 open.

| Paid | Today | Status | Open |
|---|---|---|---|
| 0.00 | 31 Jan 2026 | Due | 120.00 |
| 0.00 | 15 Feb 2026 | Overdue | 120.00 |
| 40.00 | 15 Feb 2026 | Partial | 80.00 |
| 120.00 | 15 Feb 2026 | Paid | 0.00 |

## What the calculator leaves out

This page checks one member at a time. Dues Ledger checks the whole member list in one pass, filters it by status and lists every overdue member with the days late. Tap a member and the overdue dues reminder is filled with the first name, tier, open amount, period and club name, ready to send by text, WhatsApp or email. The treasurer also gets a local notification with the number of overdue members and the total outstanding.

An interactive calculator is on the web page: https://apps.schimpf.es/small-club-dues-ledger/overdue-dues-days-late-calculator/
