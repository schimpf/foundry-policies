# Plumbing Deposit Calculator: Cover Your Parts Cost

> Check if the deposit on a plumbing quote covers the parts you must buy, and find the deposit % you need. Built for a solo plumber quote app.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/deposit-to-cover-plumbing-parts-calculator/
- App: Plumber Invoice: Estimate App, https://apps.schimpf.es/offline-plumber-invoice-app/index.md
## How the check works

A deposit is a percentage of the quote total, and the total includes labor and tax. The parts cost is what you pay the supplier. The calculator compares the two.

1. Parts sell price = cost × (1 + markup ÷ 100), rounded half up to the cent.
2. Tax = parts sell price × tax rate, rounded half up. Labor is not taxed here.
3. Total = parts sell price + labor + tax.
4. Deposit = total × deposit %, rounded half up.
5. Deposit needed = parts cost ÷ total, rounded up to 0.01%.

These steps match the price, tax and deposit rules in the app.

## Try it

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/deposit-to-cover-plumbing-parts-calculator/

## Worked example: a water heater swap

- Parts cost from the supplier: $330.00
- Markup 25%: parts sell price $412.50
- Tax at 8.25% on parts: $412.50 × 0.0825 = $34.03
- Labor: $300.00
- Total: $412.50 + $300.00 + $34.03 = $746.53
- Deposit at 30%: $223.96

The deposit is $106.04 short of the $330.00 you must pay the supplier. You would carry that amount until the job is done. To cover the parts, the deposit must be at least $330.00 ÷ $746.53 = 44.21%, which is $330.04.

Jobs with a high parts share need a higher deposit. On a job that is mostly labor, 30% is usually enough.

## What the calculator leaves out

- It treats all parts as one line with one markup. A real quote has many lines, each with its own markup.
- It taxes the parts and not the labor. Your state may tax differently, so check with your state department of revenue.
- It does not include fuel, supply house trips or returns.
- It does not know what the supplier lets you put on account.

## Deposits in the plumber quote app

In Offline Plumber Invoice App, each quote has its own deposit %, and a new quote starts from the default in your business profile. The quote editor shows the deposit amount as you change lines. When the customer pays it, you record it as a payment on the invoice and the balance due drops by that amount.

Your price book holds the cost and the markup % of each part, so the sell price on the quote comes from the same formula used above.
