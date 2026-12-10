# Umgang dokumentieren: Export als CSV und PDF

> Umgangsprotokoll als CSV oder PDF exportieren: Spalten der Datei und was die SHA-256-Integritätszeile zeigt und was nicht.

- Web: https://apps.schimpf.es/co-parent-exchange-log/de/custody-documentation-export-csv-pdf/
- App: Exchange Log: Umgangsprotokoll, https://apps.schimpf.es/co-parent-exchange-log/de/index.md
## Was du weitergeben kannst

Exchange Log exportiert deine Umgangsdokumentation als eine Datei für die letzten 30 Tage, die letzten 90 Tage oder einen Zeitraum, den du wählst. Die Optionen 30 und 90 Tage schließen heute ein: "Letzte 30 Tage" umfasst heute und die 29 Tage davor.

- CSV: eine Zeile pro Fassung jedes Eintrags.
- PDF-Bericht: alle Einträge im Zeitraum, die Zahl der Verspätungen und Ausfälle und eine Integritätszeile mit einem Hash der Einträge.

Der CSV-Export gehört ohne Kauf zur App. PDF-Berichte gibt es mit dem einmaligen Kauf bei Google Play.

## CSV-Spalten

Die Kopfzeile der CSV ist fest, damit eine Tabellenkalkulation sie jedes Mal lesen kann:

| Spalte | Bedeutung |
| --- | --- |
| entry_id, revision | Welcher Eintrag und welche Fassung davon |
| saved_at | Wann diese Fassung gespeichert wurde |
| occurred_at | Wann die Übergabe stattfand |
| type | DROP_OFF (Abgabe) oder PICK_UP (Abholung) |
| place, children | Wo und welche Kinder |
| expected_at, status, minutes_late | Die Eingaben und das Ergebnis der Verspätungsregel: ON_TIME, LATE oder NO_SHOW |
| condition, note | Dein Text |
| photo_sha256 | Hash eines angehängten Fotos, falls vorhanden |
| latitude, longitude | Nur wenn du den Standortstempel eingeschaltet hast |
| voided | true, wenn der Eintrag storniert wurde |
| revision_hash | Der Kettenhash dieser Fassung |

Zeiten stehen im Format ISO 8601 mit UTC-Versatz, zum Beispiel 2026-03-06T17:42:00+01:00. Die Datei folgt den Anführungsregeln von RFC 4180 (IETF, 2005). Eine Textzelle, die mit =, +, - oder @ beginnt, bekommt einen Apostroph davor, damit eine Tabellenkalkulation sie nicht als Formel ausführt.

Die Spalten sind durch Kommas getrennt. Excel mit deutschen Einstellungen erwartet oft Semikolons und zeigt dann alles in einer Spalte. Importiere die Datei in diesem Fall über Daten > Aus Text/CSV.

Nach den Zeilen endet die Datei mit Kommentarzeilen: Zeitraum, Erstellungszeit, Kettenanfang (Chain head) und der SHA-256 des CSV-Textes.

## So funktioniert die Integritätszeile

Jede Fassung bekommt einen Hash:

hash = SHA-256 aus vorherigem Hash, Eintragsdaten, Speicherzeit und Eintrags-ID, verbunden mit |-Zeichen

Die erste Fassung beginnt mit 64 Nullen. Jede weitere Fassung enthält den Hash davor, über alle Einträge hinweg, sodass die Einträge eine einzige Kette bilden. SHA-256 ist in FIPS PUB 180-4, Secure Hash Standard (NIST, 2015) festgelegt.

Ändert sich eine gespeicherte Fassung, passt ihr Hash nicht mehr, und jedes spätere Glied bricht. "Protokoll prüfen" in den Einstellungen geht die Kette durch und meldet das erste Problem, das es findet: ein gebrochenes Glied, einen falschen Hash, eine Lücke in den Fassungsnummern, einen Eintrag, der von seiner letzten Fassung abweicht, oder ein geändertes Foto.

CSV und PDF drucken denselben Hash des CSV-Textes. Wenn du für einen Zeitraum beide Dateien weitergibst, kann ein Leser sie abgleichen.

## Was die Kette nicht beweist

Die Hash-Kette zeigt, dass die Einträge in der App zusammenpassen. Jemand mit vollem Zugriff auf dein Handy könnte trotzdem eine Kette neu aufbauen. Sieh den Export als sorgfältige, datierte Aufzeichnung deiner eigenen Notizen. Ob ein Gericht sie anerkennt, entscheidet das Gericht. Welches Format dein Fall braucht, sagt dir deine Anwältin oder dein Anwalt.

## Schritte zum Export

1. Öffne Export in Exchange Log.
2. Wähle die letzten 30 Tage, die letzten 90 Tage oder einen eigenen Zeitraum.
3. Wähle CSV, oder PDF, wenn du den Kauf hast.
4. Teile die Datei über das Android-Teilen-Menü mit der Person, die sie braucht.
5. Behalte eine Kopie. Mit dem Hash kannst du später prüfen, ob die Kopie noch stimmt.

Ist ein Eintrag falsch, storniere ihn vor dem Export, denn Einträge lassen sich nicht entfernen. Ein stornierter Eintrag bleibt sichtbar, ist als storniert markiert und wird getrennt von Verspätungen und Ausfällen gezählt. [Umgangsprotokoll: was du bei jeder Übergabe einträgst](../custody-log-what-to-write/) zeigt, wie du Einträge formulierst, und [Verspätung dokumentieren: Minuten richtig zählen](../late-pickup-log-minutes-late/) erklärt die Minutenspalte.
