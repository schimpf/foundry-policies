# Schranktüren Rechner: Türmaß mit Überlappung und Fuge

> Schranktür berechnen aus Öffnung, Überlappung und Fuge. Formel, Beispiel in Millimetern und ein Rechner für Zuschnittmaße von Schranktüren.

- Web: https://apps.schimpf.es/cabinet-door-size-calculator/de/cabinet-door-size-calculator/
- App: Schranktüren Rechner, https://apps.schimpf.es/cabinet-door-size-calculator/de/index.md
## Formel für das Schranktür Maß

Das Maß einer Schranktür ist die Öffnung plus Überlappung auf jeder Seite, minus Fuge auf jeder Seite. Dieselbe Regel gilt für Breite und Höhe:

**Türmaß = Öffnung + Überlappung (Seite A) + Überlappung (Seite B) - Fuge (Seite A) - Fuge (Seite B)**

- Die Öffnung ist der freie Raum, den die Tür abdeckt, am Korpus gemessen.
- Die Überlappung gibt an, wie weit die Tür über den Rahmen oder die Korpuskante reicht.
- Die Fuge ist der kleine Spalt zwischen Türkante und dem nächsten Bauteil, damit sich die Tür öffnen lässt und die Kanten nicht reiben.

Eine einliegende Tür sitzt in der Öffnung und hat keine Überlappung. Ihr Maß ist die Öffnung minus die Fuge auf jeder Seite.

## Schranktüren Rechner

Gib die Öffnung ein und wähle die Überlappung. Das Ergebnis wird auf 1/32 Zoll oder 0,5 mm gerundet.

An interactive calculator is on the web page: https://apps.schimpf.es/cabinet-door-size-calculator/de/cabinet-door-size-calculator/

## Rechenbeispiel: volle Überlappung

Eine Öffnung ist 400 mm breit und 700 mm hoch. Die Tür hat 12,7 mm volle Überlappung und an jeder Seite 1,5 mm Fuge.

1. Breite: 400 + 12,7 + 12,7 - 1,5 - 1,5 = 422,4
2. Höhe: 700 + 12,7 + 12,7 - 1,5 - 1,5 = 722,4

Das Zuschnittmaß der Schranktür ist 422,4 x 722,4 mm. Der Rechner zeigt es auf 0,5 mm gerundet als 422,5 x 722,5 mm.

## Türfront Maße nach Überlappung

Dieselbe Öffnung (400 x 700 mm) mit 1,5 mm Fuge an allen Seiten ergibt diese Türmaße, auf 0,5 mm gerundet:

| Überlappung | Überlappung pro Seite | Türbreite | Türhöhe |
|---|---|---|---|
| Voll | 12,7 mm | 422,5 mm | 722,5 mm |
| Halb | 9,525 mm | 416 mm | 716 mm |
| Einliegend | keine | 397 mm | 697 mm |

Die App startet die volle Überlappung bei 1/2 Zoll (12,7 mm) und die halbe bei 3/8 Zoll (9,525 mm). Beide lassen sich ändern, und eine eigene Überlappung nimmt jeden Wert, den du eingibst.

## Doppeltüren

Zwei Türen, die sich an einer Mittelfuge treffen, teilen sich die Gesamtbreite. Rechne zuerst die Breite einer einzelnen Tür, ziehe dann die Mittelfuge ab und teile durch zwei:

**Breite jeder Tür = (Breite der Einzeltür - Mittelfuge) / 2**

Beispiel: Die Öffnung oben ergibt eine Einzeltür von 422,4 mm Breite. Mit 3 mm Mittelfuge:

- (422,4 - 3) / 2 = 209,7 mm, vom Rechner auf 0,5 mm gerundet als 209,5 mm angezeigt
- Jede Tür ist 209,5 x 722,5 mm, und du schneidest 2 zu.

## Unterschiedliche Fugen pro Seite

Scharnierseite, Unterkante und enge Stellen brauchen oft eine eigene Fuge. Setze den Wert jeder Seite in die Formel ein. Bei 3 mm Fuge links und 1,5 mm rechts zieht die Breitenformel insgesamt 3 + 1,5 = 4,5 mm ab. Die Höhe funktioniert genauso mit den Werten für oben und unten.

## Beispiel mit eigener Überlappung in Millimetern

Die Formel ist in Zoll und Millimetern dieselbe. Eine Öffnung von 500 x 800 mm mit 16 mm eigener Überlappung und 1,5 mm Fuge an allen Seiten ergibt:

1. Breite: 500 + 16 + 16 - 1,5 - 1,5 = 529 mm
2. Höhe: 800 + 16 + 16 - 1,5 - 1,5 = 829 mm

Mit der vollen Überlappung von 12,7 mm wären es 522,4 x 822,4 mm.

## Das Ergebnis runden

Ein Maß wie 422,4 mm lässt sich am Maßband nicht ablesen. Runde auf den kleinsten Schritt, den Säge und Maßband halten. Der Rechner oben rundet auf 1/32 Zoll oder 0,5 mm. Die App bietet auch 1/16 Zoll, 1 mm und 0,1 mm. Es wird einmal gerundet, am fertigen Maß, damit sich Fehler über mehrere Schritte nicht addieren.

## Vor dem Zuschnitt prüfen

- Miss die Öffnung in jeder Richtung an zwei Stellen und nimm den kleineren Wert.
- Nimm für alle Werte dieselbe Einheit. 1/16 Zoll sind rund 1,6 mm.
- Ein Ergebnis von null oder weniger heißt, dass Überlappung und Fuge nicht zur Öffnung passen. Ändere eines von beiden.
- Für einen Block Schubladen nimm den [Schubladenfront-Rechner](../drawer-front-size-calculator/).
- Für eine Rahmentür mit Füllung nimm den [Shaker-Tür-Rechner](../shaker-door-size-calculator/).

## Mit der App die ganze Zuschnittliste rechnen

Die App Cabinet Door Calculator wendet diese Formel auf jede Öffnung eines Projekts an. Du gibst die Öffnung in Zoll oder Millimetern auf einer Bruchtastatur ein, wählst volle, halbe, einliegende oder eigene Überlappung und rundest auf 1/16 oder 1/32 Zoll oder auf 1, 0,5 oder 0,1 mm. Gleiche Maße stehen in einer Zeile der Zuschnittliste mit Stückzahl, 4 gleiche Türen sind also eine Zeile.
