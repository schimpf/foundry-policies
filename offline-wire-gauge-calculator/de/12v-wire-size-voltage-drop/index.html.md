# 12V 24V Kabel Rechner: Kabelquerschnitt und Spannungsfall

> Kabelquerschnitt für 12V und 24V berechnen: Formel für den Spannungsfall, ein Rechenbeispiel und die maximale Kabellänge je AWG Größe.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/de/12v-wire-size-voltage-drop/
- App: Wire Gauge: AWG Rechner, https://apps.schimpf.es/offline-wire-gauge-calculator/de/index.md
Bei 12 V ist schon ein kleiner Spannungsverlust ein großer Teil der Versorgung. 0,6 V Spannungsfall sind bei 12 V 5 %, bei 240 V nur 0,25 %. Deshalb wird der Kabelquerschnitt bei 12 V und 24 V meist zuerst nach dem Spannungsfall bestimmt und danach auf Strombelastbarkeit geprüft. Diese Seite zeigt die Formel, ein Rechenbeispiel und eine Tabelle mit maximalen Längen.

## Spannungsfall berechnen: Formel für Gleichstrom

Der Strom fließt auf einem Leiter hin und auf dem anderen zurück. Deshalb zählt der Widerstand der doppelten einfachen Länge.

1. Spannungsfall in Volt: Spannungsfall = 2 × L × I × R
2. Spannungsfall in Prozent: Spannungsfall / Versorgungsspannung × 100
3. Erlaubter Spannungsfall in Volt: Zielwert % / 100 × Versorgungsspannung
4. Maximale einfache Länge: L max = erlaubter Spannungsfall / (2 × I × R)

Dabei ist L die einfache Länge in Fuß (1 ft = 0,3048 m), I der Strom in Ampere und R der Leitungswiderstand in Ohm je Fuß (der Tabellenwert je 1000 ft geteilt durch 1000). Bei Gleichstrom ergibt Watt geteilt durch Volt den Strom in Ampere.

Ein üblicher Zielwert sind 3 % für einen Endstromkreis. NFPA 70 (der NEC), Ausgabe 2023, nennt 3 % für einen Endstromkreis und 5 % für Zuleitung und Endstromkreis zusammen, in Hinweisen (Informational Notes) zu den Artikeln 210 und 215. Diese Hinweise sind keine Vorschrift. Ihr eigener Zielwert kann strenger sein, zum Beispiel für empfindliche Elektronik oder LED-Beleuchtung.

## Kupferwiderstand in den Beispielen

Die Werte gelten für massives Kupfer bei 20 °C. Sie sind aus der öffentlichen AWG-Durchmesserformel und dem spezifischen Widerstand von weichgeglühtem Kupfer berechnet. Wie sie entstehen, steht in der [AWG-mm²-Tabelle](../awg-to-mm2-chart/).

| AWG | Ω je 1000 ft |
|---|---|
| 12 | 1,59 |
| 10 | 0,999 |
| 8 | 0,628 |
| 6 | 0,395 |
| 4 | 0,248 |

## 12V Kabelquerschnitt berechnen: 240 W Last, 15 ft (4,6 m) von der Batterie

Ein 12-V-Verbraucher nimmt 240 W auf. Die Leitung ist 15 ft (4,6 m) lang, einfache Strecke. Kupfer, Zielwert 3 %.

1. Strom: 240 W / 12 V = 20 A.
2. Erlaubter Spannungsfall: 3 % × 12 V = 0,36 V.
3. Hin- und Rückweg: 2 × 15 ft = 30 ft. Mal den Strom: 30 × 20 = 600 ft·A.
4. Jede Größe probieren:

| AWG | Spannungsfall (V) | Spannungsfall (%) | Innerhalb 3 %? |
|---|---|---|---|
| 12 | 0,953 | 7,9 | Nein |
| 10 | 0,599 | 5,0 | Nein |
| 8 | 0,377 | 3,1 | Nein, 0,14 % darüber |
| 6 | 0,237 | 2,0 | Ja |
| 4 | 0,149 | 1,2 | Ja |

5. Die kleinste Größe, die besteht, ist 6 AWG (13,3 mm²). Spannungsfall bei 6 AWG: 600 × 0,000395 = 0,237 V oder 1,98 %.

8 AWG kommt auf 3,14 % und verfehlt den Zielwert von 3 %. Prüfen Sie deshalb jede Größe, bevor Sie runden.

## 12V 24V Kabel: maximale Kabellänge bei 20 A, 12 V, 3 %

Die Rechnung lautet L max = 0,36 / (2 × 20 × R).

| AWG | Maximale Länge, ft (m) |
|---|---|
| 10 | 9,0 (2,7) |
| 8 | 14,3 (4,4) |
| 6 | 22,8 (6,9) |
| 4 | 36,2 (11,0) |

Bei 24 V verdoppelt sich der erlaubte Spannungsfall in Volt. Dieselbe Last braucht den halben Strom, deshalb ist die maximale Länge für denselben Leiter viermal so groß.

## NEC Strombelastbarkeit und Schutzschalter gelten weiter

Der Spannungsfall ist nur eine Grenze. Der Leiter muss den Strom auch tragen, und der Schutzschalter muss den Leiter schützen. Ein NEC Rechner für Leiter und Schutzschalter prüft die Strombelastbarkeit nach NEC Tabelle 310.16 (Rohr oder Kabel) oder Tabelle 310.17 (freie Luft) und mindert sie für Umgebungstemperatur und die Zahl stromführender Leiter. Bei Dauerlast verlangt der NEC, den Stromkreis für 125 % der Last auszulegen (NFPA 70, Ausgabe 2023, 210.19(A)(1) und 215.2(A)(1)). Ein bestandener Spannungsfall ersetzt die Prüfung der Strombelastbarkeit nicht. Die größere der beiden Größen gilt.

## Spannungsfall bei Wechselstrom berechnen

Bei Wechselstrom rechnet die Formel mit der Impedanz statt mit dem reinen Widerstand:

- Wirksame Ohm je Fuß: R × cos θ + X × sin θ. Dabei ist cos θ der Leistungsfaktor, R der Widerstand und X die Reaktanz.
- Einphasig: Der Faktor 2 bleibt.
- Dreiphasig (Drehstrom): Der Faktor 2 wird zu √3 (1,732).

Der NEC nennt R und X in Kapitel 9, Tabelle 9. Tabelle 8 enthält die Gleichstromwiderstände. Die Werte in den Tabellen oben sind die Werte der öffentlichen Formel bei 20 °C. Sie weichen leicht von den NEC-Tabellen ab, und am Rand kann das Ergebnis um eine Größe abweichen.

## NEC Rechner in der App

Offline Wire Gauge Calculator rechnet das ohne Empfang für Sie, als NEC Rechner mit NEC 2023 als voreingestellter Ausgabe und NEC 2020 einen Fingertipp entfernt. Geben Sie Ampere oder Watt und Volt, die Länge (in Fuß oder Metern) und Ihren Zielwert ein. Die App prüft Spannungsfall, Strombelastbarkeit, Abminderung, Schutzschaltergröße und Anschlusstemperatur und zeigt, welche davon die Größe bestimmt hat. Sie nutzt NEC Kapitel 9 Tabelle 8 für DC und Tabelle 9 für AC und nennt Tabelle und Ausgabe in jedem Ergebnis. Dazu gibt es zwei Rückwärtsrechnungen: die maximale Länge für einen gewählten Leiter und die maximale Last für einen gewählten Leiter und eine Länge. Die DC-Voreinstellungen decken 12 V und 24 V ab, und 18 AWG und 16 AWG gibt es für DC.

Die Ergebnisse sind Schätzwerte. Prüfen Sie sie anhand der örtlichen Vorschriften und der zuständigen Behörde. Der NEC ist die US-Norm und gilt in Deutschland nicht, hier gilt DIN VDE 0100.
