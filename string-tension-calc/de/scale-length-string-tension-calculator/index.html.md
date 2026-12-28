# Mensur Rechner für Saitenzug bei anderer Mensur

> Saitenzug auf zwei Mensuren vergleichen, etwa 648 und 686 mm bei Gitarre oder 864 und 889 mm bei Bass, für jede Saite.

- Web: https://werkalio.com/string-tension-calc/de/scale-length-string-tension-calculator/
- App: String Calc: Saitenzug Rechner, https://werkalio.com/string-tension-calc/de/index.md
## So wird gerechnet

Der Rechner nutzt die Formel, die D'Addario im „String Tension Guide“ veröffentlicht, einmal für jede Mensur:

**T = UW × (2 × L × F)² / 386,4**

T ist der Zug in Pfund, UW das Gewicht der Saite in Pfund je Zoll, L die Mensur in Zoll und F die Frequenz in Hertz, mit A4 = 440 Hz (ISO 16).

Die Mensur geht quadratisch ein. Bei gleicher Saite und gleichem Ton ist das Verhältnis der beiden Züge deshalb (B / A)². Dieser Prozentwert ist für jede Saite und jeden Satz gleich. Die zweite Zeile rechnet den Unterschied in Halbtöne um: 12 × log2(B / A).

## Beispiel: 648 mm gegen 686 mm

1. 27 Zoll / 25,5 Zoll = 1,0588
2. 1,0588² = 1,121, der Zug steigt also um 12,1 %
3. Ein Satz .010 bis .046 in E-Standard geht von 46,6 kg auf 52,2 kg
4. 12 × log2(1,0588) = 1,0, einen Halbton tiefer fühlt sich die 686er Gitarre also etwa an wie E-Standard auf 648 mm

| Mensuren | Änderung des Zugs |
|---|---|
| 648 auf 629 mm (25,5 auf 24,75 Zoll) | 5,8 % weniger |
| 648 auf 686 mm (25,5 auf 27 Zoll) | 12,1 % mehr |
| 864 auf 889 mm, Bass (34 auf 35 Zoll) | 6 % mehr |
| 864 auf 762 mm, Bass (34 auf 30 Zoll) | 22,1 % weniger |

## Bariton-Stimmung

In diesem Rechner und in der App liegt die Bariton-Stimmung fünf Halbtöne unter Standard, die tiefste Saite einer 6-saitigen Gitarre ist also H1 (im Rechner B1). Ein Satz .010 bis .046 hat in dieser Stimmung auf 686 mm zusammen 29,3 kg, weit unter den 46,6 kg von E-Standard auf 648 mm. Die längere Mensur allein gleicht das nicht aus, du brauchst auch dickere Saiten. Ändere die Stärken in der Tabelle, um zu sehen, was sie bringen.

## Was der Rechner nicht berücksichtigt

Die Ergebnisse sind Schätzungen. Die Gewichte der umwickelten Saiten sind unser eigenes Modell für Nickelwicklung, und Marken unterscheiden sich. Die Mensur verändert auch die Bundabstände und die Greifweite, was die Zahlen nicht zeigen. Prüfe, ob die Saiten, die du kaufst, lang genug für die längere Mensur sind.

Die Android-App String Calc funktioniert ohne Internet. Du stellst dort Mensur, Stärken und Töne ein und speicherst bis zu 3 Sätze mit Namen. Pro als Einmalkauf bringt beliebig viele Sätze, den Vergleich zweier gespeicherter Sätze und Multiscale, bei dem Bass- und Diskantseite eines Fanned-Fret-Halses eigene Mensuren haben.

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/de/scale-length-string-tension-calculator/
