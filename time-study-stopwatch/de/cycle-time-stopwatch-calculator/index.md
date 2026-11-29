# Zykluszeit messen: Rechner für Mittelwert und Streuung

> Zykluszeit messen: Zeiten aus der Zeitstudie eingeben und Mittelwert, schnellsten und langsamsten Zyklus und Standardabweichung berechnen.

- Web: https://apps.schimpf.es/time-study-stopwatch/de/cycle-time-stopwatch-calculator/
- App: Zeitstudie Stoppuhr, https://apps.schimpf.es/time-study-stopwatch/de/index.md
## So wird die Antwort berechnet

Gib pro Zyklus einen Stoppuhr-Messwert in Sekunden ein. Der Rechner liefert dieselben Grundwerte wie die App:

- Mittelwert: Summe aller Zykluszeiten geteilt durch die Zahl der Zyklen.
- Schnellster und langsamster Zyklus: der kleinste und der größte Messwert.
- Standardabweichung: die Stichprobenvariante, geteilt durch n - 1. Sie braucht mindestens 2 Zyklen.

Zyklen pro Stunde sind 3600 geteilt durch die mittlere Zykluszeit in Sekunden. Die Messwerte werden auf Millisekunden gerundet.

Eine kleine Standardabweichung neben dem Mittelwert heißt, dass die Zyklen einander gleichen. Eine große heißt, dass Arbeitsmethode, Mitarbeiter oder die Aufteilung in Ablaufabschnitte noch nicht stabil sind. Prüfe das, bevor du Leistungsgrad oder Zuschlag anwendest.

## Rechenbeispiel

Fünf Zyklen mit der Stoppuhr gemessen: 61, 63, 60, 64 und 62 s.

- Mittelwert: 310 / 5 = 62,00 s
- Schnellster Zyklus 60,00 s, langsamster 64,00 s
- Quadrierte Abstände vom Mittelwert: 1 + 1 + 4 + 4 + 0 = 10
- Standardabweichung: Wurzel aus 10 / 4 = 1,58 s
- Zyklen pro Stunde: 3600 / 62 = 58,06

Der langsamste Zyklus liegt 4 s über dem schnellsten, die Streuung beträgt etwa 2,5 % des Mittelwerts.

## Was der Rechner nicht abdeckt

- Er behandelt jeden Messwert als einen ganzen Zyklus. Er teilt einen Zyklus nicht in Arbeitselemente auf.
- Er wendet keinen Leistungsgrad und keinen PF&D-Zuschlag an, das Ergebnis ist also die beobachtete Zeit.
- Er markiert keine Ausreißer und prüft nicht, wie viele Zyklen du brauchst.

Zeitstudie Stoppuhr erfasst jedes Element eines Zyklus mit einem großen Rundenknopf, speichert mehrere Zyklen und zeigt Mittelwert, Minimum, Maximum und Standardabweichung pro Element. Der CSV-Export bringt die Messwerte in eine Tabellenkalkulation. Leistungsgrad, Zuschlag und Standardzeit gehören zu Zeitstudie Pro.

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/de/cycle-time-stopwatch-calculator/
