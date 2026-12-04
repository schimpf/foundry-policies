# Leitungsschutzschalter Größe berechnen nach NEC

> Schutzschalter Größe berechnen: Ampere oder Watt eingeben und die nächste NEC Standardgröße ablesen, mit 125 % Aufschlag bei Dauerlast.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/de/breaker-size-calculator/
- App: Wire Gauge: AWG Rechner, https://apps.schimpf.es/offline-wire-gauge-calculator/de/index.md
## So wird die Antwort berechnet

Der Rechner wandelt die Last in Ampere um, addiert 25 %, wenn die Last eine Dauerlast ist, und wählt die kleinste Standardgröße, die mindestens so groß ist.

- Ampere aus Watt, DC: W / V
- Ampere aus Watt, AC einphasig: W / (V × Leistungsfaktor)
- Ampere aus Watt, AC dreiphasig: W / (√3 × V × Leistungsfaktor)
- Dauerlast (3 Stunden oder länger): Bemessungsstrom = 125 % der Last
- Die Standardgrößen folgen NFPA 70 (dem NEC), Ausgabe 2023, 240.6(A): 15, 20, 25, 30, 35, 40, 45, 50, 60, 70, 80, 90, 100, 110, 125, 150, 175, 200 A und größere Größen

Die 125-%-Regel für die Schutzeinrichtung steht in 210.20(A) für Endstromkreise und in 215.3 für Zuleitungen, jeweils in derselben Ausgabe.

## Rechenbeispiel

Eine Last von 7000 W läuft dauerhaft an 240 V einphasig mit einem Leistungsfaktor von 0,85.

- Laststrom: 7000 / (240 × 0,85) = 34,31 A
- Bemessungsstrom: 34,31 × 1,25 = 42,89 A
- Nächste Standardgröße: 45 A

Dieselbe Last ohne Dauerbetrieb braucht 34,31 A, also einen Schutzschalter mit 35 A.

Für das europäische Netz tragen Sie 230 V (einphasig) oder 400 V (dreiphasig) ein. Die Größen sind die des NEC, europäische Größen wie 16 A stehen nicht in der Liste.

## Was der Rechner nicht prüft

Der Schutzschalter schützt den Leiter, also muss der Leiter dazu passen. Offline Wire Gauge Calculator erledigt zusätzlich diese Schritte:

- wählt den Leiter aus Strombelastbarkeit, Spannungsfall und Schutzschalter-Regeln zusammen und nennt die Grenze, die die Größe bestimmt hat
- mindert die Strombelastbarkeit für Umgebungstemperatur und für mehr als drei stromführende Leiter
- wendet die Grenzen für kleine Leiter nach 240.4(D) an, zum Beispiel 15 A bei 14 AWG Kupfer, und die Anschlusstemperatur nach 110.14(C)
- prüft eine Schutzschaltergröße, die Sie eingeben, und meldet, ob sie für die Last zu klein oder für den Leiter zu groß ist
- lässt Sie den vorgeschlagenen Schutzschalter überschreiben

Die Ergebnisse sind Schätzwerte. Prüfen Sie sie anhand der örtlichen Vorschriften und der zuständigen Behörde.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/de/breaker-size-calculator/
