# PDF durchsuchbar machen: Dokumente scannen auf Android

> PDF durchsuchbar machen und Dokumente scannen auf Android: Texterkennung (OCR) im privaten PDF Leser Scanner, nichts wird hochgeladen.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/make-scanned-pdf-searchable/
- App: PDF Leser Scanner, https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/index.md
Du hast Dokumente gescannt, öffnest das PDF, tippst ein Wort in die Suche und bekommst „Keine Treffer“. Auf der Seite stehen Wörter, aber in der Datei steckt nur ein Bild davon. Ein privater Dokumentenscanner auf deinem Handy kann den fehlenden Text ergänzen, ohne etwas hochzuladen.

## Warum ein gescanntes PDF keinen durchsuchbaren Text hat

Eine PDF-Seite kann zwei Arten von Inhalt enthalten:

- Textobjekte sind echte Zeichen mit Schrift und Position. Suchen, Kopieren und Markieren funktionieren damit.
- Bilder sind ein Foto der Seite. Auf dem Bildschirm siehst du Wörter, aber die Datei enthält keine Zeichen.

Ein Kamerascan liefert nur ein Bild. Ein PDF aus Word oder von einer Webseite enthält meist echten Text. Deshalb scheitert die Suche bei Scans und klappt bei Dokumenten vom Computer.

## So prüfst du, ob dein PDF eine Textebene hat

1. Öffne das PDF in einem Reader.
2. Suche nach einem Wort, das du auf der Seite siehst.
3. Versuche, eine Zeile mit langem Drücken zu markieren.

Wenn die Suche nichts findet und du keinen Text markieren kannst, besteht die Seite nur aus einem Bild.

## Was OCR macht

OCR steht für optische Zeichenerkennung (Texterkennung). Die Software sieht sich das Bild an, findet Textzeilen und bestimmt, welche Zeichen es sind. Diese Zeichen schreibt sie als unsichtbare Ebene über das Bild ins PDF.

- Die Seite sieht genauso aus wie vorher.
- Suchen, Kopieren und Markieren funktionieren jetzt auf der Seite.
- Das Originalbild bleibt in der Datei.

Die Genauigkeit hängt vom Scan ab. Scharfe, flache, gut beleuchtete Seiten mit gedrucktem Text liefern die besten Ergebnisse. Unscharfe Fotos, Schatten, Handschrift und ungewöhnliche Schriften führen zu mehr Fehlern.

## Dokumentenscanner PDF mit OCR: ein privater PDF Leser Scanner

Dieser PDF Scanner führt die Texterkennung auf deinem Handy mit dem mitgelieferten Google-ML-Kit-Modell für lateinische Schrift aus. Nichts wird hochgeladen, und die App hat keine Internetberechtigung. Die Texterkennung ist eine Pro-Funktion (einmaliger Kauf).

### Variante 1: Dokumente scannen und ein durchsuchbares PDF bekommen

1. Öffne die **Einstellungen** und prüfe, ob **Scans durchsuchbar machen** an ist. Mit freigeschaltetem Pro ist es standardmäßig an.
2. Tippe auf dem Startbildschirm auf **Dokument scannen**.
3. Scanne die Seiten und tippe auf **Scan speichern**.
4. Nach dem Speichern startet die Texterkennung. Den Fortschritt siehst du in der Zeile des Scans in der Bibliothek.

Das Ergebnis ersetzt den Scan, du behältst also eine Datei pro Scan.

### Variante 2: Ein vorhandenes PDF durchsuchbar machen

1. Öffne das PDF, das nur aus Bildern besteht, im Reader.
2. Suche nach einem Wort. Die App meldet, dass es keine Textebene gibt, und fragt, ob sie das PDF durchsuchbar machen soll.
3. Bestätige. Die App startet die Texterkennung.

Bei einem importierten PDF speichert die App das Ergebnis als Kopie in der Bibliothek mit dem Namenszusatz „(durchsuchbar)“. Die Originaldatei bleibt unverändert.

### Variante 3: Nach dem Hinzufügen von Seiten

Wenn du im Seiteneditor Seiten zu einem gespeicherten Scan hinzufügst, bekommen die neuen Seiten ebenfalls Texterkennung. Das Speichern ersetzt den Scan.

## Was bei der Erkennung passiert

- Jede Seite wird mit 2480 Pixeln Breite gerendert. Bei einer A4-Seite sind das etwa 300 dpi, eine übliche Auflösung für OCR.
- Das Modell für lateinische Schrift liest jede Seite und liefert Textzeilen mit ihren Positionen.
- Die App schreibt alle Zeilen als unsichtbaren Text ins PDF und ersetzt die Datei danach einmal.
- Die Erkennung läuft als normale Hintergrundarbeit. Du kannst die App währenddessen verlassen.
- Dauert sie länger als 30 Minuten oder schlägt sie fehl, markiert die App den Scan als fehlgeschlagen. Die Datei bleibt, wie sie war.

Lange Dokumente brauchen länger, weil jede Seite einzeln verarbeitet wird.

## Grenzen

- Es funktioniert nur lateinische Schrift. Deutsch, Englisch, Spanisch und andere Sprachen mit lateinischen Buchstaben werden erkannt. Kyrillisch, Griechisch, Arabisch, Chinesisch, Japanisch und Koreanisch werden nicht unterstützt.
- Die Texterkennung braucht Pro. Lesen, einfaches Scannen und die Suche in PDFs, die schon Text enthalten, brauchen kein Pro.
- Scannen und Pro brauchen die Google-Play-Dienste. PDFs lesen geht auch ohne sie.
- OCR kann eine 5 als 6 lesen. Vergleiche Beträge, Daten und Nummern mit der Seite.

## Nach der Erkennung: suchen und markieren

Sobald eine Seite eine Textebene hat, kannst du:

1. Im Reader auf das Suchsymbol tippen und ein Wort eingeben.
2. Mit den Tasten für nächsten und vorherigen Treffer zwischen den Treffern springen.
3. Lange drücken und über den Text ziehen, um ihn zu markieren (PDF Text markieren). Die Markierungen sind normale PDF-Anmerkungen, andere Reader zeigen sie also an. Die App speichert sie als Kopie in deiner Bibliothek und ändert das Original nie.

## Fragen

### Wird die Datei durch OCR größer?

Ein wenig. Die Textebene ist klein im Vergleich zu den Seitenbildern.

### Kann ich vor der OCR suchen?

Nein. Ohne Textebene gibt es nichts zu durchsuchen. Starte zuerst die Texterkennung.

### Wird mein Scan an einen Server geschickt?

Nein. Die Erkennung läuft auf dem Handy, und die App hat keine Internetberechtigung.

## Ausprobieren

Offline PDF reader and scanner ist ein privater Dokumentenscanner und PDF Leser Scanner. Scanne ein Dokument als PDF, warte, bis die Erkennung fertig ist, und suche ein Wort auf der Seite. Danach kannst du in derselben Bibliothek PDF unterschreiben.
