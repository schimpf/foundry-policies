# Poolchemie Rechner: CSI Sättigungsindex berechnen

> Poolchemie Rechner für den CSI mit Formel und Rechenbeispiel. Ergebnis ins Pool Wassertest Protokoll eintragen und sehen, was zu ändern ist.

- Web: https://apps.schimpf.es/offline-pool-chemistry-log/de/pool-csi-calculator/
- App: Pool Wassertest Protokoll, https://apps.schimpf.es/offline-pool-chemistry-log/de/index.md
Der Calcit-Sättigungsindex (CSI) zeigt, ob dein Poolwasser dazu neigt, Putz und Metall anzugreifen oder Kalk abzusetzen. Ein CSI nahe null bedeutet ausgewogenes Wasser. Auf dieser Seite findest du einen Rechner, die Formel und ein Rechenbeispiel.

## CSI Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/offline-pool-chemistry-log/de/pool-csi-calculator/

## So liest du das Ergebnis

- **Unter -0,3:** korrosiv. Das Wasser kann Putz anlösen, Fugen beschädigen und Metallteile angreifen.
- **-0,3 bis +0,3:** ausgewogen. Diesen Bereich nutzt Pool Chem Log als Ziel.
- **Über +0,3:** kalkabscheidend. Kalk kann sich an Fliesen, Oberflächen, in der Salzzelle und im Wärmetauscher absetzen.

Der Bereich von -0,3 bis +0,3 ist ein praxisnahes Ziel. Pools mit Putz profitieren am meisten, wenn sie darin bleiben.

## Was in den CSI eingeht

Der CSI nutzt diese Messwerte:

- pH
- Gesamtalkalinität (TA) in ppm
- Calciumhärte (CH) in ppm
- Cyanursäure (CYA) in ppm
- Borate in ppm (optional)
- Salz in ppm
- Wassertemperatur

ppm entspricht mg/l. Die Alkalinität nennst du vielleicht Säurekapazität (KS4,3) in mmol/l: 1 mmol/l sind 50 ppm TA. Die Calciumhärte kennst du vielleicht in °dH: 1 °dH sind etwa 17,8 ppm.

Warmes Wasser setzt eher Kalk ab, deshalb zählt die Temperatur. Salz wirkt über die Ionenstärke nur wenig. Wenn du deinen Salzgehalt nicht kennst, nimmt der Rechner 1.000 ppm an. Das ist typisch für Füllwasser plus Chlor-Nebenprodukte. Lässt du CYA oder Borate leer, zählen sie als 0.

## Die Formel

Die Formel ist die von Trouble Free Pool (TFP) und Pool Math. Sie stammt vom Chemiker, der als "chem geek" bekannt ist.

CSI = pH - 6,9395 + log10(CH) + log10(Carbonat-Alkalinität) - 2,56 x sqrt(I) / (1 + 1,65 x sqrt(I)) - 1412,5 / T

Dabei gilt:

- **Carbonat-Alkalinität** = TA - 0,38772 x CYA / (1 + 10^(6,83 - pH)) - 4,63 x Borate / (1 + 10^(9,11 - pH)). CYA und Borate zählen im Testset zur TA, helfen dem Carbonat-Gleichgewicht aber nicht, deshalb werden sie abgezogen.
- **I (Ionenstärke)** = (1,5 x CH + TA) / 50045 + Salz / 58440.
- **T** ist die Wassertemperatur in Kelvin: Grad C + 273,15.

Ist CH gleich 0 oder die Carbonat-Alkalinität 0 oder kleiner, lässt sich der CSI nicht berechnen.

## Rechenbeispiel

Ein Folienpool misst:

- pH 7,5
- TA 80 ppm
- CH 250 ppm
- CYA 40 ppm
- Borate 0
- Salz 1.000 ppm (angenommen)
- Wasser 26 °C, das sind 299,15 K

Schritt für Schritt:

1. Carbonat-Alkalinität: 10^(6,83 - 7,5) = 0,2138, also CYA-Anteil = 0,38772 x 40 / 1,2138 = 12,78. Carbonat-Alkalinität = 80 - 12,78 = 67,22.
2. Ionenstärke: (1,5 x 250 + 80) / 50045 + 1000 / 58440 = 0,00909 + 0,01711 = 0,02620. Die Wurzel daraus ist 0,1619.
3. Ionenterm: 2,56 x 0,1619 / (1 + 1,65 x 0,1619) = 0,4145 / 1,2671 = 0,3271.
4. Temperaturterm: 1412,5 / 299,15 = 4,7217.
5. Logarithmen: log10(250) = 2,3979 und log10(67,22) = 1,8275.
6. Summe: 7,5 - 6,9395 + 2,3979 + 1,8275 - 0,3271 - 4,7217 = -0,26.

Der CSI liegt bei etwa -0,26. Das ist noch im ausgewogenen Bereich, aber nah an der unteren Grenze.

## Was tun, wenn der CSI nicht passt?

Ist der CSI zu niedrig (korrosiv), erhöhe einen dieser Werte:

- **Calciumhärte:** der größte Hebel für Pools mit Putz. Calciumchlorid erhöht sie, aber langsam, also gib es in Schritten zu.
- **pH:** Eine Erhöhung des pH um 0,1 hebt den CSI um etwa 0,1.
- **Gesamtalkalinität:** Natron erhöht sie.

Ist der CSI zu hoch (kalkabscheidend), senke den pH mit Säure oder senke die TA. Um Calcium zu senken, musst du Wasser austauschen, denn kein Produkt entfernt es.

Die Calcium-Ziele in Pool Chem Log hängen von der Oberfläche ab:

| Oberfläche | CH-Bereich (ppm) |
|---|---|
| Putz oder Kiesel | 250 bis 650 |
| Folie oder GFK | 50 bis 350 |
| Acryl | 150 bis 250 (üblicher Bereich) |

Die Bereiche für Putz, Kiesel, Folie und GFK folgen den TFP-Hinweisen. Der Bereich für Acryl ist ein in der Branche üblicher Bereich.

## Borate und Salz

Borate sind optional. Manche Besitzer halten 30 bis 50 ppm als pH-Puffer. Wenn du Borate nutzt, nimm sie in die Rechnung auf, denn sie erhöhen die TA-Anzeige, ohne dem Gleichgewicht zu helfen. Salzwasser-Pools sollten ihren echten Salzgehalt eingeben.

## Grenzen

Der CSI ist ein Modell und hängt von genauen Messungen ab, besonders bei TA, CH und pH. Ein kleiner Messfehler kann den CSI um 0,1 oder mehr verschieben. Teste erneut, bevor du etwas Großes änderst. Mische niemals Chemikalien, trage Schutzausrüstung und folge dem Etikett des Produkts.

## CSI im Pool Wassertest Protokoll verfolgen

Pool Chem Log ist ein Pool Wassertest Protokoll für Android, das ohne Internet arbeitet. Die App berechnet den CSI aus jedem Test, den du einträgst, mit Boraten und Salz, und nutzt die Temperatur vom letzten Test. Sie zeigt außerdem deine Ziele nach Oberfläche, berechnet Dosierungen für Calcium, Alkalinität und pH und speichert alle Tests in einem Verlauf. Die Formel in der App ist dieselbe wie auf dieser Seite. Die App ist auf Englisch.
