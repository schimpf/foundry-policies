# Vorschub berechnen für Oberflächengüte Ra beim Drehen

> Höchsten Vorschub je Umdrehung für die Ra auf deiner Zeichnung beim gewählten Schneidenradius berechnen oder die Ra deines Vorschubs prüfen.

- Web: https://werkalio.com/cnc-lathe-calculator/de/surface-finish-feed-calculator/
- App: CNC Drehen Rechner, https://werkalio.com/cnc-lathe-calculator/de/index.md
Beim Drehen hinterlässt die gerundete Plattenspitze eine feine spiralförmige Rille. Ein höherer Vorschub setzt die Rillen weiter auseinander und macht die Oberfläche rauer. Ein größerer Schneidenradius macht sie flacher.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/de/surface-finish-feed-calculator/

## So wird gerechnet

Die übliche Schätzung für die theoretische Rauheit ist:

Ra ≈ f² ÷ (32 × r) × 1000

Ra steht in µm, der Vorschub f in mm pro Umdrehung und der Schneidenradius r in mm. Nach dem Vorschub aufgelöst:

f = √(Ra × 32 × r ÷ 1000)

Bei Zollwerten rechnet der Rechner in metrische Werte um, wendet dieselbe Formel an und rechnet zurück (1 µm = 39,37 µin).

## Rechenbeispiel

Die Zeichnung verlangt Ra 1,6 µm, und die Platte hat 0,8 mm Schneidenradius.

1. 1,6 × 32 × 0,8 ÷ 1000 = 0,04096
2. √0,04096 = 0,2024, also höchstens 0,202 mm/U Vorschub

Ein geplanter Vorschub von 0,25 mm/U ergäbe 0,25² ÷ (32 × 0,8) × 1000 = 2,44 µm, also rauer als verlangt.

## Schneidenradien im Vergleich

Höchster Vorschub für Ra 1,6 µm:

| Schneidenradius | Vorschub |
|---|---|
| 0,2 mm | 0,101 mm/U |
| 0,4 mm | 0,143 mm/U |
| 0,8 mm | 0,202 mm/U |
| 1,2 mm | 0,247 mm/U |

Ein größerer Radius erlaubt mehr Vorschub, drückt aber auch stärker gegen das Werkstück und kann bei schlanken Teilen Rattern verursachen.

## Was die Schätzung nicht berücksichtigt

Die echte Oberfläche hängt auch von Platte, Maschine und Werkstoff ab. Aufbauschneide, Schwingungen, Werkzeugverschleiß und Kühlschmierstoff können sie rauer machen als berechnet. Für Wiperplatten gelten andere Regeln. Miss das erste Teil und senke den Vorschub, wenn nötig.

Die Formel gilt nur für Ra. Sie rechnet nicht in Rz um.

## In der App

Die App CNC Lathe Calculator für Android zeigt die Ra-Schätzung aus Vorschub und Schneidenradius neben Drehzahl und Vorschubgeschwindigkeit. Außerdem enthält sie Bereiche für Schnittgeschwindigkeit und Vorschub zu 31 Werkstoffen. Für die Spindel nimm den [Schnittdaten-Rechner zum Drehen](../lathe-speeds-and-feeds-calculator/).
