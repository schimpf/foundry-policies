# Umgangsprotokoll: Was du bei jeder Übergabe einträgst

> Übergabe Protokoll Kinder führen: die Felder für Abholung und Abgabe, ein Beispieleintrag und Regeln für sachliche Formulierungen.

- Web: https://apps.schimpf.es/co-parent-exchange-log/de/custody-log-what-to-write/
- App: Exchange Log: Umgangsprotokoll, https://apps.schimpf.es/co-parent-exchange-log/de/index.md
## Was ein Umgangsprotokoll ist

Ein Umgangsprotokoll ist deine eigene, datierte Aufzeichnung der Umgangszeiten. Jedes Mal, wenn die Kinder das Zuhause wechseln, hältst du fest, wann, wo und was passiert ist. Mediatoren, Jugendamt und Familiengerichte fragen oft nach Daten und Uhrzeiten. Ein Protokoll, das im Moment der Übergabe entsteht, ist daher verlässlicher als eines, das du später aus dem Gedächtnis rekonstruierst.

Das ist keine Rechtsberatung. Frag deine Anwältin, deinen Anwalt oder die Mediation, was dein Fall braucht.

## Die Felder, die du erfasst

Erfasse jedes Mal dieselben Felder. Ein Abholung-Kind-Protokoll hilft nur, wenn sich die Einträge vergleichen lassen.

| Feld | Was du einträgst | Beispiel |
| --- | --- | --- |
| Art | Abholung oder Abgabe | Abholung |
| Datum und Uhrzeit | Wann die Übergabe stattfand | 06.03.2026, 17:42 |
| Ort | Wo sie stattfand | Schulparkplatz, Lindenstraße |
| Kinder | Welche Kinder übergeben wurden | Mia, Leo |
| Erwartete Zeit | Die vereinbarte Zeit, nur wenn sie zählt | 17:30 |
| Status | Pünktlich, verspätet oder nicht erschienen | Verspätet, 12 Minuten |
| Zustand | Wie das Kind wirkte, in einfachen Worten | Müde, hatte gegessen |
| Notiz | Ein oder zwei Fakten zu allem Ungewöhnlichen | Rucksack im anderen Haushalt geblieben |

Exchange Log, das Umgangsprotokoll für Android, nutzt diese Felder. Ein neuer Eintrag übernimmt Datum und Uhrzeit von deinem Handy. Du wählst Abgabe oder Abholung, prüfst Ort und Kinder und speicherst.

## Ein Beispieleintrag

> Abholung, 06.03.2026, 17:42. Schulparkplatz, Lindenstraße. Mia und Leo. Erwartet 17:30, 12 Minuten verspätet. Mia müde, hatte gegessen. Leos Rucksack blieb im anderen Haushalt.

Jeder Teil dieses Eintrags ist ein Fakt, den jemand prüfen kann. Die Verspätung ergibt sich aus zwei Uhrzeiten: 17:42 minus 17:30 sind 12 Minuten. [Verspätung dokumentieren: Minuten richtig zählen](../late-pickup-log-minutes-late/) zeigt die ganze Regel.

## Regeln für die Formulierung

1. Schreib auf, was du gesehen und gehört hast. "Mia sagte, ihr sei kalt" ist ein Fakt. "Mia wurde vernachlässigt" ist ein Schluss.
2. Zitiere kurze Sätze, wenn jemand etwas Wichtiges gesagt hat, und nenne, wer es gesagt hat.
3. Lass Meinungen über den anderen Elternteil weg. Ein Leser soll dieselben Ereignisse sehen wie du.
4. Schreib den Eintrag am selben Tag, am besten in der Minute der Übergabe.
5. Erfasse auch gute Übergaben. Ein Protokoll nur mit Problemen wirkt einseitig.
6. Beschränke jede Notiz auf das, was bei dieser Übergabe geschah. Andere Themen gehören in einen eigenen Eintrag.

## Fehler korrigieren, ohne das Original zu verlieren

Manchmal vertippst du dich bei einer Uhrzeit oder einem Ort. Ein Umgangstagebuch bleibt glaubwürdig, wenn die Korrektur sichtbar ist und die erste Fassung noch da ist.

In Exchange Log ist die gespeicherte Zeit eines Eintrags gesperrt. Eine Bearbeitung legt eine neue Fassung an und behält das Original. Ein stornierter Eintrag bleibt im Protokoll und ist als storniert markiert, und Einträge werden nie gelöscht. Jede Fassung ist per SHA-256 mit der davor verkettet, und "Protokoll prüfen" in den Einstellungen prüft die Kette. [Wie Umgangsprotokolle exportiert und geprüft werden](../custody-documentation-export-csv-pdf/) erklärt, was diese Prüfung zeigt.

## Wann du einträgst

- Bei jeder Abholung und Abgabe, auch wenn sie wie geplant verläuft.
- Bei einer Verspätung, mit der erwarteten Zeit und den Minuten.
- Bei einem Nichterscheinen, mit der Dauer deines Wartens.
- Bei einem Ortswechsel, der vorher vereinbart war.

## Das Protokoll privat halten

Ein Umgangsprotokoll enthält Namen, Orte und Notizen über Kinder. Exchange Log speichert alles auf deinem Handy. Es gibt kein Konto und keine Cloud, und die Release-Version hat keine Internetberechtigung. Namen, Orte, Notizen und Fotos sind mit einem Schlüssel im Android Keystore verschlüsselt, und die App-Sperre öffnet mit Fingerabdruck oder Bildschirmsperre.
