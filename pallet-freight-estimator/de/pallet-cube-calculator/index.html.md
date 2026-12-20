# Palettenvolumen berechnen: Kubikfuß, Dichte, Linear Feet

> Palettenvolumen in Kubikfuß oder Kubikmetern berechnen, dazu Frachtdichte, Linear Feet und Palettenstellplätze, die ein LTL Frachtführer ansetzt.

- Web: https://werkalio.com/pallet-freight-estimator/de/pallet-cube-calculator/
- App: Paletten Frachtrechner, https://werkalio.com/pallet-freight-estimator/de/index.md
## Was das Palettenvolumen ist

Das Volumen (englisch cube) ist der Raum, den eine Palette einnimmt, gemessen als Quader um die ganze Ladung: Palettenlänge mal Breite mal Höhe am höchsten Punkt. LTL Frachtführer nutzen das Volumen, um die Dichte zu berechnen, und die Dichte bestimmt die Frachtklasse. Eine leichte Palette, die hoch und breit ist, hat eine niedrige Dichte und eine hohe Klassennummer.

## Die Formel

Volumen in Kubikfuß = Länge (in) x Breite (in) x Höhe (in) / 1.728.

Ein Kubikfuß hat 1.728 Kubikzoll (12 x 12 x 12). Metrisch ist ein Kubikfuß 0,0283168 Kubikmeter, eine Palette mit 60 cu ft hat also 1,70 Kubikmeter.

Dichte in Pfund pro Kubikfuß = Gesamtgewicht in Pfund / Volumen in Kubikfuß. Ein Pfund pro Kubikfuß sind 16,02 Kilogramm pro Kubikmeter. Die Klassentabelle steht in Pfund pro Kubikfuß, siehe [Frachtklasse berechnen](../freight-class-calculator/).

Wenn du in Metern rechnest: Länge x Breite x Höhe in Metern ergibt direkt Kubikmeter. Eine Europalette von 120 x 80 cm und 165 cm Höhe hat 1,2 x 0,8 x 1,65 = 1,584 m³, das sind rund 55,9 cu ft.

## So wird die Höhe ermittelt

Die Höhe bestimmt den größten Teil des Volumens. Die App ermittelt sie so:

1. Für jede SKU auf der Palette prüft sie, wie viele Kartons in eine Lage passen. Sie probiert den Karton in beiden Ausrichtungen auf der Palettenfläche und behält den besseren Wert, mit mindestens einem Karton pro Lage.
2. Sie teilt die Kartonanzahl durch die Kartons pro Lage, rundet auf volle Lagen auf und multipliziert mit der Kartonhöhe.
3. Sie nimmt den höchsten SKU Stapel und addiert 6 in (15,2 cm) für den Palettenboden.
4. Gibst du selbst eine Stapelhöhe ein und sie ist größer als die berechnete Höhe, nimmt die App deine Zahl. Einen kleineren Wert als die berechnete Höhe nimmt sie nie.

Beispiel: eine Palette von 48 x 40 in (122 x 102 cm) mit Kartons von 20 x 16 x 12 in (51 x 41 x 30 cm). Gedreht mit der 16 in Seite an der 48 in Kante passen 3 x 2 = 6 Kartons pro Lage. In der anderen Richtung passen 2 x 2 = 4. Also ergeben 24 Kartons 4 Lagen, 48 in Kartons plus 6 in Palettenboden, eine Höhe von 54 in (137 cm).

Volumen = 48 x 40 x 54 / 1.728 = 60 cu ft (1,70 m³).

Wenn du die Ladung in Folie wickelst und sie sich ausbeult, miss die echte Höhe und gib sie als Stapelhöhe ein.

## Linear Feet und Palettenstellplätze

Manche Frachtführer rechnen nach der Ladefläche, die eine Sendung im Auflieger belegt.

- Linear Feet in der App = Länge x Breite / (96 x 12), mit der Palettengröße in Zoll. Die 96 steht für einen Auflieger von 96 in (8 ft) Breite. Bei einer Palette von 48 x 40 in sind das 1.920 / 1.152 = 1,7 Linear Feet (0,51 m). Linear Feet sind nicht dasselbe wie Lademeter (LDM), und die App berechnet keine LDM.
- Palettenstellplätze sind 0,5, wenn jede SKU auf der Palette als stapelbar markiert ist und die Gesamthöhe 48 in (122 cm) oder weniger beträgt. Sonst zählt die Palette als 1 Stellplatz.

Das sind Planungszahlen. Die Regeln deines Frachtführers zu Stapelbarkeit, Doppelstapelung und Mindestbeträgen bestimmen den berechneten Wert. Kläre sie deshalb, wenn du ein Angebot anfragst.

## Volumenfehler, die die Klasse ändern

- Die Kartons messen und den Palettenboden vergessen. Ein Palettenboden von 6 in bei 48 in Ladung erhöht das Volumen um 12,5 Prozent.
- Die Fläche der Kartons statt der Palette nehmen. Überstand zählt, weil der Frachtführer die breitesten Punkte misst.
- Zoll und Zentimeter mischen. Rechne zuerst um, oder nimm eine App, die eine Einheit speichert und am Rand umrechnet.
- Zu früh runden. Behalte die Nachkommastellen, bis du die Dichte hast.

Die Dichte aus dem Beispiel ist 760 lb / 60 cu ft = 12,67 pcf, das ist Klasse 85. Mit einer fünften Lage sind es 30 Kartons, die Höhe wird 66 in (168 cm), und das Volumen ist 48 x 40 x 66 / 1.728 = 73,3 cu ft (2,08 m³). Das Gewicht ist 940 lb (426 kg) und die Dichte 12,82 pcf, was weiter Klasse 85 ist. Volumen und Gewicht ändern sich mit jeder Lage, also rechne die ganze Palette jedes Mal neu. Die Gewichtsseite behandelt die Seite [Palettengewicht berechnen](../pallet-weight-calculator/).

## In der App berechnen

Der Paletten Frachtrechner zeigt das Volumen in Kubikfuß oder Kubikmetern, dazu Dichte, Gesamtgewicht und Frachtklasse, während du die Kartonanzahl änderst. Du speicherst die Kartonmaße einmal pro SKU und wählst die Palette aus Vorlagen. Beim ersten Start entsteht die Vorlage Standard mit 48 x 40 in und 72 in maximaler Höhe, und du kannst eigene Palettengrößen anlegen und eine Standardvorlage bestimmen.

Geht die gestapelte Höhe über die maximale Höhe der Vorlage, zeigt das Ergebnis eine Warnung. Ergebnisse lassen sich speichern, als Text teilen und auf einem Widget auf dem Startbildschirm zeigen. Die App arbeitet offline und ohne Konto.

Die Zahlen sind Schätzungen. Der Frachtführer kann die Palette nachmessen und die Klasse ändern.
