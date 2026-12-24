# CFDI XML Felder, Rechnungstypen und UUID-Prüfung

> Was die wichtigsten Felder einer CFDI 3.3 oder 4.0 XML Rechnung bedeuten, was die Typen I, E, P, N und T sind und wie Sie eine UUID beim SAT prüfen.

- Web: https://werkalio.com/cfdi-invoice-viewer/de/cfdi-xml-fields-and-types/
- App: CFDI Viewer: CFDI Betrachter, https://werkalio.com/cfdi-invoice-viewer/de/index.md
## Wo die Daten im XML stehen

Eine CFDI XML Datei sieht lang aus, aber das meiste, was Sie brauchen, steht an wenigen Stellen. Das Wurzelelement heißt Comprobante. Seine Attribute enthalten die Summen, und seine Unterelemente enthalten die Beteiligten, die Positionen, die Steuern und den Stempel. Aufbau und Kataloge stammen aus dem technischen Anhang des SAT für CFDI (Anexo 20) und den dazu veröffentlichten Katalogen.

| Attribut | Bedeutung |
|---|---|
| Version | 3.3 oder 4.0 |
| Fecha | Datum und Uhrzeit der Ausstellung |
| Serie, Folio | Die eigene Nummerierung des Ausstellers, beide optional |
| TipoDeComprobante | Rechnungstyp, siehe nächster Abschnitt |
| Moneda | Währungscode, zum Beispiel MXN oder USD. Die App nimmt MXN, wenn er fehlt |
| TipoCambio | Wechselkurs, bei Fremdwährung vorhanden |
| SubTotal | Summe der Positionen vor Steuern |
| Descuento | Rabatt, optional |
| Total | Zu zahlender Betrag nach Steuern |
| MetodoPago | Code der Zahlungsmethode, meist PUE (eine Zahlung) oder PPD (aufgeschoben oder in Raten) |
| FormaPago | Code der Zahlungsform, zum Beispiel 03 für Banküberweisung |
| LugarExpedicion | Postleitzahl des Ausstellungsorts |

Das Element Emisor ist der Aussteller und das Element Receptor der Empfänger. Beide haben einen Rfc (die mexikanische Steuernummer) und einen Nombre. In Version 4.0 trägt der Empfänger außerdem RegimenFiscalReceptor, UsoCFDI und DomicilioFiscalReceptor.

## Die fünf Rechnungstypen

TipoDeComprobante hat einen von fünf Codes aus dem SAT-Katalog c_TipoDeComprobante:

| Code | Name | Verwendung |
|---|---|---|
| I | Ingreso | Eine normale Verkaufsrechnung |
| E | Egreso | Eine Gutschrift, für Rücksendungen, Rabatte oder Korrekturen |
| P | Pago | Ein Zahlungsbeleg, wenn eine Rechnung später oder in Raten bezahlt wurde |
| N | Nómina | Eine Lohnabrechnung |
| T | Traslado | Ein Warentransport |

Eine Datei mit fehlendem oder unbekanntem Code zeigt die App als Typ I.

## Steuern im XML

Jede Steuerzeile hat einen Impuesto-Code aus dem SAT-Katalog c_Impuesto: 001 ist ISR (Einkommensteuer), 002 ist IVA (Umsatzsteuer) und 003 ist IEPS (Verbrauchsteuer). Übertragene Steuern (Traslados) werden dem Empfänger berechnet. Einbehaltene Steuern (Retenciones) behält der Empfänger ein und führt sie an das SAT ab.

TasaOCuota ist der Satz als Dezimalzahl, mit Punkt geschrieben. Ein Wert von 0.160000 bedeutet 16 %, den allgemeinen IVA-Satz nach Artikel 1 des Ley del Impuesto al Valor Agregado. Zeilen mit TipoFactor Exento haben weder Satz noch Betrag.

Das Element Impuestos am Ende des Comprobante enthält die Summen (TotalImpuestosTrasladados und TotalImpuestosRetenidos). Fehlen diese Attribute, addiert CFDI Invoice Viewer die Steuerzeilen selbst.

## Die UUID und der Stempel

Die UUID ist die Kennung der Rechnung. Sie steht im Element TimbreFiscalDigital innerhalb von Complemento und hat 36 Zeichen in Gruppen von 8, 4, 4, 4 und 12, getrennt durch Bindestriche. Das SAT stempelt sie, wenn der PAC (der zugelassene Zertifizierungsanbieter) die Rechnung zertifiziert. Eine Datei ohne UUID ist kein gültiges CFDI. Dasselbe Element enthält FechaTimbrado, den Zeitpunkt der Stempelung.

Das Attribut Sello des Comprobante ist das digitale Siegel des Ausstellers. Die letzten 8 Zeichen davon stehen im SAT-Prüflink.

## UUID auf dem SAT-Portal prüfen

Das SAT betreibt eine öffentliche Seite zur Prüfung eines CFDI: verificacfdi.facturaelectronica.sat.gob.mx. Sie verlangt diese Werte, und ein Link kann sie enthalten:

1. Die UUID (Parameter id).
2. Den RFC des Ausstellers (Parameter re).
3. Den RFC des Empfängers (Parameter rr).
4. Den Gesamtbetrag genau so, wie er im Attribut Total steht (Parameter tt).
5. Die letzten 8 Zeichen des Siegels (Parameter fe).

Die Seite zeigt dann den Status, den das SAT für diese Rechnung führt. Die App sendet den Gesamtbetrag genau so, wie er in der Datei steht. Wenn Sie die Werte von Hand eingeben, kopieren Sie das Attribut Total daher Zeichen für Zeichen. Dieselbe Adresse steckt im QR-Code des PDF, das CFDI Invoice Viewer erstellt.

## Komplemente, die Ihnen begegnen

- Pagos 2.0 gehört zu Typ P. Es listet jede Zahlung mit Datum, Form, Währung und Betrag auf, dazu die zugehörigen Rechnungen mit vorherigem Saldo, gezahltem Betrag und Restsaldo.
- Nomina 1.2 gehört zu Typ N. Es listet Bezüge, Abzüge und sonstige Zahlungen, den Abrechnungszeitraum und die Daten der Angestellten.
- Andere Komplemente, etwa für Außenhandel oder Carta Porte, haben einen eigenen Aufbau und lassen sich am besten als Baum aus Knoten lesen.

## Alles davon in CFDI Invoice Viewer lesen

CFDI Invoice Viewer zeigt diese Felder als lesbare Rechnung, mit den Komplementen für Zahlung und Lohnabrechnung vollständig und jedem anderen Komplement als aufklappbarem Baum. Der Detailbildschirm markiert jede Rechnung mit „Not verified“ (nicht verifiziert), weil die App die Datei offline liest und den Status beim SAT nicht bestätigen kann. Ein Button „Check on SAT“ öffnet die SAT-Prüfseite, mit UUID, beiden RFC, Gesamtbetrag und Siegelende schon im Link, und die Seite braucht eine Internetverbindung. Zum Importieren von Dateien siehe [CFDI XML Datei auf Android öffnen](../open-cfdi-xml-file-on-android/).
