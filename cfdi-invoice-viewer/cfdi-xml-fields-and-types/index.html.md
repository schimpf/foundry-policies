# CFDI XML fields, invoice types and UUID check

> What the main fields of a CFDI 3.3 or 4.0 XML mean, what the types I, E, P, N and T are, and how to check a UUID on the SAT portal.

- Web: https://werkalio.com/cfdi-invoice-viewer/cfdi-xml-fields-and-types/
- App: CFDI Invoice Viewer, https://werkalio.com/cfdi-invoice-viewer/index.md
## Where to find the data in the XML

A CFDI XML file looks long, but most of what you need sits in a few places. The root element is Comprobante. Its attributes hold the totals, and its children hold the parties, the items, the taxes and the stamp. The structure and the catalogs come from the SAT technical annex for CFDI (Anexo 20) and the catalogs published with it.

| Attribute | Meaning |
|---|---|
| Version | 3.3 or 4.0 |
| Fecha | Date and time the invoice was issued |
| Serie, Folio | The issuer's own numbering, both optional |
| TipoDeComprobante | Invoice type, see the next section |
| Moneda | Currency code, for example MXN or USD. The app uses MXN when it is missing |
| TipoCambio | Exchange rate, present for foreign currency |
| SubTotal | Sum of the line items before taxes |
| Descuento | Discount, optional |
| Total | Amount to pay after taxes |
| MetodoPago | Payment method code, usually PUE (one payment) or PPD (deferred or in installments) |
| FormaPago | Payment form code, for example 03 for bank transfer |
| LugarExpedicion | Postal code of the place of issue |

The Emisor element is the issuer and the Receptor element is the receiver. Each has an Rfc and a Nombre. In version 4.0 the receiver also carries RegimenFiscalReceptor, UsoCFDI and DomicilioFiscalReceptor.

## The five invoice types

TipoDeComprobante takes one of five codes from the SAT catalog c_TipoDeComprobante:

| Code | Name | Use |
|---|---|---|
| I | Ingreso | A normal sales invoice |
| E | Egreso | A credit note, for returns, discounts or corrections |
| P | Pago | A payment receipt, issued when an invoice was paid later or in installments |
| N | Nómina | A payroll receipt |
| T | Traslado | A transfer of goods |

A file with a missing or unknown code is shown as type I by the app.

## Taxes in the XML

Each tax line has an Impuesto code from the SAT catalog c_Impuesto: 001 is ISR, 002 is IVA and 003 is IEPS. Transferred taxes (Traslados) are charged to the receiver. Withheld taxes (Retenciones) are kept by the receiver and paid to the SAT.

TasaOCuota is the rate as a decimal. A value of 0.160000 means 16%, the general IVA rate in article 1 of the Ley del Impuesto al Valor Agregado. Lines with TipoFactor Exento have no rate and no amount.

The Impuestos element at the end of the Comprobante carries the totals (TotalImpuestosTrasladados and TotalImpuestosRetenidos). If those attributes are missing, CFDI Invoice Viewer adds up the tax lines itself.

## The UUID and the stamp

The UUID is the invoice's identifier. It sits in the TimbreFiscalDigital element, inside Complemento, and has 36 characters in groups of 8, 4, 4, 4 and 12 separated by hyphens. The SAT stamps it when the PAC (the authorized certification provider) certifies the invoice. A file without it is not a valid CFDI. The same element holds FechaTimbrado, the stamping time.

The Sello attribute of the Comprobante is the issuer's digital seal. The last 8 characters of it are used in the SAT verification link.

## Check a UUID on the SAT portal

The SAT runs a public page to check a CFDI: verificacfdi.facturaelectronica.sat.gob.mx. It asks for these values, and a link can carry them:

1. The UUID (parameter id).
2. The issuer RFC (parameter re).
3. The receiver RFC (parameter rr).
4. The total exactly as written in the Total attribute (parameter tt).
5. The last 8 characters of the seal (parameter fe).

The page then shows the status the SAT holds for that invoice. The app sends the total exactly as written in the file, so if you type the values by hand, copy the Total attribute character by character. The same address goes into the QR code of the PDF that CFDI Invoice Viewer makes.

## Complements you will meet

- Pagos 2.0 belongs to type P. It lists each payment with date, form, currency, amount and the related invoices with their previous balance, amount paid and remaining balance.
- Nomina 1.2 belongs to type N. It lists perceptions, deductions and other payments, the pay period and the employee data.
- Other complements, such as foreign trade or carta porte, have their own structure and are best read as a tree of nodes.

## Read all of this in CFDI Invoice Viewer

CFDI Invoice Viewer shows these fields as a readable invoice, with the payment and payroll complements in full and every other complement as an expandable tree. The detail screen marks each invoice "Not verified", because the app reads the file offline and cannot confirm its status with the SAT. A Check on SAT button opens the SAT verification page with the UUID, both RFCs, the total and the seal ending already in the link, and the page needs an internet connection. See [how to open a CFDI XML file on Android](../open-cfdi-xml-file-on-android/) for importing files.
