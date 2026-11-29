# PDF durchsuchbar machen: Scan per Android-App mit OCR

> Warum ein Scan keinen durchsuchbaren Text hat, wie OCR eine Textebene ergänzt und wie du mit dem PDF Leser Scanner ein PDF durchsuchbar machst.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/make-scanned-pdf-searchable/
- App: Schimpf: PDF Leser Scanner, https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/index.md
Du scannst ein Dokument zu PDF, öffnest die Datei, gibst ein Wort in die Suche ein und bekommst „Keine Treffer“. Auf der Seite stehen Wörter, aber die Datei enthält nur ein Bild davon. Diese Seite erklärt, warum das so ist, wie du es prüfst und wie du auf Android ein PDF durchsuchbar machst, ohne die Datei irgendwo hochzuladen.

## Warum ein gescanntes PDF keinen durchsuchbaren Text hat

Eine PDF-Seite kann zwei Arten von Inhalt enthalten:

- **Textobjekte.** Echte Zeichen mit Schriftart und Position. Suchen, Kopieren und Markieren funktionieren damit.
- **Bilder.** Ein Foto der Seite. Du siehst Wörter auf dem Bildschirm, aber die Datei enthält gar keine Zeichen.

Ein Kamera-Scan erzeugt nur ein Bild. Ein PDF aus Word oder von einer Webseite hat meist echten Text. Deshalb scheitert die Suche bei Scans und klappt bei Dokumenten vom Computer.

## So prüfst du, ob dein PDF eine Textebene hat

1. Öffne das PDF in einem Reader.
2. Suche nach einem Wort, das du auf der Seite siehst.
3. Versuche, eine Zeile mit langem Drücken auszuwählen.

Findet die Suche nichts und lässt sich kein Text auswählen, besteht die Seite nur aus einem Bild.

## Was OCR macht

OCR steht für optische Zeichenerkennung (Texterkennung). Die Software sieht sich das Bild an, findet Textzeilen und ermittelt die Zeichen. Diese Zeichen schreibt sie als unsichtbare Ebene über das Bild ins PDF.

- Die Seite sieht genau gleich aus.
- Suchen, Kopieren und Markieren funktionieren jetzt auf der Seite.
- Das Originalbild bleibt in der Datei.

Die Genauigkeit hängt vom Scan ab. Scharfe, flache, gut beleuchtete Seiten mit Druckschrift liefern die besten Ergebnisse. Unscharfe Fotos, Schatten, Handschrift und ungewöhnliche Schriftarten führen zu mehr Fehlern.

## Dokumentenscanner mit OCR: Offline PDF reader and scanner

Dieser PDF Leser Scanner erkennt Text auf deinem Handy mit dem mitgelieferten lateinischen Modell von Google ML Kit. Nichts wird hochgeladen, und die App hat keine Internetberechtigung. Die Texterkennung ist eine Pro-Funktion (einmaliger Kauf).

### Variante 1: Dokumente scannen mit automatischer Texterkennung

1. Öffne die **Einstellungen** und prüfe, ob **Scans durchsuchbar machen** an ist. Mit freigeschaltetem Pro ist es standardmäßig an.
2. Tippe auf dem Startbildschirm auf **Dokument scannen**.
3. Scanne die Seiten und tippe auf **Scan speichern**.
4. Die Texterkennung startet nach dem Speichern. Den Fortschritt siehst du in der Zeile des Scans in der Bibliothek.

Das Ergebnis ersetzt den Scan, du behältst also eine Datei pro Scan.

### Variante 2: Ein vorhandenes PDF durchsuchbar machen

1. Öffne das PDF, das nur aus Bildern besteht, im Reader.
2. Suche nach einem Wort. Die App meldet, dass keine Textebene vorhanden ist, und fragt, ob du das PDF durchsuchbar machen möchtest.
3. Bestätige. Die App startet die Texterkennung.

Bei einem importierten PDF speichert die App das Ergebnis als Kopie in der Bibliothek, mit dem Zusatz „(durchsuchbar)“. Die Originaldatei bleibt unverändert.

### Variante 3: Nach dem Hinzufügen von Seiten

Wenn du im Seiteneditor Seiten zu einem gespeicherten Scan hinzufügst, erhalten die neuen Seiten ebenfalls Texterkennung. Speichern ersetzt den Scan.

## Was bei der Erkennung passiert

- Jede Seite wird 2480 Pixel breit gerendert. Bei einer A4-Seite sind das etwa 300 dpi, eine gängige Auflösung für OCR.
- Das Modell für lateinische Schrift liest jede Seite und liefert Textzeilen mit ihren Positionen.
- Die App schreibt alle Zeilen als unsichtbaren Text ins PDF und ersetzt die Datei dann einmal.
- Die Erkennung läuft als normale Hintergrundarbeit. Du kannst die App währenddessen verlassen.
- Dauert sie länger als 30 Minuten oder schlägt sie fehl, wird der Scan als fehlgeschlagen markiert. Die Datei bleibt, wie sie war.

Lange Dokumente brauchen länger, weil jede Seite einzeln verarbeitet wird.

## Grenzen

- **Nur lateinische Schrift.** Deutsch, Englisch, Spanisch und andere Sprachen mit lateinischen Buchstaben funktionieren. Kyrillisch, Griechisch, Arabisch, Chinesisch, Japanisch und Koreanisch werden nicht unterstützt.
- **Nur mit Pro.** PDFs lesen, einfaches Scannen und die Suche in PDFs, die schon Text enthalten, brauchen kein Pro.
- **Google-Play-Dienste.** Scannen und Pro brauchen sie. PDFs lesen funktioniert auch ohne.
- **Wichtige Zahlen prüfen.** OCR kann eine 5 als 6 lesen. Vergleiche Beträge, Daten und IBANs mit der Seite.

## Nach der Erkennung: Suchen und Markieren

Sobald eine Seite eine Textebene hat, kannst du:

1. Im Reader auf das Suchsymbol tippen und ein Wort eingeben.
2. Mit den Tasten für nächsten und vorherigen Treffer springen.
3. Mit langem Drücken und Ziehen über Text das PDF Text markieren. Die Markierungen sind normale PDF-Anmerkungen, andere Reader zeigen sie also an. Die App speichert sie als Kopie in deiner Bibliothek und ändert das Original nie.

## Fragen

### Wird die Datei durch OCR größer?

Etwas. Die Textebene ist klein im Vergleich zu den Seitenbildern.

### Kann ich vor der OCR suchen?

Nein. Ohne Textebene gibt es nichts zu durchsuchen. Starte zuerst die Texterkennung.

### Wird mein Scan an einen Server gesendet?

Nein. Die Erkennung läuft auf dem Handy, und die App hat keine Internetberechtigung.

## Ausprobieren

Offline PDF reader and scanner ist ein privater Dokumentenscanner und PDF Leser bei Google Play. Scanne eine Seite, warte, bis die Erkennung fertig ist, und suche darauf nach einem Wort.
