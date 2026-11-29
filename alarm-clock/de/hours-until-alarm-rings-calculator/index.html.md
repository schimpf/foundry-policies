# Wie lange noch bis der Wecker klingelt? Rechner

> Berechne, wie viele Stunden du bis zum nächsten Wecker schläfst, mit Wiederholungstagen und Überspringen. Für Schwerschläfer mit mehreren Weckern.

- Web: https://apps.schimpf.es/alarm-clock/de/hours-until-alarm-rings-calculator/
- App: Wecker für Schwerschläfer, https://apps.schimpf.es/alarm-clock/de/index.md
Gib die Zeit zum Schlafengehen, die Weckzeit und die Wiederholungstage ein. Der Rechner zeigt die Wartezeit bis zum Wecker, der als Nächstes klingelt. So siehst du, wie viel Schlaf du bekommst, bevor ein Wecker für Schwerschläfer losgeht.

## So wird das Ergebnis berechnet

Wecker sucht das erste Klingeln, das strikt nach dem aktuellen Zeitpunkt liegt:

1. Beginne mit heute und prüfe jeden Tag, bis zu 14 Tage voraus.
2. Überspringe jeden Tag, der nicht zu den Wiederholungstagen gehört. Ohne Wiederholungstage klingelt der Wecker einmal, am ersten Tag, dessen Uhrzeit noch bevorsteht.
3. Überspringe ein Klingeln, dessen Zeit nicht nach jetzt liegt. Ein Wecker auf 06:30 Uhr klingelt um genau 06:30 Uhr erst am nächsten Tag.
4. Ist „Nächsten überspringen“ bei einem wiederholenden Wecker an, wird das erste verbleibende Klingeln übersprungen.

Die Wartezeit ist die Zeit zwischen diesen beiden Zeitpunkten.

## Rechenbeispiel

Sonntag 23:00 Uhr schlafen gehen, Wecker 06:30 Uhr, Wiederholung Montag bis Freitag:

1. Sonntag 06:30 Uhr ist vorbei, und Sonntag ist kein Wiederholungstag.
2. Montag 06:30 Uhr ist das nächste Klingeln.
3. Die Wartezeit beträgt 7 Std. 30 Min. (450 Minuten).

Ist „Nächsten überspringen“ an, wird der Montag übersprungen, und der Wecker klingelt am Dienstag um 06:30 Uhr, also in 31 Std. 30 Min.

## Was der Rechner nicht berücksichtigt

- Zeitumstellung. Die App behandelt eine Umstellung im März oder Oktober von selbst: In einer Lücke springt die Zeit um die Lücke vor, bei einer Überschneidung gilt die frühere Zeit. Diese Seite zählt reine Uhrminuten.
- Zeitzonenwechsel. Die App plant ihre Wecker nach einer Zeit- oder Zeitzonenänderung und nach einem Neustart neu.
- Einschlafen. Das Ergebnis ist die Wartezeit ab der eingegebenen Zeit, nicht die Stunden, die du tatsächlich schläfst.

Wecker nutzt den Systemaufruf für Weckeruhren. Deshalb klingelt er auf die Minute genau und erscheint mit Countdown im Banner für den nächsten Wecker und im Startbildschirm-Widget. Für den Moment des Klingelns bietet die App auch eine Aufgabe mit Rechenaufgaben und eine mit QR-Code.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/de/hours-until-alarm-rings-calculator/
