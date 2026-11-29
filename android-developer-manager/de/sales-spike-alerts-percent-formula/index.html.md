# Verkaufsalarm: Prozent über dem 7-Tage-Schnitt

> So berechnet die App einen Verkaufsalarm für Installationen und Umsatz gegen den 7-Tage-Schnitt, mit Beispiel, Standardwerten und Rechner.

- Web: https://apps.schimpf.es/android-developer-manager/de/sales-spike-alerts-percent-formula/
- App: Dev: Play Console Statistiken, https://apps.schimpf.es/android-developer-manager/de/index.md
## Was ein Verkaufsalarm prüft

Ein Verkaufsalarm meldet dir, wenn Installationen oder Nettoumsatz einer App deutlich über dem Normalwert liegen. Normal heißt hier der Durchschnitt der 7 Tage davor. Developer Manager führt diese Prüfung nach jedem Abgleich aus, getrennt für Installationen und Nettoumsatz, für jede App.

Für die Verkaufsübersicht eines Entwicklers ist das nützlich, weil ein Ausschlag oft das erste Zeichen für eine Erwähnung, eine Funktion oder eine Änderung im Store ist, und du noch am selben Tag reagieren kannst.

## Die Formel

Für den neuesten Berichtstag:

1. Nimm die 7 Tage davor.
2. Addiere ihre Werte und teile durch 7. Tage ohne Daten zählen als 0.
3. Ausschlag in Prozent = (heute minus Durchschnitt) geteilt durch Durchschnitt mal 100, gerundet auf ganze Prozent.
4. Der Alarm löst aus, wenn der Ausschlag mindestens deinem Schwellenwert entspricht.

Zwei Regeln schützen vor Fehlalarmen:

- Mindestens 3 der 7 früheren Tage müssen Daten haben. Bei weniger Verlauf urteilt die App nicht.
- Ist der Durchschnitt 0, gibt es keine Vergleichsbasis und kein Alarm löst aus.

Der Umsatz wird als Nettoumsatz (nach Steuer und Gebühr) verglichen, Erstattungen und Servicegebühr stecken also schon in den Zahlen. Die Rechnung dazu steht unter [Nettoumsatz nach Play-Gebühren](../app-revenue-tracker-net-revenue/).

## Rechenbeispiel

Installationen einer App an den 7 Tagen vor dem neuesten Berichtstag:

| Tag | Installationen |
|---|---|
| 1 | 20 |
| 2 | 24 |
| 3 | 18 |
| 4 | 22 |
| 5 | 26 |
| 6 | 20 |
| 7 | 22 |

Die Summe ist 152, der Durchschnitt also 152 / 7 = 21,7. Der neueste Tag hat 40 Installationen.

Ausschlag in Prozent = (40 - 21,7) / 21,7 x 100 = 84 Prozent.

Beim Standard-Schwellenwert von 50 Prozent löst das aus. Bei einem Schwellenwert von 100 Prozent nicht.

## Selbst ausprobieren

An interactive calculator is on the web page: https://apps.schimpf.es/android-developer-manager/de/sales-spike-alerts-percent-formula/

Lass einen Tag leer, wenn der Bericht dafür keine Zeile hat.

## Einstellungen

| Einstellung | Standard | Bereich |
|---|---|---|
| Schwellenwert | 50 Prozent | 10 bis 500 Prozent |
| Sperrzeit | 12 Stunden | 1 bis 72 Stunden |
| Verkaufsalarm | an | an oder aus |

Ein niedriger Schwellenwert passt zu einer App mit gleichmäßigen Tageszahlen. Eine App mit 2 Installationen an den meisten Tagen springt bei 4 Installationen um 100 Prozent, deshalb halten bei ihr höhere Schwellenwerte die Alarme brauchbar.

## Sperrzeit

Ein Alarm löst einmal pro Berichtsdatum aus. Danach wartet derselbe Alarmtyp für dieselbe App, bis die Sperrzeit vorbei ist und ein neuerer Berichtstag vorliegt. Eine erneute Prüfung derselben Daten sendet nie eine zweite Meldung.

## Alarme kommen gebündelt

Alarme eines Abgleichs kommen als eine Zusammenfassung statt als eine Meldung pro App. Du kannst auch eine Zusammenfassung wählen, eine Benachrichtigung pro Stunde oder pro Tag zu einer Uhrzeit deiner Wahl. Auf dem Sperrbildschirm blenden Benachrichtigungen Beträge aus.

## Schwellenwert wählen

Sieh dir die Tageszahlen deiner meistgenutzten App über einen normalen Monat an. Schwanken die Installationen zwischen 40 und 60 um einen Schnitt von 50, ist ein Tag mit 75 genau 50 Prozent über dem Schnitt und schon ein starker Tag, der Standard passt also. Liegt eine App bei 5 Installationen am Tag, sind 8 Installationen 60 Prozent über dem Schnitt, also nur drei zusätzliche Installationen. Erhöhe den Schwellenwert für kleine Apps, zum Beispiel auf 150 oder 200 Prozent, und behalte den Standard für Apps mit gleichmäßigem Volumen.

Ausschläge bei Installationen und Umsatz nutzen denselben Schwellenwert, werden aber nach ihrem eigenen Verlauf beurteilt. Ein Tag mit vielen Installationen und normalem Umsatz löst nur bei den Installationen aus.

## Zeitpunkt der Berichte

Google aktualisiert die Berichte etwa einmal am Tag, und die App gleicht stündlich ab. Der neueste Tag kann beim ersten Erscheinen unvollständig sein, ein Verkaufsalarm zeigt also den Bericht so, wie Google ihn zu dem Zeitpunkt veröffentlicht hat.

## Alarm bei Absturzrate und ANR Rate

Der Verkaufsalarm deckt Installationen und Umsatz ab. Die Stabilität hat eigene Alarme. Die Schwellenwerte findest du unter [Grenzwerte für Absturzrate und ANR Rate bei Google Play](../crash-and-anr-rate-alerts-play-limits/).

## Den Alarm aufs Smartphone holen

Developer Manager ist eine App für Play Console Statistiken mit Umsatzübersicht, Installationsübersicht und Verkaufsalarm für alle deine Apps an einem Ort. Stell Prozentwert und Sperrzeit in den Einstellungen ein, und die App führt die Prüfungen nach jedem Abgleich aus.
