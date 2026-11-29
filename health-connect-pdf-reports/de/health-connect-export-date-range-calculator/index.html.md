# Health Connect Export: Zeitraum und 30-Tage-Grenze prüfen

> Prüfe, welchen Zeitraum ein Health Connect PDF Export abdeckt und ob er die Verlaufsberechtigung braucht. Für 7, 30, 90 Tage oder eigene Daten.

- Web: https://apps.schimpf.es/health-connect-pdf-reports/de/health-connect-export-date-range-calculator/
- App: BP: Blutdruck PDF Bericht, https://apps.schimpf.es/health-connect-pdf-reports/de/index.md
## So wird der Zeitraum berechnet

Health Connect lässt eine App standardmäßig die letzten 30 Tage an Daten lesen. Ältere Einträge brauchen die zusätzliche Verlaufsberechtigung, die du einmal in Android erteilst.

Der Rechner folgt denselben Regeln wie die App Health Connect PDF Reports:

- Die Voreinstellungen (7, 30 und 90 Tage) enden gestern, damit der Bericht nur vollständige Tage enthält.
- Der Beginn ist das Enddatum minus die Anzahl der Tage, plus eins.
- Ein Zeitraum braucht die Verlaufsberechtigung, wenn sein Beginn vor „heute minus 30 Tage“ liegt.
- Ein eigener Zeitraum nutzt die Daten, die du wählst. Das Ende darf nicht vor dem Beginn liegen.

## Rechenbeispiel

Heute ist der 29. November 2026.

| Zeitraum | Von | Bis | Tage | Verlaufsberechtigung |
|---|---|---|---|---|
| 7 Tage | 22. Nov. | 28. Nov. | 7 | Nein |
| 30 Tage | 30. Okt. | 28. Nov. | 30 | Nein |
| 90 Tage | 31. Aug. | 28. Nov. | 90 | Ja |

Die Grenze liegt 30 Tage vor heute, also am 30. Oktober. Die Voreinstellung mit 30 Tagen beginnt am 30. Oktober, genau auf der Grenze, und funktioniert deshalb ohne die zusätzliche Berechtigung. Die Voreinstellung mit 90 Tagen beginnt am 31. August und braucht sie.

Ein eigener Zeitraum vom 15. Oktober bis zum 28. November beginnt ebenfalls vor dem 30. Oktober und braucht die Berechtigung deshalb auch.

## Was der Rechner nicht abdeckt

Der Rechner prüft nur Daten. Die App fragt nach der Verlaufsberechtigung, wenn du einen Zeitraum wählst, der sie braucht, und sie erstellt das PDF auf deinem Handy. Außerdem:

- liest sie Puls, Blutdruck und Schlaf aus Health Connect für die gewählten Tage
- zeigt sie eine Vorschau der Seiten, bevor du teilst oder druckst
- fügt sie einen Ruhepuls Verlauf hinzu, wenn der Zeitraum 14 Tage oder mehr hat
- führt sie doppelte Einträge zusammen, wenn zwei Apps denselben Wert geschrieben haben

Einträge gibt es nur für die Tage, an denen eine App sie in Health Connect geschrieben hat. Ein langer Zeitraum erzeugt keine Daten, die nie aufgezeichnet wurden.

An interactive calculator is on the web page: https://apps.schimpf.es/health-connect-pdf-reports/de/health-connect-export-date-range-calculator/
