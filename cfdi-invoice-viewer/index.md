# CFDI Invoice Viewer

> CFDI invoice viewer and CFDI reader for XML invoices, with monthly totals.

- Android app, Gerrit Schimpf
- Web: https://werkalio.com/cfdi-invoice-viewer/
- Coming soon to Google Play
- Privacy policy: https://werkalio.com/cfdi-invoice-viewer/privacy/
- Business
- Contact: apps@schimpf.es
- DE: https://werkalio.com/cfdi-invoice-viewer/de/index.md
- ES: https://werkalio.com/cfdi-invoice-viewer/es/index.md

## About

CFDI Invoice Viewer is a Mexico invoice viewer, CFDI viewer and CFDI reader. It opens CFDI 3.3 and CFDI 4.0 XML files on your phone and shows the whole invoice: issuer, receiver, line items, taxes, totals, payment method and UUID.

It is made for freelancers under RESICO or honorarios, small businesses and their accountants, who get Mexican invoice XML files through WhatsApp, email or Downloads. Use it as an XML invoice viewer that needs no login.

## Features

### Open xml invoices from anywhere

- Share an XML from WhatsApp or email, open it from Downloads, or pick files in the app
- SAT ZIP import: add a whole ZIP at once, duplicates are detected by UUID
- Every file gets a result: imported, already in your library, or why it could not be read

### Every detail of the invoice

- Issuer and receiver with RFC, name, tax regime and CFDI use
- Line items with SAT key, quantity, unit price and amount
- IVA, ISR and IEPS, transferred and withheld
- Payment complement 2.0 and payroll 1.2 shown in full
- Any other complement in an expandable tree
- A printable PDF of the invoice with the SAT verification QR code
- A button that opens the SAT portal to check the UUID

### Monthly totals

- Set your RFC once and every invoice is split into issued and received
- Subtotal, IVA and total for each month
- Credit notes on their own line, payroll on its own line
- Each foreign currency on its own line, never converted
- A home-screen widget with this month's totals

### Find any invoice

- Search by RFC, name, amount or date
- Filter by issued or received, year and type

### Private by design

- Your invoices stay on your phone: no account, no analytics, nothing sent unless you tap Send on a report
- XML files and the library are encrypted with a key kept in the phone's secure hardware
- Optional app lock with fingerprint, face or device PIN
- Never asks for your e.firma, CSD (.cer/.key) or SAT password

### Free and pro

Available in Spanish and English.

CFDI Invoice Viewer reads files on your phone and does not validate invoices with the SAT. It is not affiliated with the SAT.

- The free library holds up to 50 invoices, and all of them stay viewable
- Pro removes the limit of 50 invoices
- Pro adds folders to sort invoices by client, year or topic
- Pro adds batch export to CSV and PDF for your accountant, and an encrypted backup to move your library to a new phone

## Screenshots

- [Screenshot 1](https://werkalio.com/cfdi-invoice-viewer/screen-1.png)
- [Screenshot 2](https://werkalio.com/cfdi-invoice-viewer/screen-2.png)

## Guides

- [Monthly IVA totals from CFDI invoices](https://werkalio.com/cfdi-invoice-viewer/cfdi-monthly-iva-totals/index.md): How to add up issued and received CFDI invoices by month: subtotal, IVA and total, with credit notes, payroll and foreign currency kept apart.
- [CFDI monthly totals calculator: IVA, subtotal and total](https://werkalio.com/cfdi-invoice-viewer/cfdi-monthly-totals-calculator/index.md): Free calculator for the monthly totals of CFDI 3.3 and 4.0 invoices. Enter issued and received invoices and get subtotal, IVA and total by type and currency.
- [CFDI XML fields, invoice types and UUID check](https://werkalio.com/cfdi-invoice-viewer/cfdi-xml-fields-and-types/index.md): What the main fields of a CFDI 3.3 or 4.0 XML mean, what the types I, E, P, N and T are, and how to check a UUID on the SAT portal.
- [Open a CFDI XML invoice on Android](https://werkalio.com/cfdi-invoice-viewer/open-cfdi-xml-file-on-android/index.md): How to open a CFDI 3.3 or 4.0 XML invoice on your phone, import a SAT ZIP in bulk and fix the files that will not open.

## Questions and answers

### Do I need an account or a login?

No. The app has no account and no login, and it never asks for your e.firma, your CSD files (.cer/.key) or your SAT password.

### Does the app send my invoices anywhere?

No. Invoices stay on your phone, and the XML files and the library are encrypted with a key kept in the Android Keystore. The app sends something only when you tap Send on an optional report.

### Which files can I open?

CFDI 3.3 and 4.0 XML files from WhatsApp, email, Downloads or the file picker, and a whole SAT ZIP at once (up to 10,000 XML files). Duplicates are detected by UUID.

### Can I use it for free?

Yes. The free library holds up to 50 invoices, and all of them stay viewable. Pro removes that limit and adds folders, batch export to CSV and PDF, and an encrypted backup.

### Does it check that an invoice is valid with the SAT?

No. The app reads the file offline and marks the invoice "Not verified". The Check on SAT button opens the SAT verification page with the UUID, both RFCs, the total and the seal ending already filled in, and that page needs internet.

### Does it add up my monthly IVA?

Yes. Enter your RFC once and the Monthly totals screen shows subtotal, IVA and total for each month, split into issued and received. Credit notes, payroll and each foreign currency get their own lines.
