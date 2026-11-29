# Alte Dateien finden auf Android: Was belegt Speicher

> Alte Dateien auf Android finden und löschen: Dateien ohne Änderung seit über 90 Tagen, mit Gruppen für Downloads, WhatsApp und APKs.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/de/find-old-files-on-android/
- App: Analyzer: Speicher analysieren, https://apps.schimpf.es/ad-free-storage-analyzer/de/index.md
Alte Dateien sammeln sich an ein paar vorhersehbaren Stellen. Downloads, die du einmal geöffnet hast, Screenshots, die du nicht mehr brauchst, Chat-Medien und Installer-Dateien für Apps, die längst installiert sind. Wenn dein Handy "Speicher voll" meldet und du wissen willst, was deinen Speicher belegt, schau zuerst hier nach. Diese Seite erklärt, wo du suchst, was "alt" bedeutet und wie du sie sicher löschst. Für exakte Kopien siehe [doppelte Dateien auf Android finden](../find-duplicate-files-on-android/).

## Was "alt" bedeutet

Eine Datei ist alt, wenn sie sich eine bestimmte Zeit nicht geändert hat. Android speichert für jede Datei ein Datum der letzten Änderung. Storage Analyzer nennt eine Datei alt, wenn dieses Datum mehr als 90 Tage zurückliegt.

Die Regel in Zahlen: 90 Tage × 24 Stunden × 60 Minuten × 60 Sekunden × 1.000 Millisekunden = 7.776.000.000 ms. Eine Datei ist alt, wenn jetzt minus letzte Änderung größer ist als dieser Wert.

### Rechenbeispiel

Heute ist der 1. November. Prüfe drei Dateien:

| Datei | Zuletzt geändert | Tage her | Alt? |
|---|---|---|---|
| `invoice.pdf` | 15. Juli | 109 | Ja |
| `setup.apk` | 10. September | 52 | Nein |
| `meme.jpg` | 3. August | 90 | Nein, genau 90 ist nicht mehr als 90 |

"Zuletzt geändert" heißt nicht "zuletzt geöffnet". Eine Datei, die du oft öffnest, aber nie änderst, ist trotzdem alt.

## Wo sich alte Dateien verstecken: was Speicher belegt

### Downloads

Browser und Apps speichern standardmäßig hier. Das ist der erste Ordner, den du prüfen solltest.

### Screenshots

Screenshots entstehen für einen Moment und werden selten wieder gebraucht. Oft liegen sie in einem Ordner namens Screenshots.

### WhatsApp-Medien

Fotos, Videos und Sprachnachrichten aus Chats liegen in den WhatsApp-Ordnern. Im Lauf eines Jahres werden sie groß.

### APK-Installer

Eine APK ist eine Installationsdatei für eine App. Nach der Installation braucht man die Datei meist nicht mehr.

## Schritt für Schritt: von Hand aufräumen

1. Öffne einen Dateimanager und gehe zu Downloads.
2. Sortiere nach Datum, die älteste Datei zuerst.
3. Prüfe Dateien, die älter als 90 Tage sind. Lösche, was du nicht brauchst.
4. Wiederhole das für den Ordner Screenshots, die WhatsApp-Ordner und jeden Ordner mit APK-Dateien.
5. Kopiere ein Dokument, das du vielleicht noch brauchst, vor dem Löschen an einen sicheren Ort.

## Alte Dateien finden mit Storage Analyzer

Storage Analyzer analysiert den Speicher deines Handys und der SD-Karte. Nach dem Tippen auf Scan gruppiert die App alte Dateien für dich:

- **Downloads:** alte Dateien im obersten Ordner Download oder Downloads.
- **Screenshots:** alte Dateien in jedem Ordner namens Screenshots.
- **WhatsApp-Medien:** alte Dateien in WhatsApp-Ordnern, auch in WhatsApp Business.
- **APK-Installer:** alte Installer-Dateien (APK, APKS, XAPK und APKM), außer sie liegen in Downloads, Screenshots oder WhatsApp-Ordnern, dann gehören sie in diese Gruppe.
- **Weitere alte Dateien:** alles andere, was alt ist.

"Weitere alte Dateien" lässt deine eigenen Foto-, Video- und Musikordner aus: DCIM, Pictures, Movies, Music, Recordings, Podcasts und Audiobooks. Ein altes Urlaubsfoto ist kein Datenmüll. Willst du diese Ordner prüfen, nutze die Liste zum Finden großer Dateien, nach Größe sortiert.

Der Startbildschirm zeigt eine freigebbare Größe. Sie addiert alte Dateien, APK-Installer und jede doppelte Kopie außer der neuesten. Große Dateien zählen nicht mit, weil eine große Datei allein noch kein Datenmüll ist.

## Ohne Risiko löschen

- Gelöschte Dateien landen im Papierkorb der App. Tippe sofort auf Rückgängig oder stelle sie innerhalb von 7 Tagen aus dem Papierkorb wieder her.
- Nach 7 Tagen sind die Dateien endgültig gelöscht. Die Prüfung läuft beim Start der App und einmal am Tag.
- Dateien werden verschoben, ohne zu kopieren, deshalb geht das Löschen schnell.
- Ordner werden nie gelöscht, nur Dateien.
- Beim Deinstallieren der App wird auch ihr Papierkorb geleert, stelle also vorher wieder her, was du behalten willst.

## Scans sind manuell

Die App scannt nur, wenn du auf Scan tippst. Sie scannt nie im Hintergrund. Im vollen Modus prüft sie mit dem Zugriff auf alle Dateien jeden Ordner im internen Speicher und auf der SD-Karte. Im eingeschränkten Modus betrachtet sie nur die Fotos, Videos und Musik, die Android mit Apps teilt, deshalb ist die Liste der alten Dateien kleiner.

## Kurze Checkliste

- Alt heißt: mehr als 90 Tage seit der letzten Änderung.
- Prüfe zuerst Downloads, Screenshots, WhatsApp-Medien und APK-Dateien.
- Lass persönliche Fotos und Musik aus dem Datenmüll heraus.
- Lösche zuerst in den Papierkorb und leere ihn später.
