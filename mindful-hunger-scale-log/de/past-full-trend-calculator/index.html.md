# Übervoll-Trend berechnen im Hunger Sättigung Tagebuch

> Vergleiche Nachher-Check-ins mit Übervoll der letzten 14 Tage mit den 14 Tagen davor und sieh, ob der Trend seltener, ähnlich oder öfter lautet.

- Web: https://apps.schimpf.es/mindful-hunger-scale-log/de/past-full-trend-calculator/
- App: Mindful Hunger: Hungerskala, https://apps.schimpf.es/mindful-hunger-scale-log/de/index.md
## Wie der Trend berechnet wird

Die App nimmt deine Nachher-Check-ins der letzten 28 Tage und teilt sie in zwei Hälften: die früheren 14 Tage und die letzten 14 Tage. In jeder Hälfte berechnet sie den Anteil der Nachher-Check-ins mit Übervoll (Stufe 5).

Dann vergleicht sie die beiden Anteile:

- Neuer Anteil niedriger als früherer Anteil minus 10 Prozentpunkte: "seltener".
- Neuer Anteil höher als früherer Anteil plus 10 Prozentpunkte: "öfter".
- Alles andere: "ähnlich".

Hat eine der beiden Hälften keine Nachher-Check-ins, zeigt die App keinen Trend.

## Rechenbeispiel

Frühere 14 Tage: 10 Nachher-Check-ins, davon 3 Übervoll. Der Anteil beträgt 30 %.

Letzte 14 Tage: 8 Nachher-Check-ins, davon 1 Übervoll. Der Anteil beträgt 12,5 %.

Der Unterschied beträgt 17,5 Punkte. Der neue Anteil liegt unter 30 % minus 10 Punkte (20 %), also lautet der Trend "seltener".

Bei 2 von 8 in der neuen Hälfte (25 %) beträgt der Unterschied 5 Punkte. Das liegt innerhalb von 10 Punkten, also lautet der Trend "ähnlich".

## Was der Rechner weglässt

- Er nimmt Zahlen, die du eintippst. Die App liest sie aus deinen gespeicherten Einträgen und sortiert sie nach Datum.
- Er prüft nicht, ob du in den 28 Tagen mindestens 5 Check-ins hast.
- Er deckt nicht die anderen Muster der App ab, lange Pausen zwischen Mahlzeiten und Essen ohne Hunger. Der [Rechner für manchmal oder oft](../often-or-sometimes-hunger-pattern-calculator/) zeigt, wie diese formuliert werden.

Der Trend beschreibt, was du eingetragen hast. Ein vergessenes Nachher fehlt in seiner Hälfte, deshalb kann eine kleine Zahl von Einträgen das Ergebnis stark verschieben.

An interactive calculator is on the web page: https://apps.schimpf.es/mindful-hunger-scale-log/de/past-full-trend-calculator/
