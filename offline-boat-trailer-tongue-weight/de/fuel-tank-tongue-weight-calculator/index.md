# Stützlast mit vollem Tank berechnen: Bootsanhänger

> Wie ein voller oder leerer Tank die Stützlast am Bootsanhänger ändert: Rechner mit Tankgröße, Füllstand und Position in kg und cm.

- Web: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/de/fuel-tank-tongue-weight-calculator/
- App: Stützlast: Bootsanhänger, https://apps.schimpf.es/offline-boat-trailer-tongue-weight/de/index.md
## So wird die Antwort berechnet

Sprit macht den Anhänger schwerer und bringt ein Moment um die Achse. Ein Tank hinter der Achse hebt die Deichsel. Ein Tank vor der Achse drückt sie nach unten.

1. Kraftstoffgewicht = Tankgröße x Füllstand x Gewicht pro Liter
2. Neue Stützlast = Stützlast mit leerem Tank + Kraftstoffgewicht x Position des Tanks / Abstand von der Kupplung zur Achse
3. Neues Anhängergewicht = Anhängergewicht mit leerem Tank + Kraftstoffgewicht
4. Stützlast in Prozent = neue Stützlast / neues Anhängergewicht

Positionen sind in Zentimetern von der Achse angegeben, positiv Richtung Kupplung und negativ Richtung Heck. Die App rechnet mit 6,1 lb pro US-Gallone für Benzin (0,731 kg pro Liter) und 7,1 lb für Diesel (0,851 kg pro Liter).

Das Ergebnis ist Bestanden von 7 bis 10 Prozent, Warnung von 5 bis unter 7 und über 10 bis 15 Prozent, und Durchgefallen außerhalb von 5 bis 15 Prozent. Die Spanne von 7 bis 10 Prozent ist eine Faustregel für Bootsanhänger, und die Handbücher von Kupplung und Anhänger haben das letzte Wort.

## Rechenbeispiel

Ein Tandemanhänger hat 420 cm von der Kupplung bis zur Achse. Mit leerem Tank wiegt er 1.600 kg und hat 162,6 kg auf der Deichsel. Der Benzintank mit 150 Litern sitzt 100 cm hinter der Achse.

| Füllstand | Kraftstoff (kg) | Stützlast (kg) | Stützlast (%) |
| --- | --- | --- | --- |
| 0 % | 0 | 162,6 | 10,2 |
| 50 % | 55 | 149,5 | 9,0 |
| 100 % | 110 | 136,5 | 8,0 |

Ein voller Tank nimmt 26 kg von der Stützlast. Der leere Tank ergibt 10,2 Prozent (Warnung). Der volle Tank ergibt 8,0 Prozent (Bestanden). Wenn du mit vollem Tank ins Wasser lässt und mit fast leerem Tank wieder auflädst, prüfe beide Fälle.

## Was der Rechner auslässt

- Er nutzt einen Tank. Ein Boot mit zwei Tanks braucht einen Durchlauf pro Tank, oder die App, die alle Teile zusammen rechnet.
- Sprit schwappt, und der Tank sitzt selten an einem Punkt. Nimm für die Position die Mitte des Tanks.
- Er geht von einer Stützlast mit leerem Tank aus. Die App ermittelt diesen Wert aus Rumpf, Motor, Wasser und Ausrüstung, jeweils mit Gewicht und Position.
- Er prüft weder die zulässige Stützlast der Kupplung noch die Achslast oder die Anhängelast.

Die Android-App hat für jedes Gespann einen Regler für den Sprit und zeigt den trockenen und den beladenen Anhänger nebeneinander. Sie funktioniert an der Slipanlage ohne Netz. Diese Seite ist eine Planungshilfe und ersetzt keine geeichte Waage.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/de/fuel-tank-tongue-weight-calculator/
