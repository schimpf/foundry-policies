# Spaced Repetition Rechner: Wiederholungsplan mit FSRS

> Sieh die Wiederholungstermine einer Karte oder Gedächtnispalast-Station mit FSRS und wie viele Wiederholungen bis zum Meistern nötig sind.

- Web: https://apps.schimpf.es/memory-palace-builder/de/spaced-repetition-schedule-calculator/
- App: Gedächtnispalast: Loci Methode, https://apps.schimpf.es/memory-palace-builder/de/index.md
## So wird das Ergebnis berechnet

Der Rechner lässt eine neue Karte durch FSRS-5 laufen, mit den Standardgewichten und 90 % Ziel-Behaltensrate. Das sind die Einstellungen von Memory Palace Builder. Du wählst die Bewertung, die du bei jeder Wiederholung gibst. Am Wiederholungstag wendet der Rechner die Bewertung an, nimmt die neue Stabilität und setzt die nächste Wiederholung so viele Tage später an, auf ganze Tage gerundet.

Eine Karte gilt als gemeistert, sobald ihre Stabilität 21 Tage erreicht. Nach dieser Regel zählt die App die gemeisterten Stationen auf der Karte zum Teilen.

"Tage zu spät" fügt jeder Wiederholung eine feste Verzögerung hinzu. Eine späte Wiederholung trifft auf eine niedrigere Abrufwahrscheinlichkeit, und das nächste Intervall wächst stärker. Es bedeutet aber auch mehr Zeit mit einem schwächeren Gedächtnis, deshalb bringen späte Wiederholungen keinen echten Gewinn.

## Rechenbeispiel

Du bewertest eine neue Station bei jeder Wiederholung mit Gut und wiederholst nie zu spät.

| Wiederholung | Tag | Stabilität danach | Nächste Wiederholung in |
|---|---|---|---|
| 1 | 0 | 3,17 Tage | 3 Tage |
| 2 | 3 | 10,7 Tage | 11 Tage |
| 3 | 14 | etwa 34,6 Tage | 35 Tage |

Nach der dritten Wiederholung liegt die Stabilität über 21 Tagen, die Station gilt also an Tag 14 als gemeistert. Drei Wiederholungen bringen sie von neu auf ein Intervall von 35 Tagen.

Bewertest du bei der ersten Wiederholung mit Schwer, ist das erste Intervall 1 Tag. Mit Leicht sind es 16 Tage.

## Was der Rechner weglässt

- Er nimmt an, dass du dich jedes Mal an die Karte erinnerst. Beim echten Üben schickt Nochmal die Station nach 10 Minuten zurück, und die Stabilität sinkt.
- Er verfolgt eine Karte. Dein Palast hat viele Stationen, jede mit eigenem Fälligkeitstermin. Der [Rechner für tägliche Wiederholungen](../memory-palace-daily-reviews-calculator/) addiert sie.
- Memory Palace Builder bewertet jede Station mit Nochmal, Schwer, Gut oder Leicht, zeigt das Intervall vor dem Tippen und führt das Wiederholungsprotokoll. Die Formeln stehen in [FSRS Spaced Repetition erklärt](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/de/spaced-repetition-schedule-calculator/
