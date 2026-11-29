# Rohrgröße berechnen: Kupfer und PEX Tabelle nach GPM

> Rohrdimensionierung Trinkwasser: Tabelle für Kupfer Typ L und PEX, 1/2 bis 4 Zoll, max. GPM bei 5 und 8 fps, Innendurchmesser, Rechenbeispiel.

- Web: https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/copper-and-pex-pipe-size-chart-gpm/
- App: Rohrgröße berechnen, https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/index.md
Eine Kupferleitung Typ L mit 3/4" führt bei 8 fps bis zu 12,07 GPM (45,7 l/min) und bei 5 fps 7,54 GPM (28,5 l/min). Der Höchstwert hängt von der Geschwindigkeitsgrenze ab, die Sie zulassen, und vom echten Innendurchmesser des Rohrs. Diese Seite ist eine Tabelle für die Rohrdimensionierung von Trinkwasserleitungen: maximaler Durchfluss je Rohrgröße für Kupfer Typ L und PEX. Sie zeigt, wie die Werte entstehen, und bestimmt aus einem gegebenen Durchfluss die Rohrgröße.

Umrechnung: 1 GPM = 3,785 l/min, 1 fps = 0,3048 m/s, 1 in = 25,4 mm.

## Warum die Geschwindigkeit die Größe bestimmt

Meist wird für die Rohrgröße das kleinste Rohr gewählt, in dem die Fließgeschwindigkeit unter einer Grenze bleibt. Schnelles Wasser macht Geräusche und nutzt das Rohr ab, besonders in Warmwasserleitungen. Zwei Grenzen sind üblich:

- 8 fps (2,44 m/s) für Kaltwasser.
- 5 fps (1,52 m/s) für Warmwasser in Kupfer.

Der IPC nennt für diese Werkstoffe keine Geschwindigkeitsgrenze. Die Werte stammen aus Angaben von Herstellern und der Copper Development Association (*Copper Tube Handbook*). Der UPC (Ausgaben 2024 und 2021, Anhang A, Abschnitt A 105.1) nennt 8 fps für Kaltwasser. Welche Grenze gilt, entscheidet die zuständige Behörde. Prüfen Sie das, bevor Sie sich auf eine Grenze verlassen.

## Die Formel hinter der Tabelle

Stellen Sie die Geschwindigkeitsgleichung um, dann erhalten Sie den Durchfluss, den ein Rohr bei einer bestimmten Geschwindigkeit führt:

**GPM = Geschwindigkeit in fps × d² / 0,4085**

Dabei ist d der Innendurchmesser in Zoll. Bei 8 fps gilt GPM = 19,58 × d². Bei 5 fps gilt GPM = 12,24 × d².

## Innendurchmesser

Die Innendurchmesser stammen aus ASTM B88 (Kupfer Typ L) und ASTM F876 (PEX, SDR 9). Die Nennweite ist nur eine Bezeichnung. Kupferrohre werden in Deutschland meist nach Außendurchmesser und Wandstärke angegeben (zum Beispiel 22 x 1 mm). Diese Tabellen rechnen mit den US-Größen.

## Maximaler Durchfluss, Kupfer Typ L

| Nennweite | Innen-Ø (in) | Innen-Ø (mm) | Max. GPM bei 8 fps (kalt) | Max. GPM bei 5 fps (warm) |
|---|---|---|---|---|
| 1/2" | 0,545 | 13,8 | 5,82 | 3,64 |
| 3/4" | 0,785 | 19,9 | 12,07 | 7,54 |
| 1" | 1,025 | 26,0 | 20,58 | 12,86 |
| 1-1/4" | 1,265 | 32,1 | 31,34 | 19,59 |
| 1-1/2" | 1,505 | 38,2 | 44,36 | 27,72 |
| 2" | 1,985 | 50,4 | 77,17 | 48,23 |
| 2-1/2" | 2,465 | 62,6 | 119,0 | 74,37 |
| 3" | 2,945 | 74,8 | 169,9 | 106,2 |
| 4" | 3,905 | 99,2 | 298,6 | 186,6 |

## Rohrdimensionierung mit PEX: maximaler Durchfluss, PEX (SDR 9)

Für PEX gilt in den hier verwendeten Herstellerangaben auch bei Warmwasser keine Grenze von 5 fps. Eine Spalte mit 8 fps deckt deshalb beides ab.

| Nennweite | Innen-Ø (in) | Innen-Ø (mm) | Max. GPM bei 8 fps |
|---|---|---|---|
| 1/2" | 0,475 | 12,1 | 4,42 |
| 3/4" | 0,671 | 17,0 | 8,82 |
| 1" | 0,862 | 21,9 | 14,55 |
| 1-1/4" | 1,054 | 26,8 | 21,76 |
| 1-1/2" | 1,244 | 31,6 | 30,31 |
| 2" | 1,629 | 41,4 | 51,97 |
| 2-1/2" | 2,011 | 51,1 | 79,20 |
| 3" | 2,400 | 61,0 | 112,8 |
| 4" | 3,162 | 80,3 | 195,8 |

Vergleichen Sie die beiden Tabellen. Bei gleicher Nennweite führt PEX weniger, weil die Wand dicker und der Innendurchmesser kleiner ist. Eine PEX-Leitung mit 1" führt bei 8 fps etwa 14,5 GPM (55 l/min), Kupfer L mit 1" etwa 20,6 GPM (78 l/min).

## So nutzen Sie die Tabelle

1. Bestimmen Sie Ihren Auslegungsdurchfluss in GPM (1 GPM = 3,785 l/min). Haben Sie eine Summe in WSFU, rechnen Sie sie mit der Hunter-Kurve um (siehe [WSFU in GPM umrechnen](../wsfu-to-gpm-conversion-chart/)).
2. Wählen Sie den Werkstoff und die Geschwindigkeitsgrenze.
3. Gehen Sie die Spalte abwärts bis zur ersten Größe, deren Höchstwert in GPM Ihren Durchfluss erreicht oder übersteigt.

## Rechenbeispiel

Eine Warmwasserleitung aus Kupfer Typ L muss 14,6 GPM (55,3 l/min) führen, mit der Warmwassergrenze von 5 fps.

1. 3/4" schafft höchstens 7,54 GPM und ist zu klein.
2. 1" schafft höchstens 12,86 GPM und ist noch zu klein.
3. 1-1/4" schafft höchstens 19,59 GPM. Das ist die erste Größe, die passt.

Prüfen Sie die Geschwindigkeit: 0,4085 × 14,6 / 1,265² = 3,7 fps (1,14 m/s). Derselbe Durchfluss passt in einer Kaltwasserleitung mit 8 fps in 1" (5,7 fps, 1,73 m/s).

## Auch den Druckverlust prüfen

Die Geschwindigkeit ist nur ein Teil der Prüfung, weil lange Leitungen Druck verlieren. Der Druckverlust nach Hazen-Williams für das Kaltwasser-Beispiel oben (14,6 GPM, 1" Kupfer L, C = 130) beträgt etwa 6,99 psi je 100 ft (0,48 bar je 30,5 m). Auf einer Strecke von 60 ft (18,3 m) sind das etwa 4,2 psi (0,29 bar). Die Seite [Hazen-Williams Formel für den Druckverlust im Rohr](../hazen-williams-friction-loss-formula/) zeigt die ganze Rechnung.

## Grenzen dieser Tabelle und IPC und UPC

- Die Werte sind berechnet und können leicht von gedruckten Tabellen abweichen.
- Mindestgrößen aus dem Code gelten weiter. Der IPC 2024 verlangt zum Beispiel mindestens 3/4" für den Hausanschluss (Abschnitt 603.1) und der UPC 2024 mindestens 3/4" für die Gebäudezuleitung (Abschnitt 610.8). Ein Tabellenwert von 1/2" hebt das nicht auf.
- Formstücke, Wasserzähler, Höhenunterschied und Netzdruck gehören nicht zu dieser Tabelle.
- IPC und UPC sind US-Regelwerke. In Deutschland wird die Trinkwasserinstallation nach DIN 1988-300 dimensioniert.

## Rohrgröße berechnen in der App

Die Android-App Offline Plumbing Pipe Sizing erstellt diese Tabelle für Ihren genauen Durchfluss. Sie geben GPM oder WSFU ein, wählen IPC oder UPC, die Ausgabe 2024 oder 2021 und einen Werkstoff. Die App markiert die kleinste Größe innerhalb der Geschwindigkeitsgrenze und listet Geschwindigkeit und psi je 100 ft für jede Größe von 1/2" bis 4". Sie können die Grenze ändern und auf den Standard zurücksetzen. Die App funktioniert ohne Verbindung. Die App ist auf Englisch und rechnet in US-Einheiten. Kupfer L und PEX sind ab dem ersten Start verfügbar. Kupfer K und M, CPVC, PEX-AL-PEX und PE-RT sowie gespeicherte Aufträge gehören zum einmaligen Pro-Kauf.

## Quellen

- ASTM B88, Standard Specification for Seamless Copper Water Tube (Innendurchmesser, Typ L).
- ASTM F876, Standard Specification for Crosslinked Polyethylene (PEX) Tubing (Innendurchmesser SDR 9).
- Copper Development Association, *Copper Tube Handbook* (Geschwindigkeitsangaben für Kupfer).
- International Plumbing Code (ICC), Ausgabe 2024, Abschnitt 603.1.
- Uniform Plumbing Code (IAPMO), Ausgabe 2024, Abschnitte 610.8 und Anhang A, A 105.1.
