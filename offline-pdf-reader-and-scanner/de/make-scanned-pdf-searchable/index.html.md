# PDF durchsuchbar machen: Dokumente scannen mit OCR

> Warum ein gescanntes PDF keinen Text hat und wie der PDF Leser Scanner offline per Texterkennung ein durchsuchbares PDF auf Android erstellt.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/make-scanned-pdf-searchable/
- App: PDF Leser Scanner, https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/index.md
Du willst Dokumente scannen und als PDF speichern, öffnest die Datei, gibst ein Wort in die Suche ein und bekommst „Keine Treffer“. Auf der Seite stehen Wörter, aber in der Datei steckt nur ein Bild davon. Diese Seite erklärt, warum das so ist, wie du es prüfst und wie du auf Android ein durchsuchbares PDF bekommst, mit einem privaten Dokumentenscanner, der nichts hochlädt.

## Warum ein gescanntes PDF keinen durchsuchbaren Text hat

Eine PDF-Seite kann zwei Arten von Inhalt haben:

- Textobjekte sind echte Zeichen mit Schrift und Position. Suchen, Kopieren und Markieren funktionieren damit.
- Bilder sind ein Foto der Seite. Du siehst Wörter auf dem Bildschirm, aber die Datei enthält keine Zeichen.

Ein Kamera-Scan erzeugt nur ein Bild. Ein PDF aus Word oder von einer Webseite enthält meist echten Text. Deshalb scheitert die Suche bei Scans und klappt bei Dokumenten vom Computer.

## So prüfst du, ob dein PDF eine Textebene hat

1. Öffne das PDF in einem Reader.
2. Suche nach einem Wort, das du auf der Seite siehst.
3. Versuche, mit langem Drücken eine Zeile auszuwählen.

Wenn die Suche nichts findet und du keinen Text auswählen kannst, besteht die Seite nur aus einem Bild.

## Was OCR macht

OCR steht für optische Zeichenerkennung (Texterkennung). Die Software betrachtet das Bild, findet Textzeilen und ermittelt, welche Zeichen es sind. Diese Zeichen schreibt sie als unsichtbare Ebene über das Bild ins PDF.

- Die Seite sieht genau gleich aus.
- Suchen, Kopieren und Markieren funktionieren jetzt auf der Seite.
- Das Originalbild bleibt in der Datei.

Die Genauigkeit hängt vom Scan ab. Scharfe, glatte, gut beleuchtete Seiten mit gedrucktem Text liefern die besten Ergebnisse. Unscharfe Fotos, Schatten, Handschrift und ungewöhnliche Schriften führen zu mehr Fehlern.

## Dokumentenscanner PDF mit OCR: Offline PDF reader and scanner

Dieser PDF Leser Scanner führt die Texterkennung auf deinem Handy aus, mit dem mitgelieferten lateinischen Modell von Google ML Kit. Nichts wird hochgeladen, und die App hat keine Internetberechtigung. Die Texterkennung gehört zu Pro (einmaliger Kauf).

### Option 1: Dokumente scannen und als durchsuchbares PDF speichern

1. Öffne die **Einstellungen** und prüfe, ob **Scans durchsuchbar machen** an ist. Mit freigeschaltetem Pro ist es standardmäßig an.
2. Tippe auf dem Startbildschirm auf **Dokument scannen**.
3. Scanne die Seiten und tippe auf **Scan speichern**.
4. Die Texterkennung startet nach dem Speichern. Den Fortschritt siehst du in der Zeile des Scans in der Bibliothek.

Das Ergebnis ersetzt den Scan, du behältst also eine Datei pro Scan.

### Option 2: Ein vorhandenes PDF durchsuchbar machen

1. Öffne das PDF, das nur aus Bildern besteht, im Reader.
2. Suche nach einem Wort. Die App meldet, dass es keine Textebene gibt, und fragt, ob sie das PDF durchsuchbar machen soll.
3. Bestätige. Die App startet die Texterkennung.

Bei einem importierten PDF speichert die App das Ergebnis als Kopie in der Bibliothek, mit dem Namenszusatz „(durchsuchbar)“. Die Originaldatei bleibt unverändert.

### Option 3: Nach dem Hinzufügen von Seiten

Wenn du im Seiteneditor Seiten zu einem gespeicherten Scan hinzufügst, bekommen die neuen Seiten ebenfalls Texterkennung. Speichern ersetzt den Scan.

## Was bei der Erkennung passiert

- Jede Seite wird mit 2480 Pixeln Breite gerendert. Bei einer A4-Seite sind das etwa 300 dpi, eine übliche Auflösung für OCR.
- Das Modell für lateinische Schrift liest jede Seite und liefert Textzeilen mit ihren Positionen.
- Die App schreibt alle Zeilen als unsichtbaren Text ins PDF und ersetzt die Datei dann einmal.
- Die Erkennung läuft als normale Hintergrundarbeit. Du kannst die App verlassen, während sie arbeitet.
- Dauert sie länger als 30 Minuten oder schlägt sie fehl, wird der Scan als fehlgeschlagen markiert. Die Datei bleibt, wie sie war.

Lange Dokumente brauchen länger, weil jede Seite einzeln nacheinander verarbeitet wird.

## Grenzen

- Nur die lateinische Schrift funktioniert. Deutsch, Englisch, Spanisch und andere Sprachen mit lateinischen Buchstaben werden erkannt. Kyrillisch, Griechisch, Arabisch, Chinesisch, Japanisch und Koreanisch werden nicht unterstützt.
- Die Texterkennung braucht Pro. Lesen, einfaches Scannen und die Suche in PDFs, die schon Text enthalten, brauchen kein Pro.
- Scannen und Pro brauchen die Google-Play-Dienste. PDFs lesen funktioniert auch ohne sie.
- OCR kann eine 5 als 6 lesen. Vergleiche Beträge, Daten und Nummern wie IBAN oder Kundennummer mit der Seite.

## Nach der Erkennung: Suchen und Markieren

Sobald eine Seite eine Textebene hat, kannst du:

1. Im Reader auf das Suchsymbol tippen und ein Wort eingeben.
2. Mit den Tasten für nächsten und vorherigen Treffer zwischen den Treffern springen.
3. Lange drücken und über Text ziehen, um PDF-Text zu markieren. Die Markierungen sind normale PDF-Anmerkungen, andere Reader zeigen sie also auch. Die App speichert sie als Kopie in deiner Bibliothek und ändert das Original nie.

## Fragen

### Macht OCR die Datei größer?

Ein wenig. Die Textebene ist klein im Vergleich zu den Seitenbildern.

### Kann ich vor der OCR suchen?

Nein. Ohne Textebene gibt es nichts zu durchsuchen. Starte zuerst die Texterkennung.

### Wird mein Scan an einen Server gesendet?

Nein. Die Erkennung läuft auf dem Handy, und die App hat keine Internetberechtigung.

## Ausprobieren

Offline PDF reader and scanner ist ein privater PDF Leser Scanner und Dokumentenscanner. Scanne eine Seite, warte, bis die Erkennung fertig ist, und suche ein Wort darauf.
