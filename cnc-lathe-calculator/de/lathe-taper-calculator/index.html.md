# Kegelrechner Drehen, Kegel berechnen und Winkel

> Halben Kegelwinkel, Kegelwinkel, Verjüngung 1:x oder kleinen Durchmesser aus der Zeichnung berechnen, mit Formeln, Beispielen und G-Code.

- Web: https://werkalio.com/cnc-lathe-calculator/de/lathe-taper-calculator/
- App: CNC Drehen Rechner, https://werkalio.com/cnc-lathe-calculator/de/index.md
Eine Zeichnung gibt einen Kegel als zwei Durchmesser und eine Länge, als Winkel oder als Verhältnis wie 1:5 an. Deine Drehmaschine braucht eine bestimmte Form davon: Endkoordinaten für ein CNC-Programm oder den halben Winkel für den Oberschlitten. Diese Seite rechnet zwischen ihnen um.

## Kegelrechner

Nimm für alle Längen dieselbe Einheit, mm oder Zoll. Wähle, ob du beide Durchmesser oder den halben Winkel kennst.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/de/lathe-taper-calculator/

## Kegelformeln

D ist der große Durchmesser, d der kleine und L die Kegellänge entlang der Achse.

| Wert | Formel |
|---|---|
| Kegelverhältnis | (D − d) ÷ L |
| Form „1:x“ | x = L ÷ (D − d) |
| Halber Winkel (α/2) | arctan((D − d) ÷ (2 × L)) |
| Kegelwinkel (α) | 2 × halber Winkel |
| Kleiner Durchmesser aus dem halben Winkel | d = D − 2 × L × tan(α/2) |

Das folgt aus dem rechtwinkligen Dreieck zwischen Achse und Mantelfläche des Kegels. Die lange Kathete ist L, die kurze die Differenz der **Radien**, (D − d) ÷ 2.

## Beispiel 1: aus zwei Durchmessern

D = 50 mm, d = 40 mm, L = 50 mm.

- Verhältnis: (50 − 40) ÷ 50 = 0,2, also 1:5
- Halber Winkel: arctan(10 ÷ 100) = 5,711°
- Kegelwinkel: 11,421°

## Beispiel 2: aus dem Winkel

D = 30 mm, L = 40 mm, halber Winkel 5°.

- d = 30 − 2 × 40 × tan 5° = 23,001 mm

Käme ein Wert unter null heraus, ist der Winkel für diese Länge zu steil: Der Kegel würde vor dem Ende spitz zulaufen.

## Halber Winkel oder Kegelwinkel?

Das ist der häufigste Fehler beim Kegel. Der **halbe Winkel** wird zwischen Achse und Mantelfläche gemessen. Ihn stellst du am Oberschlitten ein oder nutzt ihn, um eine Schräge im Programm zu prüfen. Der **Kegelwinkel** wird zwischen den beiden gegenüberliegenden Mantellinien gemessen. Zeichnungen geben oft den Kegelwinkel an, lies also die Maßpfeile, bevor du die Zahl eintippst.

Das Verhältnis bezieht sich auf Durchmesser. Ein Kegel 1:5 ändert den Durchmesser um 1 mm je 5 mm Länge, das sind 0,5 mm im Radius.

## G-Code für den Schlichtschnitt am Kegel

Bei Durchmesserprogrammierung ist der Kegel eine G01-Bewegung, die X und Z gleichzeitig ändert. Für Beispiel 1, mit dem kleinen Ende an der Planfläche (Z0):

1. G00 X40.0 Z2.0
2. G01 Z0.0 F0.1
3. G01 X50.0 Z-50.0
4. G00 X52.0
5. G00 Z2.0

F0.1 ist nur ein Beispielvorschub in mm pro Umdrehung. Das ist allein der Schlichtschnitt, also zuerst schruppen. Spindel, Werkzeug und Sicherheitssätze passend zu deiner Maschine setzen.

## Auf den Schneidenradius achten

Ein Programm, das ohne G41 oder G42 den Zeichnungspunkten folgt, hinterlässt an jedem Kegel einen kleinen Fehler, weil die Platte eine gerundete Spitze hat. Zylinder und Planflächen werden maßhaltig, die Schräge nicht. Wie groß der Fehler ist, zeigt die [Schneidenradiuskompensation](../nose-radius-compensation/).

## Den Kegel prüfen

- Miss beide Durchmesser in bekanntem Abstand von der Planfläche und rechne diese Werte mit der Durchmesserformel nach.
- Ein Durchmesser, der genau an einem scharfen Ende gemessen wird, ist unzuverlässig, wenn die Kante gefast ist oder Grat hat. Miss etwas weiter innen und rechne mit der kürzeren Länge.
- Stimmt der Winkel, aber beide Durchmesser weichen um denselben Betrag ab, korrigiere den X-Versatz. Stimmt der Winkel nicht, prüfe die Spitzenhöhe des Werkzeugs und die Schneidenradiuskompensation.

## In der App

Die App CNC Lathe Calculator für Android hat einen Kegelrechner, der mit zwei Durchmessern oder mit dem Winkel beginnt. Er zeigt halben Winkel, Kegelwinkel, Verhältnis 1:x und (D − d) ÷ L und zeichnet D, d, L und den Winkel, damit du sie mit deiner Zeichnung vergleichen kannst. Er rechnet in mm oder Zoll. Mit dem Pro-Kauf schreibt die App den Schlichtschnitt für den Kegel für Fanuc, Siemens oder Haas.

Als Nächstes ein Gewinde? Nimm den [G76 Gewinderechner](../g76-threading-calculator/).
