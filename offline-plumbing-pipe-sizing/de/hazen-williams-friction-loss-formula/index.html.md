# Druckverlust Rohr berechnen: Hazen-Williams Formel

> Hazen-Williams Rechner für den Druckverlust im Rohr: Formel in psi je 100 ft, C-Werte für Kupfer und PEX, Rohrgröße berechnen mit Beispiel.

- Web: https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/hazen-williams-friction-loss-formula/
- App: Rohrgröße berechnen, https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/index.md
Hazen-Williams ist das gängige Verfahren, um den Druckverlust in Trinkwasserleitungen abzuschätzen. Es ist einfach, rechnet in US-Einheiten und ist für die Rohrdimensionierung von Kalt- und Warmwasserleitungen genau genug. Diese Seite zeigt die Formel, die C-Werte für Kupfer und Kunststoff, einen Rechner für den Druckverlust im Rohr und ein Rechenbeispiel, das Sie von Hand nachvollziehen können.

Umrechnung: 1 GPM = 3,785 l/min, 1 ft = 0,3048 m, 1 in = 25,4 mm, 1 psi = 0,06895 bar, 1 fps = 0,3048 m/s.

## Druckverlust-Formel in psi je 100 ft

Für Wasser im vollen Rohr gilt für den Druckverlust in psi je 100 Fuß Rohr:

**psi je 100 ft = 100 × 4,52 × Q^1,852 / (C^1,852 × d^4,8704)**

Dabei gilt:

- Q ist der Durchfluss in Gallonen pro Minute (GPM).
- C ist der Rauheitsbeiwert nach Hazen-Williams. Ein höheres C bedeutet ein glatteres Rohr.
- d ist der tatsächliche Innendurchmesser des Rohrs in Zoll. Die Nennweite gehört nicht in die Formel.

Die Formel geht auf die Arbeit von Williams und Hazen zurück (*Hydraulic Tables*, 1905). Die Form oben ist die übliche Fassung in US-Einheiten aus Nachschlagewerken für Sanitär und Brandschutz.

Den Verlust über eine Strecke erhalten Sie über die Länge:

**Verlust in psi = psi je 100 ft × Länge in ft / 100**

Das gilt nur für gerades Rohr. Formstücke, Armaturen und Wasserzähler verursachen zusätzlichen Verlust, den diese Formel nicht enthält.

## Fließgeschwindigkeit im Rohr

Die Geschwindigkeit ist so wichtig wie der Druckverlust. Schnelles Wasser verursacht Geräusche und Abtrag, deshalb beginnt die Rohrdimensionierung meist mit einer Geschwindigkeitsgrenze.

**Geschwindigkeit in fps = 0,4085 × Q / d²**

Q steht in GPM und d ist der Innendurchmesser in Zoll.

## C-Werte

Auslegungswerte, niedriger als die Bestwerte für neue Rohre:

| Werkstoff | C |
|---|---|
| Kupfer (Typ K, L, M) | 130 |
| PEX, PE-RT, CPVC, PEX-AL-PEX | 150 |

## Den Innendurchmesser verwenden

Die Nennweite ist nur ein Name. Kupferrohr wird nach Nenndurchmesser benannt, und der echte Innendurchmesser ändert sich mit dem Wandtyp. Diese Innendurchmesser gelten auf dieser Seite, aus ASTM B88 (Kupfer Typ L) und ASTM F876 (PEX, SDR 9):

| Nennweite | Kupfer L Innen-Ø (in) | Kupfer L Innen-Ø (mm) | PEX SDR 9 Innen-Ø (in) | PEX SDR 9 Innen-Ø (mm) |
|---|---|---|---|---|
| 1/2" | 0,545 | 13,8 | 0,475 | 12,1 |
| 3/4" | 0,785 | 19,9 | 0,671 | 17,0 |
| 1" | 1,025 | 26,0 | 0,862 | 21,9 |
| 1-1/4" | 1,265 | 32,1 | 1,054 | 26,8 |
| 1-1/2" | 1,505 | 38,2 | 1,244 | 31,6 |
| 2" | 1,985 | 50,4 | 1,629 | 41,4 |

Weil der Druckverlust von d hoch 4,87 abhängt, wirkt sich ein kleiner Unterschied im Innendurchmesser stark aus. Eine PEX-Leitung ist bei gleichem Durchfluss oft eine Größe größer als Kupfer.

## Rechenbeispiel

Ein Strang versorgt 10 Wasserbelastungswerte (WSFU, water supply fixture units) mit Spülkasten. Mit der Hunter-Kurve ([WSFU in GPM umrechnen](../wsfu-to-gpm-conversion-chart/)) sind 10 WSFU gleich 14,6 GPM (55,3 l/min). Das Rohr ist Kupfer Typ L (C = 130), die Grenze für Kaltwasser ist 8 fps (2,44 m/s). Die Strecke ist 60 ft (18,3 m) lang.

Schritt 1: Prüfen Sie jede Größe. Die Geschwindigkeit ist 0,4085 × 14,6 / d², also 5,964 / d²:

| Größe | Innen-Ø (in) | Geschwindigkeit (fps) | Druckverlust (psi/100 ft) | Innerhalb 8 fps? |
|---|---|---|---|---|
| 1/2" | 0,545 | 20,1 | 152 | Nein |
| 3/4" | 0,785 | 9,68 | 25,6 | Nein |
| 1" | 1,025 | 5,68 | 6,99 | Ja |

Schritt 2: Wählen Sie die kleinste Größe innerhalb der Grenze. Das ist 1".

Schritt 3: Rechnen Sie den Druckverlust für 1" von Hand.

1. 14,6^1,852 = 143,3
2. 130^1,852 = 8.223
3. 1,025^4,8704 = 1,128
4. psi je 100 ft = 100 × 4,52 × 143,3 / (8.223 × 1,128) = 64.785 / 9.274 = 6,99

Schritt 4: Rechnen Sie auf 60 ft um. 6,99 × 60 / 100 = 4,19 psi (0,29 bar) Verlust auf der geraden Strecke.

Derselbe Durchfluss in Kupfer mit 3/4" würde 25,6 psi je 100 ft verlieren und mit fast 10 fps (2,95 m/s) fließen.

## Rechner für den Druckverlust im Rohr

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/hazen-williams-friction-loss-formula/

Der Rechner verwendet die Formeln und Innendurchmesser von oben. Die Ergebnisse sind berechnete Werte und können leicht von gedruckten Tabellen abweichen.

## Was hier fehlt (Rohrdimensionierung nach IPC und UPC)

- Formstücke und Armaturen. Addieren Sie deren Verlust getrennt.
- Höhenunterschied und Netzdruck.
- Andere Flüssigkeiten als normales Trinkwasser bei üblicher Temperatur.

Prüfen Sie den gültigen Code und die zuständige Behörde für Dimensionierungsregeln und Mindestgrößen. Der IPC (Ausgabe 2024) behandelt die Dimensionierung von Wasserleitungen zum Beispiel in Abschnitt 604.3 und Anhang E, der UPC (Ausgabe 2024) in Abschnitt 610.1 und Anhang A. In Deutschland wird die Trinkwasserinstallation nach DIN 1988-300 dimensioniert. Die App rechnet nach IPC und UPC.

## Rohrgröße berechnen vor Ort

Die Tabelle mit dem maximalen GPM je Größe finden Sie in der [Tabelle für Kupfer und PEX](../copper-and-pex-pipe-size-chart-gpm/). Die Android-App Offline Plumbing Pipe Sizing rechnet alle Größen von 1/2" bis 4" auf einmal. Sie geben WSFU oder GPM ein, wählen einen Werkstoff und sehen die empfohlene Größe, die Geschwindigkeit und psi je 100 ft in einer Tabelle. Mit einer Leitungslänge kommt der Gesamtverlust für gerades Rohr dazu. Die App funktioniert ohne Verbindung und nennt den IPC- oder UPC-Abschnitt für die gewählte Ausgabe (2024 oder 2021). Sie ist auf Englisch und rechnet in US-Einheiten. Kupfer L und PEX sind ab dem ersten Start nutzbar.

## Quellen

- Williams, G. S. und Hazen, A., *Hydraulic Tables*, 1905.
- ASTM B88, Standard Specification for Seamless Copper Water Tube (Innendurchmesser, Typ L).
- ASTM F876, Standard Specification for Crosslinked Polyethylene (PEX) Tubing (Innendurchmesser SDR 9).
- International Plumbing Code (ICC), Ausgabe 2024, Abschnitt 604.3 und Anhang E.
- Uniform Plumbing Code (IAPMO), Ausgabe 2024, Abschnitt 610.1 und Anhang A.
