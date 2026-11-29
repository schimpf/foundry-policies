# ITP Tax Calculator: Spanish Property Purchase Costs

> ITP tax calculator for Spanish property purchase costs: mortgage taxes by region, notary, registry and the cash you need up front.

- Web: https://apps.schimpf.es/morgage-calc/spanish-property-purchase-costs-calculator/
- App: Spain Mortgage Calculator, https://apps.schimpf.es/morgage-calc/index.md
## How the answer is worked out

The calculator adds the tax and the fees to the price, then adds the part of the price the bank does not lend.

- A resale pays ITP (Impuesto sobre Transmisiones Patrimoniales). Each region sets its own rate. Some use one rate for the whole price, others charge higher rates on the slice above each threshold. Several regions have a lower rate for young buyers, with an age limit and sometimes a price limit.
- A new build pays IVA of 10 % (5 % in Canarias in the app's data) plus AJD (Actos Jurídicos Documentados), which also varies by region.
- Notary: 0.32 % of the price, at least 600 € and at most 1,500 €.
- Registry: 0.21 % of the price, at least 400 € and at most 1,000 €.
- Gestoría 400 € and appraisal 350 €.

The fees are estimates for a resale. The loan is 80 % of the price for a resident and 70 % for a non-resident. These are usual bank limits, and no law sets them. The rates come from the regional data in Hipoteca (version 2026-11-04), sourced from guiafiscal.es and taxdown.es. Regions marked unverified in the result have not been confirmed against two sources.

## Worked example

Resale at 250,000 € in the Comunidad de Madrid, resident buyer.

| Item | Amount |
|---|---|
| ITP, 6 % | 15,000 € |
| Notary | 800 € |
| Registry | 525 € |
| Gestoría | 400 € |
| Appraisal | 350 € |
| Taxes and fees | 17,075 € |
| Down payment, 20 % | 50,000 € |
| Cash needed | 67,075 € |

A new build at the same price pays 10 % IVA plus 0.75 % AJD, which is 26,875 € in tax, so the cash needed rises to 78,950 €. In Cataluña the same resale pays 10 %, which is 25,000 € in ITP.

## What the calculator leaves out

- The monthly payment, the TIN and the TAE of the mortgage.
- Whether your savings or your income limits the price. The Afford screen in Hipoteca checks both with a 35 % debt ratio.
- Linked products (payroll, home insurance, life insurance) and whether they pay for themselves.
- Bank fees, non-resident extras such as a NIE or a bank account, and the real notary and registry bills, which depend on the deed.

An interactive calculator is on the web page: https://apps.schimpf.es/morgage-calc/spanish-property-purchase-costs-calculator/
