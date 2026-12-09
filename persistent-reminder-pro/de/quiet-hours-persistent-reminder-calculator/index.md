# Ruhezeiten und hartnäckige Erinnerung: Rechner

> Wann meldet sich eine hartnäckige Erinnerung, wenn Ruhezeiten sie überdecken? Der Rechner zeigt, welche Alarme bis zum Ende des Fensters warten.

- Web: https://apps.schimpf.es/persistent-reminder-pro/de/quiet-hours-persistent-reminder-calculator/
- App: Hartnäckige Erinnerung App, https://apps.schimpf.es/persistent-reminder-pro/de/index.md
Ruhezeiten unterdrücken Alarme in einem nächtlichen Zeitfenster. Eine hartnäckige Erinnerung, die in das Fenster fällt, wartet und ertönt wieder, wenn das Fenster endet. Der Rechner zeigt, wann das passiert, abhängig von Erinnerungszeit, Intervall und Eskalation.

## So wird gerechnet

Die Regeln entsprechen der App:

- Das Fenster läuft von der Startzeit bis zur Endzeit, die Endzeit selbst gehört nicht mehr dazu. Es kann über Mitternacht gehen, etwa von 22:00 bis 07:00.
- Sind Start und Ende gleich oder sind die Ruhezeiten aus, wird nichts zurückgehalten.
- Ein Alarm, der im Fenster ertönen würde, rückt an das Ende des Fensters.
- Nach diesem Alarm kommt der nächste Abstand aus der Eskalationsleiter. Die Zählung läuft weiter, eine Erinnerung mit Sanft beginnt also nicht von vorn.
- Eine Erinnerung mit der Markierung für Ruhezeiten übergehen ignoriert das Fenster.

## Rechenbeispiel

Die Ruhezeiten sind 22:00 bis 07:00. Eine Erinnerung mit Sanft und 10 Minuten Intervall ist auf 21:50 gestellt.

| Alarm | Uhrzeit |
|---|---|
| 1 | 21:50 |
| 2 | 07:00 (nächster Tag, ab 22:00 zurückgehalten) |
| 3 | 07:10 |
| 4 | 07:20 |
| 5 | 07:25 |
| 6 | 07:30 |

Alarm 1 ertönt pünktlich. Der nächste wäre um 22:00 fällig, also im Fenster, und wartet deshalb 9 Stunden. Die Abstände danach folgen der Leiter von Sanft: 10, 10, dann 5 Minuten.

Eine Erinnerung um 23:30 mit demselben Fenster ertönt zum ersten Mal um 07:00, 7 Std 30 Min nach der eingestellten Zeit.

## Was der Rechner nicht berücksichtigt

- Er geht davon aus, dass du jeden Alarm ignorierst. Erledigt, Schlummern oder Stopp beenden die Wiederholung.
- Er rechnet mit einer Zeitzone und berücksichtigt keine Umstellung auf Sommer- oder Winterzeit. Die App speichert die Zeitzone jeder Erinnerung und bleibt auch bei der Zeitumstellung korrekt.
- Er kann nicht erkennen, ob dein Handy den Alarm verzögert. In der App markierst du nur ausgewählte Erinnerungen, die die Ruhezeiten übergehen, und ein verpasster Alarm wird mit Grund protokolliert.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/de/quiet-hours-persistent-reminder-calculator/
