# Schneidenradiuskompensation Rechner für die Drehmaschine

> Wie groß ist der Fehler durch den Schneidenradius an Kegel oder Fase ohne G41/G42? Punkte korrigieren und die richtige Schneidenlage finden.

- Web: https://werkalio.com/cnc-lathe-calculator/de/nose-radius-compensation/
- App: CNC Drehen Rechner, https://werkalio.com/cnc-lathe-calculator/de/index.md
Eine Drehplatte hat keine scharfe Spitze. Die Spitze ist gerundet, oft mit einem Radius von 0,4, 0,8 oder 1,2 mm. Beim Ermitteln der Werkzeugkorrekturen tastest du eine Seite dieser Rundung in X und eine andere in Z an. Die Steuerung führt dann eine **theoretische Schneidenspitze** dort, wo sich diese beiden Linien kreuzen, und dieser Punkt liegt nicht auf der Platte.

An einem Zylinder oder einer Planfläche spielt das keine Rolle. An Kegel, Fase oder Radius schneidet eine andere Stelle der Rundung, und die Fläche wird falsch.

## Rechner für den Fehler durch den Schneidenradius

Gib Anfang und Ende einer geraden Linie so ein, wie sie in der Zeichnung stehen: X als Durchmesser, Z als Position. Z wird zum Futter hin negativer.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/de/nose-radius-compensation/

## Die Fehlerformel

α ist der Winkel der Linie zur Z-Achse, r der Schneidenradius. Steigt die Linie zum Futter hin an (Außendrehen, Durchmesser wächst, während Z negativ wird), ist der Fehler senkrecht zur Fläche

**e = r × (sin α + cos α − 1)**

Das Ergebnis ist Material, das am Teil stehen bleibt. Es ist bei 0° und 90° null und bei 45° am größten. Fällt die Linie in die andere Richtung, lautet die Formel e = r × (cos α − sin α − 1). Das Ergebnis ist negativ, das Werkzeug schneidet also zu tief. Bei einer Bohrung sind die beiden Fälle gespiegelt.

Um den Fehler ohne Kompensation zu beseitigen, verschiebe die Linie um einen dieser Werte:

- In X (Radiuswert): e ÷ cos α
- In Z: e ÷ sin α

| Winkel α | Fehler bei r = 0,4 | Fehler bei r = 0,8 | Fehler bei r = 1,2 |
|---|---|---|---|
| 15° | 0,090 mm | 0,180 mm | 0,270 mm |
| 30° | 0,146 mm | 0,293 mm | 0,439 mm |
| 45° | 0,166 mm | 0,331 mm | 0,497 mm |
| 60° | 0,146 mm | 0,293 mm | 0,439 mm |

## Beispiel: eine 45°-Fase

Außendrehen, r = 0,8 mm, von X18 Z0 nach X20 Z-1.

- Fehler: 0,331 mm Material bleiben stehen
- Versatz in X: 0,469 mm im Radius, also 0,937 mm im Durchmesser
- Korrigierte Linie: X17.063 Z0 nach X19.063 Z-1

Die korrigierte Linie muss noch an die nächste Fläche anschließen. Hier muss sie weiterlaufen, bis sie den Durchmesser 20 mm erreicht, das ist etwa bei Z-1,469. Prüfe beide Enden der Linie dort, wo sie auf eine Planfläche oder einen Durchmesser treffen.

## Stattdessen G41 und G42 nutzen

Mit der Schneidenradiuskompensation (SRK) übernimmt das die Steuerung. Du programmierst die Zeichnungspunkte, trägst Radius und Schneidenlage in die Korrekturtabelle ein und schaltest die Kompensation per G-Code ein.

| Bearbeitung (Werkzeugträger hinter der Drehmitte, X nach oben) | Code | Schneidenlage |
|---|---|---|
| Außendrehen Richtung Futter | G42 | 3 |
| Ausdrehen Richtung Futter | G41 | 2 |

Die Schneidenlagen folgen den Richtungen der theoretischen Schneidenspitze in der **Bedienungsanleitung der Fanuc-Drehmaschine**. Ein Werkzeugträger vor der Drehmitte und andere Schnittrichtungen ändern das Bild, prüfe deine Lage also in der Anleitung deiner Maschine.

Aus der Praxis:

- Schalte die Kompensation mit einer Geradenbewegung im Freien vor der Kontur ein und danach mit G40 aus.
- Die Anfahrbewegung sollte länger als der Schneidenradius sein.
- Ein Innenradius, der kleiner als der Schneidenradius ist, lässt sich nicht schneiden, und viele Steuerungen geben einen Alarm aus.
- Nie beides anwenden. Wenn du die Punkte von Hand verschiebst, rufe nicht zusätzlich G41 oder G42 auf.

## Schneidenradius und Oberfläche

Derselbe Radius bestimmt bei einem Vorschub f in mm pro Umdrehung die theoretische Rauheit:

**Ra ≈ f² ÷ (32 × r) × 1000** (Ergebnis in µm)

Mit f = 0,2 und r = 0,8 ist Ra etwa 1,56 µm. Das ist eine geometrische Schätzung. Die echte Oberfläche hängt auch von Platte, Maschine und Werkstoff ab.

## In der App

Die App CNC Lathe Calculator für Android berechnet den Fehler, den Versatz in X und Z und die korrigierten Punkte für Außen- und Bohrungsbearbeitung. Sie nennt G41 oder G42 und die Schneidenlage und schätzt Ra, wenn du einen Vorschub eingibst.

Siehe auch den [Kegelrechner zum Drehen](../lathe-taper-calculator/) und den [G76 Gewinderechner](../g76-threading-calculator/).
