# G76 Gewindezyklus Rechner für CNC-Drehen

> Gewinde drehen berechnen: Gewindetiefe, Kerndurchmesser, Zustellungen, 3-Draht-Maß und G76-Werte für metrische und UN-Gewinde, mit Beispiel M20x2,5.

- Web: https://werkalio.com/cnc-lathe-calculator/de/g76-threading-calculator/
- App: CNC Drehen Rechner, https://werkalio.com/cnc-lathe-calculator/de/index.md
Bevor du einen G76-Zyklus schreiben kannst, brauchst du vier Werte zum Gewinde: den End-Durchmesser in X, die Gewindetiefe, die erste Zustellung und die Steigung. Diese Seite zeigt, wie du sie für metrische ISO-Gewinde und Unified-Gewinde (UN) mit 60° bekommst.

## Gewinderechner

Gib die Werte in Millimetern ein. Bei einem UN-Gewinde ist die Steigung 25,4 geteilt durch die Gänge pro Zoll, und der Nenndurchmesser ist das Zollmaß mal 25,4.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/de/g76-threading-calculator/

## Formeln

P ist die Steigung und D der Nenndurchmesser. Das 60°-Grundprofil ist in **ISO 68-1** festgelegt, **ASME B1.1** legt das Unified-Gewinde fest. Gewindetiefe und Kerndurchmesser außen folgen dem Fertigungsprofil aus **DIN 13**. Hier gelten dieselben Faktoren für metrische und UN-Gewinde.

| Wert | Formel |
|---|---|
| Höhe des Profildreiecks H | 0,866025 × P |
| Gewindetiefe außen (Radius) | 0,61343 × P |
| Gewindetiefe innen (Radius) | 0,54127 × P |
| Flankendurchmesser d2 | D − 0,64952 × P |
| Kerndurchmesser außen d3 | D − 1,22687 × P |
| Kern- bzw. Bohrungsdurchmesser innen D1 | D − 1,08253 × P |
| Bester Drahtdurchmesser w | 0,57735 × P |
| Prüfmaß über 3 Drähte M | d2 + 3 × w − 0,86603 × P |

Das sind Nennmaße. Toleranzklassen wie 6g oder 6H sind nicht enthalten, nimm also die Grenzmaße für dein Teil aus der Norm oder der Zeichnung.

## Zustellungen

Ein Gewindemeißel berührt mit jedem Schnitt mehr Flanke. Wäre jede Zustellung gleich tief, würde die Belastung stetig steigen. Üblich ist deshalb ein **konstanter Spanquerschnitt**: Die Gesamttiefe nach Schnitt n ist

gesamt(n) = Schrupptiefe × √(n ÷ N)

N ist die Anzahl der Schruppschnitte, und die Schrupptiefe ist die Gewindetiefe minus Schlichtaufmaß. Kein Schruppschnitt ist kleiner als die Mindestzustellung, die du vorgibst. Danach folgen Schlichtschnitt und Leerschnitte.

## Rechenbeispiel: Außengewinde M20x2,5

Sechs Schruppschnitte, Mindestzustellung 0,1 mm, Schlichtaufmaß 0,05 mm, ein Leerschnitt, Gewindelänge 30 mm.

- Gewindetiefe: 1,534 mm
- Kerndurchmesser (End-X): 16,933 mm
- Flankendurchmesser: 18,376 mm
- Bester Draht: 1,443 mm
- Prüfmaß über 3 Drähte: 20,541 mm

| Schnitt | Zustellung (Radius) | X (Durchmesser) |
|---|---|---|
| 1 | 0,606 | 18,789 |
| 2 | 0,251 | 18,287 |
| 3 | 0,193 | 17,902 |
| 4 | 0,162 | 17,577 |
| 5 | 0,143 | 17,291 |
| 6 | 0,129 | 17,033 |
| Schlichten | 0,050 | 16,933 |
| Leerschnitt | 0,000 | 16,933 |

## G76 bei Fanuc (zwei Zeilen)

In einem metrischen Programm sieht das Beispiel so aus:

- G76 P010060 Q100 R0.05
- G76 X16.933 Z-30.0 P1534 Q606 F2.5

In der ersten Zeile enthält P010060 drei Zifferpaare: 01 Leerschnitt, 00 Anfasung (Auslauf) und 60° Flankenwinkel. Q100 ist die Mindestzustellung von 0,1 mm in Mikrometern, R0.05 das Schlichtaufmaß.

In der zweiten Zeile ist X der End-Durchmesser, Z das Gewindeende, P die Gewindetiefe (1,534 mm in Mikrometern, Radius), Q die erste Zustellung (0,606 mm) und F die Steigung. Im Zollmodus stehen die P- und Q-Wörter in Einheiten von 0,0001 Zoll.

## G76 bei Haas (eine Zeile)

- G76 X16.933 Z-30.0 K1.534 D0.606 F2.5 A60 P1

K ist die Gewindetiefe und D die erste Zustellung, beide mit Dezimalpunkt. A ist der Flankenwinkel. Der Schlichtschnitt wird in den Einstellungen der Steuerung festgelegt, nicht in dieser Zeile.

Die Bedeutung der Parameter unterscheidet sich je nach Steuerung und Softwarestand. Prüfe sie deshalb in der **Bedienungsanleitung der Fanuc- oder Haas-Drehmaschine** für deine Maschine. Eine Siemens-Steuerung nutzt dieses G76-Format nicht. Dort kannst du die Schnitte aus der Tabelle als einzelne G33-Sätze programmieren.

## Vor dem Schneiden

- Starte den Zyklus in X frei vom Gewinde und in Z so weit davor, dass die Achse die Steigung erreicht. Das Beispiel oben kann bei X22 Z5 starten.
- Drehe Gewinde mit fester Drehzahl (G97), nicht mit konstanter Schnittgeschwindigkeit.
- Lass das Programm zuerst über dem Werkstück oder in der Grafiksimulation laufen.
- Prüfe das fertige Gewinde mit einer Lehre oder über Drähte.

## In der App

Die App CNC Lathe Calculator für Android rechnet das für ISO-Größen M3 bis M64, UN-Größen #10 bis 1-1/2 Zoll oder deine eigenen Maße, außen und innen. Die Zustelltabelle erscheint schon beim Tippen. Mit dem Pro-Kauf schreibt sie das G76-Programm für Fanuc und Haas oder G33-Schnitte für Siemens.

Passend dazu: [Kegelrechner zum Drehen](../lathe-taper-calculator/) und [Schneidenradiuskompensation](../nose-radius-compensation/).
