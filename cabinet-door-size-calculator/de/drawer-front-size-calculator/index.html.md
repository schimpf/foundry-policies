# Schubladenfront berechnen: Maße für 1 bis 8 Schubladen

> Schubladenfronten Maße berechnen aus Öffnung, Überlappung, Fuge und Abstand. Formel, Beispiel und warum die unterste Schublade den Rest bekommt.

- Web: https://apps.schimpf.es/cabinet-door-size-calculator/de/drawer-front-size-calculator/
- App: Schranktüren Rechner, https://apps.schimpf.es/cabinet-door-size-calculator/de/index.md
## So berechnest du das Maß der Schubladenfront

Ein Block Schubladenfronten füllt eine Öffnung. Alle Fronten haben dieselbe Breite, und die Höhen ergeben zusammen die volle Türhöhe minus die Abstände zwischen den Fronten. Drei Schritte führen zum Frontmaß:

1. Türmaß. Breite = Breite der Öffnung + Überlappung auf beiden Seiten - Fuge auf beiden Seiten. Die Höhe rechnet sich genauso. Für diesen Schritt siehe den [Schranktüren Rechner](../cabinet-door-size-calculator/).
2. Blockhöhe. Türhöhe - (Abstand x (Anzahl der Schubladen - 1)).
3. Jede Front. Blockhöhe / Anzahl der Schubladen, gerundet auf deinen Schnittschritt.

Die Breite jeder Front ist die Türbreite aus Schritt 1.

## Rechenbeispiel: drei gleiche Schubladen

Die Öffnung ist 450 mm breit und 750 mm hoch. Die Überlappung ist voll (12,7 mm), die Fuge beträgt an jeder Seite 1,5 mm, der Abstand zwischen den Fronten 3 mm.

1. Türbreite = 450 + 12,7 + 12,7 - 1,5 - 1,5 = 472,4
2. Türhöhe = 750 + 12,7 + 12,7 - 1,5 - 1,5 = 772,4
3. Zwei Abstände von 3 mm nehmen 6 mm weg, die Blockhöhe ist also 772,4 - 6 = 766,4
4. 766,4 / 3 = 255,47 mm, das rundet bei einem Schritt von 0,5 mm auf 255,5 mm

Die oberen zwei Fronten sind 472,4 x 255,5 mm. Die unterste Front bekommt den Rest: 766,4 - 255,5 - 255,5 = 255,4 mm.

Probe: 255,5 + 255,5 + 255,4 + 3 + 3 = 772,4, das ist die Türhöhe.

## Warum die unterste Schublade den Rest bekommt

Jede Front auf 0,5 mm oder 1/32 Zoll zu runden, lässt einen kleinen Fehler übrig. Würden alle drei Fronten gleich gerundet, könnte der Block einen Hauch höher oder niedriger werden, als die Öffnung zulässt. Die App rundet die Schubladen 1 bis n-1 und gibt der letzten Front, was übrig bleibt, damit die Summe immer zur Blockhöhe passt. Im Beispiel ist die unterste Front 0,1 mm niedriger als die anderen.

## Maße der Schubladenfronten für gängige Blöcke

Dieselbe Öffnung (Tür 472,4 x 772,4 mm, Abstand 3 mm) mit gleichen Fronten, die oberen auf 0,5 mm gerundet. Die unterste Front ist der genaue Rest, der Rechner zeigt sie auf 0,5 mm gerundet:

| Schubladen | Blockhöhe | Obere Fronten | Unterste Front |
|---|---|---|---|
| 1 | 772,4 mm | keine | 772,4 mm |
| 2 | 769,4 mm | 384,5 mm | 384,9 mm |
| 3 | 766,4 mm | 255,5 mm | 255,4 mm |
| 4 | 763,4 mm | 191 mm | 190,4 mm |
| 5 | 760,4 mm | 152 mm | 152,4 mm |

Die Breite ist in jeder Zeile 472,4 mm. Die App kann 1 bis 8 Schubladen in einem Block.

## Eigene Schubladenhöhen

Ein Küchenunterschrank hat oft eine flache obere Schublade und zwei tiefe darunter. Gib die Höhen der oberen Schubladen ein, und die App legt den Rest auf die unterste. Mit einer oberen Schublade von 150 mm und einer zweiten von 250 mm im 3-Schubladen-Beispiel ist die unterste Front 766,4 - 150 - 250 = 366,4 mm.

Verbrauchen die eingegebenen Höhen den ganzen Block, ist die unterste Schublade null oder weniger hoch, und die App fordert dich auf, die anderen Höhen zu verringern.

## Den Abstand wählen

Der Abstand zwischen den Fronten ist ein eigener Wert neben der Fuge. Die App startet ihn bei 1/8 Zoll, im Millimeter-Beispiel stehen 3 mm. Nimm zwischen allen Fronten denselben Abstand, damit die Fugenlinien gleichmäßig aussehen. Die Fuge rund um den Block bleibt ein eigener Wert.

## Mit der App Schubladenblöcke rechnen

Die App Cabinet Door Calculator hat den Öffnungstyp Schubladenblock. Du wählst die Anzahl der Schubladen, entscheidest dich für gleiche oder eigene Höhen und liest jede Front von oben nach unten ab. Jede Schubladenfront kommt mit ihrem Maß in die Zuschnittliste, und gleich große Fronten aus mehreren Schränken stehen in einer Zeile mit Stückzahl. Gerundet wird auf 1/16 oder 1/32 Zoll oder auf 1, 0,5 oder 0,1 mm.
