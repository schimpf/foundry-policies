# Ruhezeiten-Rechner für ADHS Erinnerungen

> Fällt deine ADHS Erinnerung in die Ruhezeiten, und wohin rückt sie? Funktioniert auch über Mitternacht, etwa von 22:00 bis 07:00 Uhr.

- Web: https://apps.schimpf.es/no-streak-adhd-task-restart/de/reminder-quiet-hours-calculator/
- App: No-Streak: ADHS-Routinen, https://apps.schimpf.es/no-streak-adhd-task-restart/de/index.md
## So wird die Antwort berechnet

Ruhezeiten sind ein Zeitfenster am Tag ohne Erinnerungen. Du legst einen Beginn und ein Ende fest. Die App prüft jede Erinnerungszeit gegen dieses Fenster.

- Sind Beginn und Ende gleich, sind die Ruhezeiten aus.
- Liegt der Beginn vor dem Ende (zum Beispiel 13:00 bis 15:00 Uhr), liegt eine Erinnerung im Fenster, wenn sie zum Beginn oder danach und vor dem Ende liegt.
- Liegt der Beginn nach dem Ende (zum Beispiel 22:00 bis 07:00 Uhr), geht das Fenster über Mitternacht. Eine Erinnerung liegt im Fenster, wenn sie zum Beginn oder danach liegt, oder vor dem Ende.

Eine Erinnerung genau zur Endzeit liegt außerhalb des Fensters und wird nicht verschoben.

Eine Erinnerung im Fenster rückt auf das Ende des Fensters. Liegt sie vor dem Ende (nach Mitternacht), ist das derselbe Tag. Liegt sie zum Beginn oder danach, ist das Ende am nächsten Tag.

## Rechenbeispiel

Die Ruhezeiten sind 22:00 bis 07:00 Uhr, der Standard der App.

| Erinnerung | Im Fenster? | Ergebnis |
|---|---|---|
| 21:59 | Nein | 21:59 |
| 23:30 | Ja | 07:00 am nächsten Tag |
| 03:00 | Ja | 07:00 am selben Tag |
| 07:00 | Nein | 07:00 |

Eine Routine mit der Erinnerungszeit 23:30 Uhr verzögert sich um 7 Stunden 30 Minuten. Eine Erinnerungszeit außerhalb des Fensters, etwa 21:59 Uhr, vermeidet die Verzögerung.

## Was der Rechner weglässt

- Die App wendet diese Prüfung auf jede Erinnerung an, auch auf die, die nach Neu starten zurückkommt. Ein Neustart, der auf 23:00 Uhr fällt, rückt auf 07:00 Uhr am nächsten Tag.
- Die Neustartzeit selbst (in 1 Stunde, in 2 Stunden, heute Abend oder morgen) wird zuerst berechnet. Siehe den Rechner für die Neustartzeit.
- Das Fenster stellst du einmal in den Einstellungen ein, und es gilt für alle Routinen.
- Die App schickt später keine Überfällig-Hinweise als Ausgleich für eine verzögerte Erinnerung, weil es keinen Zustand „überfällig" gibt.

An interactive calculator is on the web page: https://apps.schimpf.es/no-streak-adhd-task-restart/de/reminder-quiet-hours-calculator/
