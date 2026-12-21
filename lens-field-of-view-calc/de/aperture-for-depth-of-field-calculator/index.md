# Blende berechnen: Schärfentiefe Rechner rückwärts

> Berechne Blende und Fokusentfernung, damit alles zwischen Nahpunkt und Fernpunkt scharf bleibt, passend zu Sensor und Brennweite.

- Web: https://werkalio.com/lens-field-of-view-calc/de/aperture-for-depth-of-field-calculator/
- App: Lens FoV Calc: Schärfentiefe, https://werkalio.com/lens-field-of-view-calc/de/index.md
Die übliche Schärfentiefe-Berechnung geht von einer Blende und einer Fokusentfernung aus und liefert Nahpunkt und Fernpunkt. Dieser Rechner geht den umgekehrten Weg. Du gibst die nächste und die entfernteste Distanz ein, die scharf aussehen muss, und er liefert die Fokusentfernung und die Blendenzahl.

## So kommt das Ergebnis zustande

Mit Nahpunkt Dn und Fernpunkt Df ist die Fokusentfernung s das harmonische Mittel beider Werte: 1/s = (1/Dn + 1/Df) ÷ 2. Wer darauf fokussiert, legt Nahpunkt und Fernpunkt genau auf die gewählten Entfernungen. Liegt der Fernpunkt im Unendlichen, ist s doppelt so groß wie der Nahpunkt.

Die Hyperfokaldistanz H ergibt sich aus H − f = 2 × (s − f) ÷ (s × (1/Dn − 1/Df)), die Blendenzahl aus N = f² ÷ ((H − f) × c). Dabei ist f die Brennweite und c der Zerstreuungskreis, alle Längen in Millimetern. Der Rechner nimmt für c die Sensordiagonale geteilt durch 1500, wie die App. Weil die Schärfentiefe mit der Blendenzahl nur wächst, schlägt die Seite den kleinsten Drittelstufenwert vor, der auf dem genauen Ergebnis oder darüber liegt.

## Rechenbeispiel

Ein 35-mm-Objektiv an Vollformat (c = 0,0288 mm). Alles von 2 m bis 6 m soll scharf sein.

- Fokusentfernung: 2 ÷ (1/2 + 1/6) = 3 m
- Genaue Blendenzahl: f/7,2
- Vorgeschlagene Stufe: f/8

Kontrolle bei f/8: H = 5,34 m, und bei Fokus auf 3 m reicht der scharfe Bereich von 1,92 m bis 6,80 m. Das deckt die gewünschten 2 m bis 6 m ab.

## Wenn keine Blende reicht

Kleine Blenden verlieren Schärfe durch Beugung, und die Formel ignoriert das. Die Seite meldet ein Ergebnis als nicht erreichbar, wenn es eine Stufe über f/64 braucht. In der Praxis kosten Werte jenseits von f/16 bei Vollformat oder f/11 bei Micro Four Thirds schon etwas Detail. Eine kürzere Brennweite oder ein engerer Bereich ergibt eine kleinere Blendenzahl.

## Was der Rechner weglässt

Er nutzt eine Sensorgröße und den Standard-Zerstreuungskreis. Lens FoV Calc lässt dich einen eigenen Zerstreuungskreis festlegen, aus 286 Objektiven mit ihrer echten größten Blende wählen und Nahpunkt, Fernpunkt und Schärfentiefe für jeden Aufbau ablesen. Mit Pro exportiert die App eine Hyperfokaltabelle nach Blende als CSV oder Text.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/de/aperture-for-depth-of-field-calculator/
