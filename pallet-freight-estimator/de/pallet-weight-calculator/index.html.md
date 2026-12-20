# Palettengewicht berechnen: Gesamtgewicht mit Leergewicht

> So berechnest du das Palettengewicht einer beladenen Palette aus Kartongewicht, Kartonanzahl und Leergewicht, mit Beispiel und Umrechnung in lb.

- Web: https://werkalio.com/pallet-freight-estimator/de/pallet-weight-calculator/
- App: Paletten Frachtrechner, https://werkalio.com/pallet-freight-estimator/de/index.md
## Was zum Palettengewicht zählt

Das Gewicht, das ein Frachtführer berechnet, ist das Bruttogewicht der Sendung: alle Kartons auf der Palette plus die Palette selbst plus alles, was mitreist, etwa Spanngurte, Kantenschutz, Stretchfolie und ein Zwischenlagenblatt. Die Palette und die Verpackung bilden das Leergewicht (Tara).

Um das Palettengewicht zu berechnen, brauchst du für jedes Produkt drei Angaben:

- Das Gewicht eines gepackten Kartons (Karton, Stücke und Innenverpackung).
- Die Anzahl der Kartons auf der Palette.
- Das Leergewicht der leeren Palette.

## Die Formel

Gesamtgewicht = (Kartons von SKU A x Gewicht pro Karton) + (Kartons von SKU B x Gewicht pro Karton) + ... + Palettenleergewicht.

Das Kartongewicht ist das Gewicht eines geschlossenen, gepackten Kartons. Kennst du nur das Gewicht eines Stücks, multipliziere es mit den Stück pro Karton und addiere das Gewicht des Kartons. Wiege einen gepackten Karton auf einer Waage, wenn du kannst. Datenblätter von Lieferanten nennen oft das Nettogewicht, das den Karton nicht enthält.

## Beispiel mit zwei SKUs

Du versendest auf einer Europalette von 120 x 80 cm mit einem Leergewicht von 25 kg.

| SKU | Kartons | Gewicht pro Karton | Zeilengewicht |
|---|---|---|---|
| Keramiktassen, 12 pro Karton | 10 | 12 kg | 120 kg |
| Einmachgläser, 6 pro Karton | 8 | 10 kg | 80 kg |

Kartongewicht gesamt: 120 + 80 = 200 kg. Mit 25 kg Leergewicht wiegt die Palette 225 kg.

In Pfund: Kilogramm mal 2,20462. Das ergibt 496 lb für diese Palette. Umgekehrt ergibt Pfund mal 0,45359237 Kilogramm. Die Frachtklasse rechnet in Pfund, die App wandelt für dich um.

## Typische Leergewichte

Das Leergewicht hängt von der Palette ab. Die App legt eine Vorlage namens Standard an, mit einer Fläche von 48 x 40 in (122 x 102 cm) und einem Leergewicht von 40 lb (18,1 kg), und du kannst sie ändern. Für die Europalette von 120 x 80 cm legst du eine eigene Vorlage an. Eine gebrauchte oder verstärkte Holzpalette, eine Kunststoffpalette und eine Blockpalette können unterschiedlich viel wiegen. Wiege deshalb deine eigene Palette einmal und speichere diese Zahl. Rechne Folie und aufliegende Kanthölzer dazu, wenn die Summe zu dem passen soll, was der Frachtführer auf der Waage sieht.

## Die Ladung gegen Grenzwerte prüfen

Das Gewicht allein sagt dir nicht, ob die Palette versandfertig ist:

- Prüfe die zulässige Tragfähigkeit der Palette beim Hersteller.
- Prüfe die maximale Höhe, die dein Frachtführer annimmt. Die App warnt, wenn die gestapelte Höhe über der maximalen Höhe der gewählten Vorlage liegt (72 in, also 183 cm, bei der Vorlage Standard).
- Prüfe, ob die Summe in das Gewichtslimit des Frachtführers pro Palette oder pro Sendung passt.

Das Gewicht fließt auch in die Frachtklasse ein. Teilst du es durch das Volumen, erhältst du die Dichte, und die bestimmt die Klasse. Die Tabelle steht unter [Frachtklasse berechnen](../freight-class-calculator/), die Volumenseite unter [Palettenvolumen berechnen](../pallet-cube-calculator/).

## Warum deine Zahl und die des Frachtführers abweichen

Frachtführer wiegen die beladene Palette auf einer Rampenwaage und können sie in Terminals nachwiegen. Kleine Abweichungen entstehen durch:

- Verpackungsgewicht, das nicht in deinem Kartongewicht steckt.
- Paletten, die wegen Feuchtigkeit oder Reparaturen schwerer sind als dein Leergewicht.
- Folie, Etiketten und Umreifung.
- Rundung bei Waagen und in deinen Daten.

Runde beim Angebot auf. Eine Schätzung, die ein paar Pfund zu niedrig liegt, kann eine Sendung in die nächste Gewichtsstufe schieben.

## In der App berechnen

Im Paletten Frachtrechner speicherst du jede SKU einmal: Name, Länge, Breite und Höhe des Kartons, Kartongewicht, Stück pro Karton und ob sie stapelbar ist. Um eine Palette zu bauen, wählst du SKUs aus der Bibliothek, gibst die Kartonanzahl für jede ein und wählst eine Vorlage. Das Gesamtgewicht erscheint sofort, zusammen mit Volumen, Dichte, Frachtklasse, Linear Feet und Palettenstellplätzen.

In den Einstellungen wechselst du zwischen Pfund und Kilogramm. Die App speichert alles in Pfund und Zoll und rechnet für die Anzeige um, deshalb ändert ein Wechsel der Einheit deine Daten nicht. Die Basisversion fasst 10 SKUs. Pro, ein Einmalkauf, hebt dieses Limit auf und ergänzt CSV-Import und -Export sowie PDF-Export eines Palettenergebnisses.

Die App behält die 20 neuesten gespeicherten Ergebnisse im Verlauf, und du kannst ein Ergebnis als Text teilen oder kopieren. Sie arbeitet offline und braucht kein Konto. Die Ergebnisse sind Schätzungen, und der Frachtführer kann deine Fracht nachwiegen.
