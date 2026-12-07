# NEC 690.7: Tabelle oder Voc-Koeffizient im Vergleich

> NEC 690.7 Stringauslegung mit dem Faktor aus Tabelle 690.7(A) und mit dem Voc-Koeffizienten vergleichen: wie viele Module jede Methode erlaubt.

- Web: https://apps.schimpf.es/solar-string-voltage-check/de/nec-table-or-coefficient-calculator/
- App: String Check: Stringrechner, https://apps.schimpf.es/solar-string-voltage-check/de/index.md
NEC 690.7 erlaubt zwei Wege, die Voc für kaltes Wetter zu korrigieren. Beide ergeben unterschiedliche Werte für Voc kalt, und der Unterschied kann ein Modul im String kosten.

Quelle: NFPA 70, National Electrical Code, Ausgabe 2020, Abschnitt 690.7(A). Nummerierung und Wortlaut unterscheiden sich zwischen den Ausgaben, und lokale Behörden können sie ändern.

## So wird gerechnet

- Koeffizientenmethode: Voc kalt = Voc × (1 + Koeffizient / 100 × (Tmin − 25))
- Tabellenmethode: Voc kalt = Voc × Faktor aus Tabelle 690.7(A) für die tiefste erwartete Umgebungstemperatur

Die Tabelle hat für jedes 5-°C-Band einen Faktor, von 1,02 (24 bis 20 °C) bis 1,25 (-36 bis -40 °C). Bei einer Temperatur mit Nachkommastelle gilt die kältere Zeile. Die Tabelle gilt für kristalline und multikristalline Siliziummodule und endet bei -40 °C.

Für jede Methode ist die maximale Modulanzahl nach Voc die maximale Eingangsspannung des Wechselrichters geteilt durch Voc kalt, abgerundet.

## Rechenbeispiel

Modul-Voc 45 V, Koeffizient -0,26 %/°C, Tmin -20 °C, Wechselrichter maximal 1000 V.

| Methode | Faktor | Voc kalt je Modul | Maximale Modulanzahl |
|---|---|---|---|
| Koeffizient | 1,117 | 50,27 V | 19 |
| Tabelle 690.7(A) | 1,18 | 53,10 V | 18 |

Die Tabelle liegt 2,84 V je Modul höher. Bei 19 Modulen sind das 1008,9 V gegen 955,0 V, die Tabellenmethode lehnt also das 19. Modul ab.

## Was der Rechner nicht zeigt

Die App nutzt den Datenblatt-Koeffizienten, wenn das Modul einen hat, und greift nur auf die Tabelle zurück, wenn der Voc-Koeffizient fehlt. Sie deckt außerdem ab:

- Vmp kalt und Vmp heiß gegen den MPPT-Bereich
- IEC-Modus mit optionalem Sicherheitszuschlag auf Voc kalt
- Minimale und maximale Modulanzahl pro String für jeden MPPT-Eingang
- Einen PDF-Bericht mit jedem Wert, Grenzwert und jeder Reserve

Bei der zuständigen Stelle des Projekts nachfragen, welche Methode sie akzeptiert.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/de/nec-table-or-coefficient-calculator/
