# Schnittdaten Drehen Rechner für Drehzahl und Vorschub

> Schnittdaten beim Drehen berechnen: Drehzahl und Vorschub aus Durchmesser, Vc und Vorschub je Umdrehung, mit Drehzahlgrenze und Ra-Schätzung.

- Web: https://werkalio.com/cnc-lathe-calculator/de/lathe-speeds-and-feeds-calculator/
- App: CNC Drehen Rechner, https://werkalio.com/cnc-lathe-calculator/de/index.md
Plattenhersteller nennen eine Schnittgeschwindigkeit, die Maschine will aber eine Drehzahl. Für dieselbe Schnittgeschwindigkeit braucht ein kleiner Durchmesser mehr Umdrehungen als ein großer, bis die Spindel nicht schneller kann.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/de/lathe-speeds-and-feeds-calculator/

## So wird gerechnet

| Wert | Metrische Formel |
|---|---|
| Drehzahl | n = Vc × 1000 ÷ (π × D) |
| Vorschubgeschwindigkeit | mm/min = n × f |
| Erreichte Schnittgeschwindigkeit | Vc = π × D × n ÷ 1000 |
| Durchmesser, ab dem die Grenze greift | D = Vc × 1000 ÷ (π × Drehzahlgrenze) |
| Theoretische Rauheit | Ra = f² ÷ (32 × r) × 1000 |

Vc steht in m/min, D und der Schneidenradius r in mm, f in mm pro Umdrehung und Ra in µm. In Zoll lautet die erste Formel n = SFM × 12 ÷ (π × D).

Liegt die nötige Drehzahl über deiner Drehzahlgrenze, wird für den Vorschub die Grenze verwendet und die tatsächlich erreichte Schnittgeschwindigkeit angezeigt.

## Rechenbeispiel

Vergütungsstahl C45 (1045), Durchmesser 20 mm, Schneidenradius 0,8 mm, Drehzahlgrenze 3000 U/min. Der Werkstoff trägt die Mitte seiner Bereiche ein: 200 m/min und 0,25 mm/U.

1. Nötige Drehzahl: 200 × 1000 ÷ (π × 20) = 3183 U/min
2. Das liegt über der Grenze, also 3000 U/min einstellen
3. Vorschubgeschwindigkeit: 3000 × 0,25 = 750 mm/min
4. Erreichte Schnittgeschwindigkeit: π × 20 × 3000 ÷ 1000 = 188 m/min
5. Grenzdurchmesser: 200 × 1000 ÷ (π × 3000) = 21,221 mm
6. Ra: 0,25² ÷ (32 × 0,8) × 1000 = 2,44 µm

Bei konstanter Schnittgeschwindigkeit (G96) setze eine Drehzahlbegrenzung (G50 bei vielen Fanuc-Steuerungen, LIMS bei Siemens). Unterhalb des Grenzdurchmessers sinkt die Schnittgeschwindigkeit.

## Zu den Werkstoffwerten

Die Bereiche sind Startwerte für beschichtetes Hartmetall beim allgemeinen Drehen, in der App nach den Werkstoffgruppen der ISO 513 sortiert. Die Daten deines Plattenherstellers gehen vor. HSS-Werkzeuge brauchen deutlich niedrigere Schnittgeschwindigkeiten.

Schnitttiefe, Spindelleistung, Rattern, Werkstückspannung und Standzeit prüft der Rechner nicht.

## In der App

Die App CNC Lathe Calculator für Android hat dieselbe Berechnung für 31 Werkstoffe. Du kannst ihre Bereiche ändern, eigene Werkstoffe anlegen und die Ergebnisse kopieren. Mit dem Pro-Kauf kannst du Jobs und Werkzeugvorlagen speichern.

Welcher Vorschub zur Oberfläche auf der Zeichnung passt, zeigt der [Vorschubrechner für die Oberflächengüte](../surface-finish-feed-calculator/).
