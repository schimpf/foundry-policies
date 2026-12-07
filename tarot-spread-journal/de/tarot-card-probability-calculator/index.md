# Tarot Wahrscheinlichkeit: Karte in der Legung berechnen

> Berechne die Chance, dass eine Karte, eine Farbe oder die Großen Arkana in deiner Tarot-Legung erscheinen, von 1 Karte bis Keltisches Kreuz.

- Web: https://apps.schimpf.es/tarot-spread-journal/de/tarot-card-probability-calculator/
- App: Spread Journal: Tarot Tagebuch, https://apps.schimpf.es/tarot-spread-journal/de/index.md
Ein Tarot-Deck hat 78 Karten. Wenn du eine Legung ziehst, kommt jede Karte nur einmal heraus, also kann keine Karte wiederkehren. Der Rechner nutzt diese Regel, um die Chance zu berechnen, dass mindestens eine Karte aus einer Gruppe in deiner Legung liegt.

## So wird gerechnet

Der Rechner bestimmt zuerst die Chance, dass keine Karte der Gruppe erscheint, und zieht sie dann von 1 ab.

- N ist die Zahl der Karten, die du ziehst.
- K ist die Zahl der Karten in der Gruppe (1 für eine einzelne Karte, 22 für die Großen Arkana, 14 für eine Farbe, 16 für Hofkarten).
- Chance auf keine = (78 - K) / 78 × (77 - K) / 77 × ... mit insgesamt N Faktoren.
- Chance auf mindestens eine = 1 - Chance auf keine.

Die erwartete Anzahl ist N × K / 78. Eine Legung mit 10 Karten enthält im Schnitt 2,8 Karten der Großen Arkana.

## Gruppen im Deck

| Gruppe | Karten |
|--------|--------|
| Eine bestimmte Karte | 1 |
| Große Arkana | 22 |
| Eine Farbe (Stäbe, Kelche, Schwerter oder Münzen) | 14 |
| Hofkarten (Bube, Ritter, Königin, König in vier Farben) | 16 |
| Kleine Arkana | 56 |
| Ass bis 10 in allen Farben | 40 |

## Beispiel

Du legst ein Keltisches Kreuz mit 10 Positionen und fragst, wie wahrscheinlich mindestens eine Karte der Großen Arkana ist.

- N = 10 und K = 22.
- Chance auf keine Große Arkana = 56/78 × 55/77 × 54/76 × ... × 47/69 = 2,8 %.
- Chance auf mindestens eine = 100 % - 2,8 % = 97,2 %.
- Erwartete Karten der Großen Arkana = 10 × 22 / 78 = 2,8.

Ein Keltisches Kreuz ganz ohne Große Arkana ist selten. Es kommt etwa einmal in 35 Legungen vor.

Für eine benannte Karte wie Die Sonne liegt die Chance bei 10 Karten bei 10 / 78 = 12,8 %. In einer Drei-Karten-Legung sind es 3 / 78 = 3,8 %.

## Was der Rechner auslässt

Der Rechner setzt faires Mischen voraus. Ein echtes Deck, das nur wenige Male gemischt wurde, kann Kartengruppen zusammenhalten, daher können echte Züge abweichen.

Er sagt dir auch nicht, was eine Karte an einer Position bedeutet oder ob sie umgekehrt kam. Die App Tarot Spread Journal zieht Karten ohne Wiederholung aus allen 78 Rider-Waite-Smith-Karten, dreht jede mit 50 % Chance um, wenn du umgekehrte Karten eingeschaltet lässt, und zeigt neben jeder Karte die Bedeutung nach Waite. Sie speichert jede Legung mit Frage und Notizen, sodass du über einige Monate prüfen kannst, wie oft deine vermutete Lieblingskarte wirklich kam.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/de/tarot-card-probability-calculator/
