# Rechner: Tage bis zur Mindestbestand-Warnung

> Berechne, in wie vielen Tagen deine NFC Vorratsliste den Mindestbestand meldet und wann das Regal leer ist. Aus dem Verbrauch pro Tag.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/de/days-until-low-stock-alert-calculator/
- App: Pantry: NFC Vorratsliste, https://apps.schimpf.es/nfc-pantry-restock-tags/de/index.md
## So wird gerechnet

Der Rechner nutzt die Regel der App NFC Pantry Restock Tags. Ein Artikel ist knapp, wenn sein Mindestbestand größer als 0 ist und der Bestand beim Mindestbestand oder darunter liegt. Die App sendet eine Warnung, wenn eine Änderung den Artikel von über dem Mindestbestand auf den Mindestbestand oder darunter bringt.

Der Rechner braucht drei Zahlen: den Bestand, den Mindestbestand und den durchschnittlichen Verbrauch pro Tag.

- Tage bis zur Warnung = (Bestand - Mindestbestand) / Verbrauch pro Tag, aufgerundet auf den nächsten ganzen Tag.
- Tage bis leer = Bestand / Verbrauch pro Tag, aufgerundet.
- Nachzukaufende Menge bei der Warnung = 2 x Mindestbestand - Bestand zu diesem Zeitpunkt, mindestens 1.

Ein Mindestbestand von 0 schaltet die Warnung ab. Dann zeigt der Rechner nur den Tag, an dem das Regal leer ist. Liegt der Bestand schon beim Mindestbestand oder darunter, ist der Artikel jetzt knapp und es kommt keine Warnung mehr, denn die App warnt nur beim Wechsel von darüber nach darunter.

## Rechenbeispiel

Haferdrink, 14 Packungen im Regal, Mindestbestand 4, Verbrauch 2 Packungen pro Tag.

| Schritt | Rechnung | Ergebnis |
|---|---|---|
| Packungen bis zur Warnung | 14 - 4 | 10 |
| Tage bis zur Warnung | 10 / 2 | 5 Tage |
| Tage bis leer | 14 / 2 | 7 Tage |
| Bestand an Tag 5 | 14 - 5 x 2 | 4 |
| Nachzukaufende Menge an Tag 5 | 2 x 4 - 4 | 4 |

Die Warnung kommt an Tag 5, und du hast noch 2 Tage zum Einkaufen, bevor das Regal leer ist. Bei einem Mindestbestand von 6 käme die Warnung nach 4 Tagen und du hättest 3 Tage Puffer.

## Was der Rechner nicht abdeckt

- Der echte Verbrauch schwankt. Nimm den Durchschnitt der letzten Wochen.
- Die App führt den echten Bestand. Jeder Tipp auf einen NFC-Sticker bucht 1 oder deine eingestellte Schrittweite dazu oder ab, und der Verlauf pro Artikel zeigt, was du wirklich verbraucht hast.
- Die App sendet die Warnung auf dem Handy, sobald der Bestand den Mindestbestand erreicht. Du musst kein Datum im Blick behalten.
- Die Lieferzeit fehlt in der Rechnung. Braucht ein Artikel 3 Tage bis zur Lieferung, stelle den Mindestbestand so ein, dass die Warnung mindestens 3 Tage vor dem leeren Regal kommt.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/de/days-until-low-stock-alert-calculator/
