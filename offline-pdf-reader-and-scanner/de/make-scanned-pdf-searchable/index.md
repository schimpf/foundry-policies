# PDF durchsuchbar machen: Dokumente scannen mit OCR

> PDF durchsuchbar machen auf Android: Dokumente scannen und per Texterkennung (OCR) eine Textebene anlegen. Privat, nichts wird hochgeladen.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/make-scanned-pdf-searchable/
- App: PDF Leser Scanner, https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/index.md
Du willst Dokumente scannen und als PDF speichern, öffnest die Datei, suchst nach einem Wort und bekommst „Keine Treffer“. Auf der Seite steht das Wort, in der Datei aber nur ein Foto davon. Ein privater Dokumentenscanner auf dem Handy kann den fehlenden Text ergänzen, ohne etwas hochzuladen.

## Warum ein gescanntes PDF keinen durchsuchbaren Text hat

Eine PDF-Seite kann zwei Arten von Inhalt enthalten:

- Textobjekte sind echte Zeichen mit Schrift und Position. Suchen, Kopieren und Markieren funktionieren damit.
- Bilder sind ein Foto der Seite. Du siehst Wörter auf dem Bildschirm, aber die Datei enthält keine Zeichen.

Ein Kamerascan ergibt nur ein Bild. Ein PDF aus Word oder von einer Webseite hat meist echten Text. Deshalb scheitert die Suche bei Scans und klappt bei Dokumenten vom Computer.

## So prüfst du, ob dein PDF eine Textebene hat

1. Öffne das PDF in einem PDF-Leser.
2. Suche nach einem Wort, das du auf der Seite siehst.
3. Versuche, eine Zeile mit langem Drücken zu markieren.

Findet die Suche nichts und lässt sich kein Text markieren, besteht die Seite nur aus einem Bild.

## Was OCR macht

OCR steht für optische Zeichenerkennung (Texterkennung). Die Software betrachtet das Bild, findet Textzeilen und bestimmt, welche Zeichen darin stehen. Diese Zeichen schreibt sie als unsichtbare Ebene über das Bild in das PDF.

- Die Seite sieht genau gleich aus.
- Suchen, Kopieren und Markieren funktionieren jetzt auf der Seite.
- Das Originalbild bleibt in der Datei.

Die Genauigkeit hängt vom Scan ab. Scharfe, glatte, gut beleuchtete Seiten mit Druckschrift liefern die besten Ergebnisse. Unscharfe Fotos, Schatten, Handschrift und ungewöhnliche Schriften führen zu mehr Fehlern.

## Dokumentenscanner mit OCR: ein privater PDF Leser Scanner

Diese App führt die Texterkennung mit dem mitgelieferten lateinischen Modell von Google ML Kit auf deinem Handy aus. Nichts wird hochgeladen, und die App hat keine Internetberechtigung. Die Texterkennung ist eine Pro-Funktion (einmaliger Kauf).

### Option 1: Dokumente scannen und ein durchsuchbares PDF erhalten

1. Öffne **Einstellungen** und prüfe, ob **Scans durchsuchbar machen** an ist. Mit freigeschaltetem Pro ist die Option standardmäßig an.
2. Tippe auf dem Startbildschirm auf **Dokument scannen**.
3. Scanne die Seiten und tippe auf **Scan speichern**.
4. Nach dem Speichern startet die Texterkennung. Den Fortschritt siehst du in der Zeile des Scans in der Bibliothek.

Das Ergebnis ersetzt den Scan, du behältst also eine Datei pro Scan.

### Option 2: Aus einer vorhandenen Datei ein durchsuchbares PDF machen

1. Öffne das reine Bild-PDF im Leser.
2. Suche nach einem Wort. Die App meldet, dass keine Textebene vorhanden ist, und fragt, ob sie das PDF durchsuchbar machen soll.
3. Bestätige. Die App startet die Texterkennung.

Bei einem importierten PDF speichert die App das Ergebnis als Kopie in der Bibliothek mit dem Zusatz „(durchsuchbar)“. Die Originaldatei bleibt unverändert.

### Option 3: Nach dem Hinzufügen von Seiten

Fügst du im Seiteneditor einem gespeicherten Scan Seiten hinzu, erhalten die neuen Seiten ebenfalls Texterkennung. Speichern ersetzt den Scan.

## Was bei der Erkennung passiert

- Jede Seite wird mit 2480 Pixeln Breite gerendert. Bei einer A4-Seite sind das etwa 300 dpi, eine übliche Auflösung für OCR.
- Das Modell für lateinische Schrift liest jede Seite und liefert Textzeilen mit ihren Positionen.
- Die App schreibt alle Zeilen als unsichtbaren Text ins PDF und ersetzt die Datei danach einmal.
- Das läuft als normale Hintergrundarbeit. Du kannst die App verlassen, während sie arbeitet.
- Dauert es länger als 30 Minuten oder schlägt es fehl, markiert die App den Scan als fehlgeschlagen. Die Datei bleibt, wie sie war.

Lange Dokumente brauchen länger, weil jede Seite einzeln verarbeitet wird.

## Grenzen

- Nur die lateinische Schrift funktioniert. Deutsch, Englisch, Spanisch und andere Sprachen mit lateinischen Buchstaben werden erkannt. Kyrillisch, Griechisch, Arabisch, Chinesisch, Japanisch und Koreanisch werden nicht unterstützt.
- Die Texterkennung braucht Pro. Lesen, einfaches Scannen und die Suche in PDFs, die schon Text enthalten, brauchen kein Pro.
- Scannen und Pro brauchen die Google Play-Dienste. PDFs lesen geht auch ohne sie.
- OCR kann eine 5 als 6 lesen. Vergleiche Beträge, Datumsangaben und Nummern mit der Seite.

## Nach der Erkennung: suchen und markieren

Sobald eine Seite eine Textebene hat, kannst du:

1. Im Leser auf das Suchsymbol tippen und ein Wort eingeben.
2. Mit den Tasten für den nächsten und vorherigen Treffer springen.
3. Text lange drücken und darüberziehen, um ihn zu markieren (PDF Text markieren). Markierungen sind normale PDF-Anmerkungen, andere Reader zeigen sie also auch. Die App speichert sie als Kopie in deiner Bibliothek und ändert das Original nie.

## Fragen

### Macht OCR die Datei größer?

Etwas. Die Textebene ist klein im Vergleich zu den Seitenbildern.

### Kann ich vor der OCR suchen?

Nein. Ohne Textebene gibt es nichts zu durchsuchen. Starte zuerst die Texterkennung.

### Wird mein Scan an einen Server gesendet?

Nein. Die Erkennung läuft auf dem Handy, und die App hat keine Internetberechtigung.

## Ausprobieren

Offline PDF reader and scanner ist ein privater Dokumentenscanner und PDF Leser Scanner. Scanne eine Seite, warte, bis die Erkennung fertig ist, und suche ein Wort darauf.
