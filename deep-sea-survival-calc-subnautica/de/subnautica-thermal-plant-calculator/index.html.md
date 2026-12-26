# Subnautica Thermalkraftwerk- und Bioreaktor-Rechner

> Wie viele Thermalkraftwerke, Bioreaktoren oder Atomreaktoren braucht deine Subnautica Basis bei ihrer Wassertemperatur?

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/de/subnautica-thermal-plant-calculator/
- App: Deep Dive Calc: Tauchplaner, https://werkalio.com/deep-sea-survival-calc-subnautica/de/index.md
## So wird das Ergebnis berechnet

Ein Thermalkraftwerk erzeugt bei 25 °C oder weniger nichts und bei 100 °C seine vollen 1,65 Energie pro Sekunde. Dazwischen steigt die Leistung gleichmäßig.

`ein Thermalkraftwerk = 1,65 × (Temperatur − 25) ÷ 75`

Ein laufender Bioreaktor erzeugt 0,84 und ein laufender Atomreaktor 4,16, bei jeder Temperatur. Der Rechner addiert deine Geräte, teilt durch die Leistung einer Quelle und rundet auf. Die Werte sind für das erste Spiel und Below Zero gleich.

## Rechenbeispiel

Deine Basis hat einen Wasserfilter, einen scannenden Scannerraum und ein Energiezellen-Ladegerät in 50 °C warmem Wasser.

1. Die Geräte verbrauchen 0,85 + 0,50 + 1,25 = 2,60 pro Sekunde.
2. Ein Thermalkraftwerk erzeugt 1,65 × (50 − 25) ÷ 75 = 0,55.
3. 2,60 ÷ 0,55 = 4,73, du brauchst also 5 Thermalkraftwerke. Sie erzeugen 2,75.
4. 2,60 ÷ 0,84 = 3,10, stattdessen bräuchtest du also 4 Bioreaktoren. Sie erzeugen 3,36.
5. Ein Atomreaktor erzeugt 4,16 und reicht allein.

## Thermalkraftwerk oder Bioreaktor?

Pro Stück erzeugt ein Thermalkraftwerk ab etwa 64 °C mehr als ein Bioreaktor. Darunter erzeugt der Bioreaktor mehr, braucht aber Brennstoff.

| Wassertemperatur | Ein Thermalkraftwerk | Kraftwerke für 2,60 pro Sekunde |
|---|---|---|
| 30 °C | 0,11 | 24 |
| 40 °C | 0,33 | 8 |
| 50 °C | 0,55 | 5 |
| 70 °C | 0,99 | 3 |
| 100 °C | 1,65 | 2 |

## Was nicht berücksichtigt ist

Jedes Ergebnis verwendet eine Art von Quelle. Der Rechner berechnet nicht, wie lange der Brennstoff eines Bioreaktors oder ein Brennstab reicht.

Die Zahlen sind die Tabellen, die in Deep Dive Calc eingebaut sind (Datenversion 1). Sie stammen aus Tests der Community und können sich mit Spiel-Updates ändern. Dies ist ein inoffizielles Fan-Tool. Es steht in keiner Verbindung zu Unknown Worlds Entertainment oder KRAFTON und wird von ihnen nicht unterstützt.

In der Android-App (auf Englisch) kannst du Quellen kombinieren, eigene Werte ergänzen und mehrere Basen mit Namen speichern. Um hier Quellen zu kombinieren, nutze den [Basis-Strom-Rechner](../subnautica-base-power-calculator/).

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/de/subnautica-thermal-plant-calculator/
