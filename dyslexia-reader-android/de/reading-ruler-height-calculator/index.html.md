# Lesezeile hervorheben: Höhe des Lineals berechnen

> Lesezeile hervorheben: Berechne die Höhe des Lineals für deine Schriftgröße und Zeilenhöhe und wie viele Zeilen abgedunkelt bleiben (1 bis 5).

- Web: https://apps.schimpf.es/dyslexia-reader-android/de/reading-ruler-height-calculator/
- App: Legasthenie Reader: Lesehilfe, https://apps.schimpf.es/dyslexia-reader-android/de/index.md
## So wird gerechnet

Ein Zeilenfokus-Lineal ist ein Band aus Zeilen, das klar bleibt, während der Text darüber und darunter abgedunkelt wird. Die Bandhöhe richtet sich nach dem Text.

- Zeilenhöhe = Schriftgröße × Zeilenhöhen-Faktor.
- Bandhöhe = Lineal-Zeilen × Zeilenhöhe.
- Zeilen auf dem Bildschirm = abrunden( Texthöhe / Zeilenhöhe ).
- Abgedunkelte Zeilen = Zeilen auf dem Bildschirm - Lineal-Zeilen.
- Klarer Anteil des Bildschirms = Bandhöhe / Texthöhe.

Der Legasthenie Reader zeichnet das Lineal genauso. Das Band deckt 1 bis 5 Zeilen ab, das einfache Lineal deckt 2 Zeilen ab und dunkelt den Rest auf halbe Stärke ab. Die Schriftgröße reicht von 14 bis 40 sp, die Zeilenhöhe vom 1,2- bis 3,0-Fachen der Schriftgröße. Standard sind 20 sp bei 1,6.

## Rechenbeispiel

Textfläche mit 560 dp. Schriftgröße 20 sp, Zeilenhöhe 1,6, Lineal mit 2 Zeilen.

1. Zeilenhöhe: 20 × 1,6 = 32 dp.
2. Bandhöhe: 2 × 32 = 64 dp.
3. Zeilen auf dem Bildschirm: abrunden(560 / 32) = 17.
4. Abgedunkelte Zeilen: 17 - 2 = 15.
5. Klarer Anteil: 64 / 560 = 11,4 %.

Bei 1 Zeile ist das Band 32 dp hoch und 16 Zeilen sind abgedunkelt. Bei 5 Zeilen sind es 160 dp und 12 abgedunkelte Zeilen.

## Die Höhe wählen

- Eine Zeile gibt den stärksten Fokus. Dein Auge kann nicht in die nächste Zeile rutschen, sieht aber beim Weiterspringen auch die Zeile darunter nicht.
- Zwei oder drei Zeilen halten die gelesene Zeile und die davor oder danach im Blick. Viele Leser fangen dort an.
- Vier oder fünf Zeilen passen zu großer Schrift, bei der eine Zeile nur wenige Wörter enthält.

Probiere jede Höhe an einer Seite mit echtem Text. Der Lesekomfort ist bei jedem anders, und keine Zahl in diesem Rechner sagt ihn voraus.

## Was der Rechner nicht berücksichtigt

- Stärke der Abdunklung und Farbton. Beides kannst du in der App einstellen, und du kannst das Band an einem Griff ziehen oder mit Aktionen für Screenreader Zeile für Zeile verschieben.
- Die Schriftwahl. Lexend, OpenDyslexic und Atkinson Hyperlegible haben unterschiedliche Höhen, deshalb sieht derselbe sp-Wert verschieden aus.
- Die Anzeigeskalierung. Der Rechner setzt sp und dp gleich, was bei der Standard-Schriftgröße von Android stimmt. Eine größere System-Schriftgröße macht die Zeilen höher.

An interactive calculator is on the web page: https://apps.schimpf.es/dyslexia-reader-android/de/reading-ruler-height-calculator/
