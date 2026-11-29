# Allotment partial payment: which charges it covers

> A tenant pays only part of the yearly invoice. See which allotment charges the payment clears, what stays open and what becomes credit.

- Web: https://apps.schimpf.es/german-allotment-club-ledger/partial-payment-allotment-calculator/
- App: Allotment Club Ledger, https://apps.schimpf.es/german-allotment-club-ledger/index.md
## How a payment is matched

When a member pays, the allotment treasurer has to decide which charges the money settles. The allotment club ledger app uses a fixed order:

1. The oldest year first.
2. Within a year: plot rent (Pacht), levy (Umlage), water, electricity, membership dues, community work fee.

The payment fills each charge up to its open amount and moves on to the next. When all charges are paid and money is left, the rest stays as credit for that member.

The calculator follows this order. Charges with 0,00 are skipped. You can enter one older year and the current year.

## Worked example

A member owes this year: plot rent 116,01 €, levy 25,00 €, water 77,70 €, electricity 96,00 €, dues 30,00 €, work fee 52,50 €. From the year before, 18,40 € of water is still open. The member pays 200,00 €.

| Charge | Open | Paid now | Still open |
|---|---|---|---|
| Water (older year) | 18,40 € | 18,40 € | 0,00 € |
| Plot rent | 116,01 € | 116,01 € | 0,00 € |
| Levy | 25,00 € | 25,00 € | 0,00 € |
| Water | 77,70 € | 40,59 € | 37,11 € |
| Electricity | 96,00 € | 0,00 € | 96,00 € |
| Dues | 30,00 € | 0,00 € | 30,00 € |
| Work fee | 52,50 € | 0,00 € | 52,50 € |

The payment clears three charges and covers water in part. 215,61 € stays open.

## Why the order matters

The order decides which charges show as open in the open items list. If your club wants dues paid before utilities, say so in the bylaws (Satzung). The app lets you change the split of a payment by hand. It accepts no negative part, no part above the open amount and no total above the payment.

## What the calculator leaves out

- It handles one member and one payment. The app keeps every payment and shows the balance of each member, including credit.
- It does not create the charges. The app calculates them from rates, meter readings and tenant history.
- It does not list the other unpaid members. The app has an open items list, sorted by the highest amount, with the invoice of each member ready to share.

An interactive calculator is on the web page: https://apps.schimpf.es/german-allotment-club-ledger/partial-payment-allotment-calculator/
