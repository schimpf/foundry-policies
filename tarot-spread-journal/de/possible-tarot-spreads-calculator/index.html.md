# Wie viele Tarot Legungen gibt es? Rechner

> Berechne, wie viele Tarot Legungen ein 78-Karten-Deck für 1 Karte, Drei-Karten-Legung oder Keltisches Kreuz ergibt, mit und ohne Umgekehrte.

- Web: https://apps.schimpf.es/tarot-spread-journal/de/possible-tarot-spreads-calculator/
- App: Spread Journal: Tarot Tagebuch, https://apps.schimpf.es/tarot-spread-journal/de/index.md
Jede Position einer Tarot-Legung bekommt eine Karte, und keine Karte kommt zweimal vor. Der Rechner zählt, wie viele verschiedene Legungen das für die Zahl der gezogenen Karten ergibt.

## So wird gerechnet

Die Reihenfolge zählt, denn dieselben Karten an anderen Positionen erzählen eine andere Geschichte.

- Die erste Position kann jede von 78 Karten tragen, die zweite jede der übrigen 77, und so weiter.
- Für N Karten ist die Zahl der Kartenfolgen 78 × 77 × ... × (78 - N + 1).
- Sind umgekehrte Karten an, hat jede Karte zwei Richtungen, also multiplizierst du mit 2^N.
- Die Chance, dass eine neue Legung eine schon vorhandene wiederholt, ist 1 zu der Gesamtzahl.

Die Zahlen werden mit exakter Ganzzahl-Arithmetik berechnet, daher ist auch das Ergebnis für die 12-Karten-Legung „Das kommende Jahr“ genau.

## Beispiel

Eine Drei-Karten-Legung mit umgekehrten Karten.

- Kartenfolgen = 78 × 77 × 76 = 456.456.
- Richtungen = 2 × 2 × 2 = 8.
- Gesamt = 456.456 × 8 = 3.651.648 verschiedene Legungen.

Ohne umgekehrte Karten sinkt die Gesamtzahl auf 456.456.

Ein Keltisches Kreuz hat 10 Positionen. Ohne umgekehrte Karten sind es 78 × 77 × ... × 69 = etwa 4,57 × 10^18 Legungen. Mit umgekehrten Karten liegt die Gesamtzahl bei etwa 4,68 × 10^21. Wenn du ein Jahrhundert lang jeden Tag ein Keltisches Kreuz legst (36.500 Legungen), ist die Chance, dass zwei davon gleich sind, viel zu klein, um eine Rolle zu spielen.

## Legungen in der App

| Legung | Karten |
|--------|--------|
| Eine Karte, Ja oder Nein | 1 |
| Drei Karten, Vergangenheit-Gegenwart-Zukunft | 3 |
| Beziehung, Hufeisen | 7 |
| Keltisches Kreuz | 10 |
| Das kommende Jahr | 12 |

## Was der Rechner auslässt

Die Zählung behandelt jede Legung als gleich wahrscheinlich und ignoriert die Bedeutung. Zwei Legungen, die sich nur in einer Karte unterscheiden, zählen als verschieden, auch wenn du in beiden dieselbe Botschaft lesen kannst.

Die App Tarot Spread Journal enthält alle 78 Rider-Waite-Smith-Karten, zieht ohne Wiederholung und speichert jede Legung mit Datum, Legung, Frage und Notizen. Mit Pro setzt du im Baukasten für eigene Legungen bis zu 12 Positionen selbst auf den Tisch. Im Tagebuch siehst du, welche Karten in deinen Legungen immer wiederkehren.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/de/possible-tarot-spreads-calculator/
