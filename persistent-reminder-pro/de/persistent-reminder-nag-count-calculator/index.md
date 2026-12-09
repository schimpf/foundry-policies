# Hartnäckige Erinnerung: Wie oft meldet sie sich? Rechner

> Wie oft meldet sich eine hartnäckige Erinnerung in der ersten Stunde oder einem anderen Zeitraum? Rechner für Gleichmäßig, Sanft und Stark.

- Web: https://apps.schimpf.es/persistent-reminder-pro/de/persistent-reminder-nag-count-calculator/
- App: Hartnäckige Erinnerung App, https://apps.schimpf.es/persistent-reminder-pro/de/index.md
Eine hartnäckige Erinnerung wiederholt sich, bis du Erledigt, Schlummern oder Stopp tippst. Wie oft sie sich wiederholt, hängt vom Intervall und von der Eskalation ab. Der Rechner zählt die Alarme, die vor einem Zeitpunkt ertönen, den du wählst, zum Beispiel in den ersten 60 Minuten.

## So wird gezählt

Der erste Alarm ertönt bei Minute 0. Nach jedem Alarm wartet die App einen Abstand und löst den nächsten aus. Der Abstand kommt vom Intervall (dem Basis-Abstand):

- Gleichmäßig: Jeder Abstand entspricht dem Basis-Abstand.
- Sanft: Basis-Abstand für Alarm 1 bis 3, halber Basis-Abstand für Alarm 4 bis 6, ein Fünftel des Basis-Abstands ab Alarm 7.
- Stark: Basis-Abstand nach Alarm 1, halber Basis-Abstand nach Alarm 2 und 3, ein Fünftel des Basis-Abstands ab Alarm 4.
- Kein Abstand ist kürzer als 60 Sekunden.

Der Rechner addiert die Abstände, bis er die eingegebene Zeit überschreitet. Jeder Alarm, der vor dieser Zeit beginnt, zählt. Alarme im Fünftel-Abstand sind die lauten.

## Rechenbeispiel

Du stellst für eine Medikamenten-Erinnerung ein Intervall von 10 Minuten ein und ignorierst sie 60 Minuten lang.

| Stufe | Alarme vor Minute 60 | Laute Alarme |
|---|---|---|
| Gleichmäßig | 6 | 0 |
| Sanft | 14 | 8 |
| Stark | 23 | 20 |

Sanft ertönt bei den Minuten 0, 10, 20, 30, 35, 40, 45, 47, 49 und so weiter bis 59. Die ersten sechs sind leise oder normal, die übrigen acht sind laut. Stark ertönt bei 0, 10 und 15, danach alle 2 Minuten von Minute 20 bis 58.

## Was der Rechner nicht berücksichtigt

- Er geht davon aus, dass du jeden Alarm ignorierst. Erledigt, Schlummern oder Stopp beenden die Wiederholung in der App.
- Er ignoriert Ruhezeiten. Ein Alarm, der in das Fenster fällt, wartet bis zum Ende des Fensters. Diesen Fall zeigt der [Ruhezeiten-Rechner](../quiet-hours-persistent-reminder-calculator/).
- Er weiß nicht, ob dein Handy einen Alarm verzögert. Der Bereich Zuverlässigkeit der App prüft die Benachrichtigungsberechtigung, exakte Alarme, Akku-Optimierung und den Benachrichtigungskanal, und das Protokoll verpasster Alarme nennt den Grund, wenn ein Alarm zu spät kommt.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/de/persistent-reminder-nag-count-calculator/
