# Betriebsstunden-Rechner: Wann ist die Wartung fällig?

> Zwei Zählerstände (Stunden oder km) und den Stand der nächsten Wartung eingeben. Du erhältst die Nutzung pro Tag und das erwartete Datum.

- Web: https://werkalio.com/equipment-maintenance-manager/de/service-hours-date-calculator/
- App: Maschinenwartung: Wartungsbuch, https://werkalio.com/equipment-maintenance-manager/de/index.md
## So wird das Datum geschätzt

Der Rechner nimmt deine durchschnittliche Nutzung zwischen zwei Zählerständen und schreibt sie fort.

- Durchschnitt pro Tag = (neuester Gesamtstand − früherer Gesamtstand) ÷ Tage zwischen den Ablesungen
- Zählerrest = Zählerstand, bei dem die Wartung fällig ist − neuester Gesamtstand
- Tage bis fällig = Zählerrest ÷ Durchschnitt pro Tag, aufgerundet
- Erwartetes Datum = heute + Tage bis fällig

Beide Ablesungen sollten aus den letzten 60 Tagen stammen. Gezählt werden Kalendertage, Wochenenden und Tage auf dem Betriebshof stecken also im Durchschnitt.

## Rechenbeispiel

Ein Minibagger zeigte am 3. März 2027 1.210 Stunden und am 2. April 2027 1.255 Stunden. Heute ist der 2. April, und die nächste Wartung ist bei 1.300 Stunden fällig.

| Schritt | Rechnung | Ergebnis |
|---|---|---|
| Genutzte Stunden | 1.255 − 1.210 | 45 h |
| Tage zwischen den Ablesungen | 3. März bis 2. April | 30 Tage |
| Durchschnitt pro Tag | 45 ÷ 30 | 1,5 h |
| Reststunden | 1.300 − 1.255 | 45 h |
| Tage bis fällig | 45 ÷ 1,5 | 30 Tage |
| Erwartetes Datum | 2. April + 30 Tage | 2. Mai 2027 |

## Wann es keine Schätzung gibt

Du bekommst die Reststunden, aber kein Datum, wenn beide Ablesungen vom selben Tag sind, der Zähler sich nicht bewegt hat oder die frühere Ablesung älter als 60 Tage ist. Eine niedrigere neuere Zahl bedeutet meist, dass der Zähler übergelaufen ist oder getauscht wurde. Gib dann Gesamtsummen ein, die über den Wechsel hinweg weiterzählen.

Die Schätzung verschiebt sich, wenn sich die Arbeit ändert. Ein Mäher, der im Mai täglich läuft und im Januar steht, braucht zum Saisonbeginn neue Zählerstände.

## Was der Rechner weglässt

Er betrachtet eine Zählergrenze. Eine Arbeit, die auch eine Datumsgrenze hat, etwa ein Ölwechsel alle 100 Stunden oder einmal im Jahr, kann früher fällig sein als hier angezeigt.

Die App Maschinenwartung speichert jeden Zählerstand mit Datum, auf Wunsch mit einem Foto vom Zähler. Sie mittelt aus dem ersten und letzten Stand der vergangenen 60 Tage, prüft Datums- und Zählergrenzen zusammen und kann dich eine feste Zahl von Tagen vor dem erwarteten Datum warnen.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/de/service-hours-date-calculator/
