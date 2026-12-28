# Saitenstärken Rechner für tiefere Stimmungen

> Finde die Saitenstärke, die in Drop D, Drop C oder einen Halbton tiefer deinen gewohnten Saitenzug hält, für Gitarre und Bass.

- Web: https://werkalio.com/string-tension-calc/de/saitenstaerken-rechner/
- App: String Calc: Saitenzug Rechner, https://werkalio.com/string-tension-calc/de/index.md
## So wählt der Rechner die Stärke

Zuerst berechnet er den Zug jeder Saite in deiner jetzigen Stimmung. Dann probiert er für den neuen Ton alle Stärken der Liste durch (.007 bis .090 für Gitarre, .025 bis .200 für Bass) und schlägt die vor, deren Zug dem jetzigen am nächsten kommt. Saiten, deren Ton gleich bleibt, behältst du.

Grundlage ist die Formel aus dem „String Tension Guide“ von D'Addario:

**T = UW × (2 × L × F)² / 386,4**

T ist der Zug in Pfund (lb), UW das Gewicht der Saite in Pfund je Zoll, L die Mensur in Zoll und F die Frequenz in Hertz, mit A4 = 440 Hz (ISO 16). Über .018 bei Gitarre und .045 bei Bass rechnet er mit umwickelten Saiten, unter .017 mit blanken. Kilogramm sind Pfund mal 0,4536.

## Beispiel: 10-46-Satz nach Drop C

Bei Drop C (im Rechner „Drop, Ganzton tiefer“) geht die tiefe Saite von E2 auf C2 und jede andere einen Ganzton nach unten. Mensur 648 mm (25,5 Zoll).

Für die tiefe Saite:

1. Die .046 hat in E2 (82,41 Hz) 16,9 lb, das sind 7,7 kg.
2. Dieselbe Saite in C2 (65,41 Hz) hat nur 10,7 lb, also 4,8 kg.
3. Eine .059 (0,0005842 lb je Zoll) ergibt: (2 × 25,5 × 65,41)² × 0,0005842 / 386,4 = 16,8 lb, also 7,6 kg.

| Saite | Alt | Neu | Zug neu (kg) |
|---|---|---|---|
| 1 | .010 | .011 | 7,1 |
| 2 | .013 | .015 | 7,4 |
| 3 | .017 blank | .021 umwickelt | 7,8 |
| 4 | .026 | .029 | 8,1 |
| 5 | .036 | .041 | 8,8 |
| 6 | .046 | .059 | 7,6 |

Der neue Satz hat zusammen 46,8 kg, der alte hatte in E-Standard 46,6 kg. Ohne Saitenwechsel wären es in Drop C nur 35,7 kg. Für die G-Saite schlägt der Rechner eine umwickelte .021 vor. Eine blanke .018 hätte in F3 nur 6,7 kg.

## Was der Rechner nicht berücksichtigt

Die Gewichte der umwickelten Saiten sind ein eigenes, geschätztes Modell für Nickelwicklung. Phosphorbronze, Flatwounds und Nylon beschreibt es nicht, und Hersteller unterscheiden sich. Nimm die nächste Stärke, die deine Marke anbietet. Sattelkerben, Oktavreinheit und Halskrümmung prüft der Rechner nicht, sie können nach einem Wechsel der Stärke eine Einstellung brauchen.

Die Android-App String Calc zeigt ohne Internet den Zug der Stärken, die du wählst, und speichert bis zu 3 Sätze mit Namen. Pro als Einmalkauf bringt beliebig viele Sätze, den Vergleich zweier Sätze und Multiscale.

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/de/saitenstaerken-rechner/
