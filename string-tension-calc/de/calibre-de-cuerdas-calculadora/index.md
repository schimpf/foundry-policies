# Saitenstärke für tiefere Stimmung berechnen

> Welche Saitenstärke hält deinen Saitenzug in Drop D oder einen Halbton tiefer? Für Gitarre und Bass, Saite für Saite.

- Web: https://werkalio.com/string-tension-calc/de/calibre-de-cuerdas-calculadora/
- App: String Calc: Saitenzug Rechner, https://werkalio.com/string-tension-calc/de/index.md
## So wird die Stärke gewählt

Der Rechner bestimmt zuerst den Zug jeder Saite in deiner jetzigen Stimmung. Dann probiert er für den neuen Ton alle Stärken der Liste (.007 bis .090 für Gitarre, .025 bis .200 für Bass) und schlägt die mit dem ähnlichsten Zug vor. Saiten, deren Ton gleich bleibt, bleiben wie sie sind.

Gerechnet wird mit der Formel aus dem „String Tension Guide“ von D'Addario:

**T = UW × (2 × L × F)² / 386,4**

T ist der Zug in Pfund, UW das Gewicht der Saite in Pfund je Zoll, L die Mensur in Zoll und F die Frequenz in Hertz, mit A4 = 440 Hz (ISO 16). Über .018 bei Gitarre und .045 bei Bass rechnet er mit umwickelten Saiten, unter .017 mit blanken. Kilogramm sind Pfund mal 0,4536.

## Beispiel für Bass: Drop D

Auf einem 4-saitigen Bass mit 864 mm (34 Zoll) Mensur geht die tiefe .105er von E1 (41,20 Hz) auf D1 (36,71 Hz).

1. In E1 hat die .105er (0,0015631 lb je Zoll) (2 × 34 × 41,20)² × 0,0015631 / 386,4 = 31,8 lb, etwa 14,4 kg.
2. Dieselbe Saite hat in D1 nur 25,2 lb, etwa 11,4 kg.
3. Eine .120er (0,0019194 lb je Zoll) kommt in D1 auf 31,0 lb, etwa 14,0 kg.

Der Rechner schlägt die .120er vor, weil sie den ursprünglichen 14,4 kg am nächsten kommt. Die anderen drei Saiten ändern sich nicht.

## Beispiel für Gitarre: einen Halbton tiefer

Für einen Satz .010 bis .046 auf 648 mm schlägt der Rechner für einen Halbton tiefer .011, .014, .018, .028, .038 und .049 vor. Die Summe liegt bei 47,5 kg, der ursprüngliche Satz hatte in Standard 46,6 kg.

## Was der Rechner nicht berücksichtigt

Die Gewichte der umwickelten Saiten sind ein eigenes, geschätztes Modell für Nickelwicklung. Es gilt nicht für Phosphorbronze, Flatwounds oder Nylon, und jede Marke ist anders. Nimm die nächste Stärke, die deine Marke verkauft. Sattelkerben, Oktavreinheit und Halskrümmung prüft der Rechner auch nicht. Sie können nach einem Wechsel der Stärke eine Einstellung brauchen.

Die Android-App String Calc zeigt ohne Internet den Zug der Stärken, die du wählst, und speichert bis zu 3 Sätze mit Namen. Pro als Einmalkauf bringt beliebig viele Sätze, den Vergleich zweier Sätze und Multiscale.

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/de/calibre-de-cuerdas-calculadora/
