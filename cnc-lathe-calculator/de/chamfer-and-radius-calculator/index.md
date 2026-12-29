# Fase und Radius berechnen beim CNC-Drehen

> Start- und Endpunkt in X und Z für Fase oder Eckenradius beim CNC-Drehen, außen oder innen, mit Kreismittelpunkt, G02 oder G03 und I/K.

- Web: https://werkalio.com/cnc-lathe-calculator/de/chamfer-and-radius-calculator/
- App: CNC Drehen Rechner, https://werkalio.com/cnc-lathe-calculator/de/index.md
In der Zeichnung steht „C1“ oder „R3“ an einer Ecke, das Programm braucht aber die zwei Punkte, an denen sie beginnt und endet. Dieser Rechner ermittelt sie für die vordere Ecke eines Außendurchmessers oder einer Bohrung.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/de/chamfer-and-radius-calculator/

## So wird gerechnet

D ist der Fertigdurchmesser, Z0 die Lage der Planfläche und s der Radius oder die Fasenlänge in Z. X wird im Durchmesser programmiert, deshalb zählt jedes radiale Maß doppelt.

| Wert | Formel |
|---|---|
| Radiale Tiefe, Radius | s |
| Radiale Tiefe, Fase | s × tan(Winkel zur Z-Achse) |
| Start X, außen | D − 2 × radiale Tiefe |
| Start X, Bohrung | D + 2 × radiale Tiefe |
| Start Z | Z0 |
| Endpunkt | X = D, Z = Z0 − s |
| Kreismittelpunkt | X = Start X, Z = Z0 − s |
| Kreisparameter vom Start | I = 0, K = −s |

Die Kreisrichtungen gelten für einen Werkzeugträger hinter der Drehmitte mit X positiv nach oben: G03 für eine Außenecke, G02 für eine Bohrung. Prüfe das an der Anordnung deiner Maschine.

## Beispiel 1: Außenradius

D = 40 mm, Planfläche bei Z0, R3.

1. Start X: 40 − 2 × 3 = 34, also X34.000 Z0.000
2. Endpunkt: X40.000, Z = 0 − 3 = −3.000
3. Kreisbogen: G03 mit I0 K−3, Mittelpunkt bei X34 Z−3

## Beispiel 2: Fase an einer Bohrung

Bohrung 20 mm, Planfläche bei Z0, Fase 1 mm unter 45°.

1. Radiale Tiefe: 1 × tan 45° = 1
2. Start X: 20 + 2 × 1 = 22, also X22.000 Z0.000
3. Endpunkt: X20.000 Z−1.000

Bei einer 30°-Fase prüfe, von welcher Linie aus die Zeichnung den Winkel misst. Hier wird er von der Z-Achse aus gemessen.

## Was nicht enthalten ist

Das sind die Punkte der Werkstückkontur. Die Wendeschneidplatte hat eine gerundete Spitze, deshalb wird eine Fase oder ein Radius, der ohne G41 oder G42 aus diesen Punkten programmiert wird, nicht genau zeichnungsgerecht. Nutze die Schneidenradiuskompensation der Steuerung, oder sieh dir für korrigierte Punkte an einer Fase die [Schneidenradiuskompensation](../nose-radius-compensation/) an.

Der Rechner gilt für eine rechtwinklige Ecke zwischen Planfläche und Durchmesser. Ecken neben einem Kegel, Anfahrbewegungen und Schruppschnitte deckt er nicht ab.

## In der App

Die App CNC Lathe Calculator für Android berechnet dieselben Punkte in mm oder Zoll und lässt dich sie kopieren. Mit dem Pro-Kauf schreibt sie G-Code für Fanuc, Siemens oder Haas und speichert Jobs.
