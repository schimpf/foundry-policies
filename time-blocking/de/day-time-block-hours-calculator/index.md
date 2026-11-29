# Tagesplaner Zeitblöcke: Geplante und freie Zeit berechnen

> Trage deine Zeitblöcke ein und sieh, wie viel deiner Wachzeit verplant ist und wie viel frei bleibt. Gleiche Summen wie der Tagesplaner.

- Web: https://apps.schimpf.es/time-blocking/de/day-time-block-hours-calculator/
- App: Tagesplaner Zeitblöcke, https://apps.schimpf.es/time-blocking/de/index.md
## So wird die Antwort berechnet

Der Rechner nimmt dein Wachfenster und deine Liste von Zeitblöcken.

1. Wachzeit ist die Spanne vom Aufstehen bis zum Schlafengehen. Liegt die Schlafenszeit vor der Aufstehzeit, zählt sie zum nächsten Tag. 07:00 bis 23:00 Uhr sind also 16 Stunden.
2. Jeder Block ist sein Ende minus sein Start. Ein Block muss mindestens 15 Minuten dauern und spätestens um 24:00 Uhr enden. Dieselben Grenzen setzt die App auf ihrer 24-Stunden-Zeitleiste.
3. Die Blocksumme ist die Summe aller Blocklängen. Der Tagesplaner Time Blocking zeigt diese Summe für jeden Tag an. Zwei überlappende Blöcke zählen in dieser Zahl deshalb doppelt.
4. Geplante Zeit sind die Minuten innerhalb deines Wachfensters, die mindestens ein Block abdeckt. Eine Überlappung zählt hier nur einmal, damit die freie Zeit nicht zu klein ausfällt.
5. Freie Zeit ist die Wachzeit minus die geplante Zeit.

## Rechenbeispiel

Aufstehen um 07:00 Uhr und Schlafengehen um 23:00 Uhr ergeben 960 Minuten Wachzeit. Die neun Blöcke der Standardliste dauern 30, 30, 150, 15, 45, 60, 120, 30 und 90 Minuten.

| Posten | Minuten | Stunden |
|---|---|---|
| Wachzeit | 960 | 16 Std. |
| Geplant | 570 | 9 Std. 30 Min. |
| Frei | 390 | 6 Std. 30 Min. |

570 geteilt durch 960 sind 59 %. Das Ergebnis lautet: "Du hast 9 Std. 30 Min. deines 16 Std. langen Wachtags geplant (59 %), 6 Std. 30 Min. bleiben frei."

## Wenn sich Blöcke überlappen

Ein Telefonat von 13:30 bis 14:00 Uhr liegt in einem Arbeitsblock von 13:00 bis 15:00 Uhr. Die Blocksumme beträgt 2 Std. 30 Min., aber nur 2 Std. des Tages sind belegt. Der Rechner zeigt die 30 Minuten Überlappung in einer eigenen Zeile. In der App stehen die beiden Blöcke auf der Zeitleiste in Spalten nebeneinander.

## Was der Rechner nicht kann

- Er speichert nichts. Die App behält jeden Block auf deinem Gerät und zeigt die Summe pro Tag in der Tagesliste.
- Er kennt keine Farben, Notizen oder Titel. In der App bekommt jeder Block eine von 12 Farben, sodass du Arbeit, Erledigungen und Pausen auf der Zeitleiste erkennst. Farbige Zeitblöcke helfen beim Tagesablauf planen.
- Er rechnet nur einen Tag. Die App wiederholt einen Block täglich, von Montag bis Freitag oder an gewählten Tagen und kopiert einen ganzen Tag auf ein anderes Datum.
- Hier lässt sich nichts ziehen. In der App verschiebst du einen Block mit langem Drücken und änderst seine Länge an der unteren Kante, in 15-Minuten-Schritten.

An interactive calculator is on the web page: https://apps.schimpf.es/time-blocking/de/day-time-block-hours-calculator/
