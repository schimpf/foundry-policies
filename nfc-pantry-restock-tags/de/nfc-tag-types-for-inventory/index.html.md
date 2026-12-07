# NFC Tags für die Inventur: NTAG213, 215 oder 216?

> Welcher NFC Tag für die NFC Tag Inventur? Speicher von NTAG213, NTAG215 und NTAG216 im Vergleich und wie viel Platz ein Sticker braucht.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/de/nfc-tag-types-for-inventory/
- App: Pantry: NFC Vorratsliste, https://apps.schimpf.es/nfc-pantry-restock-tags/de/index.md
Jeder NFC-Sticker, den du für eine NFC Tag Inventur kaufst, muss groß genug für die Daten sein, die du schreibst. Die App NFC Pantry Restock Tags schreibt sehr wenig, der kleinste gängige Typ reicht also aus. Diese Seite vergleicht die drei NTAG-Typen und zeigt, wie groß die Daten sind, die die App schreibt.

## NTAG-Speicher im Vergleich

Quelle: NXP Semiconductors, Datenblatt "NTAG213/215/216 NFC Forum Type 2 Tag compliant IC". Prüfe beim Kauf die aktuelle Revision.

| Typ | Nutzspeicher | Passt für den Vorrats-Eintrag |
|---|---|---|
| NTAG213 | 144 Byte | Ja |
| NTAG215 | 504 Byte | Ja |
| NTAG216 | 888 Byte | Ja |

Alle drei sind NFC Forum Type 2 Tags, und Android-Handys mit NFC lesen und beschreiben sie.

## Wie viele Daten die App schreibt

Die App schreibt einen NDEF-Eintrag vom externen Typ `schimpf.es:pantry`. Die Nutzdaten sind die zufällige 16-Byte-ID des Artikels.

| Teil | Byte |
|---|---|
| Eintragskopf, Typlänge, Nutzdatenlänge | 3 |
| Typname `schimpf.es:pantry` | 17 |
| Nutzdaten (Artikel-ID) | 16 |
| Eintrag gesamt | 36 |

Das Tag-Format fügt noch ein paar Byte für seine Hülle hinzu, die ganze Nachricht bleibt also unter 45 Byte. Der NTAG213 hat etwa das Dreifache an Platz.

## Welchen du kaufst

- **NTAG213:** die kleinste Größe, die die App unterstützt. Nimm ihn für Regale, Gläser und Kisten.
- **NTAG215 oder NTAG216:** funktionieren in der App genauso. Sie passen, wenn ein Stickerset dieses Typs in deiner Größe oder Ausführung leichter zu finden ist.
- Gesperrte oder zu kleine Sticker lassen sich nicht beschreiben. Die App meldet das, und du nimmst einen anderen Sticker.

## Sticker wiederverwenden

Enthält ein Sticker Daten einer anderen App, fragt die App nach deinem OK, bevor sie ihn überschreibt. Ein leerer Sticker braucht keine Bestätigung. Löschst du einen Artikel, wird sein Sticker nicht gelöscht, aber ein Tipp darauf bucht nichts und zeigt eine Meldung über einen unbekannten Tag.

## Vor dem Aufkleben testen

1. Beschreibe den Sticker und halte ihn einmal ans Handy.
2. Prüfe, ob sich der Artikelbestand um deine Schrittweite ändert.
3. Zieh ihn ab, klebe ihn ans Regal und tippe noch einmal.

Das dauert eine Minute pro Sticker und findet defekte Sticker und schlechte Stellen auf Metall, bevor sie an der Wand kleben.

## Sticker für Speisekammer oder Laden

- **Metallregale und Dosen:** Metall blockiert das NFC-Signal. Kaufe Sticker mit dem Vermerk "On-Metal" oder lege einen Abstandshalter unter einen normalen Sticker.
- **Kälte und Feuchtigkeit:** wähle laminierte oder mit Epoxid beschichtete Sticker für Gefrierschrank und Kühlschrank.
- **Größe:** Runde Sticker mit 25 bis 30 mm findest du mit dem Handy leicht. Klebe jeden dorthin, wo du ihn mit einer Hand erreichst.
- **Gläser:** Klebe den Sticker auf den Deckel oder an die Seite, an der die Handyrückseite aufliegt.

## Wo du das Handy hältst

Die NFC-Antenne sitzt bei den meisten Handys auf der Rückseite, oft nahe der Kamera oder in der Mitte. Halte diese Stelle etwa eine Sekunde an den Sticker. Ändert sich der Bestand nicht, bewege das Handy langsam, bis er sich ändert.

## Nächste Schritte

Sind die Sticker am Regal, beschreibe einen pro Artikel und tippe zum Auffüllen. Die Schritte stehen in [NFC Vorratsliste einrichten](../nfc-inventory-tracker-setup/). Wann ein Artikel als knapp gilt, steht in [Mindestbestand und Nachbestellmenge berechnen](../low-stock-level-restock-formula/).
