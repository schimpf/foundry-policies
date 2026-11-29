# WSFU in GPM umrechnen: Hunter Kurve und Rohrgröße

> WSFU in GPM umrechnen für die Rohrdimensionierung: Tabelle der Hunter Kurve für Spülkasten und Druckspüler, mit Rechenbeispiel von Hand.

- Web: https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/wsfu-to-gpm-conversion-chart/
- App: Rohrgröße berechnen, https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/index.md
Wasserbelastungswerte (WSFU, water supply fixture units) geben an, wie stark ein Entnahmegerät eine Trinkwasserleitung belastet. Für die Rohrdimensionierung nach Belastungswerten brauchen Sie den Durchfluss in Gallonen pro Minute (GPM). Die Hunter-Kurve verbindet beides. Diese Seite zeigt eine Tabelle von WSFU in GPM, erklärt die zwei Kurven und rechnet ein Beispiel von Hand.

Umrechnung: 1 GPM = 3,785 l/min, 1 fps = 0,3048 m/s.

## Was die Hunter-Kurve ist

Nicht alle Entnahmestellen laufen gleichzeitig. Roy B. Hunter schätzte mit Wahrscheinlichkeitsrechnung den Spitzendurchfluss, den eine Gruppe von Entnahmestellen tatsächlich zieht. Seine Arbeit *Methods of Estimating Loads in Plumbing Systems* (National Bureau of Standards, Building Materials and Structures Report BMS 65, 1940) ist gemeinfrei und bis heute die Grundlage der Bedarfstabellen in US-Sanitärcodes.

Es gibt zwei Kurven:

- Spülkasten (flush tank), für Anlagen mit Toiletten mit Spülkasten. Sie ergibt einen niedrigeren Spitzendurchfluss.
- Druckspüler (flushometer), für Anlagen mit Toiletten mit Druckspüler. Sie ergibt einen höheren Spitzendurchfluss, weil ein Druckspüler viel Wasser schnell zieht.

Wählen Sie die Kurve nach der Art der Toilette. Bei einem Auftrag mit Druckspülern gilt die Druckspüler-Kurve für den ganzen Abschnitt.

## Tabelle WSFU in GPM

Ausgewählte Punkte der Kurven. Werte dazwischen ergeben sich durch lineare Interpolation.

| WSFU gesamt | Spülkasten (GPM) | Druckspüler (GPM) |
|---|---|---|
| 5 | 9,4 (35,6 l/min) | 15,0 (56,8 l/min) |
| 10 | 14,6 (55,3 l/min) | 27,0 (102,2 l/min) |
| 20 | 19,6 (74,2 l/min) | 35,0 (132,5 l/min) |
| 30 | 23,3 (88,2 l/min) | 42,0 (159,0 l/min) |
| 40 | 26,3 (99,5 l/min) | 46,0 (174,1 l/min) |
| 50 | 29,1 (110,1 l/min) | 50,0 (189,3 l/min) |
| 100 | 43,5 (164,6 l/min) | 67,5 (255,5 l/min) |
| 200 | 65,0 (246,0 l/min) | 90,0 (340,7 l/min) |
| 300 | 85,0 (321,7 l/min) | 108,0 (408,8 l/min) |
| 500 | 124,0 (469,3 l/min) | 143,0 (541,3 l/min) |
| 1.000 | 208,0 (787,3 l/min) | 208,0 (787,3 l/min) |

Hinweise zu den Bereichen:

- Die Spülkasten-Kurve reicht von 1 bis 5.000 WSFU. Bei 1 WSFU sind es 3,0 GPM, bei 2 WSFU 5,0 GPM.
- Die Druckspüler-Kurve reicht von 5 bis 5.000 WSFU.
- Ab 1.000 WSFU treffen sich die beiden Kurven. Große Anlagen haben so viele Entnahmestellen, dass die Toilettenart den Spitzenwert nicht mehr ändert.

## So rechnen Sie um

1. Addieren Sie die WSFU aller Entnahmestellen, die das Rohr versorgt, mit den Werten aus Ihrem gültigen Code.
2. Wählen Sie die Spülkasten- oder die Druckspüler-Kurve.
3. Suchen Sie die zwei Tabellenpunkte links und rechts Ihrer Summe.
4. Interpolieren Sie dazwischen.

Die Interpolation lautet:

**GPM = GPM₁ + (WSFU − WSFU₁) / (WSFU₂ − WSFU₁) × (GPM₂ − GPM₁)**

## Rechenbeispiel

Eine Badgruppe mit Spülkasten ergibt zusammen 22 WSFU.

1. Die Tabellenpunkte links und rechts sind 20 WSFU (19,6 GPM) und 25 WSFU (21,5 GPM).
2. Die Lage dazwischen ist (22 − 20) / (25 − 20) = 0,4.
3. GPM = 19,6 + 0,4 × (21,5 − 19,6) = 19,6 + 0,76 = 20,36, gerundet 20,4 GPM (77,2 l/min).

Dieselben 22 WSFU bei Druckspülern:

1. Punkte: 20 WSFU (35,0 GPM) und 25 WSFU (38,0 GPM).
2. GPM = 35,0 + 0,4 × (38,0 − 35,0) = 36,2 GPM (137,0 l/min).

Die Anlage mit Druckspülern braucht für dieselben Belastungswerte fast 16 GPM (60 l/min) mehr.

## Von GPM zur Rohrdimensionierung

Der Durchfluss allein ergibt noch keine Rohrgröße. Danach vergleichen Sie die Fließgeschwindigkeit jeder Rohrgröße mit einer Grenze und prüfen den Druckverlust. Die Formeln finden Sie unter [Hazen-Williams Formel für den Druckverlust im Rohr](../hazen-williams-friction-loss-formula/), den maximalen Durchfluss je Größe in der [Tabelle für Kupfer und PEX](../copper-and-pex-pipe-size-chart-gpm/).

Beispiel: 20,4 GPM in Kupfer Typ L (Innendurchmesser 1,025 in bei 1", das sind 26,0 mm) ergeben eine Geschwindigkeit von 0,4085 × 20,4 / 1,025² = 7,9 fps (2,41 m/s). Das liegt innerhalb einer Kaltwassergrenze von 8 fps (2,44 m/s), also reicht 1". Bei 36,2 GPM liefe dasselbe Rohr mit 14,1 fps (4,30 m/s), und Sie bräuchten 1-1/2" (6,5 fps, 1,98 m/s).

## Grenzen des Verfahrens und IPC und UPC

- Die Hunter-Kurve ist eine Spitzenschätzung für übliche Mischungen von Entnahmestellen. Dauerlasten wie Bewässerung oder Prozesswasser kommen getrennt dazu.
- Moderne Spararmaturen ziehen oft weniger, als die Kurve vorhersagt. Die Codes verwenden weiter die Kurve, folgen Sie also dem gültigen Code.
- Ihr gültiger Code bestimmt, welche Belastungswerte und welche Ausgabe gelten. Der IPC (Ausgabe 2024) behandelt den Bedarf in Anhang E, Abschnitt E103.3. Der UPC (Ausgabe 2024) behandelt ihn in Anhang A, Abschnitt A 103.0.
- Gedruckte Code-Tabellen können leicht von so berechneten Kurvenwerten abweichen.
- In Deutschland wird die Trinkwasserinstallation nach DIN 1988-300 dimensioniert, nicht nach WSFU.

## WSFU-Rechner und Rohrdimensionierung in der App

Die Android-App Offline Plumbing Pipe Sizing arbeitet als WSFU-Rechner und übernimmt die Umrechnung. Sie geben die WSFU-Summe ein, wählen einmal Spülkasten oder Druckspüler, und die App rechnet mit der Hunter-Kurve in GPM um. Danach zeigt sie die empfohlene Rohrgröße, die Geschwindigkeit und den Druckverlust in psi je 100 ft für jede Größe von 1/2" bis 4". Sie funktioniert ohne Verbindung und nennt den IPC- oder UPC-Abschnitt für die gewählte Ausgabe. Die App ist auf Englisch und rechnet in US-Einheiten.

## Quellen

- Hunter, R. B., *Methods of Estimating Loads in Plumbing Systems*, National Bureau of Standards, Building Materials and Structures Report BMS 65, 1940.
- International Plumbing Code (ICC), Ausgabe 2024, Anhang E.
- Uniform Plumbing Code (IAPMO), Ausgabe 2024, Anhang A.
