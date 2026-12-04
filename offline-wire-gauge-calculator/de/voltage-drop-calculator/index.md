# Spannungsfall berechnen: Rechner für Leitungsquerschnitt

> Spannungsfall berechnen für Gleichstrom, einphasig und dreiphasig: der kleinste Leitungsquerschnitt (AWG), der Ihren Zielwert einhält.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/de/voltage-drop-calculator/
- App: Wire Gauge: AWG Rechner, https://apps.schimpf.es/offline-wire-gauge-calculator/de/index.md
## So wird die Antwort berechnet

Der Rechner probiert jede Leitergröße von klein nach groß und stoppt bei der ersten, deren Spannungsfall innerhalb Ihres Zielwerts liegt.

- Spannungsfall in Volt = Faktor × L × I × R
- Faktor: 2 für DC und einphasiges AC (der Strom fließt hin und zurück), 1,732 (√3) für dreiphasiges AC
- L ist die einfache Länge in Fuß (1 ft = 0,3048 m), I der Strom in Ampere, R der Leitungswiderstand in Ohm je Fuß
- Erlaubter Spannungsfall = Zielwert % / 100 × Versorgungsspannung

Der Widerstand kommt aus der öffentlichen AWG-Durchmesserformel und dem spezifischen Widerstand von weichgeglühtem Kupfer bei 20 °C. Aluminium hat 61 % der Leitfähigkeit von Kupfer, sein Widerstand ist bei gleicher Größe also etwa 1,64-mal so hoch. NFPA 70 (der NEC), Ausgabe 2023, nennt 3 % für einen Endstromkreis und 5 % für Zuleitung und Endstromkreis zusammen, in Hinweisen (Informational Notes) zu den Artikeln 210 und 215. Diese Hinweise sind keine Vorschrift, Sie können also einen strengeren Zielwert setzen.

## Rechenbeispiel

Ein einphasiger Stromkreis mit 240 V führt 32 A über 100 ft (30,5 m) einfache Länge, Kupfer, Zielwert 3 %.

- Erlaubter Spannungsfall: 3 % × 240 V = 7,2 V
- Hin- und Rückweg, 2 × 100 ft × 32 A = 6400 ft·A, mal R der jeweiligen Größe

| Größe | Spannungsfall (V) | Spannungsfall (%) | Innerhalb 3 %? |
|---|---|---|---|
| 14 AWG | 16,16 | 6,73 | Nein |
| 12 AWG | 10,16 | 4,24 | Nein |
| 10 AWG | 6,39 | 2,66 | Ja |
| 8 AWG | 4,02 | 1,68 | Ja |

Die kleinste Größe, die besteht, ist 10 AWG (5,26 mm²) mit einem Spannungsfall von 6,39 V (2,66 %).

## Was der Rechner nicht prüft

Dieses Werkzeug prüft nur den Spannungsfall. Der Leiter muss den Strom auch tragen, und 32 A bei 125 % für eine Dauerlast ergeben einen Bemessungsstrom von 40 A, der eine größere Leitergröße als 10 AWG verlangen kann. Offline Wire Gauge Calculator prüft alles zusammen und zeigt, was die Größe bestimmt hat:

- Strombelastbarkeit nach NEC Tabelle 310.16 oder 310.17, mit Abminderung für Umgebungstemperatur und Zahl der Leiter
- die Regel für 125 % Dauerlast und die Grenzen für kleine Leiter nach 240.4(D)
- die Anschlusstemperatur nach 110.14(C)
- AC-Reaktanz und Leistungsfaktor aus Kapitel 9 Tabelle 9 sowie den DC-Widerstand aus Tabelle 8
- maximale Länge für einen gewählten Leiter und maximale Last für einen gewählten Leiter und eine Länge

Die Ergebnisse sind Schätzwerte. Prüfen Sie sie anhand der örtlichen Vorschriften und der zuständigen Behörde.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/de/voltage-drop-calculator/
