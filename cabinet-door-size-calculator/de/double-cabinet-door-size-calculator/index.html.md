# Doppelte Schranktür berechnen: Breite jeder Tür

> Zwei Schranktüren berechnen: Öffnung, Überlappung, Fuge und Mittelfuge eingeben und Breite und Höhe jeder Tür ablesen.

- Web: https://apps.schimpf.es/cabinet-door-size-calculator/de/double-cabinet-door-size-calculator/
- App: Schranktüren Rechner, https://apps.schimpf.es/cabinet-door-size-calculator/de/index.md
## So wird die Breite jeder Tür berechnet

Zwei Türen teilen sich eine Öffnung. Der Rechner bestimmt deshalb zuerst eine einzelne Tür, die die ganze Öffnung abdecken würde, und teilt sie dann.

1. Breite der Einzeltür = Breite der Öffnung + Überlappung auf beiden Seiten - Fuge auf beiden Seiten.
2. Jede Tür = (Breite der Einzeltür - Mittelfuge) / 2.
3. Höhe = Höhe der Öffnung + Überlappung auf beiden Seiten - Fuge auf beiden Seiten.

Die Mittelfuge ist der Abstand zwischen den beiden Türen. Sie ist etwas anderes als die Fuge rund um die Türen. Der Startwert ist 3 mm im Millimeter-Beispiel (in der App 1/8 Zoll). Ein ungerades Ergebnis rundet die App in ihrer Ganzzahl-Rechnung ab und zeigt es dann auf 1/32 Zoll oder 0,5 mm gerundet an.

## Rechenbeispiel

Öffnung 800 x 700 mm, volle Überlappung (12,7 mm pro Seite), Fuge 1,5 mm, Mittelfuge 3 mm.

- Breite der Einzeltür: 800 + 12,7 + 12,7 - 1,5 - 1,5 = 822,4 mm
- Minus die Mittelfuge: 822,4 - 3 = 819,4 mm
- Jede Tür: 819,4 / 2 = 409,7 mm breit, vom Rechner auf 0,5 mm gerundet als 409,5 mm angezeigt
- Höhe: 700 + 25,4 - 3 = 722,4 mm, angezeigt als 722,5 mm

Die Zeile der Zuschnittliste lautet 2 Türen mit 409,5 x 722,5 mm. Probe: 409,7 + 409,7 + 3 = 822,4 mm, die Breite der Einzeltür.

## Überlappung bei Doppeltüren

Bei voller Überlappung liegt jede Tür mit 12,7 mm auf dem Rahmen auf, an ihren Außenseiten. In der Mitte treffen sich die Türen nur mit der Mittelfuge dazwischen. Bei einliegenden Türen ist die Überlappung 0, jede Tür ist dann um den Betrag der Überlappung schmaler.

## Häufige Fehler

- Die halbe Breite der Öffnung nehmen und Überlappung und Mittelfuge vergessen.
- Die Fuge für die Mitte nehmen statt der Mittelfuge. Das sind zwei verschiedene Werte.
- Beide Türen von Hand runden. Rechne mit der genauen Breite der Einzeltür und runde einmal.

## Was der Rechner weglässt

Dieser Rechner berechnet ein Paar in einer Öffnung. Die App Cabinet Door Calculator speichert das Paar als Öffnung in einem Projekt mit Stückzahl, zehn gleiche Paare sind also eine Zeile der Zuschnittliste mit der Anzahl 20. Sie stellt auch Fugen und eigene Überlappung pro Seite ein, rechnet Schubladenfronten und teilt Shaker-Türen in Stiele, Riegel und Füllung. Zuschnittlisten lassen sich als PDF und CSV exportieren.

An interactive calculator is on the web page: https://apps.schimpf.es/cabinet-door-size-calculator/de/double-cabinet-door-size-calculator/
