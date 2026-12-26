# Subnautica Sauerstoff-Rechner und Tauchplaner

> Wie lange reicht dein Sauerstoff je nach Flasche und Tauchtiefe, und kommst du zurück? Für Subnautica und Subnautica Below Zero.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/de/subnautica-oxygen-calculator/
- App: Deep Dive Calc: Tauchplaner, https://werkalio.com/deep-sea-survival-calc-subnautica/de/index.md
Deine Luft muss für den Abstieg, die Zeit unten und den Rückweg reichen. Gib jeden Teil des Tauchgangs als Abschnitt mit Tiefe und Zeit ein, und der Rechner zeigt die Restluft nach jedem Abschnitt.

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/de/subnautica-oxygen-calculator/

Die Zahlen auf dieser Seite sind die Tabellen, die in Deep Dive Calc eingebaut sind (Datenversion 1). Sie stammen aus Tests der Community und können sich mit Spiel-Updates ändern. Dies ist ein inoffizielles Fan-Tool. Es steht in keiner Verbindung zu Unknown Worlds Entertainment oder KRAFTON und wird von ihnen nicht unterstützt.

## Luft je O2-Flasche

Ohne Flasche hast du 45 Sekunden Luft. Eine Flasche kommt dazu. Die App verwendet für das erste Spiel und Below Zero dieselben Werte.

| Flasche | Zusätzlich durch die Flasche | Luft gesamt |
|---|---|---|
| Ohne Flasche | 0 s | 0:45 |
| Standard-O2-Flasche | 30 s | 1:15 |
| Hochleistungs-O2-Flasche | 90 s | 2:15 |
| Leichte Hochleistungsflasche | 90 s | 2:15 |
| Ultra-Hochleistungsflasche | 180 s | 3:45 |

Diese Summen sind Sekunden in flachem Wasser. Weiter unten verbrauchst du mehr als eine davon pro Sekunde.

## Sauerstoffverbrauch nach Tauchtiefe

| Tiefe | Verbrauchte Luft pro Sekunde |
|---|---|
| 0 bis 100 m | 1,0 |
| 150 m | 1,25 |
| 200 m | 1,5 |
| 300 m | 1,75 |
| 400 m und tiefer | 2,0 |

Zwischen 100 und 400 m zieht der Rechner eine gerade Linie zwischen den benachbarten Punkten. Mit eingeschaltetem Rebreather bleibt der Verbrauch in jeder Tiefe bei 1,0.

## Wie lange eine volle Flasche reicht

Teile die gesamte Luft durch den Verbrauch in deiner Tiefe. Die Zeiten gelten ohne Rebreather und ohne Reserve, in Minuten und Sekunden.

| Flasche | Bis 100 m | 200 m | 300 m | 400 m |
|---|---|---|---|---|
| Ohne Flasche | 0:45 | 0:30 | 0:26 | 0:23 |
| Standard | 1:15 | 0:50 | 0:43 | 0:38 |
| Hochleistung | 2:15 | 1:30 | 1:17 | 1:08 |
| Ultra-Hochleistung | 3:45 | 2:30 | 2:09 | 1:53 |

Die leichte Hochleistungsflasche hat dieselben Zeiten wie die Hochleistungsflasche.

## Rechenbeispiel: ein Tauchgang auf 250 m

Du nimmst die Ultra-Hochleistungsflasche, behältst 10 Sekunden Reserve und hast keinen Rebreather. Du schwimmst 30 Sekunden in 50 m und 40 Sekunden in 150 m, bleibst 40 Sekunden in 250 m und schwimmst dann die ersten beiden Abschnitte auf dem Weg nach oben noch einmal.

| Abschnitt | Tiefe | Zeit | Verbrauchte Luft | Restluft |
|---|---|---|---|---|
| Hin 1 | 50 m | 30 s | 30 | 3:15 |
| Hin 2 | 150 m | 40 s | 50 | 2:25 |
| Hin 3 | 250 m | 40 s | 65 | 1:20 |
| Zurück 1 | 150 m | 40 s | 50 | 0:30 |
| Zurück 2 | 50 m | 30 s | 30 | 0:00 |

Das Ergebnis lautet „Nicht sicher: Du greifst deine Reserve an“. Am Ende bleibt dir nichts übrig. Mit eingeschaltetem Rebreather endet derselbe Tauchgang mit 0:45 und ist sicher.

## Den Rückweg eingeben

Hake einen Abschnitt an, um ihn auf dem Rückweg noch einmal zu schwimmen, in umgekehrter Reihenfolge. Lass den Abschnitt an deinem Ziel ohne Haken, damit seine Zeit nur einmal zählt. Wenn dein Weg nach oben anders ist als dein Weg nach unten, füge ihn nach dem Ziel als weitere Abschnitte ohne Haken an, in der Reihenfolge, in der du sie schwimmst. Der Rechner zählt nur die Abschnitte, die du eingibst. Ein Tauchgang ohne Rückweg sagt also nichts darüber, ob du zurückkommst.

Es gibt drei Ergebnisse:

- Sicher: Die Luft geht nie aus, und am Ende ist mindestens deine Reserve übrig.
- Reserve: Die Luft geht nie aus, aber es bleibt weniger als deine Reserve.
- Keine Luft: Mindestens ein Abschnitt endet unter null.

Luft, die du unterwegs nachfüllst, zum Beispiel an einem Fahrzeug oder in einer Basis, zählt der Rechner nicht. Plane die Teile zwischen zwei Nachfüllungen als eigene Tauchgänge.

## Tauchgänge auf dem Handy planen

Deep Dive Calc ist eine Android-App mit derselben Rechnung für bis zu 20 Abschnitte. Du kannst Tauchgänge speichern, sie später wieder öffnen und zwischen dem ersten Spiel und Below Zero wechseln. Sie funktioniert ohne Internetverbindung, und die App ist auf Englisch.

Wenn du unter Wasser einen Ort zum Nachfüllen baust, [prüfe seinen Strom mit dem Basis-Strom-Rechner](../subnautica-base-power-calculator/).
