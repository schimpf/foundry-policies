# Nachbestellliste berechnen für die Speisekammer

> Trage Artikel mit Bestand und Mindestbestand ein. Der Rechner zeigt, was knapp ist und wie viel du nachkaufen sollst, wie die Liste der App.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/de/pantry-restock-list-calculator/
- App: Pantry: NFC Vorratsliste, https://apps.schimpf.es/nfc-pantry-restock-tags/de/index.md
## So entsteht die Liste

Der Rechner folgt der Nachbestellliste der App NFC Pantry Restock Tags. Jede Zeile hat einen Namen, den Bestand und einen Mindestbestand.

1. Ein Artikel ist knapp, wenn sein Mindestbestand über 0 liegt und der Bestand beim Mindestbestand oder darunter liegt.
2. Nur knappe Artikel kommen auf die Liste. Artikel über ihrem Mindestbestand fehlen, ebenso Artikel mit Mindestbestand 0.
3. Die vorgeschlagene Menge für einen knappen Artikel ist 2 x Mindestbestand - Bestand, mindestens 1.
4. Die Summe ist die Gesamtzahl der vorgeschlagenen Mengen.

Lass eine Zeile leer, um sie zu überspringen. Namen sind nur Beschriftungen und ändern das Ergebnis nicht.

## Rechenbeispiel

Fünf Artikel aus der Speisekammer, wie oben eingetragen.

| Artikel | Bestand | Mindestbestand | Knapp? | Rechnung | Kaufen |
|---|---|---|---|---|---|
| Nudeln | 3 | 4 | ja | 2 x 4 - 3 | 5 |
| Dosentomaten | 12 | 6 | nein | | |
| Kaffee | 0 | 3 | ja | 2 x 3 - 0 | 6 |
| Reis | 5 | 2 | nein | | |
| Olivenöl | 1 | 2 | ja | 2 x 2 - 1 | 3 |

Drei von fünf Artikeln sind knapp, und der Einkauf umfasst insgesamt 14 Stück. Jeder Kauf bringt einen Artikel zurück auf den doppelten Mindestbestand, bis zur nächsten Warnung ist also ein voller Mindestbestand an Verbrauch nötig.

## Was der Rechner nicht abdeckt

- Die App führt den Bestand für dich. Ein Tipp auf den NFC-Sticker am Regal bucht 1 oder deine eingestellte Schrittweite dazu oder ab, du tippst also keine Zahlen ein.
- Die App baut die Nachbestellliste selbst und sendet eine Meldung, wenn ein Artikel seinen Mindestbestand erreicht.
- Du kannst eine Menge in der Liste vor dem Kauf ändern, bis zu 9.999 pro Eintrag.
- Der Verlauf jedes Artikels zeigt jede Auffüllung und Entnahme mit der Uhrzeit.
- Der Rechner merkt sich deine Zeilen nicht. Die App speichert die Artikel auf dem Handy und arbeitet ohne Internet.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/de/pantry-restock-list-calculator/
