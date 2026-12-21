# Schärfentiefe Rechner: Nahpunkt und Fernpunkt

> Schärfentiefe berechnen: Nahpunkt, Fernpunkt und Gesamtbereich für Sensor, Brennweite, Blende und Entfernung. Formeln, Beispiele, Rechner.

- Web: https://werkalio.com/lens-field-of-view-calc/de/depth-of-field-calculator/
- App: Lens FoV Calc: Schärfentiefe, https://werkalio.com/lens-field-of-view-calc/de/index.md
Die Schärfentiefe ist der Entfernungsbereich, der auf einem Foto ausreichend scharf aussieht. Eine Kamera fokussiert nur auf eine Entfernung, und die Schärfe nimmt zu beiden Seiten allmählich ab. Die Schärfentiefe ist die Zone, in der diese Unschärfe unter einem gewählten Grenzwert bleibt, dem Zerstreuungskreis.

## Vier Dinge bestimmen sie

- **Blende.** Eine größere Blendenzahl (f/11 statt f/2,8) ergibt mehr Schärfentiefe.
- **Brennweite.** Ein längeres Objektiv ergibt bei gleicher Motiventfernung weniger.
- **Motiventfernung.** Näheres Fokussieren ergibt weniger.
- **Sensorgröße.** Bei gleicher Brennweite, Blende und Entfernung hat ein kleinerer Sensor einen kleineren Zerstreuungskreis und damit weniger Schärfentiefe. Wer dieselbe Szene vom selben Standort mit einer kürzeren Brennweite an diesem Sensor einfängt, bekommt mehr.

## Die Formeln

Zuerst die Hyperfokaldistanz H = f² ÷ (N × c) + f, mit f als Brennweite, N als Blendenzahl und c als Zerstreuungskreis, alle Längen in Millimetern. Für eine Motiventfernung s gilt:

- **Nahpunkt = s × (H − f) ÷ (H + s − 2f)**
- **Fernpunkt = s × (H − f) ÷ (H − s)**
- **Schärfentiefe = Fernpunkt − Nahpunkt**

Ist s gleich H oder größer, liegt der Fernpunkt im Unendlichen und die Schärfentiefe hat kein Ende. Der Rechner und die App zeigen das als unendlich an.

## Rechner

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/de/depth-of-field-calculator/

## Beispiel 1: Porträtobjektiv bei offener Blende

85 mm bei f/1,8, Motiv in 2 m, Vollformat (c = 0,0288 mm).

H = 85² ÷ (1,8 × 0,0288) + 85 = 139,5 m.

- Nahpunkt: 1,97 m
- Fernpunkt: 2,03 m
- Schärfentiefe: etwa 5,5 cm

Fokussierst du auf das Auge, liegt die Nasenspitze schon außerhalb der Schärfezone. Deshalb blenden Porträtfotografen bei Gruppenbildern auf f/2,8 oder f/4 ab.

## Beispiel 2: Normalobjektiv bei mittlerer Entfernung

50 mm bei f/2,8, Motiv in 3 m, Vollformat.

H = 31,05 m.

- Nahpunkt: 2,74 m
- Fernpunkt: 3,32 m
- Schärfentiefe: 0,58 m

Hier liegen 26 cm der Zone vor dem Fokuspunkt und 32 cm dahinter. Nah an der Kamera ist die Aufteilung fast gleich, und mit wachsender Entfernung fällt mehr der Zone hinter das Motiv. Bei der Hyperfokaldistanz ist der Nahpunkt die halbe Fokusentfernung.

## Welchen Zerstreuungskreis du nehmen solltest

Die Rechnung braucht einen Wert für c. Lens FoV Calc nimmt standardmäßig die Sensordiagonale geteilt durch 1500:

| Sensor | Zerstreuungskreis |
|---|---|
| Vollformat | 0,0288 mm |
| APS-C (Nikon, Sony, Fujifilm) | 0,0188 mm |
| Micro Four Thirds | 0,0144 mm |
| 1-Zoll-Typ | 0,0106 mm |

Das Ergebnis beschreibt normales Betrachten, und die Schärfe lässt an den Grenzen allmählich nach. Wenn du stark beschneidest oder bei 100 Prozent auf einem hochauflösenden Sensor prüfst, nimm ein kleineres c, dann schrumpft die Schärfentiefe. Die Werte gehen außerdem davon aus, dass das Objektiv bei der gewählten Blende scharf ist. Jenseits von etwa f/11 macht Beugung an kleinen Sensoren das ganze Bild weicher, unabhängig von der Schärfentiefe.

## Praktische Regeln

1. Für Landschaften fokussierst du auf die [Hyperfokaldistanz](../hyperfocal-distance-calculator/), wenn alles von der halben Distanz bis unendlich scharf sein soll.
2. Für Porträts wählst du die Blende nach der Tiefe, die du bei der Motiventfernung brauchst, und vergleichst dann Nahpunkt und Fernpunkt mit dem Gesicht oder der Gruppe.
3. Bei Makro und Nahaufnahmen beträgt die Schärfentiefe bei großer Blendenöffnung wenige Millimeter. Rechne vor der Aufnahme nach.
4. Beim Video kannst du hinterher nicht neu fokussieren, also prüfe die berechnete Zone vor der Aufnahme.

## Schärfentiefe in Lens FoV Calc

Lens FoV Calc ist eine Android-App, die Nahpunkt, Fernpunkt und Schärfentiefe aus Sensor, Objektiv, Brennweite, Blende und Motiventfernung berechnet. Die Werte ändern sich mit den Schiebereglern, und Nahpunkt und Fernpunkt erscheinen auf einer Entfernungsskala neben dem Diagramm des [Bildwinkels](../lens-field-of-view/). Die Objektivdatenbank enthält 286 Objektive und 63 Sensoren, mit dem echten Brennweitenbereich und der größten Blende jedes Objektivs. Du kannst zwischen Metern und Fuß wechseln, einen eigenen Zerstreuungskreis festlegen und das Ergebnis als Text teilen.

Mit Pro vergleicht die App zwei Aufbauten nebeneinander, zum Beispiel 35 mm bei f/4 und 50 mm bei f/5,6, und speichert Kits für deine Ausrüstung. Die App funktioniert offline.
