# AWG Kabelquerschnitt: AWG in mm² Tabelle und Rechner

> AWG in mm² umrechnen: Tabelle mit Querschnitt, nächster Normgröße und Kupferwiderstand, dazu ein AWG Rechner für jede Größe und ein Rechenbeispiel.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/de/awg-to-mm2-chart/
- App: Wire Gauge: AWG Rechner, https://apps.schimpf.es/offline-wire-gauge-calculator/de/index.md
Eine AWG-Größe ist eine Stelle auf einer Skala. Je größer die Zahl, desto dünner der Leiter. Diese Seite enthält eine Umrechnungstabelle von 18 AWG bis 250 kcmil, die Formel dahinter und einen kleinen Rechner für jede Größe.

## AWG in mm² Tabelle (Kupfer)

Die Spalte "Nächste Normgröße" nennt den kleinsten metrischen Standardquerschnitt, der mindestens so groß ist wie der AWG-Leiter. Sie ordnet nur Größen zu und dimensioniert keinen Stromkreis.

| AWG | Querschnitt (mm²) | Nächste Normgröße (mm²) | Ω/km | Ω je 1000 ft |
|---|---|---|---|---|
| 18 | 0,823 | 1 | 20,9 | 6,39 |
| 16 | 1,31 | 1,5 | 13,2 | 4,02 |
| 14 | 2,08 | 2,5 | 8,29 | 2,53 |
| 12 | 3,31 | 4 | 5,21 | 1,59 |
| 10 | 5,26 | 6 | 3,28 | 0,999 |
| 8 | 8,37 | 10 | 2,06 | 0,628 |
| 6 | 13,3 | 16 | 1,30 | 0,395 |
| 4 | 21,2 | 25 | 0,815 | 0,248 |
| 2 | 33,6 | 35 | 0,513 | 0,156 |
| 1/0 | 53,5 | 70 | 0,322 | 0,0983 |
| 2/0 | 67,4 | 70 | 0,256 | 0,0779 |
| 3/0 | 85,0 | 95 | 0,203 | 0,0618 |
| 4/0 | 107 | 120 | 0,161 | 0,0490 |
| 250 kcmil | 127 | 150 | 0,136 | 0,0415 |

Der Widerstand gilt für einen massiven Kupferleiter bei 20 °C. Aluminium hat bei gleicher Größe etwa das 1,64-fache des Kupferwiderstands, weil seine Leitfähigkeit 61 % der von Kupfer beträgt.

## So funktioniert AWG

Jeder Schritt zu einer kleineren AWG-Zahl macht den Leiter dicker. Alle 6 Schritte halbiert sich der Durchmesser ungefähr, und alle 3 Schritte verdoppelt sich der Querschnitt ungefähr. Daraus ergeben sich einfache Kopfrechnungen:

- 10 AWG hat etwa 5,3 mm². Drei Schritte dicker (7 AWG) wären etwa 10,6 mm², der doppelte Querschnitt.
- Von 12 AWG auf 6 AWG vervierfacht sich der Querschnitt ungefähr (3,31 auf 13,3 mm²).
- Größen über 4/0 werden in kcmil angegeben. Ein kcmil sind 0,5067 mm².

## Die Formel

Der AWG-Durchmesser folgt einer geometrischen Reihe zwischen 36 AWG und 0000 (4/0) AWG. Die Norm ASTM B258, *Standard Specification for Standard Nominal Diameters and Cross-Sectional Areas of AWG Sizes of Solid Round Wires Used as Electrical Conductors*, verwendet sie.

1. Durchmesser in mm: d = 0,127 × 92^((36 − n) / 39), dabei ist n die Zahl der AWG-Größe. Für 1/0 gilt n = 0, für 2/0 n = −1, für 3/0 n = −2 und für 4/0 n = −3.
2. Querschnitt in mm²: A = π / 4 × d².
3. Für kcmil-Größen: A = kcmil × 0,5067.
4. Widerstand in Ω/km: ρ / A × 1000, mit ρ = 1/58 Ω·mm²/m für weichgeglühtes Kupfer (100 % IACS, International Annealed Copper Standard) und ρ = (1/58) / 0,61 für Aluminium (61 % IACS).
5. Ω je 1000 ft = Ω/km × 0,3048.

### Rechenbeispiel: 10 AWG Kupfer

1. n = 10, also d = 0,127 × 92^(26 / 39) = 0,127 × 92^0,6667 = 0,127 × 20,38 = 2,588 mm.
2. A = π / 4 × 2,588² = 5,26 mm².
3. Widerstand = (1 / 58) / 5,26 × 1000 = 3,28 Ω/km.
4. In Fuß: 3,277 × 0,3048 = 0,999 Ω je 1000 ft.
5. Die kleinste Normgröße ab 5,26 mm² ist 6 mm².

## Metrische Größen

Die Spalte "Nächste Normgröße" nutzt die Nennquerschnitte nach IEC 60228, *Conductors of insulated cables*. Sie lauten 0,5; 0,75; 1; 1,5; 2,5; 4; 6; 10; 16; 25; 35; 50; 70; 95; 120; 150; 185; 240; 300; 400; 500; 630; 800 und 1000 mm². AWG- und Normgrößen stimmen selten genau überein, deshalb heißt ein Tausch meist, auf die nächste Normgröße aufzurunden. Prüfen Sie die Strombelastbarkeit des metrischen Kabels getrennt. Der Querschnitt allein bestimmt sie nicht, denn Isolierung, Verlegeart und Umgebungstemperatur ändern sie.

## Leiterquerschnitt Rechner: jede Größe umrechnen

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/de/awg-to-mm2-chart/

## Grenzen dieser Tabelle

- Die Tabelle zeigt einen massiven Leiter. Mehrdrähtige Leiter haben denselben Nennquerschnitt, aber einen etwas größeren Außendurchmesser und einen etwas höheren Widerstand.
- Der Widerstand gilt bei 20 °C. Der Kupferwiderstand steigt um etwa 0,39 % je °C, bei 75 °C ist er also etwa 22 % höher.
- NEC-Berechnungen des Spannungsfalls nutzen die Widerstandswerte aus NFPA 70, Kapitel 9, Tabelle 8 (Ausgabe 2023). Sie gelten für eine andere Temperatur und für unbeschichtete Leiter und weichen leicht von den Werten oben ab. Diese Seite gibt keine NEC-Tabellen wieder.

## AWG Rechner und NEC Rechner in der App

Offline Wire Gauge Calculator hat diese Tabelle unter "Reference" eingebaut, für Kupfer und Aluminium, in mm² und Ω je km und je 1000 ft. Sie funktioniert ohne Empfang. Dieselbe App ist ein AWG Rechner, der den Leiterquerschnitt nach NEC Strombelastbarkeit (Tabelle 310.16), Spannungsfall und Schutzschalter-Regeln bestimmt, mit NEC 2023 als voreingestellter Ausgabe. Für eine 12-V- oder 24-V-Leitung lesen Sie den [Leitfaden zu 12V Kabelquerschnitt und Spannungsfall](../12v-wire-size-voltage-drop/). Jedes Ergebnis zeigt, welche Grenze die Größe bestimmt hat und aus welcher NEC-Tabelle und Ausgabe es stammt. Die Ergebnisse sind Schätzwerte. Prüfen Sie sie anhand der örtlichen Vorschriften und der zuständigen Behörde.
