# Wiederkehrende Zeitblöcke berechnen: Termine und Stunden

> Zähle, wie oft ein wiederkehrender Zeitblock zwischen zwei Daten vorkommt und wie viele Stunden er braucht. Täglich oder an eigenen Tagen.

- Web: https://apps.schimpf.es/time-blocking/de/repeating-time-block-hours-calculator/
- App: Tagesplaner Zeitblöcke, https://apps.schimpf.es/time-blocking/de/index.md
## So wird die Antwort berechnet

Ein wiederkehrender Block im Tagesplaner Time Blocking hat eine Menge von Wochentagen, einen ersten Tag und optional einen letzten Tag. Ein Datum bekommt den Block, wenn alle drei Regeln zutreffen:

- Das Datum liegt nicht vor dem ersten Tag.
- Das Datum liegt nicht nach dem letzten Tag.
- Der Wochentag des Datums gehört zu den gewählten Wochentagen.

Der Rechner geht jedes Datum vom ersten bis zum letzten Tag durch und zählt die passenden. Die Gesamtzeit ist diese Anzahl mal die Blocklänge. Der Wochendurchschnitt ist die Gesamtzeit geteilt durch die Zahl der Tage, mal 7.

Die App bietet Daily (alle sieben Wochentage), Weekdays (Montag bis Freitag) und Custom weekdays. Hake hier dieselben Felder an, um sie nachzubilden.

## Rechenbeispiel

Ein E-Mail-Block von 45 Minuten wiederholt sich von Montag bis Freitag vom 1. Dezember 2026 bis zum 31. Dezember 2026. Der Dezember hat 31 Tage, und der 1. Dezember ist ein Dienstag.

| Woche | Wochentage im Zeitraum | Anzahl |
|---|---|---|
| 1. bis 4. Dez. | Di bis Fr | 4 |
| 7. bis 11. Dez. | Mo bis Fr | 5 |
| 14. bis 18. Dez. | Mo bis Fr | 5 |
| 21. bis 25. Dez. | Mo bis Fr | 5 |
| 28. bis 31. Dez. | Mo bis Do | 4 |

Das sind 23 Mal. 23 x 45 Minuten sind 1.035 Minuten, also 17 Std. 15 Min. Auf 31 Tage verteilt liegt der Durchschnitt bei 234 Minuten (3 Std. 54 Min.) pro Woche.

Das Ergebnis lautet: "Dieser Block kommt 23 Mal vor und dauert in 31 Tagen insgesamt 17 Std. 15 Min."

## Was der Rechner nicht kann

- Feiertage und freie Tage. Der Rechner zählt jedes passende Datum, auch den 25. Dezember. In der App überspringst du einen Tag, indem du einen einzelnen Termin löschst, und der Rest der Serie bleibt.
- Geänderte Termine. Wenn du in der App einen Termin bearbeitest, verschiebst oder in der Länge änderst, wird er zu einem einmaligen Block und verlässt die Serie.
- Serien ohne Ende. Die App lässt eine Serie ohne Enddatum laufen. Hier brauchst du einen letzten Tag, höchstens 10 Jahre nach dem ersten.
- Den Plan selbst. Die App zeigt jeden Termin auf der 24-Stunden-Zeitleiste neben deinen anderen Blöcken, in einer von 12 Farben, und addiert die Tagessumme in der Tagesliste.
- Vorlagen. Du kannst einen Block mit Name, Länge und Farbe als Vorlage speichern und ihn zu jedem Tag hinzufügen, ohne ihn neu zu tippen.

An interactive calculator is on the web page: https://apps.schimpf.es/time-blocking/de/repeating-time-block-hours-calculator/
