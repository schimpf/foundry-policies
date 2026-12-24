# Open a CFDI XML invoice on Android

> How to open a CFDI 3.3 or 4.0 XML invoice on your phone, import a SAT ZIP in bulk and fix the files that will not open.

- Web: https://werkalio.com/cfdi-invoice-viewer/open-cfdi-xml-file-on-android/
- App: CFDI Invoice Viewer, https://werkalio.com/cfdi-invoice-viewer/index.md
## What a CFDI XML file is

A CFDI is the electronic invoice used in Mexico. The XML file is the invoice itself. The PDF you sometimes get next to it is only a printed copy. The SAT (Servicio de Administración Tributaria) defines the format in its technical annex for CFDI (Anexo 20), and two versions are still in circulation: 3.3 and 4.0.

Most people receive the XML through WhatsApp, email or a download link. Android has no built-in app that understands the format, so the file shows up as plain text or as "no app can open this file".

## Three ways to open one XML file

1. From WhatsApp or email. Tap the attachment, choose Share or Open with, and pick CFDI Invoice Viewer.
2. From Downloads. Open your file manager, tap the .xml file and choose the viewer.
3. From inside the app. Use the import button and pick one or several files with the Android file picker.

You can select many XML files at once. The app does not need a login, and reading a file does not need an internet connection.

## Import a whole SAT ZIP

When you download your invoices from the SAT portal for a period, you get a ZIP with one XML per invoice. Save the ZIP to your phone and import it like any other file. The app detects a ZIP by its first bytes, so the file name does not matter.

What happens inside the ZIP:

- Only files that end in .xml are read. Folders, PDFs and hidden files that start with a dot are skipped.
- The app reads up to 10,000 XML files per ZIP and 500 MB of XML in total.
- Each XML can be up to 5 MB. A larger file is rejected as too large.
- Folder names inside the ZIP are ignored, so two files with the same name in different folders are both read.
- If the ZIP is damaged halfway, the invoices read before the damage stay imported and the rest is reported as one error.

## Every file gets a result

After an import you see one line per file:

- Imported, with the issuer, the total and the currency.
- Already in your library. The app compares the UUID, the 36-character identifier the SAT stamps on each invoice, so importing the same ZIP twice adds nothing.
- Could not be read, with the reason.
- Blocked, when the library already holds 50 invoices and Pro is not active. Existing invoices stay viewable and nothing is deleted.

## Why a file does not open

The app accepts a file only when all of this is true:

- The root element is Comprobante. Other XML files give the message "Not a CFDI 3.3 or 4.0 invoice".
- The Version attribute is 3.3 or 4.0. Other versions give "Only CFDI 3.3 and 4.0 are supported".
- The file has a Complemento with a TimbreFiscalDigital that carries a valid UUID. An invoice that was never stamped gives "Not stamped" and cannot be imported.
- The file has an Emisor, a Receptor and a Fecha.
- The file is not larger than 5 MB.
- The file does not declare a DOCTYPE. The app rejects those for safety.

## What you see after opening

The detail screen shows the data in the XML:

- Issuer and receiver with RFC, name, tax regime and CFDI use.
- Line items with SAT product key, quantity, unit price and amount.
- Taxes: IVA, ISR and IEPS, transferred and withheld.
- Subtotal, discount, total, currency and exchange rate, payment method and payment form.
- The payment complement 2.0 and the payroll complement 1.2 in full. Any other complement appears as an expandable tree of its nodes.
- A PDF of the invoice with the SAT verification QR code, made on the phone.

Reading an XML on your phone does not validate it. The app does not check the digital seal or the stamp against the SAT. To check a UUID, open the SAT verification page from the invoice; see [CFDI XML fields, invoice types and the UUID check](../cfdi-xml-fields-and-types/).

## Where the files are kept

Imported XML files and the invoice database are encrypted on the phone with a key held in the Android Keystore. The app never asks for your e.firma, your CSD files (.cer and .key) or your SAT password.

## Open CFDI files with CFDI Invoice Viewer

CFDI Invoice Viewer opens CFDI 3.3 and 4.0 XML invoices from the share sheet, from Downloads or from the file picker, imports SAT ZIP files in bulk, and then searches the library by RFC, name, amount or date and adds up each month. See [monthly IVA totals from CFDI invoices](../cfdi-monthly-iva-totals/) for how the sums work.
