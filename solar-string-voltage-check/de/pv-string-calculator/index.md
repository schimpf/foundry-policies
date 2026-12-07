# Stringrechner PV: Voc, Vmp und MPPT-Spannung prüfen

> Stringrechner für Photovoltaik: Voc kalt, Vmp heiß und maximale Modulanzahl pro String berechnen, mit Formeln und Rechenbeispiel.

- Web: https://apps.schimpf.es/solar-string-voltage-check/de/pv-string-calculator/
- App: String Check: Stringrechner, https://apps.schimpf.es/solar-string-voltage-check/de/index.md
Ein Stringrechner prüft, ob eine Anzahl von Modulen in Reihe bei der kältesten und der heißesten Auslegungstemperatur innerhalb der Spannungsgrenzen des Wechselrichters bleibt. Diese Seite zeigt die drei Prüfungen, die Formeln, ein Rechenbeispiel und einen Rechner, den du direkt hier nutzen kannst.

## Die drei Prüfungen der Stringauslegung

Datenblätter nennen Voc und Vmp bei 25 °C (STC). Die Spannung steigt bei kalten Zellen und sinkt bei heißen. Ein String wird deshalb an beiden Extremen geprüft.

| Prüfung | Wert | Grenze | Besteht, wenn |
|---|---|---|---|
| Voc kalt | Voc bei der tiefsten Auslegungstemperatur, mal Modulanzahl | Maximale Eingangsspannung des Wechselrichters | Wert höchstens so hoch wie die Grenze |
| Vmp kalt | Vmp bei der tiefsten Auslegungstemperatur, mal Modulanzahl | Obergrenze des MPPT-Bereichs | Wert höchstens so hoch wie die Grenze |
| Vmp heiß | Vmp bei der höchsten Zelltemperatur, mal Modulanzahl | Untergrenze des MPPT-Bereichs | Wert mindestens so hoch wie die Grenze |

Die Reserve ist der Abstand zur Grenze in Volt. Die Reserve in Prozent ist dieser Abstand geteilt durch die Grenze. Eine negative Reserve fällt durch.

## Formeln

Die Temperaturkoeffizienten haben die Einheit %/°C und sind bei Siliziummodulen negativ.

1. Temperaturkorrigierte Voc (Voc kalt je Modul) = Voc × (1 + Koeffizient Voc / 100 × (Tmin − 25))
2. Vmp kalt je Modul = Vmp × (1 + Koeffizient Vmp / 100 × (Tmin − 25))
3. Vmp heiß je Modul = Vmp × (1 + Koeffizient Vmp / 100 × (Tmax + Zellerwärmung − 25))
4. Stringwert = Modulanzahl pro String × Wert je Modul

Tmin ist die tiefste Auslegungstemperatur der Luft. Tmax ist die höchste Umgebungstemperatur. Die Zellerwärmung gibt an, um wie viel heißer die Zellen als die Luft werden. Die App startet mit einem Auslegungsbereich von -10 bis 40 °C und einer Zellerwärmung von 30 °C. Alle drei Werte an den Standort anpassen.

Fehlt im Datenblatt der Voc-Koeffizient, nutzt der Modus NEC 690.7 stattdessen die Korrekturtabelle. Siehe [NEC 690.7 Stringauslegung](../nec-690-7-string-sizing/). Der IEC-Modus multipliziert die korrigierte Voc mit 1 + Sicherheitszuschlag / 100.

## Maximale und minimale Modulanzahl pro String

Jede Grenze ergibt eine Schranke.

- Maximum nach Voc = maximale Eingangsspannung des Wechselrichters ÷ Voc kalt je Modul, abgerundet
- Maximum nach Vmp = Obergrenze des MPPT-Bereichs ÷ Vmp kalt je Modul, abgerundet
- Minimum = Untergrenze des MPPT-Bereichs ÷ Vmp heiß je Modul, aufgerundet

Die maximale Modulanzahl pro String ist das kleinere der beiden Maxima. Ist das Minimum größer als das Maximum, passt keine Stringlänge zu dieser Kombination aus Modul und Wechselrichter.

## Rechenbeispiel

Modul: Voc 41,5 V, Vmp 34,5 V, Voc-Koeffizient -0,27 %/°C, Vmp-Koeffizient -0,34 %/°C.
Wechselrichter: maximale Eingangsspannung 600 V, MPPT-Bereich 200 bis 500 V.
Auslegung: -10 °C bis 40 °C, Zellerwärmung 30 °C.

1. Faktor Voc kalt = 1 + (-0,27 / 100) × (-10 − 25) = 1,0945. Voc kalt je Modul = 41,5 × 1,0945 = 45,42 V.
2. Faktor Vmp kalt = 1 + (-0,34 / 100) × (-35) = 1,119. Vmp kalt je Modul = 34,5 × 1,119 = 38,61 V.
3. Faktor Vmp heiß = 1 + (-0,34 / 100) × (40 + 30 − 25) = 0,847. Vmp heiß je Modul = 34,5 × 0,847 = 29,22 V.
4. Maximum nach Voc = 600 ÷ 45,42 = 13,2, also 13.
5. Maximum nach Vmp = 500 ÷ 38,61 = 12,95, also 12.
6. Minimum = 200 ÷ 29,22 = 6,84, also 7.

Gültige Strings haben 7 bis 12 Module. Vmp kalt bestimmt hier die Obergrenze.

Ergebnis für 12 Module:

| Prüfung | Wert | Grenze | Reserve |
|---|---|---|---|
| Voc kalt | 545,06 V | 600 V | 54,94 V (9,16 %) |
| Vmp kalt | 463,27 V | 500 V | 36,73 V (7,35 %) |
| Vmp heiß | 350,66 V | 200 V | 150,66 V (75,33 %) |

Bei 13 Modulen beträgt Vmp kalt 501,87 V. Das sind 1,87 V über der MPPT-Grenze, die Prüfung fällt durch, obwohl Voc kalt noch besteht.

## Ausprobieren

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/de/pv-string-calculator/

## Dieselbe Prüfung in der App

String Check: Stringrechner führt diese drei Prüfungen für jeden MPPT-Eingang aus. Modul und Wechselrichter wählen, die Modulanzahl pro String einstellen und bestanden oder durchgefallen mit der Reserve in Volt und Prozent ablesen. Die App zeigt die minimale und die maximale Modulanzahl pro String, und Übernehmen setzt jeden MPPT-Eingang auf eine gültige Länge. Passt keine Länge, nennt das Ergebnis den Grenzwert, der sie verhindert.

- Bis zu 60 Module pro String und 20 parallele Strings je MPPT-Eingang
- Modi NEC 690.7 und IEC, einmal in den Einstellungen festlegen oder je Prüfung ändern
- Eingebaute Module und Wechselrichter sowie eigene Einträge mit Voc, Vmp, Isc, Imp, Koeffizienten und MPPT-Bereich
- PDF-Bericht mit jedem Wert, Grenzwert und jeder Reserve
- Funktioniert offline und ohne Konto

Die eingebauten Werte sind typische Datenblattwerte. Vor dem Einbau mit dem Datenblatt des genauen Modells und mit den geltenden Vorschriften vergleichen.
