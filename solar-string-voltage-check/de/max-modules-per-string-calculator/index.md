# Maximale Stringgröße: Module pro String berechnen

> Modulanzahl pro String aus Voc kalt, Vmp kalt und Vmp heiß berechnen. MPPT-Spannung prüfen, mit Rechenbeispiel zur Wechselrichter-Auslegung.

- Web: https://apps.schimpf.es/solar-string-voltage-check/de/max-modules-per-string-calculator/
- App: String Check: Stringrechner, https://apps.schimpf.es/solar-string-voltage-check/de/index.md
Der Rechner liefert einen Bereich. Das Maximum kommt aus den beiden oberen Grenzen, das Minimum aus der Untergrenze des MPPT-Bereichs.

## So wird gerechnet

Jeder Modulwert wird mit den Koeffizienten aus dem Datenblatt (in %/°C) auf die Temperatur korrigiert.

- Voc kalt = Voc × (1 + Voc-Koeffizient / 100 × (Tmin − 25))
- Vmp kalt = Vmp × (1 + Vmp-Koeffizient / 100 × (Tmin − 25))
- Vmp heiß = Vmp × (1 + Vmp-Koeffizient / 100 × (Tmax + Zellerwärmung − 25))

Jede Grenze ergibt dann eine Schranke.

- Maximum nach Voc = maximale Eingangsspannung des Wechselrichters ÷ Voc kalt, abgerundet
- Maximum nach Vmp = Obergrenze des MPPT-Bereichs ÷ Vmp kalt, abgerundet
- Minimum = Untergrenze des MPPT-Bereichs ÷ Vmp heiß, aufgerundet

Die maximale Modulanzahl pro String ist das kleinere der beiden Maxima. Ist das Minimum größer, passt keine Stringlänge. Fehlt im Datenblatt der Voc-Koeffizient, nutzt der Modus NEC 690.7 die Tabelle 690.7(A) aus NFPA 70, National Electrical Code, Ausgabe 2020. Der IEC-Modus multipliziert Voc kalt mit 1 + Sicherheitszuschlag / 100.

## Rechenbeispiel

Modul: Voc 37 V, Vmp 31 V, Voc-Koeffizient -0,28 %/°C, Vmp-Koeffizient -0,35 %/°C. Wechselrichter: maximal 1000 V, MPPT-Bereich 250 bis 800 V. Auslegungsbereich -15 bis 35 °C, Zellerwärmung 30 °C.

- Voc kalt = 37 × 1,112 = 41,14 V, also 1000 ÷ 41,14 = 24,3 und damit 24 Module
- Vmp kalt = 31 × 1,14 = 35,34 V, also 800 ÷ 35,34 = 22,6 und damit 22 Module
- Vmp heiß = 31 × 0,86 = 26,66 V, also 250 ÷ 26,66 = 9,4 und damit 10 Module

Gültige Strings haben 10 bis 22 Module. Vmp kalt bestimmt das Maximum. Bei 22 Modulen beträgt Vmp kalt 777,48 V, also 22,52 V unter dem Grenzwert. Bei 23 Modulen sind es 812,82 V, der String fällt durch.

## Was der Rechner nicht zeigt

Er prüft einen Modultyp an einem Wechselrichter. Die App deckt zusätzlich ab:

- Bestanden oder durchgefallen mit der Reserve in Volt und Prozent für jeden MPPT-Eingang
- Mehrere MPPT-Eingänge mit eigener Modul- und Stringanzahl
- Eingebaute Module und Wechselrichter sowie eigene Einträge
- Einen PDF-Bericht mit jedem Wert, Grenzwert und jeder Reserve

Das Ergebnis mit den Datenblättern der genauen Modelle und mit den Vorschriften vergleichen, die für das Projekt gelten.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/de/max-modules-per-string-calculator/
