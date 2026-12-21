# Bildwinkel Rechner: Objektiv nach Brennweite

> So berechnest du den horizontalen, vertikalen und diagonalen Bildwinkel eines Objektivs aus Sensorgröße und Brennweite. Mit Rechner und Tabelle.

- Web: https://werkalio.com/lens-field-of-view-calc/de/lens-field-of-view/
- App: Lens FoV Calc: Schärfentiefe, https://werkalio.com/lens-field-of-view-calc/de/index.md
Der Bildwinkel eines Objektivs ist der Winkel der Szene, der auf den Sensor fällt. Er hängt nur von zwei Zahlen ab: der Brennweite des Objektivs und der Größe des Sensors. Blende und Fokusentfernung ändern ihn nicht (abgesehen vom leichten Focus Breathing bei manchen Objektiven).

## Die Formel

Für eine Seite des Sensors gilt:

**Bildwinkel = 2 × arctan(Seite ÷ (2 × Brennweite))**

Nimm die Sensorbreite für den horizontalen Winkel, die Höhe für den vertikalen und die Diagonale für den diagonalen. Die Diagonale ist die Wurzel aus Breite² + Höhe². Objektivhersteller geben den diagonalen Bildwinkel an, ein „50 mm, 46,8°“-Objektiv nennt also den Diagonalwert an Vollformat.

## Rechner

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/de/lens-field-of-view/

## Beispiel: 50 mm an Vollformat

Ein Vollformatsensor misst 36 × 24 mm, mit einer Diagonale von 43,27 mm.

- Horizontal: 2 × arctan(36 ÷ 100) = 39,6°
- Vertikal: 2 × arctan(24 ÷ 100) = 27,0°
- Diagonal: 2 × arctan(43,27 ÷ 100) = 46,8°

Setzt du dasselbe 50-mm-Objektiv an einen APS-C-Sensor (23,5 × 15,6 mm), sinkt der horizontale Winkel auf 26,4°. Das Objektiv hat sich nicht geändert. Der Sensor sieht nur einen kleineren Teil des Bildkreises.

## Bildwinkel an Vollformat nach Brennweite

| Brennweite | Horizontal | Vertikal | Diagonal |
|---|---|---|---|
| 24 mm | 73,7° | 53,1° | 84,0° |
| 35 mm | 54,4° | 37,9° | 63,4° |
| 50 mm | 39,6° | 27,0° | 46,8° |
| 85 mm | 23,9° | 16,1° | 28,6° |
| 135 mm | 15,2° | 10,2° | 18,2° |

Der Winkel schrumpft mit wachsender Brennweite immer langsamer. Von 24 mm auf 50 mm sinkt der horizontale Winkel um etwa 34°. Von 85 mm auf 135 mm sinkt er um etwa 9°.

## Cropfaktor

Der Cropfaktor vergleicht einen Sensor über die Diagonale mit Vollformat:

**Cropfaktor = 43,27 mm ÷ Sensordiagonale**

| Sensor | Größe | Cropfaktor |
|---|---|---|
| Vollformat | 36 × 24 mm | 1,0 |
| APS-C (Nikon, Sony, Fujifilm) | 23,5 × 15,6 mm | 1,53 |
| Micro Four Thirds | 17,3 × 13,0 mm | 2,0 |
| 1-Zoll-Typ | 13,2 × 8,8 mm | 2,73 |

Multipliziere die Brennweite mit dem Cropfaktor, um die Vollformat-Brennweite mit gleichem Bildwinkel zu erhalten. Ein 50-mm-Objektiv an APS-C (1,53) bildet wie ein 76,5-mm-Objektiv an Vollformat ab. Ein 25-mm-Objektiv an Micro Four Thirds bildet wie ein 50-mm-Objektiv an Vollformat ab. Die Äquivalenz gilt nur für den Winkel. Schärfentiefe und Lichtstärke folgen der echten Blende und der echten Sensorfläche.

## Häufige Fehler

- Die auf dem Objektiv aufgedruckte Brennweite ohne die Sensorgröße zu verwenden. Dasselbe Objektiv ergibt an jedem Sensor einen anderen Winkel.
- Horizontale und diagonale Winkel beim Vergleich von Objektivdaten zu verwechseln. Prüfe, welchen ein Datenblatt angibt.
- Ein Zoom nur an den Endstellungen zu betrachten. Der Winkel bei 70 mm und bei 200 mm an einem 70-200-mm-Objektiv unterscheidet sich um fast den Faktor drei.
- Die Pixelmaße des Sensors zu verwenden. Die Formel braucht die physische Größe in Millimetern.

## Unterwegs prüfen mit Lens FoV Calc

Lens FoV Calc ist eine Android-App, die diese Rechnung für eine Datenbank aus 63 Sensoren und 286 Objektiven von Sony, Canon, Nikon, Fujifilm, Panasonic, OM System, Leica, Pentax, DJI und anderen durchführt. Du wählst einen Sensor und ein Objektiv, bewegst den Brennweitenregler im echten Bereich dieses Objektivs und liest den horizontalen, vertikalen und diagonalen Bildwinkel mit einem Diagramm ab. Der Cropfaktor wird für den gewählten Sensor angezeigt. Fehlt ein Objektiv oder Sensor, kannst du ein eigenes mit Brennweite und Sensorgröße anlegen.

Die App funktioniert offline und behält alles auf dem Gerät. Ergebnisse lassen sich als Text teilen. Dieselben Zahlen siehst du auch im Widget für dein Favoriten-Kit auf dem Startbildschirm, und dieselbe Ansicht dient für Schärfentiefe und [Hyperfokaldistanz](../hyperfocal-distance-calculator/). Zu den Schärfegrenzen siehe den Leitfaden zum [Schärfentiefe Rechner](../depth-of-field-calculator/).
