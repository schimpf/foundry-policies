# Brennweite berechnen: Motiv formatfüllend aufnehmen

> Berechne die Brennweite, mit der ein Motiv bestimmter Breite aus einer Entfernung ins Bild passt, samt Bildwinkel für deinen Sensor.

- Web: https://werkalio.com/lens-field-of-view-calc/de/focal-length-calculator/
- App: Lens FoV Calc: Schärfentiefe, https://werkalio.com/lens-field-of-view-calc/de/index.md
Vor einem Shooting kennst du oft zwei Dinge: wie breit die Szene ist und wie weit du entfernt stehen kannst. Eine Gruppe von vier Personen ist etwa 4 m breit, und der Zaun hält dich bei 8 m. Aus diesen Zahlen und der Sensorgröße ergibt sich die Brennweite.

## So kommt das Ergebnis zustande

Ein Objektiv bildet eine Szene der Breite W in der Entfernung D über die Brennweite f auf einen Sensor der Breite w ab, mit W ÷ D = w ÷ f. Nach dem Objektiv aufgelöst:

**f = w × D ÷ W**

Nimm die lange Sensorseite für ein Querformat und die kurze für ein Hochformat. Der Bildwinkel folgt dann aus derselben Formel wie in der App, 2 × arctan(Seite ÷ (2 × f)). Die Kleinbild-äquivalente Brennweite ist f mal Cropfaktor, also 43,27 mm geteilt durch die Sensordiagonale.

## Rechenbeispiel

Eine Gruppe von 4 m Breite, aus 8 m Entfernung mit einer Vollformatkamera im Querformat (36 × 24 mm) fotografiert.

- Brennweite: 36 × 8 ÷ 4 = 72 mm
- Bildhöhe in 8 m: 24 ÷ 36 × 4 = 2,67 m
- Horizontaler Bildwinkel: 2 × arctan(36 ÷ 144) = 28,1°

Die nächsten gängigen Objektive sind 70 mm oder ein 24-70-mm-Zoom am langen Ende. Mit 70 mm deckt das Bild etwa 4,1 m ab, die Gruppe passt also mit etwas Rand hinein.

An einem APS-C-Sensor (23,5 × 15,6 mm) braucht derselbe Ausschnitt 23,5 × 8 ÷ 4 = 47 mm, was an Vollformat 72 mm entspricht.

## Was der Rechner weglässt

Die Formel nimmt an, dass das Motiv weit genug entfernt ist, sodass die Fokusentfernung den Winkel nicht ändert. Im Nahbereich verlieren viele Objektive beim Fokussieren etwas Brennweite (Focus Breathing), das echte Bild ist dann weiter als berechnet. Weitwinkel dehnen die Bildränder. Die Seite korrigiert das nicht.

Lens FoV Calc arbeitet mit einer Datenbank aus 63 Sensoren und 286 Objektiven und zeigt den horizontalen, vertikalen und diagonalen Bildwinkel für den echten Brennweitenbereich jedes Objektivs, sodass du siehst, ob ein Zoom deinen Ausschnitt erreicht. Dieselbe Ansicht zeigt die Schärfentiefe bei deiner Entfernung und Blende. Die App funktioniert offline.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/de/focal-length-calculator/
