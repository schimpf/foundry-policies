# Lauter werdender Wecker: Lautstärke-Rechner

> Sieh, wie laut dein Wecker nach 5, 10 oder 30 Sekunden ist. Wähle die Rampe für einen lauten Wecker, der Schwerschläfer ohne Schreck weckt.

- Web: https://apps.schimpf.es/alarm-clock/de/loud-alarm-clock-volume-ramp-calculator/
- App: Wecker für Schwerschläfer, https://apps.schimpf.es/alarm-clock/de/index.md
Eine Rampe startet den Wecker leise und steigert ihn bis zur vollen Lautstärke. Eine kurze Rampe passt zu einem lauten Wecker für Schwerschläfer. Eine lange Rampe weckt leichte Schläfer sanfter. Der Rechner zeigt die Lautstärke für jede Sekunde.

## So wird das Ergebnis berechnet

Wecker nutzt diese Regel, mit der Rampenzeit in Sekunden:

- Fortschritt = Sekunden seit dem Start ÷ Rampenzeit, begrenzt auf 0 bis 1.
- Lineare Stufe = 0,1 + 0,9 × Fortschritt.
- Lautstärke = lineare Stufe zum Quadrat.

Das Quadrat sorgt dafür, dass der Anstieg zum Lautheitsempfinden des Ohrs passt. Der Start liegt bei 1 % (0,1 zum Quadrat), das Ende bei 100 % des Wecker-Kanals. Bei einer Rampe von 0 startet der Wecker mit 100 %. Die Rampe kann 0 bis 120 Sekunden lang sein, der Standard ist 30.

Um zu finden, wann ein Anteil der Lautstärke erreicht ist, ziehst du die Wurzel aus dem Anteil, subtrahierst 0,1, teilst durch 0,9 und multiplizierst mit der Rampenzeit.

## Rechenbeispiel

Eine Rampe von 30 Sekunden, geprüft nach 10 Sekunden:

1. Fortschritt = 10 ÷ 30 = 0,33.
2. Lineare Stufe = 0,1 + 0,9 × 0,33 = 0,4.
3. Lautstärke = 0,4 × 0,4 = 0,16, also 16 %.

| Sekunden | Lautstärke |
| --- | --- |
| 0 | 1 % |
| 7,5 | 11 % |
| 15 | 30 % |
| 22,5 | 60 % |
| 30 | 100 % |

Halbe Lautstärke erreicht der Wecker nach 20,2 Sekunden und 90 % nach 28,3 Sekunden.

## Was der Rechner nicht berücksichtigt

Die Prozentwerte beziehen sich auf den Wecker-Kanal. Wie laut du den Wecker hörst, hängt außerdem von der Lautstärke ab, die du in Android für diesen Kanal einstellst, vom Lautsprecher und vom Ton.

Wecker spielt über den Wecker-Kanal und klingelt deshalb auch im Lautlos-Modus. Du kannst einen mitgelieferten Ton, einen System-Klingelton oder eine eigene Audiodatei wählen und pro Wecker Vibration oder ein Taschenlampen-Blitzlicht zuschalten. Schläfst du trotzdem weiter, füge eine Weck-Aufgabe wie Rechenaufgaben oder einen QR-Code hinzu. Sie hält den Wecker an, bis du sie erledigt hast.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/de/loud-alarm-clock-volume-ramp-calculator/
