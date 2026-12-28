# Drop Tuning Rechner für Saitenstärke und tiefe Stimmung

> Finde die Saitenstärke für Drop D, Halbton tiefer, Ganzton tiefer oder Bariton, die deinen Saitenzug hält. Für Gitarre und Bass.

- Web: https://werkalio.com/string-tension-calc/de/drop-tuning-string-gauge-calculator/
- App: String Calc: Saitenzug Rechner, https://werkalio.com/string-tension-calc/de/index.md
## So wird die Stärke ausgewählt

Zuerst berechnet der Rechner den Zug jeder Saite, wie du sie jetzt aufgezogen hast. Dann nimmt er den Ton der neuen Stimmung und probiert jede Stärke der Liste (.007 bis .090 für Gitarre, .025 bis .200 für Bass). Er schlägt die vor, deren Zug dem jetzigen am nächsten kommt. Eine Saite, deren Ton gleich bleibt, behält ihre Stärke.

Der Zug folgt der Formel, die D'Addario im „String Tension Guide“ veröffentlicht:

**T = UW × (2 × L × F)² / 386,4**

T ist der Zug in Pfund, UW das Gewicht der Saite in Pfund je Zoll, L die Mensur in Zoll und F die Frequenz in Hertz, mit A4 = 440 Hz (ISO 16). Über .018 bei Gitarre und .045 bei Bass behandelt der Rechner eine Saite als umwickelt, unter .017 als blank.

## Beispiel: .046er auf Drop D

Auf 648 mm (25,5 Zoll) Mensur hat die tiefe .046er auf E2 (82,41 Hz) in unserer Tabelle 0,00037062 lb je Zoll.

1. 2 × 25,5 × 82,41 = 4.203
2. 4.203² = 17.665.000
3. × 0,00037062 / 386,4 = 16,9 lb (7,7 kg)

Auf D2 (73,42 Hz) hat dieselbe Saite 13,4 lb (6,1 kg). Eine .052er (0,00046443 lb je Zoll) hat auf D2 16,9 lb und ersetzt die .046er. Die anderen fünf Saiten bleiben.

## Stärken für einen Halbton tiefer

Für einen Satz .010 bis .046, der von E-Standard auf Es-Standard gestimmt wird, schlägt der Rechner .011, .014, .018, .028, .038 und .049 vor. Die Summe steigt von 46,6 kg auf 47,5 kg.

## Was der Rechner nicht berücksichtigt

Die Gewichte der umwickelten Saiten sind unsere eigene Schätzung für Nickelwicklung. Sie beschreiben weder Phosphorbronze noch Flatwounds oder Nylon, und Marken unterscheiden sich. Nimm die nächste Stärke, die dein Hersteller verkauft. Sattelkerben, Oktavreinheit und Halskrümmung prüft der Rechner nicht. Sie können nach einem Wechsel der Stärke eine Einstellung brauchen.

Die Android-App String Calc zeigt ohne Internet den Zug der Stärken, die du wählst, und kann bis zu 3 Sätze mit Namen speichern. Pro als Einmalkauf bringt beliebig viele Sätze, den Vergleich zweier Sätze Saite für Saite und Multiscale (Fanned Frets).

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/de/drop-tuning-string-gauge-calculator/
