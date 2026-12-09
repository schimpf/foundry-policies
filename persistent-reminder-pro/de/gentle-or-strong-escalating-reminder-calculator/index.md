# Sanft oder Stark: Eskalierende Erinnerung berechnen

> Wird eine eskalierende Erinnerung laut, bevor deine Aufgabe fällig ist? Gib Intervall und Wartezeit ein und vergleiche Sanft und Stark.

- Web: https://apps.schimpf.es/persistent-reminder-pro/de/gentle-or-strong-escalating-reminder-calculator/
- App: Hartnäckige Erinnerung App, https://apps.schimpf.es/persistent-reminder-pro/de/index.md
Eine eskalierende Erinnerung verkürzt den Abstand zwischen den Alarmen und wird lauter, je länger du sie ignorierst. Sanft und Stark folgen derselben Idee in unterschiedlichem Tempo. Der Rechner zeigt, wann jede Stufe den lauten Alarm erreicht, damit du die Zeit mit der Wartezeit deiner Aufgabe vergleichen kannst.

## So wird gerechnet

Beide Stufen nutzen das Intervall als Basis-Abstand, dazu einen halben und einen Fünftel-Abstand. Kein Abstand ist kürzer als 60 Sekunden.

- Sanft: drei leise Alarme im Basis-Abstand, drei normale Alarme im halben Abstand, danach laute Alarme im Fünftel-Abstand.
- Stark: ein normaler Alarm im Basis-Abstand, zwei im halben Abstand, danach laute Alarme im Fünftel-Abstand.

Die laute Stufe beginnt, wenn die Abstände davor zusammengezählt sind. Bei Sanft sind das 3 x Basis + 3 x halber Abstand. Bei Stark sind es Basis + 2 x halber Abstand. Der Rechner vergleicht diese Zeit mit der Grenze, die du eingibst, und zählt die Alarme, die vor der Grenze ertönen.

## Rechenbeispiel

Eine Rechnung ist heute fällig und ein Anruf muss innerhalb von 30 Minuten erfolgen. Das Intervall beträgt 10 Minuten.

- Abstände bei Sanft: 10, 10, 10, 5, 5, 5 Minuten. Die laute Stufe beginnt bei Minute 45 (30 + 15). Drei Alarme ertönen vor Minute 30.
- Abstände bei Stark: 10, 5, 5 Minuten. Die laute Stufe beginnt bei Minute 20. Acht Alarme ertönen vor Minute 30.

Hier passt Stark besser, denn Sanft wird erst laut, wenn die 30 Minuten vorbei sind. Bei einer Aufgabe, die 90 Minuten warten kann, werden beide Stufen rechtzeitig laut, und Sanft bietet den leiseren Start.

## Was der Rechner nicht berücksichtigt

- Er geht davon aus, dass du jeden Alarm ignorierst. Erledigt, Schlummern oder Stopp beenden die Wiederholung in beiden Stufen.
- Er rechnet keine Ruhezeiten ein, die einen Alarm bis zum Ende des Fensters zurückhalten können.
- Er kann nicht erkennen, ob dein Handy den Alarm pünktlich zustellt. Die App hat dafür den Bereich Zuverlässigkeit für Berechtigungen, exakte Alarme und Akku-Einstellungen, und der Editor zeigt die Stufen jeder Erinnerung vor dem Speichern als Grafik.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/de/gentle-or-strong-escalating-reminder-calculator/
