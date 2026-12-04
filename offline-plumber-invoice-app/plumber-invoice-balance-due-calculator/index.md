# Plumber Invoice Balance Due Calculator

> See what a customer still owes on a plumbing invoice after a deposit and partial payments, and whether it counts as partially paid or paid.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/plumber-invoice-balance-due-calculator/
- App: Plumber Invoice: Estimate App, https://apps.schimpf.es/offline-plumber-invoice-app/index.md
## How the balance due is worked out

The balance due on a plumber invoice is the invoice total minus every payment recorded so far.

1. Subtotal = the sum of all lines (quantity × unit price, rounded to the cent).
2. Tax = taxable lines × tax rate, rounded half up.
3. Total = subtotal + tax.
4. Balance due = total − the sum of payments.

The status follows the payments. No payment means the invoice is still open. Any payment below the total means Partially paid. Payments that reach the total mean Paid.

A deposit is an ordinary payment. If you collected 30% up front on a quote, it is the first payment on the invoice.

## Try it

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/plumber-invoice-balance-due-calculator/

## Worked example: a bathroom repipe

- Taxable lines: $412.00. Non-taxable labor: $300.00.
- Tax at 8.25%: $33.99
- Invoice total: $745.99
- Payment 1, a 30% deposit by check: $223.80. Balance: $522.19
- Payment 2, cash on the second day: $200.00. Balance: $322.19, status Partially paid.
- Payment 3, the final check: $322.19. Balance: $0.00, status Paid.

A payment larger than the balance is refused. If the customer hands you $350.00 against a balance of $322.19, the app rejects the $350.00 entry, and you record $322.19.

## What the calculator leaves out

- It takes the line subtotals, not the lines. Use the [estimate total calculator](../plumbing-estimate-total-calculator/) to get them.
- It takes three payments. An invoice in the app can hold any number.
- It does not record the payment date, the method (cash, check or other) or a check number.
- It does not know the due date or send a reminder.
- It does not save anything.

## Balances in the plumber invoice app

In Offline Plumber Invoice App, each payment on an invoice has an amount, a date, a method and an optional reference such as a check number. The invoice detail shows the payments list and the balance due, and the job list shows the status as Invoiced, Partially paid or Paid. The home widget shows the open balance and the count of unpaid invoices across all jobs.

Everything is stored on the device, so you can record a cash payment at the job site with no signal.
