# Legasthenie Schrift: Schriftgröße und Abstand berechnen

> Berechne, wie viele Bildschirmseiten ein Text mit größerer Schrift, mehr Buchstaben-, Wort- und Zeilenabstand braucht. Mit Rechenbeispiel.

- Web: https://apps.schimpf.es/dyslexia-reader-android/de/dyslexia-font-size-spacing-calculator/
- App: Legasthenie Reader: Lesehilfe, https://apps.schimpf.es/dyslexia-reader-android/de/index.md
## So wird gerechnet

Größere Schrift und mehr Abstand bedeuten weniger Zeichen pro Zeile und weniger Zeilen pro Bildschirm. Der Rechner zählt beides.

- Zeichen pro Zeile = abrunden( Textbreite / (Schriftgröße × Breite pro Zeichen) ).
- Breite pro Zeichen = 0,5 + Buchstabenabstand + ein Sechstel des zusätzlichen Wortabstands, in em.
- Zeilen pro Bildschirm = abrunden( Texthöhe / (Schriftgröße × Zeilenhöhe) ).
- Bildschirmseiten = aufrunden( Zeichen / (Zeichen pro Zeile × Zeilen pro Bildschirm) ).

Die Abstandsregeln folgen den Reglern im Legasthenie Reader. Der Buchstabenabstand ist ein Prozentwert eines em, von 0 bis 20. Der Wortabstand ist zusätzlicher Platz bei jedem Leerzeichen, von 0 bis 100. Compose kennt keinen Wortabstand, deshalb gibt die App jedem Leerzeichen 0,3 em Buchstabenabstand pro 100 %. Etwa jedes sechste Zeichen ist ein Leerzeichen, daher das Sechstel oben. Die Schriftgröße reicht von 14 bis 40 sp, die Zeilenhöhe vom 1,2- bis 3,0-Fachen der Schriftgröße.

Die durchschnittliche Zeichenbreite von 0,5 em ist eine Schätzung. Die Schriften unterscheiden sich: Lexend und OpenDyslexic laufen breiter, deshalb liegt die echte Seitenzahl höher.

## Rechenbeispiel

Ein Buch mit 50.000 Wörtern hat etwa 300.000 Zeichen. Die Textfläche misst 328 × 560 dp. Standard in der App: 20 sp, Zeilenhöhe 1,6, kein zusätzlicher Abstand.

Standard:
1. Breite pro Zeichen: 0,5 em, also 10 dp. Zeichen pro Zeile: abrunden(328 / 10) = 32.
2. Zeilenhöhe: 20 × 1,6 = 32 dp. Zeilen pro Bildschirm: abrunden(560 / 32) = 17.
3. 32 × 17 = 544 Zeichen pro Bildschirm. 300.000 / 544 = 551,5, also 552 Bildschirmseiten.

Deine Einstellungen: 24 sp, Zeilenhöhe 2,0, Buchstabenabstand 5 %, Wortabstand 40 %.
1. Breite pro Zeichen: 0,5 + 0,05 + 0,4 × 0,3 / 6 = 0,57 em, also 13,68 dp. Zeichen pro Zeile: abrunden(328 / 13,68) = 23.
2. Zeilenhöhe: 24 × 2,0 = 48 dp. Zeilen pro Bildschirm: abrunden(560 / 48) = 11.
3. 23 × 11 = 253 Zeichen pro Bildschirm. 300.000 / 253 = 1.185,8, also 1.186 Bildschirmseiten.

Das sind 634 Seiten mehr, 115 % mehr.

## Was der Rechner nicht berücksichtigt

- Absätze, Überschriften und kurze Zeilen, die Seiten hinzufügen.
- Zeilenumbrüche, die am Zeilenende etwas Platz verschenken.
- Ränder und Statusleiste. Miss deine eigene Textfläche, wenn du eine genauere Zahl brauchst.
- Welche Einstellung dir beim Lesen hilft. Probiere sie an echtem Text aus. Die App hat je einen Regler für Buchstaben-, Wort- und Zeilenabstand, drei Schriften (Lexend, OpenDyslexic und Atkinson Hyperlegible) und Leseprofile für Hintergrund und Kontrast. Eine Lesezeile blendet die Zeilen um die gelesene Zeile ab.

An interactive calculator is on the web page: https://apps.schimpf.es/dyslexia-reader-android/de/dyslexia-font-size-spacing-calculator/
