# Hyperfokaldistanz Rechner und Formel

> Hyperfokaldistanz berechnen für Sensor, Brennweite und Blende. Formel, Rechenbeispiele, Hyperfokal Tabelle und Rechner.

- Web: https://werkalio.com/lens-field-of-view-calc/de/hyperfocal-distance-calculator/
- App: Lens FoV Calc: Schärfentiefe, https://werkalio.com/lens-field-of-view-calc/de/index.md
Die Hyperfokaldistanz ist die Fokusentfernung, bei der alles von der halben Entfernung bis unendlich ausreichend scharf ist. Landschaftsfotografen stellen damit einmal scharf und halten einen Stein im Vordergrund und den Horizont zugleich scharf.

## Die Formel

**H = f² ÷ (N × c) + f**

- f ist die Brennweite in Millimetern.
- N ist die Blendenzahl (8 bei f/8).
- c ist der Zerstreuungskreis in Millimetern, der größte Unschärfefleck, der noch wie ein Punkt aussieht.

Fokussierst du auf H, liegt der Fernpunkt im Unendlichen. Der Nahpunkt ist H ÷ 2. Alles von H ÷ 2 bis unendlich gilt als scharf.

Manche Quellen verwenden H = f² ÷ (N × c) ohne das abschließende + f. Der Unterschied ist die Brennweite selbst, die neben H winzig ist (50 mm bei fast 11 m). Lens FoV Calc rechnet sie mit.

## Rechner

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/de/hyperfocal-distance-calculator/

## Der Zerstreuungskreis entscheidet

Es gibt keinen einzig richtigen Zerstreuungskreis. Er hängt von der Sensorgröße, der Druck- oder Bildschirmgröße und dem Betrachtungsabstand ab. Eine verbreitete Regel ist die Sensordiagonale geteilt durch 1500, und das ist der Standard in Lens FoV Calc.

| Sensor | Diagonale | Zerstreuungskreis (Diagonale ÷ 1500) |
|---|---|---|
| Vollformat | 43,27 mm | 0,0288 mm |
| APS-C (Nikon, Sony, Fujifilm) | 28,2 mm | 0,0188 mm |
| Micro Four Thirds | 21,6 mm | 0,0144 mm |
| 1-Zoll-Typ | 15,9 mm | 0,0106 mm |

Ein kleinerer Sensor hat einen kleineren Zerstreuungskreis, daher ergeben gleiche Brennweite und Blende eine größere Hyperfokaldistanz. Wenn du groß druckst oder Bilder bei 100 Prozent prüfst, nimm einen kleineren Wert, und die Hyperfokaldistanz wächst. Du kannst in der App einen eigenen Wert eingeben.

## Rechenbeispiel

Ein 35-mm-Objektiv bei f/8 an einer Vollformatkamera:

H = 35² ÷ (8 × 0,0288) + 35 = 1225 ÷ 0,2304 + 35 = 5351,8 mm, also 5,35 m.

Fokussiere auf 5,35 m. Alles von etwa 2,68 m bis unendlich ist ausreichend scharf.

Dasselbe Objektiv mit derselben Blende an einer APS-C-Kamera (c = 0,0188 mm) ergibt H = 8,18 m. Der kleinere Sensor braucht für dieselben Einstellungen einen weiter entfernten Fokuspunkt.

## Hyperfokal Tabelle für Vollformat

Zerstreuungskreis 0,0288 mm.

| Brennweite | f/8 | f/11 |
|---|---|---|
| 24 mm | 2,52 m | 1,84 m |
| 35 mm | 5,35 m | 3,90 m |
| 50 mm | 10,90 m | 7,94 m |

Die Distanz wächst mit dem Quadrat der Brennweite. Von 24 mm auf 50 mm (etwas mehr als das Doppelte) steigt sie auf mehr als das Vierfache. Eine Blendenstufe weiter schließen (f/8 auf f/11) senkt sie um etwa 27 Prozent.

## Anwendung vor Ort

1. Wähle den größten Bildwinkel, der zur Szene passt. Eine kürzere Brennweite ergibt eine nähere Hyperfokaldistanz.
2. Wähle eine Blende. Weit über f/11 hinaus macht Beugung an einem kleinen Sensor das Bild weicher, die zusätzliche Schärfentiefe kostet also Schärfe.
3. Berechne H und fokussiere dort. Viele Objektive haben keine Entfernungsskala, schätze die Distanz also in Schritten oder nutze die Entfernungsanzeige der Kamera.
4. Prüfe den Nahpunkt. Liegt dein Vordergrund näher als H ÷ 2, blende weiter ab, nimm eine kürzere Brennweite oder fokussiere etwas näher und akzeptiere einen weicheren Horizont.

Etwas hinter H zu fokussieren bringt nichts, denn der Fernpunkt ist schon unendlich und der Nahpunkt rückt weg.

## Hyperfokaldistanz in Lens FoV Calc

Lens FoV Calc ist eine Android-App, die H für jeden Sensor, jede Brennweite und jede Blende berechnet. Die Regler bleiben im echten Brennweitenbereich und bei der größten Blende des Objektivs, das du aus der Datenbank mit 63 Sensoren und 286 Objektiven wählst. Das Ergebnis zeigt die Hyperfokaldistanz zusammen mit Nahpunkt, Fernpunkt und [Bildwinkel](../lens-field-of-view/), in Metern oder Fuß.

Mit Pro exportiert die App eine Hyperfokaltabelle für ein Objektiv als CSV oder Text, damit du die Zahlen ohne App dabeihast. Das Widget auf dem Startbildschirm zeigt Hyperfokaldistanz und Bildwinkel deines Favoriten-Kits. Alles läuft offline, und keine Daten verlassen das Gerät. Wie die Fokusentfernung die Schärfe in anderen Entfernungen verändert, steht im Leitfaden zum [Schärfentiefe Rechner](../depth-of-field-calculator/).
