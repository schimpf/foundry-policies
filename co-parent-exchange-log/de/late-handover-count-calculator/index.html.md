# Verspätungen zählen: Rechner für Übergaben und Minuten

> Gib die Zeiten aus deinem Umgangsprotokoll ein und zähle Verspätungen, pünktliche Übergaben, Ausfälle, stornierte Einträge und Minuten.

- Web: https://apps.schimpf.es/co-parent-exchange-log/de/late-handover-count-calculator/
- App: Exchange Log: Umgangsprotokoll, https://apps.schimpf.es/co-parent-exchange-log/de/index.md
## So wird gezählt

Gib eine Übergabe pro Zeile ein: die erwartete Zeit, die Zeit der Übergabe und, wenn es zutrifft, das Wort noshow oder void. Jede Zeile wird so gelesen, wie das Umgangsprotokoll von Exchange Log einen Eintrag liest.

- Minuten Verspätung sind die vollen Minuten von der erwarteten Zeit bis zur Übergabe, abgerundet. Sekunden fallen weg.
- Minuten gehen nie unter 0. Eine frühere Übergabe zählt als pünktlich.
- Eine Übergabe ist verspätet, wenn sie mindestens 1 volle Minute nach der erwarteten Zeit liegt.
- Ein nicht erschienener Elternteil (noshow) bleibt ein Ausfall. Seine Minuten fließen nicht in die Summe ein.
- Ein stornierter Eintrag (void) wird getrennt gezählt. Er ist nie verspätet und nie ein Ausfall.
- Beide Zeiten liegen am selben Tag. Eine Übergabe über Mitternacht hinaus wird nicht unterstützt.

Die Summe und der Durchschnitt zählen nur verspätete Übergaben.

## Rechenbeispiel

Die vorausgefüllten Zeilen sind sechs Übergaben aus dem März.

| Erwartet | Übergabe | Markierung | Gezählt als |
| --- | --- | --- | --- |
| 17:30 | 17:42 | | Verspätet, 12 Minuten |
| 09:00 | 09:00:59 | | Pünktlich (59 Sekunden fallen weg) |
| 08:15 | 09:40 | | Verspätet, 85 Minuten |
| 17:30 | 18:15 | noshow | Ausfall |
| 09:00 | 09:20 | void | Storniert, nicht gezählt |
| 17:30 | 17:25 | | Pünktlich (früher) |

Fünf Einträge zählen. Zwei sind verspätet, mit 12 + 85 = 97 Minuten insgesamt, einem Durchschnitt von 48,5 und einem Maximum von 85. Ein Eintrag ist ein Ausfall und einer ist storniert.

## Was der Rechner auslässt

Der Rechner liest nur Zeiten, die du eintippst. In der App ist jede verspätete Übergabe ein Eintrag im Übergabeprotokoll mit Datum, Ort, Kindern, Zustand und einer Notiz zu dem, was passiert ist. Bearbeitungen eines Eintrags bleiben als Fassungen erhalten, und die ursprüngliche Zeit bleibt gesperrt.

Der PDF-Bericht zählt Verspätungen, Ausfälle und stornierte Einträge für den Zeitraum, den du wählst. Die CSV hat die Spalten expected_at, status und minutes_late für eine Tabellenkalkulation.

[Verspätung dokumentieren: Minuten richtig zählen](../late-pickup-log-minutes-late/) erklärt die Regel für eine einzelne Übergabe.

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/de/late-handover-count-calculator/
