# Mindestbestand und Nachbestellmenge berechnen: Formel

> So legst du den Mindestbestand fest und rechnest die Nachbestellmenge aus. Formel, Beispiele und ein kleiner Rechner für die Vorratsliste.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/de/low-stock-level-restock-formula/
- App: Pantry: NFC Vorratsliste, https://apps.schimpf.es/nfc-pantry-restock-tags/de/index.md
Der Mindestbestand ist die Menge, bei der du eine Warnung willst. Die Nachbestellmenge sagt, wie viel du kaufen sollst, wenn die Warnung kommt. Diese Seite zeigt die Formeln, die die App NFC Pantry Restock Tags für beides nutzt, mit Rechenbeispielen und einem Rechner.

## Mindestbestand: die Regel

Ein Artikel ist knapp, wenn beides zutrifft:

1. Du hast einen Mindestbestand über 0 festgelegt.
2. Der aktuelle Bestand ist gleich dem Mindestbestand oder liegt darunter.

Als Formel: **knapp = Mindestbestand > 0 und Bestand <= Mindestbestand**.

Ein Mindestbestand von 0 schaltet die Warnung für diesen Artikel ab. Bestand und Mindestbestand können jede ganze Zahl von 0 bis 9.999.999 sein.

## Nachbestellmenge: die Formel

Die vorgeschlagene Menge füllt den Artikel auf den doppelten Mindestbestand auf:

**Kaufmenge = 2 x Mindestbestand - Bestand**, mindestens 1.

Durch den Faktor 2 hast du nach dem Auffüllen einen Puffer von einem vollen Mindestbestand über der Warnschwelle.

### Rechenbeispiele

| Artikel | Mindestbestand | Bestand | Rechnung | Kaufen |
|---|---|---|---|---|
| Olivenöl (Flaschen) | 2 | 2 | 2 x 2 - 2 | 2 |
| Reis (Packungen) | 3 | 1 | 2 x 3 - 1 | 5 |
| Kaffee (Packungen) | 4 | 0 | 2 x 4 - 0 | 8 |
| Klebeband (Rollen) | 1 | 1 | 2 x 1 - 1 | 1 |
| Mehl (Packungen) | 2 | 3 | nicht knapp, 2 x 2 - 3 = 1 | 1 |

Die letzte Zeile zeigt die Untergrenze von 1. Die App setzt einen Artikel nur auf die Nachbestellliste, wenn er knapp ist. Dieser Fall tritt also nur auf, wenn du die Menge von Hand abfragst.

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/de/low-stock-level-restock-formula/

## Wann die Warnung kommt

Die App sendet eine Warnung, wenn eine Änderung einen Artikel von über dem Mindestbestand auf den Mindestbestand oder darunter bringt. Beispiel: Mindestbestand 2, Bestand 3. Ein Verbrauchs-Tipp senkt den Bestand auf 2, und du bekommst eine Warnung. Ein zweiter Verbrauchs-Tipp senkt ihn auf 1 und sendet nichts, weil der Artikel schon knapp war. Wenn du auf 5 auffüllst und der Bestand später wieder auf 2 fällt, kommt eine neue Warnung.

Blendet dein Sperrbildschirm private Inhalte aus, zeigt die Warnung den Artikelnamen erst nach dem Entsperren.

## Der Bestandsbalken

Jede Artikelzeile zeigt einen Balken. Der Balken ist beim doppelten Mindestbestand voll und bei 0 leer:

**Füllung = Bestand / (2 x Mindestbestand)**, begrenzt auf 0 bis 1.

Für Mindestbestand 4:

| Bestand | Füllung | Status |
|---|---|---|
| 8 oder mehr | 100 % | nicht knapp |
| 6 | 75 % | nicht knapp |
| 4 | 50 % | knapp, am Mindestbestand |
| 2 | 25 % | knapp |
| 0 | 0 % | knapp, leer |

Neben dem Balken steht eine Textmarke, du musst also nicht nach der Farbe urteilen. Ein Artikel mit Mindestbestand 0 zeigt immer einen vollen Balken, weil er keine Warnschwelle hat.

## Zwei weitere Beispiele

- **Ladenregal:** Handyhüllen, Mindestbestand 5, 3 auf Lager. 2 x 5 - 3 = 7, die Liste schlägt also 7 vor. Nachdem du 7 gekauft und den Tipp auf Auffüllen gebucht hast, ist der Bestand 10 und der Balken voll.
- **Große Mengen:** Kopierpapier, Mindestbestand 500, noch 120 Blatt. 2 x 500 - 120 = 880. Die vorgeschlagene Menge kannst du in der Liste ändern, bis zu 9.999 pro Eintrag.

## Den Mindestbestand wählen

- Zähle, wie viele Stück du zwischen zwei Einkäufen verbrauchst, und setze den Mindestbestand auf diese Zahl oder knapp darüber.
- Bei Artikeln mit Lieferzeit rechne den Verbrauch während der Wartezeit dazu.
- Starte mit dem Standardwert 2 und passe ihn pro Artikel an, sobald du siehst, wie schnell der Bestand sinkt.

## Bestand per NFC-Sticker buchen

Von Hand zählen geht, ein Tipp ist schneller. Mit NFC Pantry Restock Tags klebst du einen Sticker ans Regal, hältst das Handy daran, und der Bestand ändert sich um 1 oder um eine Menge, die du einstellst. Die App prüft bei jeder Änderung den Mindestbestand und baut die Nachbestellliste für dich. Die Schritte stehen in [NFC Vorratsliste einrichten](../nfc-inventory-tracker-setup/), und welche Sticker du kaufst, steht in [NFC Tags für die Inventur](../nfc-tag-types-for-inventory/).
