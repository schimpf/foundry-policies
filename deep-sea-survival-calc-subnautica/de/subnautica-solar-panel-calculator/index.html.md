# Subnautica Solarpanel-Rechner

> Wie viele Solarpanels braucht deine Basis bei ihrer Tiefe und dem Tageslicht? Für Subnautica und Subnautica Below Zero.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/de/subnautica-solar-panel-calculator/
- App: Deep Dive Calc: Tauchplaner, https://werkalio.com/deep-sea-survival-calc-subnautica/de/index.md
## So wird das Ergebnis berechnet

Ein Panel erzeugt bis zu 0,25 Energie pro Sekunde. Die Leistung sinkt gleichmäßig mit der Tiefe und erreicht null bei 250 m im ersten Spiel und bei 200 m in Below Zero.

`ein Panel = 0,25 × (maximale Tiefe − Tiefe) ÷ maximale Tiefe × Tageslichtanteil`

Der Rechner addiert den Verbrauch deiner Geräte, teilt ihn durch die Leistung eines Panels und rundet auf ganze Panels auf.

## Rechenbeispiel

Deine Basis im ersten Spiel liegt in 100 m Tiefe und hat einen Wasserfilter, einen scannenden Scannerraum und ein Energiezellen-Ladegerät.

1. Die Geräte verbrauchen 0,85 + 0,50 + 1,25 = 2,60 pro Sekunde.
2. Ein Panel erzeugt 0,25 × (250 − 100) ÷ 250 = 0,15 pro Sekunde.
3. 2,60 ÷ 0,15 = 17,33, du brauchst also 18 Panels.
4. Sie erzeugen 18 × 0,15 = 2,70, ein Überschuss von 0,10.

In Below Zero erzeugt ein Panel in derselben Tiefe 0,125, du brauchst also 21. Bei 50 % Tageslicht im ersten Spiel brauchst du 35.

## Panels pro Gerät bei vollem Tageslicht

| Gerät | Oberfläche | 100 m, erstes Spiel | 100 m, Below Zero | 200 m, erstes Spiel |
|---|---|---|---|---|
| Energiezellen-Ladegerät (1,25) | 5 | 9 | 10 | 25 |
| Wasserfilter (0,85) | 4 | 6 | 7 | 17 |
| Batterieladegerät (0,75) | 3 | 5 | 6 | 15 |
| Scannerraum (0,50) | 2 | 4 | 4 | 10 |

Jede Zeile gilt für dieses Gerät allein. Bei mehreren Geräten addierst du erst den Verbrauch und rundest einmal auf.

## Was nicht berücksichtigt ist

Das Ergebnis gilt für den Tageslichtanteil, den du eingibst. Nachts liefern Panels nichts. Der Rechner berechnet nicht, wie viel Energie deine Basis speichert, um durch die Nacht zu kommen.

Die Zahlen sind die Tabellen, die in Deep Dive Calc eingebaut sind (Datenversion 1). Sie stammen aus Tests der Community und können sich mit Spiel-Updates ändern. Dies ist ein inoffizielles Fan-Tool. Es steht in keiner Verbindung zu Unknown Worlds Entertainment oder KRAFTON und wird von ihnen nicht unterstützt.

In der Android-App (auf Englisch) kannst du Solarpanels mit anderen Quellen mischen, mehrere Basen mit Namen speichern und den Überschuss oder das Defizit einer Basis auf den Startbildschirm legen. Um hier Quellen zu mischen, nutze den [Basis-Strom-Rechner](../subnautica-base-power-calculator/).

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/de/subnautica-solar-panel-calculator/
