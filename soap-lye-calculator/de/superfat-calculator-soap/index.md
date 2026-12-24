# Seifenrechner Überfettung: Lauge bei jedem Prozentwert

> Wie die Überfettung die Laugenmenge im Seifenrezept ändert: Formel, Tabelle von 0 bis 30 % für ein Rezept und die Warngrenzen der App.

- Web: https://werkalio.com/soap-lye-calculator/de/superfat-calculator-soap/
- App: Seifenrechner: Laugenrechner, https://werkalio.com/soap-lye-calculator/de/index.md
Die Überfettung ist der Anteil der Öle, den die Lauge nicht verbraucht. Du legst sie bei der Berechnung des Rezepts fest, indem du weniger Lauge nimmst, als die Öle umsetzen könnten. Diese Seite zeigt die Formel und wie sich das Laugengewicht für ein Beispielrezept ändert.

## Die Formel

1. Berechne die Lauge, die mit allen Ölen reagieren würde: Addiere für jedes Öl Ölgewicht × Verseifungszahl.
2. Multipliziere mit (1 minus Überfettung ÷ 100).

Bei 5 % Überfettung ist der Faktor 0,95. Bei 0 % ist der Faktor 1, die Lauge passt dann genau zu den Ölen. Das Wasser geht in diese Rechnung nicht ein. Es ändert die Konzentration, aber nicht das Laugengewicht.

Verseifungszahlen sind in Gramm Lauge pro Gramm Öl angegeben und unterscheiden sich je nach Lieferant. Die Überfettung ist nur so genau wie diese Werte. Fünf Prozent auf dem Papier können im Stück etwas mehr oder weniger sein.

## Ein Rezept bei verschiedenen Überfettungen

Das Rezept hat 700 g Olivenöl und 300 g Kokosöl (76°) und nutzt NaOH. Die volle Lauge ist 700 × 0,135 + 300 × 0,183 = 149,4 g.

| Überfettung | Faktor | NaOH |
| --- | --- | --- |
| 0 % | 1,00 | 149,4 g |
| 3 % | 0,97 | 144,9 g |
| 5 % | 0,95 | 141,9 g |
| 8 % | 0,92 | 137,4 g |
| 10 % | 0,90 | 134,5 g |
| 20 % | 0,80 | 119,5 g |
| 30 % | 0,70 | 104,6 g |

Jedes zusätzliche Prozent Überfettung nimmt in diesem Rezept etwa 1,5 g Lauge weg. Von 5 % auf 8 % ändert sich die Lauge um 4,5 g, was auf einer Küchenwaage, die nur ganze Gramm anzeigt, leicht danebengeht. Wiege die Lauge auf einer Waage, die auf 0,1 g genau anzeigt.

## Was die App prüft

Die App startet ein neues Rezept bei 5 % und wendet diese Regeln an.

- Unter 0 % zeigt die App einen Fehler. Eine negative Überfettung bedeutet mehr Lauge, als die Öle umsetzen können, und die Seife bliebe ätzend.
- Ab 100 % wird die Eingabe abgelehnt.
- Über 30 % zeigt die App einen Hinweis, weil ein großer Teil des Öls unverseift im Stück bleibt.
- Jeder Wert zwischen 0 % und 30 % wird akzeptiert, und du entscheidest.

Die Überfettung gilt auch für Rezepte mit Dual-Lauge. Die Verminderung wird auf den NaOH-Teil und auf den KOH-Teil angewendet.

## Das Ergebnis lesen

Prüfe nach dem Einstellen der Überfettung die übrigen Zahlen auf dem Ergebnisbildschirm. Die Laugenkonzentration zeigt Lauge ÷ (Lauge + Wasser), und die App warnt, wenn sie außerhalb von 20 % bis 50 % liegt. Für das Beispiel mit 5 % Überfettung und 33 % Wasser beträgt die Konzentration 30,1 %. Bei 30 % Überfettung sinkt die Lauge auf 104,6 g, und dieselben 330 g Wasser ergeben 24,1 %. Eine Änderung der Überfettung verschiebt die Konzentration, auch wenn das Wasser gleich bleibt. Schau dir deshalb beide Zahlen an, wenn du Fassungen eines Rezepts vergleichst.

Die Qualitätswerte der Öle (Härte, Reinigung, Schaum, Cremigkeit, INS) hängen nicht von der Überfettung ab. Es sind gewichtete Durchschnitte der gewählten Öle.

## Überfettung für jedes Rezept festlegen

Die Überfettung ist eine Einstellung jedes Rezepts, zwei gespeicherte Rezepte können also verschiedene Werte nutzen. Wenn du ein Rezept auf eine neue Ansatzgröße umrechnest, wird jedes Ölgewicht mit demselben Faktor multipliziert, und die Lauge ergibt sich aus den neuen Gewichten bei gleichem Überfettungsprozentsatz. Ein Ansatz von 1000 g, auf 1500 g umgerechnet, multipliziert jede Menge mit 1,5.

## Sicherheit und Genauigkeit

Lauge ist ätzend (siehe den Eintrag Sodium hydroxide im NIOSH Pocket Guide to Chemical Hazards). Trage Handschuhe und Schutzbrille, gib die Lauge ins Wasser und mach einen kleinen Testansatz, nachdem du die Überfettung oder ein Öl geändert hast. Gibt dein Lieferant Verseifungszahlen für ein Öl an, nimm diese statt der mitgelieferten.

Die vollständige Berechnung von Lauge und Wasser mit einem Rechner findest du unter [Seifenrechner](../soap-lye-calculator/). Den Unterschied zwischen NaOH und KOH beschreibt [Natronlauge und Kalilauge im Seifenrechner](../naoh-koh-soap-calculator/).

## In der App nutzen

Soap Lye Calculator für Android hat in jedem Rezept ein Feld für die Überfettung. Ändere sie, und Lauge, Wasser, Ansatzgewicht und Konzentration aktualisieren sich sofort. Die App funktioniert offline, enthält Verseifungszahlen für NaOH und KOH von 55 Ölen und Butterarten und lässt dich eigene Öle anlegen.
