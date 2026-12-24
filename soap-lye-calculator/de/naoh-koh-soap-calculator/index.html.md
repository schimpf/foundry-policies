# Natronlauge und Kalilauge im Seifenrechner: NaOH oder KOH

> Wie viel NaOH oder KOH ein Seifenrezept braucht, was KOH-Reinheit und Dual-Lauge ändern, mit Rechenbeispiel für dieselben Öle.

- Web: https://werkalio.com/soap-lye-calculator/de/naoh-koh-soap-calculator/
- App: Seifenrechner: Laugenrechner, https://werkalio.com/soap-lye-calculator/de/index.md
Natriumhydroxid (NaOH, Natronlauge) und Kaliumhydroxid (KOH, Kalilauge) machen beide aus Ölen Seife, brauchen aber unterschiedliche Gewichte. Diese Seite erklärt, wie du ein Rezept von der einen auf die andere umstellst, was die KOH-Reinheit an der Zahl ändert und wie ein Rezept mit Dual-Lauge die Menge aufteilt.

## Warum die Gewichte abweichen

Jedes Öl hat zwei Verseifungszahlen (SAP-Werte): Gramm NaOH und Gramm KOH, die mit 1 Gramm Öl vollständig reagieren. Der KOH-Wert ist größer, weil ein KOH-Teilchen mehr wiegt als ein NaOH-Teilchen. Die molaren Massen betragen etwa 56,11 g/mol für KOH und 40,00 g/mol für NaOH, das ergibt ein Verhältnis von 1,403. Die App nutzt dieses Verhältnis, wenn du ein eigenes Öl anlegst und nur einen der beiden Werte einträgst. Übliche Ölwerte folgen ihm eng. Olivenöl hat 0,135 für NaOH und 0,190 für KOH.

NaOH nimmt man für feste Seife. KOH nimmt man für weiche und flüssige Seife.

## Die Formeln

Für eine Laugenart:

1. Addiere für jedes Öl Ölgewicht × Verseifungszahl, aus der NaOH-Spalte oder der KOH-Spalte.
2. Multipliziere mit (1 minus Überfettung in % ÷ 100).
3. Teile bei KOH durch die Reinheit als Bruch. KOH mit 90 % Reinheit braucht die Menge geteilt durch 0,9.

Bei einem Rezept mit Dual-Lauge wählst du den NaOH-Anteil. Die NaOH-Menge ist der volle NaOH-Wert × Überfettungsfaktor × NaOH-Anteil. Die KOH-Menge ist der volle KOH-Wert × Überfettungsfaktor × (1 minus NaOH-Anteil) ÷ Reinheit.

## KOH-Reinheit

KOH-Flocken werden mit etwas Wasser und Carbonat verkauft, deshalb steht auf dem Etikett eine Reinheit. Die App beginnt bei 90 % und lässt jeden Wert über 0 bis 100 zu. Nimm die Angabe vom Etikett oder aus dem Sicherheitsdatenblatt deines Lieferanten. Eine falsche Reinheit ändert das Laugengewicht direkt: Bei 90 % Reinheit brauchst du 11 % mehr Flocken als bei 100 %.

NaOH gilt in der App als 100 % rein, wie in den meisten Seifenrechnern. Ist dein NaOH weniger rein, prüfe die Angaben des Lieferanten.

## Rechenbeispiel

Das Rezept hat 700 g Olivenöl und 300 g Kokosöl (76°), 5 % Überfettung und Wasser mit 33 % der Öle (330 g).

Volle Lauge ohne Überfettung:

- NaOH: 700 × 0,135 + 300 × 0,183 = 149,4 g
- KOH: 700 × 0,190 + 300 × 0,257 = 210,1 g

| Laugenwahl | Rechnung | Lauge | Wasser | Konzentration |
| --- | --- | --- | --- | --- |
| Nur NaOH | 149,4 × 0,95 | 141,9 g | 330 g | 30,1 % |
| Nur KOH, 90 % rein | 210,1 × 0,95 ÷ 0,9 | 221,8 g | 330 g | 40,2 % |
| 80 % NaOH, 20 % KOH | 113,5 g NaOH + 44,4 g KOH | 157,9 g | 330 g | 32,4 % |

Dieselbe Wassermenge ergibt mit KOH eine stärkere Laugenlösung, weil das Laugengewicht höher ist. Viele Seifensieder wählen das Wasser deshalb nach der Laugenkonzentration. In der App kannst du zwischen Wasser als Prozent der Öle und Wasser als Laugenkonzentration wechseln. Mit Konzentration gilt: Wasser = Lauge × (100 − Konzentration) ÷ Konzentration.

## Bereiche, die die App prüft

Die App zeigt einen Hinweis, wenn die Laugenkonzentration unter 20 % oder über 50 % liegt und wenn das Wasser unter 25 % oder über 50 % der Öle liegt. Das Beispiel mit nur KOH liegt mit 40,2 % im Bereich.

Hat ein Öl keine Verseifungszahl für die gewählte Lauge, stoppt die App und nennt das Öl. Eigene Öle akzeptieren NaOH-Werte von 0,05 bis 0,30 und KOH-Werte von 0,07 bis 0,42, sodass ein Tippfehler wie 1,35 statt 0,135 vor dem Speichern auffällt.

## Sicherheit

NaOH und KOH sind beide ätzend für Haut und Augen (siehe die Einträge Sodium hydroxide und Potassium hydroxide im NIOSH Pocket Guide to Chemical Hazards). Trage Handschuhe und Schutzbrille, gib die Lauge ins Wasser und teste einen kleinen Ansatz, wenn du die Laugenart wechselst. Verseifungszahlen unterscheiden sich je nach Lieferant, vergleiche die Ergebnisse deshalb mit den Daten deines Lieferanten.

Die Grundlagen der Berechnung stehen auf der Seite [Seifenrechner](../soap-lye-calculator/), die einen Rechner hat. Die Rolle des Überfettungsfaktors behandelt [Seifenrechner Überfettung](../superfat-calculator-soap/).

## In der App nutzen

Soap Lye Calculator für Android hat einen Schalter für die Laugenart mit NaOH, KOH und Dual-Lauge, ein Feld für die KOH-Reinheit und ein Feld für den NaOH-Anteil. Die App enthält Verseifungszahlen für NaOH und KOH von 55 Ölen und Butterarten, funktioniert ohne Empfang und speichert deine Rezepte auf deinem Handy.
