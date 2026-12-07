# NFC Vorratsliste einrichten: Bestand per NFC buchen

> NFC Vorratsliste einrichten: Sticker beschreiben, Bestand per NFC buchen und Mindestbestand-Warnung erhalten. Schritte und Grenzen.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/de/nfc-inventory-tracker-setup/
- App: Pantry: NFC Vorratsliste, https://apps.schimpf.es/nfc-pantry-restock-tags/de/index.md
Mit einer NFC Vorratsliste änderst du einen Bestand, indem du das Handy an einen Sticker hältst. Diese Anleitung zeigt, wie du sie für Speisekammer, Vorratsraum oder einen kleinen Laden mit NFC Pantry Restock Tags einrichtest. Du brauchst ein Android-Handy mit NFC und ein paar NFC-Sticker.

## Was du brauchst

- Ein Android-Handy oder Tablet mit eingeschaltetem NFC.
- Einen NFC-Sticker pro Artikel. Nimm Typ NTAG213 oder größer (siehe [NFC Tags für die Inventur](../nfc-tag-types-for-inventory/)).
- Die App. Sie braucht kein Konto und hat keine Internetberechtigung.

Ohne NFC am Handy kannst du die Liste trotzdem führen und Bestände von Hand ändern.

## Schritt 1: Artikel anlegen

1. Öffne die App und lege einen Artikel an, mit Namen (bis zu 60 Zeichen), einer optionalen Einheit wie "Flaschen", dem aktuellen Bestand und einem Mindestbestand.
2. Wiederhole das für jedes Produkt.

Ohne Pro kannst du bis zu 10 Artikel verwalten. Pro hebt dieses Limit auf.

Der Mindestbestand bestimmt, wann du eine Warnung bekommst und was auf die Nachbestellliste kommt. Wie das funktioniert, steht in [Mindestbestand und Nachbestellmenge berechnen](../low-stock-level-restock-formula/).

## Schritt 2: Sticker pro Artikel beschreiben

1. Öffne den Artikel und wähle die Schreiben-Option für einen Sticker.
2. Halte die Handyrückseite an einen leeren Sticker.
3. Klebe ihn ans Regal, aufs Glas oder an die Kiste.

Auf dem Sticker steht ein zufälliger 16-Byte-Code und sonst nichts. Er enthält nie den Artikelnamen oder eine Menge, wer ihn mit einem anderen Handy scannt, sieht also keine Bestandsdaten. Alle Daten bleiben in der App.

Enthält ein Sticker schon fremde Daten, fragt die App nach, bevor sie ihn überschreibt. Gesperrte oder zu kleine Sticker lehnt die App mit einer Meldung ab.

## Schritt 3: Tippen zum Auffüllen

1. Halte die Handyrückseite an den Sticker.
2. Der Bestand steigt sofort um deine Schrittweite.
3. Rückgängig machen geht 8 Sekunden lang.

Die Schrittweite kann 1, 5, 10 oder eine eigene Menge bis 9.999 sein. Derselbe Sticker zählt innerhalb von 2 Sekunden nur einmal, ein langes Halten bucht also eine Änderung.

## Schritt 4: Tippen zum Entnehmen

Wenn du etwas herausnimmst, stelle den Tipp auf Verbrauch um, und der Bestand sinkt um die Schrittweite. In den Einstellungen legst du fest, ob ein Tipp standardmäßig auffüllt oder entnimmt.

Ein Tipp legt nie einen Artikel an und löscht keinen. Ein Sticker, dessen Artikel gelöscht wurde, zeigt eine Meldung über einen unbekannten Tag und ändert nichts.

## Schritt 5: Mindestbestand-Warnung erhalten

Sinkt ein Artikel auf seinen Mindestbestand, sendet die App eine Warnung. Weitere Tipps, solange er knapp bleibt, senden keine weiteren Warnungen. Schalte die Warnungen in den Einstellungen ab, wenn du sie nicht willst.

## Schritt 6: Mit der Nachbestellliste einkaufen

- Jeder knappe Artikel steht in einer Liste mit Mengenvorschlag: der doppelte Mindestbestand minus dein aktueller Bestand.
- Ändere jede Menge, bevor du einkaufst.
- Hake Gekauftes ab und buche es mit einem Tipp als aufgefüllt.
- Teile die Liste als Text mit einer App deiner Wahl.

## Den Verlauf ansehen

Jeder Artikel führt einen Verlauf mit jeder Auffüllung, Entnahme und Handkorrektur samt Uhrzeit. Er zeigt, wie schnell ein Artikel zur Neige geht, und hilft dir, einen besseren Mindestbestand zu wählen.

## Export und Backup

CSV-Export für Tabellenprogramme sowie verschlüsseltes Backup und Wiederherstellung brauchen Pro. Die Backup-Datei nutzt ein Passwort, das du wählst, und die App kann ein vergessenes Passwort nicht wiederherstellen.
