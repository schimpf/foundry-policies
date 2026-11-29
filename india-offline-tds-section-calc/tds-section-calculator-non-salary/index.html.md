# TDS Section Calculator for Non Salary TDS

> TDS section calculator for non salary TDS. Pick the payment type, amount and PAN status to get the TDS deduction, the rate and both section numbers.

- Web: https://apps.schimpf.es/india-offline-tds-section-calc/tds-section-calculator-non-salary/
- App: TDS Section Calculator, https://apps.schimpf.es/india-offline-tds-section-calc/index.md
## How the answer is worked out

The calculator takes the rate for the payment type, the payee type (individual or HUF, or others) and the PAN status. It then checks the threshold of that section. If the threshold is crossed, TDS is the taxable amount times the rate, rounded half-up to the whole rupee. Net payable is the payment minus TDS.

Thresholds come in four forms:

- Per payment, such as ₹30,000 for a single contractor payment under 194C.
- Per month, such as ₹50,000 for rent.
- Per financial year, such as ₹50,000 for professional fees.
- Excess only, where TDS applies to the part above the limit (194Q above ₹50 lakh, 194N above ₹1 crore).

In FY 2025-26 (Income-tax Act, 1961) the old section number leads. In FY 2026-27 (Income-tax Act, 2025) the section 393(1) serial number leads.

## Worked example

FY 2026-27, ₹75,000 of professional fees to a company that gave a PAN. Nothing was paid to it earlier this year.

- Threshold: ₹50,000 per FY. The year total of ₹75,000 is above it.
- Rate: 10%.
- TDS: 75,000 × 10% = ₹7,500.
- Net payable: ₹67,500.
- Section: s.393(1) Sl. 11(ii), which is 194J in the 1961 Act.

If GST is shown separately on the invoice, enter the amount without GST.

## What the calculator leaves out

This page does not apply lower or nil deduction certificates, keep a list of payees or save a history of calculations. The app does all three. It also has a searchable rate chart, a due date calendar with a home screen widget, due date reminders, an interest and late fee calculator, and PDF and Excel export. It works offline.

Salary TDS (section 192) and TCS are not covered. The rate for insurance commission (194D) depends on the payee type: 2% for individual or HUF, 10% for others.

## Sources

- Income-tax Act, 1961, Chapter XVII-B (deduction of tax at source).
- Income-tax Act, 2025, section 393 (tax deductible at source).
- Rates and thresholds as bundled in the app, as of 1 April 2026.

Results are estimates and not tax advice. Check the Act and current notifications before you deduct.

An interactive calculator is on the web page: https://apps.schimpf.es/india-offline-tds-section-calc/tds-section-calculator-non-salary/
