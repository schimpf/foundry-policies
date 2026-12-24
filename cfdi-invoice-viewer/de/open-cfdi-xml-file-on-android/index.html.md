# CFDI XML auf Android öffnen: CFDI Betrachter

> So öffnen Sie eine CFDI 3.3 oder 4.0 XML Rechnung auf dem Handy, importieren eine SAT-ZIP auf einmal und beheben Fehler beim Öffnen.

- Web: https://werkalio.com/cfdi-invoice-viewer/de/open-cfdi-xml-file-on-android/
- App: CFDI Viewer: CFDI Betrachter, https://werkalio.com/cfdi-invoice-viewer/de/index.md
## Was eine CFDI XML Datei ist

Ein CFDI ist die elektronische Rechnung (Factura electrónica), die in Mexiko gilt. Die XML-Datei ist die Rechnung selbst. Das PDF, das manchmal dabei liegt, ist nur eine Druckansicht. Das SAT (Servicio de Administración Tributaria, die mexikanische Steuerbehörde) legt das Format in seinem technischen Anhang für CFDI fest (Anexo 20), und zwei Versionen sind noch im Umlauf: 3.3 und 4.0.

Die meisten bekommen das XML über WhatsApp, per E-Mail oder über einen Download-Link. Android hat keine eingebaute App, die das Format versteht. Die Datei erscheint deshalb als reiner Text oder mit der Meldung „Keine App kann diese Datei öffnen“.

## Drei Wege, eine XML Datei zu öffnen

1. Aus WhatsApp oder E-Mail. Tippen Sie auf den Anhang, wählen Sie Teilen oder Öffnen mit und dann CFDI Invoice Viewer.
2. Aus Downloads. Öffnen Sie Ihren Dateimanager, tippen Sie auf die .xml-Datei und wählen Sie den Viewer.
3. In der App. Nutzen Sie den Import-Button und wählen Sie eine oder mehrere Dateien mit dem Android-Dateiauswahldialog.

Sie können viele XML-Dateien auf einmal auswählen. Die App braucht kein Konto, und zum Lesen einer Datei ist keine Internetverbindung nötig.

## Eine ganze SAT-ZIP importieren

Wenn Sie Ihre Rechnungen für einen Zeitraum vom SAT-Portal herunterladen, erhalten Sie eine ZIP-Datei mit einem XML pro Rechnung. Speichern Sie die ZIP auf dem Handy und importieren Sie sie wie jede andere Datei. Die App erkennt eine ZIP an den ersten Bytes, der Dateiname spielt also keine Rolle.

Was in der ZIP passiert:

- Nur Dateien, die auf .xml enden, werden gelesen. Ordner, PDFs und versteckte Dateien, die mit einem Punkt beginnen, werden übersprungen.
- Die App liest bis zu 10.000 XML-Dateien pro ZIP und insgesamt 500 MB XML.
- Jedes XML darf bis zu 5 MB groß sein. Eine größere Datei wird als zu groß abgelehnt.
- Ordnernamen in der ZIP werden ignoriert, zwei Dateien mit demselben Namen in verschiedenen Ordnern werden also beide gelesen.
- Ist die ZIP auf halbem Weg beschädigt, bleiben die Rechnungen vor dem Schaden importiert, und der Rest wird als ein Fehler gemeldet.

## Jede Datei bekommt ein Ergebnis

Nach einem Import sehen Sie eine Zeile pro Datei:

- Importiert, mit Aussteller, Gesamtbetrag und Währung.
- Schon in Ihrer Bibliothek. Die App vergleicht die UUID, die 36 Zeichen lange Kennung, die das SAT auf jede Rechnung stempelt. Dieselbe ZIP zweimal zu importieren fügt also nichts hinzu.
- Nicht lesbar, mit dem Grund.
- Blockiert, wenn die Bibliothek schon 50 Rechnungen enthält und Pro nicht aktiv ist. Vorhandene Rechnungen bleiben ansehbar, und nichts wird gelöscht.

## Warum eine Datei sich nicht öffnen lässt

Die App akzeptiert eine Datei nur, wenn alles Folgende zutrifft:

- Das Wurzelelement ist Comprobante. Andere XML-Dateien ergeben die Meldung „Not a CFDI 3.3 or 4.0 invoice“ (kein CFDI 3.3 oder 4.0).
- Das Attribut Version ist 3.3 oder 4.0. Andere Versionen ergeben „Only CFDI 3.3 and 4.0 are supported“ (nur CFDI 3.3 und 4.0 werden unterstützt).
- Die Datei hat ein Complemento mit einem TimbreFiscalDigital, das eine gültige UUID trägt. Eine Rechnung, die nie gestempelt wurde, ergibt „Not stamped“ (nicht gestempelt) und lässt sich nicht importieren.
- Die Datei hat einen Emisor, einen Receptor und eine Fecha.
- Die Datei ist nicht größer als 5 MB.
- Die Datei deklariert keinen DOCTYPE. Die App lehnt solche Dateien aus Sicherheitsgründen ab.

## Was Sie nach dem Öffnen sehen

Der Detailbildschirm zeigt die Daten aus dem XML:

- Aussteller und Empfänger mit RFC (der mexikanischen Steuernummer), Name, Steuerregime und CFDI-Verwendung.
- Positionen mit SAT-Produktschlüssel, Menge, Einzelpreis und Betrag.
- Steuern: IVA, ISR und IEPS, übertragen und einbehalten.
- Zwischensumme, Rabatt, Gesamtbetrag, Währung und Wechselkurs, Zahlungsmethode und Zahlungsform.
- Das Zahlungskomplement 2.0 und das Lohnabrechnungskomplement 1.2 vollständig. Jedes andere Komplement erscheint als aufklappbarer Baum seiner Knoten.
- Ein PDF der Rechnung mit dem QR-Code zur SAT-Prüfung, auf dem Handy erstellt.

Ein XML auf dem Handy zu lesen, prüft es nicht. Die App gleicht das digitale Siegel und den Stempel nicht mit dem SAT ab. Um eine UUID zu prüfen, öffnen Sie die SAT-Prüfseite aus der Rechnung; siehe [CFDI XML Felder, Rechnungstypen und UUID-Prüfung](../cfdi-xml-fields-and-types/).

## Wo die Dateien liegen

Importierte XML-Dateien und die Rechnungsdatenbank sind auf dem Handy mit einem Schlüssel aus dem Android Keystore verschlüsselt. Die App fragt nie nach Ihrer e.firma, Ihren CSD-Dateien (.cer und .key) oder Ihrem SAT-Passwort.

## CFDI Dateien mit CFDI Invoice Viewer öffnen

CFDI Invoice Viewer öffnet CFDI 3.3 und 4.0 XML Rechnungen über das Teilen-Menü, aus Downloads oder über die Dateiauswahl, importiert SAT-ZIP-Dateien im Sammelimport, durchsucht danach die Bibliothek nach RFC, Name, Betrag oder Datum und addiert jeden Monat. Wie die Summen funktionieren, steht unter [CFDI Monatssummen und IVA berechnen](../cfdi-monthly-iva-totals/).
