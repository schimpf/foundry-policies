# Verspätung dokumentieren: Minuten bei der Abholung zählen

> Verspätung dokumentieren im Umgangsprotokoll: die Regel für Minuten, Beispiele und ein Rechner für erwartete und tatsächliche Zeit.

- Web: https://apps.schimpf.es/co-parent-exchange-log/de/late-pickup-log-minutes-late/
- App: Exchange Log: Umgangsprotokoll, https://apps.schimpf.es/co-parent-exchange-log/de/index.md
## Die Regel für Minuten Verspätung

Ein Verspätungsprotokoll braucht eine Zahl, die jeder nachrechnen kann: die vollen Minuten zwischen der vereinbarten Zeit und der Zeit, zu der die Übergabe stattfand.

Exchange Log nutzt diese Regel:

- Minuten Verspätung = volle Minuten von der erwarteten Zeit bis zur Übergabezeit, abgerundet.
- Der Wert geht nie unter 0. Ein früheres Eintreffen zählt als 0.
- Eine Übergabe gilt als verspätet, wenn sie mindestens 1 volle Minute nach der erwarteten Zeit liegt.
- Sekunden fallen weg. Von 17:30 bis 17:42:50 sind es 12 Minuten.
- Ein Ausfall (der andere Elternteil erscheint nicht) bleibt ein Ausfall, was die Zeiten auch sagen.

Beide Zeiten liegen am selben lokalen Datum, weil die erwartete Zeit als Uhrzeit am Tag der Übergabe festgelegt wird.

## Rechenbeispiele

| Erwartet | Übergabe | Rechnung | Ergebnis |
| --- | --- | --- | --- |
| 17:30 | 17:42 | 12 Minuten | Verspätet, 12 Minuten |
| 09:00 | 09:00 | 0 Minuten | Pünktlich |
| 09:00 | 09:00 und 59 Sekunden | 0 volle Minuten | Pünktlich |
| 18:00 | 17:50 | Vor der erwarteten Zeit | Pünktlich, 0 Minuten |
| 08:15 | 09:40 | 85 Minuten | Verspätet, 85 Minuten |

Die zweite und die dritte Zeile zeigen, warum die Regel abrundet. Eine Übergabe 59 Sekunden nach der vereinbarten Zeit wird nicht als verspätete Minute erfasst.

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/de/late-pickup-log-minutes-late/

## Was du in den Eintrag schreibst

Ein Eintrag zu einer Verspätung im Übergabeprotokoll sollte vier Fakten enthalten: die erwartete Zeit, die tatsächliche Zeit, die Minuten Verspätung und den Ort. Ergänze eine Zeile dazu, was passiert ist, zum Beispiel ob du gewartet hast und ob du den anderen Elternteil erreicht hast.

Beispiel:

> Abgabe, 13.03.2026, erwartet 08:15, tatsächlich 09:40, 85 Minuten verspätet. Am Schuleingang ab 08:10 gewartet. Um 08:35 einmal angerufen, keine Antwort.

Halte den Anruf und das Warten als Fakten fest. Lass Vermutungen darüber weg, warum es dazu kam.

## Ausfälle

Wenn der andere Elternteil gar nicht kommt, markiere die Übergabe als nicht erschienen und lass die Minuten leer. Schreib auf, wann du angekommen bist, wie lange du gewartet hast und wann du gegangen bist. Ein Ausfall wird im Export getrennt von Verspätungen gezählt.

## Verspätungen später finden

In Exchange Log kannst du die Liste auf verspätete Übergaben filtern. Der PDF-Bericht listet jeden Eintrag und zählt Verspätungen und Ausfälle. Die CSV hat die Spalten expected_at, status und minutes_late, sodass du in einer Tabellenkalkulation sortieren und zählen kannst. Stornierte Einträge werden getrennt gezählt und nie als verspätet oder als Ausfall.

[Umgangsprotokoll: was du bei jeder Übergabe einträgst](../custody-log-what-to-write/) behandelt die übrigen Felder eines Eintrags.
