# Umgekehrte Tarotkarten: Wahrscheinlichkeit berechnen

> Berechne die Chance auf eine bestimmte Zahl umgekehrter Karten in der Legung, von drei Karten bis Keltisches Kreuz, und notiere sie im Tarot Tagebuch.

- Web: https://apps.schimpf.es/tarot-spread-journal/de/reversed-tarot-card-chance-calculator/
- App: Spread Journal: Tarot Tagebuch, https://apps.schimpf.es/tarot-spread-journal/de/index.md
Wenn du umgekehrte Karten liest, ist jede Karte einer Legung entweder aufrecht oder umgekehrt. Bei fairem Mischen ist das für jede Karte ein Münzwurf, und die Würfe hängen nicht voneinander ab. Der Rechner zeigt, wie viele umgekehrte Karten eine Legung dieser Größe meist enthält.

## So wird gerechnet

Die Zahl der umgekehrten Karten folgt einer Binomialverteilung mit der Chance 0,5 pro Karte.

- N ist die Zahl der Karten in der Legung.
- Die Chance auf genau r umgekehrte Karten = C(N, r) / 2^N.
- Die Chance auf mindestens k umgekehrte Karten ist die Summe dieser Werte für r = k bis N.
- Die erwartete Zahl umgekehrter Karten ist N / 2.

C(N, r) ist die Zahl der Möglichkeiten, r der N Positionen als umgekehrt auszuwählen.

## Beispiel

Du legst ein Keltisches Kreuz mit 10 Karten und willst wissen, wie wahrscheinlich 5 oder mehr umgekehrte Karten sind.

| Umgekehrte Karten | Möglichkeiten | Chance |
|-------------------|---------------|--------|
| 5 | 252 | 24,6 % |
| 6 | 210 | 20,5 % |
| 7 | 120 | 11,7 % |
| 8 | 45 | 4,4 % |
| 9 | 10 | 1,0 % |
| 10 | 1 | 0,1 % |

Die Summe ist 638 von 1.024 Kombinationen, also kommen 5 oder mehr umgekehrte Karten bei 62,3 % der Keltischen Kreuze vor. Im Schnitt sind es 5 umgekehrte Karten. Alle 10 aufrecht kommt bei 1 Legung von 1.024 vor.

Bei einer Drei-Karten-Legung liegt die Chance auf keine umgekehrte Karte bei 12,5 % und auf zwei oder mehr umgekehrte Karten bei 50 %.

## Was der Rechner auslässt

Der Rechner nimmt an, dass jede Karte mit gleicher Chance umgekehrt liegt. Beim Mischen eines echten Decks verändern Abheben und Wenden der Karten diese Chance. Wenn du alle Karten absichtlich aufrecht lässt, bekommst du jedes Mal 0 umgekehrte Karten.

Der Rechner sagt dir nicht, was eine umgekehrte Karte bedeutet. Die App Tarot Spread Journal hat für alle 78 Rider-Waite-Smith-Karten eine Bedeutung aufrecht und eine umgekehrt, gekürzt nach A. E. Waite, The Pictorial Key to the Tarot (1911). Wenn du in der App Karten ziehst, schaltet ein Kontrollkästchen umgekehrte Karten an oder aus, und jede Karte wird mit 50 % Chance umgedreht, wenn es an ist. Du kannst auch einzelne Karten per Tipp umdrehen. Jede gespeicherte Legung behält die Karten, ihre Richtung, deine Frage und deine Notizen.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/de/reversed-tarot-card-chance-calculator/
