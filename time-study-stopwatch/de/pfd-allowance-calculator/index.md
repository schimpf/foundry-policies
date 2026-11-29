# Standardzeit berechnen: Zuschlag-Rechner (PF&D)

> PF&D-Zuschlag berechnen: Normalzeit plus Zuschlag für persönliche Bedürfnisse, Ermüdung und Störungen ergibt die Standardzeit und Stück pro Stunde.

- Web: https://apps.schimpf.es/time-study-stopwatch/de/pfd-allowance-calculator/
- App: Zeitstudie Stoppuhr, https://apps.schimpf.es/time-study-stopwatch/de/index.md
## So wird die Antwort berechnet

PF&D steht für persönliche Bedürfnisse (personal needs), Ermüdung (fatigue) und Störungen (delays). Der Zuschlag ist ein Prozentsatz der Normalzeit, der diese Zeiten abdeckt. Die Standardzeit ist die Normalzeit mal (1 + Zuschlag / 100). Ein Zuschlag von 15 % multipliziert die Normalzeit mit 1,15.

Der Rechner nimmt Zuschläge von 0 bis 100 % an, wie die App. Stück pro Stunde sind 3600 geteilt durch die Standardzeit in Sekunden.

Manche Betriebe definieren den Zuschlag als Anteil an der gesamten Schicht. Dann ist die Standardzeit die Normalzeit geteilt durch (1 - Zuschlag / 100), und das Ergebnis fällt länger aus. Der Rechner zeigt diesen Wert unter dem Hauptergebnis zum Vergleich. Zeitstudie Stoppuhr rechnet mit dem Aufschlag auf die Normalzeit.

Zur Methode siehe Niebel und Freivalds, *Methods, Standards, and Work Design* (McGraw-Hill, 12. Auflage, 2009).

## Rechenbeispiel

Die normale Zykluszeit beträgt 60 s, der Zuschlag 15 %.

- Zugeschlagene Zeit: 60 × 0,15 = 9,00 s
- Standardzeit: 60 × 1,15 = 69,00 s
- Stück pro Stunde: 3600 / 69,00 = 52,17
- Variante Anteil an der Schicht: 60 / 0,85 = 70,59 s

Die beiden Definitionen unterscheiden sich um 1,59 s pro Zyklus. Prüfe deshalb, welche dein Betrieb verwendet.

## Was der Rechner nicht abdeckt

- Er übernimmt die Normalzeit als Eingabe. Er berechnet sie nicht aus Stoppuhr-Messwerten oder Leistungsgraden.
- Er verwendet einen Zuschlag für den ganzen Zyklus. Er teilt Zuschläge für persönliche Bedürfnisse, Ermüdung und Störungen nicht nach Elementen auf.
- Er schlägt keine Zuschlagstabellen nach.

Zeitstudie Stoppuhr misst die Elemente mit dem Rundenknopf, wendet pro Beobachtung einen Leistungsgrad an und liest den Zuschlag aus dem Studien-Setup. Der Ergebnisbildschirm zeigt die Standardzeit. Leistungsgrad, Zuschlag und Standardzeit gehören zu Zeitstudie Pro.

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/de/pfd-allowance-calculator/
