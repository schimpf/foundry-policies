# 24V Kabel Rechner: Kabellänge maximal je AWG Größe

> 24V Kabel Rechner für 12V, 24V und 48V. Zeigt, wie weit eine AWG Größe reicht, bevor der Spannungsfall Ihren Zielwert überschreitet.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/de/24v-wire-gauge-calculator/
- App: Wire Gauge: AWG Rechner, https://apps.schimpf.es/offline-wire-gauge-calculator/de/index.md
## So wird die Antwort berechnet

Der Rechner legt den erlaubten Spannungsfall in Volt fest und teilt ihn durch den Spannungsfall, den jeder Fuß Leitung verursacht.

- Erlaubter Spannungsfall = Zielwert % / 100 × Versorgungsspannung
- Maximale einfache Länge = erlaubter Spannungsfall / (2 × I × R)
- I ist der Strom in Ampere, R der Leitungswiderstand in Ohm je Fuß

Der Widerstand kommt aus der öffentlichen AWG-Durchmesserformel und dem spezifischen Widerstand von weichgeglühtem Kupfer bei 20 °C. Aluminium hat 61 % der Leitfähigkeit von Kupfer. Der Faktor 2 zählt Hin- und Rückleiter.

Bei doppelter Spannung verdoppelt sich der erlaubte Spannungsfall in Volt, und der Strom halbiert sich bei gleicher Leistung. Die maximale Länge wird viermal so groß.

## Rechenbeispiel

Eine Last von 20 A an 24 V, Kupfer, Zielwert 3 %. Der erlaubte Spannungsfall ist 0,72 V.

| Größe | Maximale einfache Länge |
|---|---|
| 12 AWG | 11,3 ft (3,5 m) |
| 10 AWG | 18,0 ft (5,5 m) |
| 8 AWG | 28,7 ft (8,7 m) |
| 6 AWG | 45,6 ft (13,9 m) |
| 4 AWG | 72,4 ft (22,1 m) |

Für 10 AWG: 0,72 / (2 × 20 × 0,000999) = 18,0 ft.

Dieselben 480 W an 12 V ziehen 40 A und reichen mit 10 AWG nur 4,5 ft (1,4 m) weit. Bei 48 V sind es 10 A und 72,1 ft (22,0 m).

## Was der Rechner nicht prüft

Dieses Werkzeug prüft nur den Spannungsfall. Der Leiter muss den Strom auch tragen und zur Sicherung oder zum Schutzschalter passen. Offline Wire Gauge Calculator übernimmt den Rest ohne Empfang:

- DC-Voreinstellungen für 12 V und 24 V, mit Größen ab 18 AWG
- Dimensionierung nach Spannungsfall, mit der NEC Strombelastbarkeit als Untergrenze und den Widerständen aus Kapitel 9 Tabelle 8
- Abminderung für Umgebungstemperatur und Zahl der Leiter
- Schutzschaltergröße und die Regel für 125 % Dauerlast
- maximale Last für einen gewählten Leiter und eine Länge

Die Ergebnisse sind Schätzwerte. Prüfen Sie sie anhand der örtlichen Vorschriften und der zuständigen Behörde.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/de/24v-wire-gauge-calculator/
