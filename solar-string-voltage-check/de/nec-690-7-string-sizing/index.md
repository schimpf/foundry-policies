# NEC 690.7 Stringauslegung: Voc-Tabelle und Faktoren

> NEC 690.7 Korrekturfaktoren für Voc mit Tabelle 690.7(A), Koeffizientenmethode und Rechenbeispiel zur Stringauslegung.

- Web: https://apps.schimpf.es/solar-string-voltage-check/de/nec-690-7-string-sizing/
- App: String Check: Stringrechner, https://apps.schimpf.es/solar-string-voltage-check/de/index.md
NEC 690.7 legt die maximale Spannung einer PV-Anlage fest. Die Voc des Moduls muss für die tiefste erwartete Temperatur korrigiert, mit der Anzahl der Module in Reihe multipliziert und höchstens auf die maximale Eingangsspannung des Geräts begrenzt werden. Diese Seite listet die Korrekturfaktoren auf und zeigt die Rechnung für die Stringauslegung.

Quelle: NFPA 70, National Electrical Code, Ausgabe 2020, Abschnitt 690.7(A). Nummerierung und Wortlaut unterscheiden sich zwischen den Ausgaben, und lokale Behörden können sie ändern. Die Ausgabe prüfen, die in der jeweiligen Rechtsordnung gilt. In Europa gilt die NEC nicht. Für Projekte dort bietet die App den IEC-Modus.

## Zwei Wege, Voc zu korrigieren

1. Datenblatt-Koeffizient. Nennt das Datenblatt des Moduls einen Temperaturkoeffizienten der Voc, ihn mit der tiefsten erwarteten Umgebungstemperatur verwenden.
2. Tabelle 690.7(A). Hat das Modul keinen Voc-Koeffizienten, die Voc mit dem Faktor aus der Tabelle multiplizieren. Die Tabelle gilt für kristalline und multikristalline Siliziummodule.

Die Koeffizientenmethode ist die übliche, weil fast jedes Datenblatt den Koeffizienten nennt.

## Koeffizientenmethode

Voc kalt je Modul = Voc × (1 + Koeffizient / 100 × (Tmin − 25))

Der Koeffizient hat die Einheit %/°C und ist negativ. Tmin ist die tiefste erwartete Umgebungstemperatur in °C.

Beispiel: Voc 41,5 V, Koeffizient -0,27 %/°C, Tmin -10 °C.

- Faktor = 1 + (-0,27 / 100) × (-10 − 25) = 1,0945
- Voc kalt = 41,5 × 1,0945 = 45,42 V

## Korrekturfaktoren aus Tabelle 690.7(A)

| Tiefste erwartete Umgebungstemperatur (°C) | Faktor |
|---|---|
| 24 bis 20 | 1,02 |
| 19 bis 15 | 1,04 |
| 14 bis 10 | 1,06 |
| 9 bis 5 | 1,08 |
| 4 bis 0 | 1,10 |
| -1 bis -5 | 1,12 |
| -6 bis -10 | 1,14 |
| -11 bis -15 | 1,16 |
| -16 bis -20 | 1,18 |
| -21 bis -25 | 1,20 |
| -26 bis -30 | 1,21 |
| -31 bis -35 | 1,23 |
| -36 bis -40 | 1,25 |

Bei einer Temperatur mit Nachkommastelle gilt die kältere Zeile. Die Tabelle endet bei -40 °C. Darunter ist der Koeffizient des Moduls nötig.

Beispiel: dasselbe Modul ohne Koeffizient, Tmin -10 °C. Faktor 1,14, also Voc kalt = 41,5 × 1,14 = 47,31 V. Das sind 1,89 V je Modul mehr als bei der Koeffizientenmethode, weil die Tabelle vorsichtig rechnet.

## Von Voc kalt zur Modulanzahl pro String

Maximale Modulanzahl pro String = maximale Eingangsspannung des Wechselrichters ÷ Voc kalt je Modul, abgerundet.

Bei einem Wechselrichter mit 600 V und 45,42 V Voc kalt je Modul: 600 ÷ 45,42 = 13,2, also 13 Module. Mit dem Tabellenfaktor: 600 ÷ 47,31 = 12,7, also 12 Module. Die Tabellenmethode kostet hier ein Modul.

Das ist nur die Grenze nach Voc. Der String muss außerdem Vmp kalt unter der Obergrenze des MPPT-Bereichs und Vmp heiß über der Untergrenze halten. Die Formeln und ein vollständiges Beispiel stehen im Leitfaden [Stringrechner PV](../pv-string-calculator/).

## Die echte Grenze prüfen

- Die tiefste Temperatur verwenden, die die zuständige Stelle akzeptiert. Manche nutzen das ASHRAE-Extremminimum, andere einen lokalen Tiefstwert.
- Für die Voc-Prüfung die maximale Eingangsspannung des Wechselrichters verwenden.
- Den Datenblatt-Koeffizienten des genauen Modulmodells verwenden.
- Abrunden ist die sichere Richtung. Ein String genau auf dem Grenzwert besteht.

## NEC 690.7 Stringauslegung in der App

String Check: Stringrechner hat einen Modus NEC 690.7. Er korrigiert Voc kalt mit dem Datenblatt-Koeffizienten. Hat ein Modul keinen Voc-Koeffizienten, nutzt er die Tabelle 690.7(A) bis -40 °C. Das Ergebnis zeigt Voc kalt gegen die maximale Eingangsspannung des Wechselrichters mit der Reserve in Volt und Prozent und nennt die minimale und maximale Modulanzahl pro String. NEC 690.7 lässt sich in den Einstellungen als Standardnorm festlegen. Eine einzelne Prüfung kann auf den IEC-Modus wechseln, der einen optionalen Sicherheitszuschlag auf Voc kalt addiert.

Die App ist eine Rechenhilfe. Ihre Werte mit dem Datenblatt des Moduls und den Vorschriften vergleichen, die für das Projekt gelten.
