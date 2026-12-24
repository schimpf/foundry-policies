# CFDI Monatssummen und IVA berechnen

> Mexikanische CFDI Rechnungen pro Monat addieren: Zwischensumme, IVA und Gesamtbetrag, Gutschriften, Lohnabrechnung und Fremdwährung getrennt.

- Web: https://werkalio.com/cfdi-invoice-viewer/de/cfdi-monthly-iva-totals/
- App: CFDI Viewer: CFDI Betrachter, https://werkalio.com/cfdi-invoice-viewer/de/index.md
## Was Sie addieren müssen

Für jeden Monat brauchen Sie drei Summen, einmal für die Rechnungen, die Sie ausgestellt haben, und einmal für die Rechnungen, die Sie erhalten haben:

- Zwischensumme, der Betrag vor Steuern.
- IVA, die Steuer, die auf den Rechnungen berechnet wird (die mexikanische Umsatzsteuer).
- Gesamtbetrag, der Betrag auf der Rechnung.

Diese Seite beschreibt die Regeln, nach denen CFDI Invoice Viewer rechnet. Sie können dieselben Regeln in einer Tabellenkalkulation anwenden. Die Summen sind eine Arbeitsübersicht Ihrer XML-Dateien. Sie sind keine Steuererklärung, und in welchem Monat die IVA zählt, bestimmt das Steuerrecht. Klären Sie das mit Ihrem Buchhalter.

## Schritt 1: Festlegen, welche Rechnungen zu Ihnen gehören

Ein CFDI hat einen Aussteller (Emisor) und einen Empfänger (Receptor), jeweils mit einem RFC, der mexikanischen Steuernummer. Die Richtung einer Rechnung ergibt sich aus Ihrem eigenen RFC:

- Ihr RFC ist der Aussteller: Die Rechnung ist ausgestellt.
- Ihr RFC ist der Empfänger: Die Rechnung ist erhalten.
- Ihr RFC ist beides: Sie zählt als ausgestellt.
- Ihr RFC ist keins von beiden: Die Rechnung gehört niemandem aus Ihrer Liste und bleibt außerhalb der Summen. Sie wird nur als nicht zugeordnet gezählt.

Wenn Sie zwei RFC haben, zum Beispiel einen privaten und einen für eine Firma, tragen Sie beide ein. Eine Rechnung passt, wenn einer von beiden Aussteller oder Empfänger ist. RFC werden in Großbuchstaben verglichen, Leerzeichen und Bindestriche werden entfernt. Ein RFC hat 3 Buchstaben für eine persona moral (juristische Person) oder 4 für eine persona física (natürliche Person), dann ein 6-stelliges Datum (JJMMTT) und eine Homoclave mit 3 Zeichen, insgesamt 12 oder 13 Zeichen.

## Schritt 2: Jede Rechnung einem Monat zuordnen

Maßgeblich ist der Monat im Attribut Fecha, dem Ausstellungsdatum im XML. Das Datum der Zertifizierung (Timbrado) zählt nicht.

## Schritt 3: Nach Typ sortieren

TipoDeComprobante entscheidet, wohin eine Rechnung kommt:

| Typ | Wohin sie kommt |
|---|---|
| I (Ingreso) | In die Hauptzeile ihrer Richtung |
| E (Egreso, Gutschrift) | In eine eigene Gutschriftzeile |
| N (Nómina) | In eine eigene Zeile für Lohnabrechnungen |
| P (Pago) und T (Traslado) | Werden als Belege gezählt, ohne Beträge |

Gutschriften stehen neben der Hauptzeile und werden nicht davon abgezogen. Für einen Nettobetrag ziehen Sie die Gutschriftzeile selbst ab.

Zahlungsbelege haben keinen eigenen Umsatzbetrag. Die Beträge standen schon auf der ursprünglichen Rechnung, und eine zweite Addition würde den Umsatz doppelt zählen.

## Schritt 4: Währungen getrennt halten

Gruppieren Sie die Rechnungen nach dem Attribut Moneda. Jede Währung bekommt eine eigene Zeile, und mit TipoCambio (dem Wechselkurs) wird nichts umgerechnet. Ein Monat mit 12 Rechnungen in MXN (mexikanische Pesos) und 2 in USD ergibt zwei Zeilen pro Richtung und Typ.

## Schritt 5: Drei Zahlen addieren

Für jede Gruppe:

1. Die Zwischensumme ist die Summe der SubTotal-Attribute.
2. Der Gesamtbetrag ist die Summe der Total-Attribute.
3. Die IVA ist die Summe des Importe jeder übertragenen Steuerzeile (Traslado) mit Impuesto 002 (IVA). Einbehaltene IVA (Retenciones) wird nicht abgezogen.

Für die IVA addieren Sie die Traslado-Zeilen im Element Impuestos am Ende des Comprobante. Rechnen Sie nicht Total minus SubTotal. Diese Differenz enthält auch einbehaltene Steuern und andere Steuerzeilen wie die IEPS.

## Beispiel

März, wobei der RFC der freiberuflichen Person als einer von „Meine RFC“ eingetragen ist. Die Beträge sind in Pesos und in der deutschen Schreibweise angegeben, mit Punkt als Tausendertrenner und Komma als Dezimalzeichen:

| Rechnung | Richtung | Typ | Währung | Zwischensumme | IVA | Gesamtbetrag |
|---|---|---|---|---|---|---|
| A | Ausgestellt | I | MXN | 10.000,00 | 1.600,00 | 11.600,00 |
| B | Ausgestellt | I | MXN | 2.500,00 | 400,00 | 2.900,00 |
| C | Erhalten | I | MXN | 3.000,00 | 480,00 | 3.480,00 |
| D | Ausgestellt | E | MXN | 1.000,00 | 160,00 | 1.160,00 |
| E | Ausgestellt | I | USD | 500,00 | 0,00 | 500,00 |

Das Ergebnis für März:

- Ausgestellt, MXN: 2 Rechnungen, Zwischensumme 12.500,00, IVA 2.000,00, Gesamtbetrag 14.500,00.
- Ausgestellte Gutschriften, MXN: 1 Rechnung, Zwischensumme 1.000,00, IVA 160,00, Gesamtbetrag 1.160,00.
- Ausgestellt, USD: 1 Rechnung, Zwischensumme 500,00, IVA 0,00, Gesamtbetrag 500,00.
- Erhalten, MXN: 1 Rechnung, Zwischensumme 3.000,00, IVA 480,00, Gesamtbetrag 3.480,00.

Die IVA beträgt hier 16 % der Zwischensumme (0.160000 in TasaOCuota, so steht der Wert im XML). Das ist der allgemeine Satz nach Artikel 1 des Ley del Impuesto al Valor Agregado, des mexikanischen Umsatzsteuergesetzes. Befreite Zeilen und Zeilen mit Satz null ergeben 0,00.

## Das Ganze in CFDI Invoice Viewer

CFDI Invoice Viewer wendet diese Regeln auf jede Rechnung in der Bibliothek an. Tragen Sie Ihren RFC einmal unter „Settings“ ein, importieren Sie Ihre XML-Dateien oder eine SAT-ZIP-Datei (siehe [CFDI XML Datei auf Android öffnen](../open-cfdi-xml-file-on-android/)), und der Bildschirm „Monthly totals“ zeigt Zwischensumme, IVA und Gesamtbetrag für jeden Monat, getrennt nach ausgestellt und erhalten, mit Gutschriften, Lohnabrechnungen und jeder Fremdwährung in eigenen Zeilen. Er zeigt auch, wie viele Rechnungen zu keinem Ihrer RFC passten, und ein Widget auf dem Startbildschirm zeigt die Summen des laufenden Monats. Die Felder, die die App liest, erklärt [CFDI XML Felder, Rechnungstypen und UUID-Prüfung](../cfdi-xml-fields-and-types/).
