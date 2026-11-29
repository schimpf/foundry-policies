# Binaurale Beats zum Schlafen: Verlaufsrechner nach Band

> Ein Verlauf für binaurale Beats zum Schlafen von 12 auf 3 Hz: wie viele Minuten in Alpha, Theta und Delta liegen, und der Beat zu jedem Zeitpunkt.

- Web: https://apps.schimpf.es/binaural-beats/de/sleep-binaural-beats-glide-calculator/
- App: Orb: Binaurale Beats Generator, https://apps.schimpf.es/binaural-beats/de/index.md
## So wird der Verlauf berechnet

In der App Binaural Beats kann ein Schritt im Verlauf den Beat von einem Startwert zu einem Endwert gleiten lassen. Das Gleiten ist geometrisch, also in gleichen Schritten auf einer logarithmischen Skala. Von 12 auf 6 Hz dauert genauso lange wie von 6 auf 3 Hz. Der Beat an einem Punkt im Schritt ist:

Beat = Start × (Ende ÷ Start) ^ (vergangene Minuten ÷ Länge des Schritts)

Sind Start und Ende gleich, bleibt der Beat konstant.

Der Rechner teilt den Verlauf an den Bandgrenzen der App: Delta unter 4 Hz, Theta unter 8, Alpha unter 12, Beta unter 30, Gamma ab 30. Die Zeit in einem Band ist der Anteil der logarithmischen Strecke in diesem Band mal die Länge des Schritts.

## Rechenbeispiel

Das ist die Idee von Runterkommen aus der App, als einzelner Verlauf von 30 Minuten von 12 Hz auf 3 Hz, etwa für binaurale Beats zum Schlafen.

- 12 Hz ist der Start. Nach den Grenzen der App ist das Beta, und der Beat fällt sofort in Alpha.
- Alpha (12 bis 8 Hz): 8,8 Minuten
- Theta (8 bis 4 Hz): 15 Minuten
- Delta (4 bis 3 Hz): 6,2 Minuten

Der Beat in der Mitte ist das geometrische Mittel, 12 × (3 ÷ 12) ^ 0,5 = 6 Hz. Eine gerade Linie würde 7,5 Hz ergeben, der logarithmische Verlauf fällt also am Anfang schneller und am Ende langsamer.

## Was der Rechner nicht berücksichtigt

- Mehrere Schritte. Die App reiht Schritte aneinander, jeden mit eigenem Beat-Bereich, Träger und eigener Länge. Runterkommen besteht aus drei: 12 auf 6 Hz in 15 Minuten, 6 auf 3 Hz in 10 Minuten, dann 3 Hz gehalten für 5.
- Die Zeit nach dem letzten Schritt. Die App hält die Endwerte, bis die Sitzungslänge erreicht ist.
- Den Klang. Trägerton, Beat-Art, Rauschen und Lautstärke stellst du in der App ein, und ein Diagramm dort zeigt den Beat über die ganze Sitzung.
- Das Ein- und Ausblenden. Jede Sitzung blendet 10 Sekunden lang ein und am Ende wieder aus.

Die Bandnamen sind Bezeichnungen und versprechen kein bestimmtes Gefühl. Die Belege für binaurale Beats sind uneinheitlich.

An interactive calculator is on the web page: https://apps.schimpf.es/binaural-beats/de/sleep-binaural-beats-glide-calculator/
