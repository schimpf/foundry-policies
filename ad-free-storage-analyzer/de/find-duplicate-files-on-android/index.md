# Doppelte Dateien finden auf Android: Speicher analysieren

> Doppelte Dateien finden auf Android: So beweisen SHA-256-Prüfsummen exakte Kopien, mit Rechenbeispiel und Tipp, welche Kopie du behältst.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/de/find-duplicate-files-on-android/
- App: Analyzer: Speicher analysieren, https://apps.schimpf.es/ad-free-storage-analyzer/de/index.md
Doppelte Dateien füllen ein Handy unbemerkt. Dasselbe Video liegt zweimal da, ein Download wurde wiederholt, oder ein Foto steckt in zwei Ordnern. Wenn du dich fragst, was auf deinem Handy Platz belegt, sind Duplikate eine mögliche Antwort. Diese Seite zeigt, wie du doppelte Dateien findest, wie du sicher bist, dass es exakte Kopien sind, und wie du sie löschst, ohne etwas zu verlieren. Dateien, die du seit Monaten nicht angefasst hast, findest du unter [alte Dateien auf Android finden](../find-old-files-on-android/).

## Was als Duplikat gilt

Ein exaktes Duplikat hat denselben Inhalt, Byte für Byte. Name, Ordner und Datum können sich unterscheiden. Zwei Fotos, die sich nur ähnlich sehen, sind keine exakten Duplikate, denn ihre Bytes unterscheiden sich.

Ein Vergleich nach Namen ist unzuverlässig. Zwei Dateien namens `IMG_0042.jpg` können verschiedene Fotos sein, und ein Video, das als `clip.mp4` und `clip (1).mp4` gespeichert ist, ist dieselbe Datei unter zwei Namen.

## Schritt für Schritt: Duplikate von Hand finden

1. Öffne einen Dateimanager und gehe in den Ordner, den du im Verdacht hast, zum Beispiel Downloads.
2. Sortiere nach Größe, die größte Datei zuerst.
3. Suche Dateien mit exakt derselben Größe in Bytes. Die genaue Zahl steht in den Dateidetails.
4. Öffne beide Dateien und vergleiche sie.
5. Lösche die Kopie, die du nicht brauchst.

Das klappt bei wenigen Dateien. Bei Hunderten wird es langsam. Außerdem beweist gleiche Größe nicht, dass zwei Dateien identisch sind, denn verschiedene Dateien können dieselbe Größe haben.

## Wie eine Prüfsumme beweist, dass zwei Dateien gleich sind

Eine Prüfsumme ist ein kurzer Fingerabdruck, der aus jedem Byte einer Datei berechnet wird. SHA-256 ist eine Standard-Hashfunktion (NIST, *FIPS PUB 180-4: Secure Hash Standard*, 2015). Sie liefert ein Ergebnis mit 64 Zeichen, zum Beispiel `9f86d081…`.

- Identische Dateien ergeben immer denselben SHA-256-Wert.
- Unterscheidet sich ein einziges Byte, ist das Ergebnis völlig anders.
- Dass zwei verschiedene Dateien denselben Wert ergeben, spielt in der Praxis keine Rolle.

Jedes Byte einer großen Datei zu lesen dauert, deshalb arbeitet ein guter Scanner in zwei Schritten:

1. **Nach Größe gruppieren.** Eine Datei mit einer Größe, die keine andere hat, kann kein Duplikat sein. Sie wird übersprungen.
2. **Nur die Gruppen hashen.** Dateien mit gleicher Größe bekommen einen SHA-256-Wert über die ganze Datei. Gleiches Ergebnis heißt exakte Kopie.

### Rechenbeispiel

Dein Handy enthält diese Dateien:

| Datei | Größe |
|---|---|
| `trip.mp4` | 48.201.330 Bytes |
| `trip (1).mp4` | 48.201.330 Bytes |
| `lecture.mp4` | 48.201.330 Bytes |
| `notes.pdf` | 2.310.004 Bytes |

1. `notes.pdf` hat eine einmalige Größe und wird übersprungen.
2. Die drei Videos haben dieselbe Größe, deshalb bekommt jedes einen SHA-256-Wert.
3. `trip.mp4` und `trip (1).mp4` ergeben dasselbe Ergebnis. `lecture.mp4` ergibt ein anderes.
4. Ergebnis: eine Duplikatgruppe mit zwei Dateien. Wenn du eine Kopie löschst, gibst du 48.201.330 Bytes frei, etwa 48,2 MB.

## Welche Kopie du behältst

Behalte die neueste Kopie. Sie hast du am ehesten mit Absicht bearbeitet oder verschoben, ältere Kopien sind meist Überbleibsel. Haben zwei Kopien dasselbe Datum, ist es egal, welche du behältst, denn der Inhalt ist gleich.

Behalte von jeder Gruppe immer mindestens eine Kopie. Löschst du alle, ist die Datei weg.

## Doppelte Dateien finden mit Storage Analyzer

Storage Analyzer analysiert den Speicherplatz, listet deine größten Dateien nach Größe sortiert auf und findet exakte Duplikate, sobald du auf Scan tippst. Die App folgt den zwei Schritten oben:

- Geprüft werden nur Dateien ab 1 MB (1.000.000 Bytes). Kleine Dateien belegen wenig Platz.
- Dateien mit gleicher Größe werden per SHA-256 über die ganze Datei verglichen. Angezeigt werden nur echte Kopien.
- Die Gruppen sind nach dem Platzgewinn sortiert, die größte zuerst.
- Die neueste Kopie ist vorab zum Behalten ausgewählt. Du kannst die Wahl für jede Datei ändern.
- Mindestens eine Kopie bleibt immer erhalten.
- Eine Datei, die die App nicht lesen kann, fehlt in den Ergebnissen. Sie wird nicht als Kopie gezählt.

Gelöschte Dateien landen im Papierkorb der App. Du kannst direkt nach dem Löschen auf Rückgängig tippen oder die Dateien 7 Tage lang aus dem Papierkorb wiederherstellen. Danach sind sie endgültig gelöscht. Die Dateien werden auf demselben Speicher verschoben, ohne zu kopieren, deshalb geht es auch bei großen Videos schnell. Beim Deinstallieren der App wird ihr Papierkorb geleert, stelle also vorher wieder her, was du behalten willst.

Die App findet nur exakte Duplikate. Ähnliche Fotos werden nicht zugeordnet.

## Kurze Checkliste

- Gleiche Größe, dann gleiche Prüfsumme, heißt gleiche Datei.
- Behalte die neueste Kopie.
- Prüfe die Gruppe, bevor du löschst.
- Lösche zuerst in den Papierkorb und leere ihn später.
