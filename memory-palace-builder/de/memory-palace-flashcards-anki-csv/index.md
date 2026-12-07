# Gedächtnispalast Lernkarten: Anki Import und CSV

> Anki-Stapel oder CSV-Datei in einen Gedächtnispalast importieren: Grenzen, Spaltenzuordnung, Ablage der Stationen und Tipps zur Vorbereitung.

- Web: https://apps.schimpf.es/memory-palace-builder/de/memory-palace-flashcards-anki-csv/
- App: Gedächtnispalast: Loci Methode, https://apps.schimpf.es/memory-palace-builder/de/index.md
Wenn du schon einen Stapel Lernkarten hast, musst du ihn für einen Gedächtnispalast nicht neu abtippen. Memory Palace Builder kann einen Palast aus einem Anki-Paket (.apkg) oder einer CSV-Datei füllen. Die Karten werden zu Stationen, und jede Station bekommt einen eigenen FSRS-Plan. Der Import gehört zu Pro.

## Was du brauchst

- Einen Anki-Export als .apkg oder eine CSV-Datei.
- Einen Palast mit mindestens einem Foto. Importierte Stationen landen auf dem letzten Foto des Palasts.
- Zeit, die Stationen danach zu verschieben. Die App ordnet importierte Markierungen in einem Raster mit 5 pro Reihe am oberen Rand des Fotos an, und du ziehst jede zu einem Orientierungspunkt.

## Grenzen

| Grenze | Wert |
|---|---|
| Dateigröße | 20 MB |
| Zeilen | 5.000 |
| Gelesene Spalten pro Zeile | 20 |
| Text pro Zelle | 500 Zeichen |
| Emoji | bis zu 8 Zeichen |

Eine Datei über der Größen- oder Zeilengrenze wird mit einer Fehlermeldung abgelehnt, und nichts wird importiert. Steuerzeichen werden aus den Zellen entfernt, und HTML in Anki-Feldern wird zu reinem Text.

## Export aus Anki

1. Öffne in Anki am Computer den Stapel und wähle Exportieren.
2. Wähle das Format .apkg für ein Paket oder Notizen als Klartext (.txt) für eine Textdatei mit einer Notiz pro Zeile.
3. Kopiere die Datei auf dein Handy. Der CSV-Import erkennt Komma, Semikolon oder Tabulator zwischen den Feldern, eine Textdatei mit Tabulatoren funktioniert also.
4. Halte Stapel bei höchstens 5.000 Notizen. Teile einen größeren Stapel in mehrere Dateien.

## Schritte beim Import

1. Öffne den Palast und wähle den Import.
2. Wähle die .apkg- oder CSV-Datei.
3. Wähle, welche Spalte der Stationstext wird. Du kannst eine zweite Spalte hinzufügen, die in einer neuen Zeile an die erste angehängt wird.
4. Wähle, welche Spalte das Emoji wird, oder keine. Die App schlägt eine Spalte vor, wenn die ersten Zeilen kurz sind und weder Buchstaben noch Ziffern enthalten.
5. Prüfe die Vorschau der ersten drei Stationen.
6. Bestätige. Die Stationen kommen nach der letzten vorhandenen Station dazu, in der Reihenfolge der Datei.

## CSV vorbereiten

Eine CSV mit zwei Spalten funktioniert gut:

| Text | Emoji |
|---|---|
| Hirnnerv III: Okulomotorius | 👁 |
| Hirnnerv IV: Trochlearis | 🪢 |
| Hirnnerv V: Trigeminus | 🔱 |

- Enthält die erste Zeile Spaltennamen, schalte im Schritt der Zuordnung die Option "Erste Zeile ist eine Überschrift" ein. Die App überspringt dann diese Zeile.
- Halte jede Zelle bei höchstens 500 Zeichen. Längerer Text wird abgeschnitten.
- Nimm einen Eintrag pro Zeile. Eine Zeile wird eine Station.

## Die Stationen platzieren

Eine importierte Liste hat eine Reihenfolge. Ihre Markierungen sitzen in einem Raster am oberen Rand des Fotos, weit weg von jedem Orientierungspunkt. Dieser Schritt macht aus der Liste einen Gedächtnispalast.

1. Öffne den Palasteditor und suche die erste importierte Station.
2. Ziehe sie auf einen Orientierungspunkt im Foto.
3. Gib dem Eintrag ein lebendiges Bild. Der Text der Karte ist der Hinweis, das Bild ist deins.
4. Arbeite die Liste der Reihe nach ab, damit die Route der Reihenfolge des Stapels entspricht.

Bei 30 importierten Karten plane zwei oder drei Fotos mit je 10 bis 15 Markierungen ein und verschiebe die Stationen im Editor per Ziehen auf die anderen Fotos. Auf einem vollen Foto sind benachbarte Markierungen schwer zu unterscheiden. Tipps zum Abstand stehen in [Gedächtnispalast aus Fotos erstellen](../memory-palace-from-photos/).

## Unterschiede zu Anki

- Die App liest nur die Kartenfelder. Jede Station beginnt als neue Karte ohne Wiederholungsverlauf.
- Ordnest du eine zweite Spalte zu, enthält der Stationstext beide Zeilen. Beim Aufdecken siehst du den ganzen Text.
- Die Planung nutzt FSRS-5 mit 90 % Ziel. [So funktioniert FSRS Spaced Repetition](../fsrs-spaced-repetition-explained/) erklärt die Intervalle.

## Nach dem Import

Starte das Üben. Neue Stationen kommen in der Reihenfolge der Route. Nach jeder Bewertung zeigt die App das nächste Intervall auf dem Knopf, etwa 10 Min. oder 3 T. Dein Fortschritt bleibt auf deinem Handy, und du kannst ihn in eine Datei deiner Wahl sichern, auf Wunsch mit Passwort. Sicherung und Wiederherstellung gehören ebenfalls zu Pro.
