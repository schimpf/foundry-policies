# Frachtdichte berechnen: Dichte zur Frachtklasse (LTL)

> Rechne Gewicht und Maße einer Palette in Dichte und NMFC Frachtklasse um und sieh, wie viel Gewicht oder Höhe die nächste Klasse bringt.

- Web: https://werkalio.com/pallet-freight-estimator/de/density-to-freight-class-calculator/
- App: Paletten Frachtrechner, https://werkalio.com/pallet-freight-estimator/de/index.md
## So wird die Klasse gefunden

LTL Frachtführer stufen die meiste Stückgutfracht nach Dichte ein: dem Gewicht der Sendung geteilt durch den Platz, den sie einnimmt. Die Klassen stammen aus der NMFC, dem Klassifizierungssystem der US Frachtführer.

1. Volumen in Kubikfuß (cu ft) = Länge (in) x Breite (in) x Höhe (in) / 1.728. Die Höhe ist der höchste Punkt der Ladung, einschließlich Palettenboden. In Kubikmetern gilt: 1 cu ft = 0,0283 m³.
2. Dichte in Pfund pro Kubikfuß (pcf) = Gesamtgewicht in Pfund / Volumen. 1 pcf sind 16,02 kg/m³.
3. Die Dichte wird einer von 18 Klassen zwischen 50 und 500 zugeordnet. Jede Klasse beginnt bei einer unteren Dichtegrenze: 50 ab 50 pcf, 55 ab 35, 60 ab 30, 65 ab 22,5, 70 ab 15, 77,5 ab 13,5, 85 ab 12, 92,5 ab 10,5, 100 ab 9, 110 ab 8, 125 ab 7, 150 ab 6, 175 ab 5, 200 ab 4, 250 ab 3, 300 ab 2, 400 ab 1 und 500 darunter.

Eine dichtere Palette bekommt eine niedrigere Klassennummer, und das heißt meist einen niedrigeren Preis.

## Rechenbeispiel

Eine Palette von 48 x 40 in (122 x 102 cm) wiegt mit Palette 760 lb (345 kg) und ist 54 in (137 cm) hoch.

- Volumen = 48 x 40 x 54 / 1.728 = 60 cu ft (1,70 m³)
- Dichte = 760 / 60 = 12,67 pcf (203 kg/m³)
- 12,67 liegt zwischen 12 und 13,5, also ist die Klasse 85

Klasse 85 deckt bei dieser Größe 720 lb (327 kg) bis 810 lb (367 kg) ab. Bei 810 lb erreicht die Dichte 13,5, und die Klasse sinkt auf 77,5. Unter 720 lb steigt sie auf 92,5. Der Rechner zeigt diese Grenzen für deine eigenen Werte.

## Was der Rechner weglässt

Diese Seite nimmt Gewicht und Höhe so, wie du sie gemessen hast. Die App ermittelt sie für dich:

- Sie addiert das Gewicht aller SKUs auf der Palette plus das Palettenleergewicht.
- Sie bestimmt, wie viele Kartons in jede Lage passen, probiert beide Ausrichtungen und nimmt den höchsten Stapel plus 6 in Palettenboden.
- Du kannst eine Stapelhöhe vorgeben, die App nimmt aber nie eine, die unter der berechneten Höhe liegt.
- Sie rechnet imperial oder metrisch (cm, kg) und aktualisiert das Ergebnis live, während du die Kartonanzahl änderst.

Auf der Seite [Frachtklasse berechnen](../freight-class-calculator/) beginnst du bei den Kartonmaßen, und auf der Seite [Palettenvolumen berechnen](../pallet-cube-calculator/) steht, wie sich die Höhe zusammensetzt.

## Grenzen einer Dichteklasse

Die Klasse hier ergibt sich nur aus der Dichte. Manche Güter haben eine artikelspezifische NMFC Klasse, die die Dichte überstimmt, und die App deckt sie nicht ab. Frachtführer können außerdem nachmessen und nachwiegen. Betrachte das Ergebnis deshalb als Schätzung und lass dir die Klasse von deinem Frachtführer bestätigen.

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/de/density-to-freight-class-calculator/
