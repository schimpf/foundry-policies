# Wiederbeschaffungswert und Kaufpreis: Rechner

> Wie ein Hausrat Inventar Werte summiert: Wiederbeschaffungswert, Kaufpreis, Menge und Raumsummen, mit Rechenbeispiel und Rechner.

- Web: https://apps.schimpf.es/home-inventory-claims/de/replacement-value-vs-purchase-price/
- App: Kept: Hausrat Inventar, https://apps.schimpf.es/home-inventory-claims/de/index.md
Beim Hausrat dokumentieren für den Schadenfall kann jeder Gegenstand zwei Zahlen haben: den Kaufpreis (was Sie bezahlt haben) und den Wiederbeschaffungswert (was ein vergleichbarer neuer Gegenstand heute kostet). Diese Seite zeigt, welche Zahl Kept, die App Home Inventory Claims, in den Summen verwendet und wie die App sie addiert.

## Die zwei Werte

- **Kaufpreis:** was Sie bezahlt haben, laut Kaufbeleg. Er ändert sich nicht.
- **Wiederbeschaffungswert:** die Kosten, einen vergleichbaren neuen Gegenstand jetzt zu kaufen. Er steigt oder sinkt mit dem Markt.

Ein Laptop, vor zwei Jahren für 1.200 gekauft, kostet neu heute vielleicht 900. Ein Vintage-Stuhl, für 50 gekauft, kostet im Ersatz vielleicht 300. Keine der beiden Zahlen ist in jedem Fall die richtige. Was Ihr Versicherer zahlt, hängt vom Wortlaut Ihrer Police ab. Prüfen Sie, ob er den Neuwert oder den Zeitwert des Gegenstands ersetzt.

Kept speichert beide Werte, dazu einen Hinweis zur Wertminderung wie "Gekauft 2021, leichte Gebrauchsspuren". Der Hinweis ist reiner Text. Kept berechnet keine Wertminderung.

## Die Formel, die Kept verwendet

Für jeden Gegenstand:

**Zeilenwert = (Wiederbeschaffungswert, oder Kaufpreis, falls es keinen Wiederbeschaffungswert gibt, oder 0) x Menge**

Danach:

- **Raumsumme** = Summe der Zeilenwerte aller Gegenstände im Raum
- **Gesamtsumme** = Summe aller Raumsummen

Einzelheiten:

1. Hat ein Gegenstand einen Wiederbeschaffungswert, nimmt Kept ihn und lässt den Kaufpreis in der Summe außen vor.
2. Hat er keinen Wiederbeschaffungswert, aber einen Kaufpreis, nimmt Kept den Kaufpreis.
3. Hat er keins von beiden, ist der Zeilenwert 0.
4. Der eingetippte Wert ist der Preis einer Einheit. Kept multipliziert ihn mit der Menge.

Der PDF-Bericht und die Startseite verwenden dieselben Zahlen. Die Tabelle im verschlüsselten ZIP hat Kaufpreis, Wiederbeschaffungswert und Zeilenwert als eigene Spalten.

## Rechenbeispiel

Ein Wohnzimmer und eine Küche.

| Raum | Gegenstand | Menge | Kaufpreis | Wiederbeschaffungswert | Verwendet | Zeilenwert |
|---|---|---|---|---|---|---|
| Wohnzimmer | Fernseher | 1 | 800 | 700 | 700 | 700 |
| Wohnzimmer | Esszimmerstühle | 4 | 85 | keiner | 85 | 340 |
| Wohnzimmer | Laptop | 1 | 1.200 | 900 | 900 | 900 |
| Küche | Mixer | 1 | 60 | keiner | 60 | 60 |

Raumsummen:

- Wohnzimmer: 700 + 340 + 900 = 1.940
- Küche: 60
- Gesamtsumme: 1.940 + 60 = 2.000

Der Fernseher zeigt die erste Regel: Kept zählt 700 und lässt die 800 außen vor. Die Stühle zeigen die zweite und die vierte Regel: 85 ist der Kaufpreis eines Stuhls, und Kept multipliziert mit 4.

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/home-inventory-claims/de/replacement-value-vs-purchase-price/

## So tragen Sie Werte in der App ein

- Tippen Sie den Preis einer Einheit ein und stellen Sie die Menge getrennt ein. Geben Sie nicht 340 für vier Stühle ein und stellen zusätzlich Menge 4 ein.
- Beträge dürfen Sie als "2,799.00", "2.799,00" oder "12,5" eingeben. Kept liest das Trennzeichen so, wie Sie es meinen. Negative Beträge werden nicht angenommen.
- Geld erscheint in der Währung und im Format Ihres Handys.
- Tragen Sie den Wiederbeschaffungswert ein, wenn Sie ihn kennen. Ohne ihn kann ein alter Kaufpreis zu wenig anzeigen gegenüber dem, was Sie heute zahlen würden.

Ohne Premium fasst Kept 50 Gegenstände, und die Summen gelten für diese. Premium hebt die Grenze auf und bringt den PDF-Bericht mit einer Zwischensumme je Raum. Den ganzen Ablauf finden Sie unter [Hausrat Inventar für die Versicherung](../home-inventory-for-insurance/). Für die jährliche Aktualisierung der Werte lesen Sie die [Checkliste](../home-inventory-checklist/).
