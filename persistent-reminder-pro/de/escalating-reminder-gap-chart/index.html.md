# Hartnäckige Erinnerung: Abstände und Eskalation berechnen

> So verkürzt eine hartnäckige Erinnerung die Abstände: Diagramm für 5 bis 60 Minuten Intervall, Formel, Rechenbeispiel und Rechner.

- Web: https://apps.schimpf.es/persistent-reminder-pro/de/escalating-reminder-gap-chart/
- App: Hartnäckige Erinnerung App, https://apps.schimpf.es/persistent-reminder-pro/de/index.md
Eine eskalierende Erinnerung wiederholt sich, bis du reagierst. Je länger du wartest, desto kürzer werden die Abstände und desto stärker klingt der Alarm. Diese Seite zeigt die genauen Stufen der App, ein Diagramm für gängige Intervalle und einen Rechner, mit dem du dein Intervall vor dem Speichern prüfst.

## Die drei Eskalationsstufen

Jede Erinnerung hat ein Intervall, den Abstand zwischen zwei Alarmen. Die Eskalation legt fest, wie sich dieser Abstand ändert, solange du nicht reagierst.

- **Gleichmäßig**: Der Abstand bleibt gleich und jeder Alarm hat normale Stärke.
- **Sanft**: Beginnt mit leisen Alarmen, verkürzt den Abstand zweimal und endet laut.
- **Stark**: Erreicht kürzere Abstände und den lauten Alarm schon nach wenigen Wiederholungen.

Erledigt, Schlummern und Stopp beenden die Wiederholung in jeder Stufe. Eine erledigte Erinnerung meldet sich nicht mehr.

## Die Formel

Die App nimmt dein Intervall als Basis-Abstand und leitet daraus zwei kürzere Abstände ab:

- Halber Abstand: Basis geteilt durch 2
- Fünftel-Abstand: Basis geteilt durch 5
- Kein Abstand ist kürzer als 60 Sekunden, ein kurzes Intervall bleibt also bei 60 Sekunden.

Die Stufe hängt davon ab, wie viele Alarme für den aktuellen Termin schon gezeigt wurden.

| Bereits gezeigte Alarme | Gleichmäßig | Sanft | Stark |
|---|---|---|---|
| 0 | Basis, normal | Basis, leise | Basis, normal |
| 1 | Basis, normal | Basis, leise | halb, normal |
| 2 | Basis, normal | Basis, leise | halb, normal |
| 3 | Basis, normal | halb, normal | Fünftel, laut |
| 4 bis 5 | Basis, normal | halb, normal | Fünftel, laut |
| 6 und mehr | Basis, normal | Fünftel, laut | Fünftel, laut |

## Rechenbeispiel: 10 Minuten Intervall

Du stellst eine Erinnerung für Tabletten mit einem Intervall von 10 Minuten ein.

- Basis-Abstand: 10 Minuten (600 Sekunden)
- Halber Abstand: 5 Minuten (300 Sekunden)
- Fünftel-Abstand: 2 Minuten (120 Sekunden)

Bei Sanft kommen die ersten drei Alarme im Abstand von 10 Minuten und sind leise. Alarm 4 bis 6 kommen alle 5 Minuten in normaler Stärke. Ab dem siebten Alarm beträgt der Abstand 2 Minuten und der Alarm ist laut. Die laute Stufe beginnt 45 Minuten nach dem ersten Alarm (3 x 10 + 3 x 5).

Bei Stark beträgt der erste Abstand 10 Minuten, die nächsten beiden 5 Minuten, und ab dem vierten Alarm sind es 2 Minuten und laut. Die laute Stufe beginnt 20 Minuten nach dem ersten Alarm (10 + 5 + 5).

## Diagramm für gängige Intervalle

Die Zeit bis zur lautesten Stufe wird ab dem ersten Alarm gezählt.

| Intervall | Halber Abstand | Fünftel-Abstand | Laut nach (Sanft) | Laut nach (Stark) |
|---|---|---|---|---|
| 5 Min | 2,5 Min | 1 Min | 22,5 Min | 10 Min |
| 10 Min | 5 Min | 2 Min | 45 Min | 20 Min |
| 15 Min | 7,5 Min | 3 Min | 67,5 Min | 30 Min |
| 30 Min | 15 Min | 6 Min | 135 Min | 60 Min |
| 60 Min | 30 Min | 12 Min | 270 Min | 120 Min |

Die Stufe Sanft bei 10 Minuten sieht so aus, in Minuten zwischen den Alarmen: 10, 10, 10 (leise), 5, 5, 5 (normal), dann 2 (laut).

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/de/escalating-reminder-gap-chart/

## Die passende Stufe wählen

- Nimm Gleichmäßig für eine Aufgabe, bei der derselbe Hinweis alle paar Minuten reicht, etwa Blumen gießen.
- Nimm Sanft für Routinen, die du meist von selbst erledigst, damit die ersten Alarme leise bleiben.
- Nimm Stark für Aufgaben mit Frist, etwa eine Rechnung, die heute fällig ist, oder einen Rückruf.

## Ruhezeiten

Die Ruhezeiten sind auf 22:00 bis 07:00 Uhr voreingestellt und können über Mitternacht gehen. Ein Alarm, der in das Fenster fällt, wartet bis zum Ende des Fensters. Einzelne Erinnerungen können die Ruhezeiten übergehen, wenn du sie markierst.

## In der App einstellen

1. Öffne eine Erinnerung und stelle das Intervall ein.
2. Wähle Gleichmäßig, Sanft oder Stark. Der Editor zeigt die Stufen vor dem Speichern als Grafik.
3. Speichere. Die Wiederholung beginnt zur Erinnerungszeit und läuft, bis du Erledigt, Schlummern oder Stopp tippst.

Das Intervall kannst du auch eintippen. Siehe [Sätze für die Schnelleingabe einer hartnäckigen Erinnerung](../nag-reminder-quick-add-phrases/). Kommen Alarme auf deinem Handy zu spät, hilft [Erinnerung kommt nicht pünktlich auf Android](../persistent-reminder-not-going-off-android/).
