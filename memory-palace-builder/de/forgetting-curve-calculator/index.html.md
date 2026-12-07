# Vergessenskurve Rechner für FSRS Spaced Repetition

> Gib Stabilität und Tage seit der letzten Wiederholung ein. Du siehst, wie viel du noch weißt und wann es in FSRS auf 90, 80 und 50 % fällt.

- Web: https://apps.schimpf.es/memory-palace-builder/de/forgetting-curve-calculator/
- App: Gedächtnispalast: Loci Methode, https://apps.schimpf.es/memory-palace-builder/de/index.md
## So wird das Ergebnis berechnet

FSRS-5 beschreibt das Vergessen mit einer Formel. Nach t Tagen gilt für eine Karte mit der Stabilität S diese Abrufwahrscheinlichkeit:

R = (1 + 19/81 × t / S) ^ -0,5

Die Stabilität ist die Zahl der Tage, in denen R von 100 % auf 90 % sinkt. Eine Karte mit S = 10 Tagen liegt nach 10 Tagen bei 90 %, egal wie schwer sie ist. Memory Palace Builder nutzt diese Kurve für jede Station, mit 90 % als Ziel für die nächste Wiederholung.

Um den Tag zu finden, an dem R ein Ziel r erreicht, löst der Rechner dieselbe Formel nach t auf:

t = S / (19/81) × (r ^ -2 - 1)

Die Kurve fällt zuerst steil und verläuft später flach. Direkt nach einer Wiederholung sinkt die Abrufwahrscheinlichkeit am schnellsten, und die letzten Prozentpunkte dauern am längsten.

## Rechenbeispiel

Eine Station hat S = 10,7 Tage (die Stabilität nach der zweiten Wiederholung mit Gut im [Wiederholungsplan-Rechner](../spaced-repetition-schedule-calculator/)). Du siehst sie 11 Tage nach der letzten Wiederholung an.

- R = (1 + 19/81 × 11 / 10,7) ^ -0,5 = 0,898, also etwa 89,8 %.
- R erreicht 90 % nach 10,7 Tagen.
- R erreicht 80 % nach etwa 25,7 Tagen.
- R erreicht 50 % nach etwa 137 Tagen.

Eine Wiederholung an Tag 11 liegt knapp hinter dem 90-Prozent-Punkt, deshalb fragt die App dann danach.

## Was der Rechner weglässt

- Du musst die Stabilität kennen. Memory Palace Builder speichert sie für jede Station und aktualisiert sie nach jeder Bewertung, du gibst sie also nie ein.
- Die Kurve ist ein Modell für das durchschnittliche Gedächtnis. Eine einzelne Station kann früher oder später vergessen werden, als sie vorhersagt.
- Die App macht aus der Kurve für jede Station einen Fälligkeitstermin, fasst fällige Stationen in der Reihenfolge deiner Route zu einer Übungsrunde zusammen und erinnert dich einmal am Tag, wenn etwas fällig ist. Alle Formeln stehen in [FSRS Spaced Repetition erklärt](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/de/forgetting-curve-calculator/
