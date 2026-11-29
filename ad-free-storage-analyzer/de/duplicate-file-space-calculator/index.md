# Rechner: Platz durch doppelte Dateien auf Android

> Berechne, wie viel Platz das Löschen doppelter Dateien freigibt. Größe, Kopien und Dateien eingeben, wie bei einer App, die doppelte Dateien findet.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/de/duplicate-file-space-calculator/
- App: Analyzer: Speicher analysieren, https://apps.schimpf.es/ad-free-storage-analyzer/de/index.md
## So wird das Ergebnis berechnet

Von jeder Gruppe exakter Duplikate bleibt eine Kopie. Alle anderen Kopien können weg, eine Gruppe gibt also Dateigröße mal (Kopien minus 1) frei. Der Rechner multipliziert das mit der Zahl der Gruppen.

Die Größen sind dezimal, wie in den Speichereinstellungen von Android: 1 MB sind 1.000.000 Bytes und 1 GB sind 1.000 MB.

Dateien unter 1 MB (1.000.000 Bytes) zählen nicht mit. Storage Analyzer überspringt sie, weil sie wenig Platz belegen, und der Rechner folgt derselben Regel.

## Rechenbeispiel

Du hast dasselbe 48,2-MB-Video an 3 Stellen gespeichert, und 12 Videos auf dem Handy sind so vorhanden.

- Zu löschende Kopien pro Video: 3 − 1 = 2
- Platz pro Video: 2 × 48,2 MB = 96,4 MB
- Alle 12 Videos: 12 × 96,4 MB = 1.156,8 MB, angezeigt als 1,2 GB

Das sind 24 Dateien, die du löschen kannst, während jedes Video einmal auf dem Handy bleibt.

## Was der Rechner nicht kann

Der Rechner glaubt den Zahlen, die du eingibst. Er kann nicht prüfen, ob zwei Dateien wirklich identisch sind. Die App prüft das auf deinem Handy:

- Sie gruppiert Dateien nach Größe und vergleicht dann eine SHA-256-Prüfsumme über die ganze Datei.
- Sie listet die Gruppen mit dem größten Gewinn zuerst.
- Sie wählt die neueste Kopie vorab zum Behalten aus und behält immer mindestens eine Kopie.
- Sie überspringt Dateien, die sie nicht lesen kann, statt sie als Kopien zu zählen.

Gelöschte Dateien liegen 7 Tage im Papierkorb der App und lassen sich wiederherstellen. Dateien, die du seit Monaten nicht geöffnet hast, findest du unter [alte Dateien auf Android finden](../find-old-files-on-android/).

An interactive calculator is on the web page: https://apps.schimpf.es/ad-free-storage-analyzer/de/duplicate-file-space-calculator/
