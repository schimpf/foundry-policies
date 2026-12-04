# Plumbing Estimate Calculator: Total, Tax and Deposit

> Add up the lines of a plumbing estimate, tax only the taxable ones and see the total and deposit. Same rounding as a plumbing estimate app.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/plumbing-estimate-total-calculator/
- App: Plumber Invoice: Estimate App, https://apps.schimpf.es/offline-plumber-invoice-app/index.md
## How the estimate total is worked out

A plumbing estimate is a list of lines. Each line is a quantity times a unit price, and you mark each line as taxable or not. The total follows in four steps.

1. Line total = quantity × unit price, rounded half up to the cent.
2. Subtotal = the sum of all line totals.
3. Sales tax = the sum of the taxable line totals × the tax rate, rounded half up to the cent.
4. Total = subtotal + tax. Deposit = total × deposit %, rounded half up.

Quantities can have up to 3 decimals, so 2.5 hours or 12.375 ft both work. Tax is applied once to the whole taxable base, so it is rounded once.

## Try it

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/plumbing-estimate-total-calculator/

## Worked example: a bathroom repipe

| Line | Qty | Unit price | Taxable | Line total |
|------|-----|-----------|---------|-----------|
| PEX pipe, 3/4 in | 100 ft | $1.20 | yes | $120.00 |
| Fittings and valves | 1 | $292.00 | yes | $292.00 |
| Labor | 6 hr | $50.00 | no | $300.00 |

- Subtotal: $712.00
- Taxable base: $120.00 + $292.00 = $412.00
- Tax at 8.25%: $412.00 × 0.0825 = $33.99
- Total: $745.99
- Deposit at 30%: $223.797, rounded to $223.80
- Balance after the deposit: $522.19

If you mark labor as taxable, the tax becomes $58.74 and the total $770.74. Whether plumbing labor is taxable depends on the state and on the kind of work, so check the rule with your state department of revenue.

## What the calculator leaves out

- It has three lines. A real estimate often has 10 or more.
- It does not pick prices from a list or add a markup to your cost.
- It uses one combined tax rate (state, county and city together).
- It does not record the customer, the job address or a signature.
- It does not save anything. Close the page and the numbers are gone.

## Estimate to invoice in the app

Offline Plumber Invoice App is a plumbing estimate app for solo plumbers. It uses these rules. You add lines from your plumbing price book or type free text. The tax and deposit update as you type. The customer signs the quote with a finger on the screen, and one tap turns the signed quote into an invoice with the same lines.

The app works without signal. You can build the estimate in a basement and send the PDF later from the outbox.
