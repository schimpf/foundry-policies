# LTL Linear Feet berechnen: Linear Feet und Stellplätze

> Schätze die Linear Feet und Palettenstellplätze deiner Paletten im LTL Auflieger aus Palettengröße, Ladehöhe und Stapelbarkeit.

- Web: https://werkalio.com/pallet-freight-estimator/de/ltl-linear-feet-calculator/
- App: Paletten Frachtrechner, https://werkalio.com/pallet-freight-estimator/de/index.md
## Warum Frachtführer nach Linear Feet fragen

Manche LTL Frachtführer berechnen oder begrenzen eine Sendung nach der Ladefläche, die sie im Auflieger belegt, und nicht nur nach Gewicht und Klasse. Das ist bei langen oder sperrigen Ladungen und bei Mengenangeboten üblich. Zwei Zahlen zählen, Linear Feet und Palettenstellplätze.

Linear Feet sind nicht dasselbe wie Lademeter (LDM). Die App berechnet keine LDM.

## So werden die Zahlen berechnet

Der Rechner folgt den Regeln der App:

- Linear Feet = Länge (in) x Breite (in) / (96 x 12). Die 96 steht für einen Auflieger von 96 in (8 ft) Breite, also ergibt sich die Länge der Ladefläche, die die Palettenfläche belegt. Multipliziere mit der Palettenzahl für die Summe.
- Palettenstellplätze sind 0,5 pro Palette, wenn jeder Karton darauf stapelbar ist und die Gesamthöhe 48 in oder weniger beträgt. In allen anderen Fällen zählt eine Palette als 1 Stellplatz.

Der metrische Wert ist Linear Feet mal 0,3048 Meter pro Fuß. 96 in sind 2,44 m, 48 in sind 122 cm.

## Rechenbeispiel

Vier Paletten von 48 x 40 in (122 x 102 cm), jede 44 in (112 cm) hoch mit stapelbaren Kartons:

- Eine Palette: 48 x 40 / 1.152 = 1,67 Linear Feet (0,51 m)
- Vier Paletten: 1,67 x 4 = 6,7 Linear Feet (2,0 m)
- Jede Palette ist stapelbar und 44 in liegen unter 48 in, also zählt jede als 0,5 Stellplätze, insgesamt 2 Stellplätze

Bei einer Ladehöhe von 54 in (137 cm) zählen dieselben vier Paletten als 4 Stellplätze, weil sie über 48 in liegen.

Eine Europalette von 120 x 80 cm ist 47,2 x 31,5 in groß und braucht 1,29 Linear Feet (0,39 m).

## Was der Rechner weglässt

Das sind Planungszahlen. Die Regeln des Frachtführers bestimmen den berechneten Wert: wie er Stapelung, Doppelstapelung, Mindestbeträge und den Palettenüberstand behandelt. Kläre sie, wenn du ein Angebot anfragst.

Die App deckt den Rest der Palette ab:

- Sie baut die Palette aus deinen gespeicherten SKUs und übernimmt die Stapelbarkeit jeder SKU, sodass eine nicht stapelbare SKU die ganze Palette als 1 Stellplatz zählen lässt.
- Sie ermittelt die Höhe aus den Kartonanzahlen und warnt, wenn die Ladung höher ist als die maximale Höhe der Vorlage.
- Sie zeigt Gewicht, Volumen, Dichte und Frachtklasse neben Linear Feet und Palettenstellplätzen.

Wie Höhe und Volumen entstehen, steht auf der Seite [Palettenvolumen berechnen](../pallet-cube-calculator/). Die Klasse für dieselbe Palette findest du mit dem Rechner unter [Frachtklasse berechnen](../freight-class-calculator/).

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/de/ltl-linear-feet-calculator/
