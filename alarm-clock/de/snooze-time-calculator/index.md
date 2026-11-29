# Schlummer-Rechner für Schwerschläfer

> Berechne, was Schlummern kostet und wann der letzte Wecker klingelt. Rechner, Beispiel und eine Weck-Aufgabe gegen Schlummern bei Schwerschläfern.

- Web: https://apps.schimpf.es/alarm-clock/de/snooze-time-calculator/
- App: Wecker für Schwerschläfer, https://apps.schimpf.es/alarm-clock/de/index.md
Jedes Antippen von Schlummern schiebt dein Aufstehen nach hinten. Diese Seite zeigt die Formel, ein Rechenbeispiel und einen kleinen Rechner, damit du siehst, was deine Schlummer-Gewohnheit kostet. Sie erklärt auch, wie ein Wecker für Schwerschläfer das Schlummern begrenzen kann.

## Die Formel

Die zusätzliche Zeit, die du verlierst, folgt dieser Formel:

**Gesamtverzögerung = Schlummer-Intervall × Anzahl Schlummern**

Der letzte Wecker klingelt um:

**Letztes Klingeln = Weckzeit + Gesamtverzögerung**

Ein paar Hinweise, wie das in der Praxis aussieht:

- Das Intervall wird ab dem Moment gezählt, in dem du auf Schlummern tippst.
- Lässt du den Wecker eine Weile klingeln, bevor du tippst, ist die echte Verzögerung etwas länger als die Formel sagt.
- Die Formel liefert die Mindestverzögerung. Sie stimmt genau, wenn du sofort auf Schlummern tippst.

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/de/snooze-time-calculator/

## Rechenbeispiel

Du stellst einen Wecker auf 6:30 Uhr mit 5 Minuten Schlummer-Intervall und tippst 3-mal auf Schlummern.

1. Gesamtverzögerung = 5 Min. × 3 = 15 Min.
2. Letztes Klingeln = 6:30 Uhr + 15 Min. = 6:45 Uhr.
3. Du stehst frühestens um 6:45 Uhr auf.

Derselbe Wecker mit 10 Minuten Intervall und 4-mal Schlummern:

1. Gesamtverzögerung = 10 Min. × 4 = 40 Min.
2. Letztes Klingeln = 6:30 Uhr + 40 Min. = 7:10 Uhr.

Die Verzögerung für ein paar gängige Einstellungen:

| Intervall | Schlummern | Gesamtverzögerung |
| --- | --- | --- |
| 5 Min. | 1 | 5 Min. |
| 5 Min. | 3 | 15 Min. |
| 9 Min. | 3 | 27 Min. |
| 10 Min. | 4 | 40 Min. |
| 15 Min. | 5 | 75 Min. |
| 30 Min. | 10 | 300 Min. (5 Std.) |

## Das Ergebnis als Budget lesen

Wenn du um 7:00 Uhr aus dem Bett sein musst und schlummern willst, rechne rückwärts:

1. Wähle dein Intervall und die Zahl der Schlummern, mit denen du rechnest.
2. Multipliziere beide, um die Gesamtverzögerung zu bekommen.
3. Ziehe diese Verzögerung von 7:00 Uhr ab, um die Weckzeit zu erhalten.

Bei 5 Minuten Intervall und 3-mal Schlummern beträgt die Verzögerung 15 Minuten, der Wecker geht also um 6:45 Uhr los. Das letzte Klingeln liegt dann bei 7:00 Uhr. Plane einen kleinen Puffer für die Zeit zwischen den Klingeltönen ein, denn du tippst nicht in der ersten Sekunde auf Schlummern.

## Ein Limit setzen, mit dem du leben kannst

Unbegrenztes Schlummern hat keine Obergrenze, also auch die Gesamtverzögerung nicht. Ein Limit macht die Kosten im Voraus bekannt. Ist das Limit erreicht, bietet der Wecker kein Schlummern mehr an, und du musst aufstehen.

## Schlummer-Einstellungen in Wecker

In Wecker stellst du beide Zahlen für jeden Wecker ein:

- **Intervall:** 1 bis 30 Minuten. Der Standard sind 5 Minuten.
- **Max. Schlummern:** 0 bis 10 oder unbegrenzt. Der Standard ist 3.
- **0 Schlummern** schaltet Schlummern für diesen Wecker aus.
- Ein Chip auf dem Klingelbildschirm zeigt, wie oft du geschlummert hast.
- Schlummern ist auf dem Klingelbildschirm immer möglich, bis du dein Limit erreichst.
- Sobald eine Weck-Aufgabe gestartet ist, geht Schlummern nicht mehr. Du schließt zuerst die Aufgabe ab.

Mit den Standardwerten sind im schlimmsten Fall 5 × 3 = 15 Minuten zusätzlicher Schlaf möglich, wie im ersten Rechenbeispiel oben.

## Wecker für Schwerschläfer: Schlummern mit einer Aufgabe kombinieren

Willst du dir das Schlummern abgewöhnen, setze das Maximum auf eine kleine Zahl und füge eine Weck-Aufgabe hinzu. Wecker bietet vier: Rechenaufgaben (löse sie, um den Wecker auszuschalten), das Handy schütteln, einen QR-Code oder Barcode scannen und eine Anzahl Schritte gehen. Siehe [Rechenaufgaben für den Wecker](../math-alarm-problems-examples/). Die Aufgabe lässt sich nicht überspringen. Scheiterst du dreimal, bietet die App eine leichtere Rechenaufgabe an, damit du nie festhängst.

Wecker klingelt über die Systemschnittstelle für Weckeruhren auf die Minute genau, nutzt die Weckerlautstärke und klingelt damit auch im Lautlos-Modus. Die App hat keine Internet-Berechtigung und ist Open Source unter der GNU GPL v3 oder neuer. Stelle Intervall und Schlummer-Limit im Wecker-Editor ein.
