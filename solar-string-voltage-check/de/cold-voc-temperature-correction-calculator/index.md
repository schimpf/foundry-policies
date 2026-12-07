# Voc Rechner: Leerlaufspannung bei Kälte berechnen

> Voc bei tiefster Auslegungstemperatur berechnen und den String gegen die maximale Eingangsspannung des Wechselrichters prüfen.

- Web: https://apps.schimpf.es/solar-string-voltage-check/de/cold-voc-temperature-correction-calculator/
- App: String Check: Stringrechner, https://apps.schimpf.es/solar-string-voltage-check/de/index.md
Datenblätter nennen Voc bei 25 °C. Die Spannung steigt, wenn die Zellen kälter werden. Deshalb wird der String bei der tiefsten Temperatur geprüft, für die geplant wird.

## So wird gerechnet

Voc kalt je Modul = Voc × (1 + Voc-Koeffizient / 100 × (Tmin − 25))

Der Koeffizient hat die Einheit %/°C und ist bei Siliziummodulen negativ. Tmin ist die tiefste Auslegungstemperatur der Luft in °C. Der Stringwert ist die Modulanzahl mal Voc kalt. Der String besteht, wenn er höchstens so hoch ist wie die maximale Eingangsspannung des Wechselrichters. Ein String genau auf dem Grenzwert besteht.

Zwei Regeln ändern den Faktor:

- Ohne Voc-Koeffizient nutzt der Modus NEC 690.7 die Tabelle 690.7(A) aus NFPA 70, National Electrical Code, Ausgabe 2020. Die Tabelle endet bei -40 °C.
- Im IEC-Modus wird der korrigierte Wert mit 1 + Sicherheitszuschlag / 100 multipliziert.

## Rechenbeispiel

Modul-Voc 49,8 V, Koeffizient -0,25 %/°C, Tmin -20 °C, 18 Module, Wechselrichter maximal 1000 V.

- Faktor = 1 + (-0,25 / 100) × (-20 − 25) = 1,1125
- Voc kalt je Modul = 49,8 × 1,1125 = 55,40 V
- String = 18 × 55,40 = 997,25 V
- Reserve = etwa 2,8 V (0,28 %)

Der String besteht mit wenig Reserve. Mit einem 19. Modul sind es 1052,65 V, das liegt über dem Grenzwert. Das Maximum für dieses Modul ist 18.

## Was der Rechner nicht zeigt

Voc kalt ist eine von drei Stringprüfungen. Die App prüft außerdem:

- Vmp kalt gegen das Maximum des MPPT-Bereichs
- Vmp heiß gegen das Minimum des MPPT-Bereichs, mit Umgebungstemperatur plus Zellerwärmung
- Die minimale und die maximale Modulanzahl pro String
- Einen PDF-Bericht mit jedem Wert, Grenzwert und jeder Reserve

Die tiefste Temperatur verwenden, die die zuständige Stelle akzeptiert, und den Koeffizienten aus dem Datenblatt des genauen Modells.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/de/cold-voc-temperature-correction-calculator/
