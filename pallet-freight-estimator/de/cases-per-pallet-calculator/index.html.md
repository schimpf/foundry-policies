# Kartons pro Palette berechnen: Lagen, Höhe, Gewicht

> Berechne, wie viele Kartons bei maximaler Ladehöhe auf eine Palette passen, mit Kartons pro Lage, Lagen, Palettengewicht und Volumen.

- Web: https://werkalio.com/pallet-freight-estimator/de/cases-per-pallet-calculator/
- App: Paletten Frachtrechner, https://werkalio.com/pallet-freight-estimator/de/index.md
## So wird die Anzahl berechnet

Der Rechner nutzt dieselbe Lagenregel wie die App:

1. Kartons pro Lage: Er probiert den Karton in beiden Ausrichtungen auf der Palettenfläche. Für jede Ausrichtung nimmt er die Zahl ganzer Kartons entlang der Länge mal die Zahl entlang der Breite. Er behält das bessere Ergebnis, aber nie weniger als einen Karton pro Lage.
2. Lagen: Der Palettenboden nimmt 6 in (15,2 cm) der maximalen Höhe weg. Der Rest wird durch die Kartonhöhe geteilt und auf ganze Lagen abgerundet.
3. Kartons gesamt = Kartons pro Lage x Lagen.

Das Gewicht ist Kartons x Kartongewicht plus Palettenleergewicht. Das Volumen nutzt die echte Stapelhöhe (Lagen x Kartonhöhe plus 6 in Palettenboden), und die Dichte ist Gewicht / Volumen.

Der Rechner auf dieser Seite arbeitet mit Zoll und Pfund (1 in = 2,54 cm, 1 lb = 0,4536 kg). Die App rechnet auch in cm und kg.

## Rechenbeispiel

Eine Palette von 48 x 40 in (122 x 102 cm) mit einer maximalen Ladehöhe von 72 in (183 cm) und Kartons von 20 x 16 x 12 in (51 x 41 x 30 cm) mit 30 lb (13,6 kg). Das Leergewicht beträgt 40 lb (18,1 kg).

- Eine Ausrichtung: 2 Kartons passen auf 48 in und 2 auf 40 in, also 4 pro Lage.
- Gedreht: 3 Kartons passen auf 48 in (Seite von 16 in) und 2 auf 40 in (Seite von 20 in), also 6 pro Lage.
- Die bessere Anordnung ergibt 6 pro Lage.
- Lagen: (72 - 6) / 12 = 5,5, also 5 volle Lagen.
- Gesamt: 6 x 5 = 30 Kartons.

Die Ladung ist 5 x 12 + 6 = 66 in hoch und wiegt 30 x 30 + 40 = 940 lb (426 kg). Das Volumen ist 48 x 40 x 66 / 1.728 = 73,3 cu ft (2,08 m³) und die Dichte 12,8 pcf (205 kg/m³), Klasse 85.

Beispiel mit Europalette: 120 x 80 cm, Leergewicht 25 kg, maximale Ladehöhe 180 cm, Kartons von 50 x 35 x 30 cm mit 12 kg.

- Eine Ausrichtung: 2 x 2 = 4 pro Lage. Gedreht: 3 x 1 = 3 pro Lage. Es bleiben 4 pro Lage.
- Lagen: Der Palettenboden nimmt 15,2 cm weg, (180 - 15,2) / 30 = 5,49, also 5 volle Lagen.
- Gesamt: 4 x 5 = 20 Kartons.
- Gewicht: 20 x 12 + 25 = 265 kg. Höhe: 5 x 30 + 15,2 = 165,2 cm.
- Volumen: 1,59 m³ (56,0 cu ft). Dichte: 167 kg/m³ oder 10,4 pcf, Klasse 100.

## Was der Rechner weglässt

Diese Seite füllt eine Palette mit einer Kartongröße bis zur Höhengrenze. Die App geht den umgekehrten Weg und kann mehr:

- Du gibst die Kartonanzahl je SKU ein, mischst mehrere SKUs auf einer Palette, und die Höhe ergibt sich aus dem höchsten Stapel.
- Sie speichert deine SKUs mit Stück pro Karton und Stapelbarkeit sowie deine Palettenvorlagen.
- Sie warnt, wenn die Ladung die maximale Höhe der Vorlage überschreitet.
- Sie zeigt Frachtklasse, Linear Feet und Palettenstellplätze, während du die Anzahl änderst.

Kartons werden nicht auf andere Seitenflächen gedreht, und es wird kein Verbundstapel probiert. Eine echte Palette kann mehr oder weniger Kartons aufnehmen, und Überstand oder lose Folie ändern die Höhe, die der Frachtführer misst. Wie die Höhe das Volumen bestimmt, steht auf der Seite [Palettenvolumen berechnen](../pallet-cube-calculator/).

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/de/cases-per-pallet-calculator/
