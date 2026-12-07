# NFC Tipp-Rechner: Wie viele Tipps pro Lieferung?

> Wie viele NFC-Tipps braucht eine Lieferung? Gib Menge und Schrittweite ein und sieh Tipps, neuen Bestand und Überschuss.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/de/tap-to-restock-taps-calculator/
- App: Pantry: NFC Vorratsliste, https://apps.schimpf.es/nfc-pantry-restock-tags/de/index.md
## So wird gerechnet

Mit NFC Pantry Restock Tags bucht jeder Tipp auf einen Sticker eine Auffüllung um eine feste Schrittweite. Standard ist 1, und du kannst sie von 1 bis 9.999 einstellen. Derselbe Sticker, innerhalb von 2 Sekunden erneut angetippt, wird ignoriert, ein Halten des Handys bucht also nicht doppelt.

- Tipps = gelieferte Stück / Schrittweite, aufgerundet.
- Gebuchte Stück = Tipps x Schrittweite.
- Überschuss = gebuchte Stück - gelieferte Stück.
- Neuer Bestand = alter Bestand + gebuchte Stück. Der Rechner hört bei 9.999.999 auf, der größten Menge, die du für einen Artikel eingeben kannst.

Ein Tipp addiert immer die volle Schrittweite. Der letzte Tipp kann keine Teilmenge buchen, teilt die Schrittweite die Lieferung also nicht glatt, bleibt ein Überschuss.

## Rechenbeispiel

Eine Lieferung von 24 Dosen kommt an. Du hast 3 Dosen im Bestand und einen Mindestbestand von 6.

| Schrittweite | Tipps | Gebuchte Stück | Überschuss | Neuer Bestand |
|---|---|---|---|---|
| 1 | 24 | 24 | 0 | 27 |
| 6 | 4 | 24 | 0 | 27 |
| 10 | 3 | 30 | 6 | 33 |

Von diesen Schrittweiten ist 6 die schnellste, die genau zur Lieferung passt. Bei Schrittweite 10 wäre der Bestand um 6 zu hoch. Das korrigierst du mit der Mengenänderung im Artikel oder machst den letzten Tipp im Ergebnisfenster rückgängig.

Bei einer Lieferung von 20 und Schrittweite 6 zeigt der Rechner 4 Tipps, 24 gebuchte Stück und einen Überschuss von 4.

## Was der Rechner nicht abdeckt

- Verbrauchs-Tipps funktionieren genauso in die andere Richtung. Der Bestand sinkt nie unter 0.
- In der App wechselst du zwischen Auffüllen und Verbrauch, und jeder Tipp steht mit Rückgängig-Option im Verlauf des Artikels.
- Die App prüft nach jedem Tipp den Mindestbestand und sendet eine Warnung, wenn ein Artikel ihn erreicht.
- Der Rechner liest keinen Sticker. Das macht die App, und der Sticker enthält nur eine Artikel-ID, während das Handy alle Daten speichert.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/de/tap-to-restock-taps-calculator/
