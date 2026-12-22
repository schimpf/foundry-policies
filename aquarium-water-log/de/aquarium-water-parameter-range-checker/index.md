# Aquarium Wasserwerte prüfen: Zielbereich-Check

> Prüfe, ob dein Wassertest-Ergebnis im Zielbereich für Süßwasser-, Pflanzen- oder Riffbecken liegt, in dKH oder ppm und °C oder °F.

- Web: https://werkalio.com/aquarium-water-log/de/aquarium-water-parameter-range-checker/
- App: Tanklog: Wasserwerte Logbuch, https://werkalio.com/aquarium-water-log/de/index.md
## So funktioniert die Prüfung

Wähle den Beckentyp und den Parameter, gib den Wert aus deinem Testkit ein, und der Check vergleicht ihn mit einem Zielbereich. Die Bereiche sind die Startwerte, die die App Aquarium water log bei einem neuen Becken setzt. Du kannst Minimum und Maximum mit eigenen Zahlen überschreiben.

Der Vergleich folgt drei Regeln:

- Die Grenzen gehören dazu. Ein Wert, der genau dem Minimum oder dem Maximum entspricht, liegt im Bereich.
- Es gibt keine Toleranz. 9,01 dKH liegt über einem Maximum von 9.
- Ein Ziel kann nur eine Grenze haben. Ammoniak und Nitrit haben ein Maximum von 0 und kein Minimum, jeder Wert über 0 liegt also über dem Bereich.

Karbonathärte (KH), Gesamthärte (GH) und Temperatur werden in dKH, dGH und °C verglichen. Zeigt dein Testkit ppm oder dein Thermometer °F an, rechnet der Check den Wert zuerst um: ppm geteilt durch 17,848 ergibt dKH, und (°F − 32) × 5 / 9 ergibt °C.

## Startbereiche

| Parameter | Süßwasser | Pflanzenbecken | Riffbecken |
| --- | --- | --- | --- |
| pH | 6,5 bis 7,5 | 6,5 bis 7,5 | nicht gesetzt |
| KH | 3 bis 8 dKH | 3 bis 8 dKH | 7 bis 9 dKH |
| Nitrat | bis 20 ppm | bis 20 ppm | 2 bis 10 ppm |
| Phosphat | nicht gesetzt | 0,5 bis 2 ppm | 0,02 bis 0,1 ppm |
| Temperatur | 24 bis 26 °C | 24 bis 26 °C | 25 bis 26 °C |

Pflanzenbecken starten außerdem mit Bereichen für Eisen (0,05 bis 0,5 ppm) und CO2 (20 bis 30 ppm). Riffbecken starten mit Calcium (400 bis 450 ppm), Magnesium (1250 bis 1350 ppm) und Salinität (1,024 bis 1,026 SG).

## Beispiel

Ein Testkit für ein Riffbecken zeigt 160 ppm Karbonathärte. Geteilt durch 17,848 sind das 8,96 dKH. Der Riffbereich liegt bei 7 bis 9 dKH, der Wert ist also im Bereich, nur 0,04 dKH unter der Obergrenze. Ein Wert von 162 ppm wird zu 9,08 dKH und liegt über dem Bereich.

In einem Süßwasserbecken liegt ein Nitratwert von 25 ppm bei einem Maximum von 20 ppm um 5 ppm über dem Bereich.

## Was der Check nicht kann

Er prüft einen Wert nach dem anderen. Die App speichert jeden Test je Becken, markiert Werte außerhalb des Bereichs auf dem Beckenbildschirm und zeichnet für jeden Parameter ein Diagramm mit dem Zielbereich als Band, sodass du siehst, ob ein Wert auf eine Grenze zuläuft, bevor er sie überschreitet. Außerdem kannst du eigene Parameter mit eigener Einheit und eigenem Bereich anlegen.

An interactive calculator is on the web page: https://werkalio.com/aquarium-water-log/de/aquarium-water-parameter-range-checker/
