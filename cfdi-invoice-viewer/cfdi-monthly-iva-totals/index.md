# Monthly IVA totals from CFDI invoices

> How to add up issued and received CFDI invoices by month: subtotal, IVA and total, with credit notes, payroll and foreign currency kept apart.

- Web: https://werkalio.com/cfdi-invoice-viewer/cfdi-monthly-iva-totals/
- App: CFDI Invoice Viewer, https://werkalio.com/cfdi-invoice-viewer/index.md
## What you need to add up

For each month you want three sums, once for the invoices you issued and once for the invoices you received:

- Subtotal, the amount before taxes.
- IVA, the tax charged on the invoices.
- Total, the amount on the invoice.

This page describes the rules CFDI Invoice Viewer uses. You can follow the same rules in a spreadsheet. The totals are a working summary of your XML files. They are not a tax return, and the rules for when IVA counts in a given month are set by the tax law, so check them with your accountant.

## Step 1: decide which invoices are yours

A CFDI has an issuer and a receiver, each with an RFC. Your direction for an invoice follows from your own RFC:

- Your RFC is the issuer: the invoice is issued.
- Your RFC is the receiver: the invoice is received.
- Your RFC is both: it counts as issued.
- Your RFC is neither: the invoice belongs to nobody in your set and is left out of the sums. It is only counted as unmatched.

If you have two RFCs, for example a personal one and one for a company, enter both. An invoice matches when either one is the issuer or the receiver. RFCs are compared in capital letters, with spaces and hyphens removed. An RFC has 3 letters for a persona moral or 4 for a persona física, then a 6-digit date (YYMMDD) and a 3-character homoclave, 12 or 13 characters in all.

## Step 2: assign each invoice to a month

The month is the month of the Fecha attribute, the issue date written in the XML. The stamping date is not used.

## Step 3: sort by type

TipoDeComprobante decides where an invoice goes:

| Type | Where it goes |
|---|---|
| I (Ingreso) | The main line of its direction |
| E (Egreso, credit note) | Its own credit notes line |
| N (Nómina) | Its own payroll line |
| P (Pago) and T (Traslado) | Counted as receipts, no amounts added |

Credit notes are shown beside the main line and are not subtracted from it. If you want a net figure, subtract the credit note line yourself.

Payment receipts carry no sales amount of their own. The amounts were on the original invoice, so adding them again would count the sale twice.

## Step 4: keep currencies apart

Group the invoices by the Moneda attribute. Each currency gets its own line, and nothing is converted with TipoCambio. A month with 12 invoices in MXN and 2 in USD gives two lines per direction and type.

## Step 5: add up three numbers

For each group:

1. Subtotal is the sum of the SubTotal attributes.
2. Total is the sum of the Total attributes.
3. IVA is the sum of the Importe of every transferred tax line with Impuesto 002 (IVA). IVA that was withheld (Retenciones) is not subtracted.

For the IVA, add the Traslado lines in the Impuestos element at the end of the Comprobante. Do not use the Total minus the SubTotal. That difference also includes withheld taxes and other tax lines such as IEPS.

## Example

March, with the RFC of the freelancer entered as one of "my RFCs":

| Invoice | Direction | Type | Currency | Subtotal | IVA | Total |
|---|---|---|---|---|---|---|
| A | Issued | I | MXN | 10,000.00 | 1,600.00 | 11,600.00 |
| B | Issued | I | MXN | 2,500.00 | 400.00 | 2,900.00 |
| C | Received | I | MXN | 3,000.00 | 480.00 | 3,480.00 |
| D | Issued | E | MXN | 1,000.00 | 160.00 | 1,160.00 |
| E | Issued | I | USD | 500.00 | 0.00 | 500.00 |

The result for March:

- Issued, MXN: 2 invoices, subtotal 12,500.00, IVA 2,000.00, total 14,500.00.
- Issued credit notes, MXN: 1 invoice, subtotal 1,000.00, IVA 160.00, total 1,160.00.
- Issued, USD: 1 invoice, subtotal 500.00, IVA 0.00, total 500.00.
- Received, MXN: 1 invoice, subtotal 3,000.00, IVA 480.00, total 3,480.00.

The IVA here is 16% of the subtotal (0.160000 in TasaOCuota). That is the general rate in article 1 of the Ley del Impuesto al Valor Agregado. Exempt and zero-rate lines add 0.00.

## Do it in CFDI Invoice Viewer

CFDI Invoice Viewer applies these rules to every invoice in the library. Enter your RFC once in Settings, import your XML files or a SAT ZIP (see [how to open a CFDI XML file on Android](../open-cfdi-xml-file-on-android/)), and the Monthly totals screen shows subtotal, IVA and total for each month, split into issued and received, with credit notes, payroll and each foreign currency on their own lines. It also shows how many invoices matched none of your RFCs, and a home-screen widget shows the totals of the current month. The fields it reads are explained in [CFDI XML fields, invoice types and the UUID check](../cfdi-xml-fields-and-types/).
