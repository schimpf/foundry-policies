# Cropfaktor Rechner: Äquivalente Brennweite

> Rechne eine Brennweite auf den gleichen Bildwinkel an einem anderen Sensor um. Der Cropfaktor ergibt sich aus der Sensordiagonale.

- Web: https://werkalio.com/lens-field-of-view-calc/de/crop-factor-calculator/
- App: Lens FoV Calc: Schärfentiefe, https://werkalio.com/lens-field-of-view-calc/de/index.md
Ein Objektiv zeigt an jeder Sensorgröße einen anderen Ausschnitt der Szene. Der Cropfaktor sagt dir, um wie viel. So kannst du ein 50-mm-Objektiv an Vollformat mit einem Objektiv an einem kleineren oder größeren Sensor vergleichen.

## So kommt das Ergebnis zustande

Der Cropfaktor vergleicht einen Sensor über die Diagonale mit Vollformat:

**Cropfaktor = 43,27 mm ÷ Sensordiagonale**

Die Diagonale ist die Wurzel aus Breite² + Höhe². Für denselben Bildwinkel an einem zweiten Sensor brauchst du diese Brennweite:

**neue Brennweite = Brennweite × Cropfaktor des ersten Sensors ÷ Cropfaktor des zweiten Sensors**

Mit dieser Rechnung bestimmt die App den Cropfaktor jedes Sensors in ihrer Datenbank.

## Rechenbeispiel

Ein 50-mm-Objektiv an Vollformat, und du willst denselben Ausschnitt an APS-C (23,5 × 15,6 mm).

- Diagonale von APS-C: 28,21 mm, der Cropfaktor ist also 43,27 ÷ 28,21 = 1,53
- Äquivalente Brennweite: 50 × 1,00 ÷ 1,53 = 32,6 mm

Ein 33-mm-Objektiv an dieser APS-C-Kamera bildet wie ein 50-mm-Objektiv an Vollformat ab. In der Gegenrichtung entspricht ein 50-mm-Objektiv an APS-C einem 76,7-mm-Objektiv an Vollformat. An Micro Four Thirds (Cropfaktor 2,0) brauchst du für denselben Ausschnitt 25 mm.

| Sensor | Größe | Cropfaktor |
|---|---|---|
| Vollformat | 36 × 24 mm | 1,00 |
| APS-C | 23,5 × 15,6 mm | 1,53 |
| Micro Four Thirds | 17,3 × 13 mm | 2,00 |
| 1-Zoll-Typ | 13,2 × 8,8 mm | 2,73 |

## Was der Rechner weglässt

Das Ergebnis passt zum diagonalen Bildwinkel. Sensoren mit anderem Seitenverhältnis, etwa Micro Four Thirds mit 4:3, zeigen bei gleicher Diagonale einen etwas anderen horizontalen und vertikalen Winkel als ein 3:2-Sensor. Die äquivalente Brennweite sagt außerdem nichts über Schärfentiefe oder Licht. Bei gleichem Bildausschnitt und gleicher Blendenzahl hat der kleinere Sensor mehr Schärfentiefe.

Lens FoV Calc zeigt den Cropfaktor und den horizontalen, vertikalen und diagonalen Bildwinkel für 63 Sensoren und 286 Objektive. Du kannst einen eigenen Sensor mit Breite und Höhe anlegen, und alles funktioniert offline.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/de/crop-factor-calculator/
