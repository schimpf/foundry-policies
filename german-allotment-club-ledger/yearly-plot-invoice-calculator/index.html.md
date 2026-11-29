# Allotment yearly invoice calculator: plot rent and fees

> Add plot rent, levy, dues, water, electricity and the community work fee into one yearly invoice total for a tenant. Made for the allotment treasurer.

- Web: https://apps.schimpf.es/german-allotment-club-ledger/yearly-plot-invoice-calculator/
- App: Allotment Club Ledger, https://apps.schimpf.es/german-allotment-club-ledger/index.md
## How the total is worked out

The allotment treasurer (Kassenwart) bills six kinds of charges on the yearly invoice. Each one is calculated on its own, then added up.

- Plot rent (Pacht): plot size in m² × rate per m², or a flat amount per plot.
- Levy (Umlage): a flat amount per plot.
- Water and electricity: price per unit × meter difference, plus an optional base fee.
- Membership dues: one amount per member.
- Community work fee: required hours minus hours worked, times the fee per missing hour.

Rates keep four decimals during the calculation. Every charge is rounded to whole cents once, half up.

Plot rent, levy, water and electricity belong to the plot. When the member held the plot for fewer than 12 months, these four are multiplied by months ÷ 12. Dues belong to the member and stay in full. The required work hours are also cut by months held and rounded to half an hour.

## Worked example

A plot of 340 m² with a rate of 0,3412 € per m², held for the whole year:

| Charge | Calculation | Amount |
|---|---|---|
| Plot rent | 340 × 0,3412 € | 116,01 € |
| Levy | flat | 25,00 € |
| Water | 18,5 m³ × 4,20 € | 77,70 € |
| Electricity | 240 kWh × 0,35 € + 12,00 € base fee | 96,00 € |
| Dues | per member | 30,00 € |
| Community work fee | (10 h − 6,5 h) × 15,00 € | 52,50 € |
| Total | | 397,21 € |

If the member took over the plot in April, the plot has 9 months. Rent becomes 87,01 €, and the other plot charges shrink the same way. Dues stay at 30,00 €.

## What the calculator leaves out

- It shows one tenant. When a plot changes hands, the app splits each plot charge between both tenants and gives the cent remainder to the last one.
- It does not read meters. The app takes start and end readings per meter and warns when an end reading is lower than the start.
- It does not track payments. The app matches each payment to the open charges and lists who has paid in part.
- It does not create the invoice PDF with your IBAN.

An interactive calculator is on the web page: https://apps.schimpf.es/german-allotment-club-ledger/yearly-plot-invoice-calculator/
