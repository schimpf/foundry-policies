# Passwortgeschütztes PDF öffnen auf Android

> Passwortgeschütztes PDF auf Android öffnen: die zwei PDF-Passwörter und welche Android-Versionen es in diesem privaten PDF Leser unterstützen.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/open-password-protected-pdf-on-android/
- App: PDF Leser Scanner, https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/index.md
Du tippst auf ein PDF und es verlangt ein Passwort, oder es öffnet sich gar nicht. Ob ein privater PDF Leser es öffnen kann, hängt vom Passwort und von deiner Android-Version ab.

## Zwei Arten von PDF-Passwort

Die PDF-Spezifikation (ISO 32000-1:2008, Abschnitt 7.6, und ISO 32000-2:2020 für PDF 2.0) kennt zwei Passwörter:

| Passwort | Was es bewirkt |
| --- | --- |
| **Benutzerpasswort (Öffnen)** | Nötig, um die Datei zu öffnen und zu lesen. |
| **Besitzerpasswort (Berechtigungen)** | Setzt Grenzen, etwa kein Drucken oder kein Kopieren. Die Datei öffnet sich auch ohne es. |

Ein Leser fragt nur dann nach einem Passwort, wenn die Datei ein Benutzerpasswort hat. Der Absender hat es festgelegt. Niemand kann es aus der Datei auslesen, und die App kann ein verlorenes Passwort nicht wiederherstellen.

## Welche Android-Versionen ein passwortgeschütztes PDF öffnen

In Offline PDF reader and scanner hängt die Antwort von der PDF-Engine des Systems ab:

| Android-Version | Passwortgeschütztes PDF |
| --- | --- |
| Android 15 (API 35) und neuer | Öffnet sich nach Eingabe des Passworts |
| Android 14 (API 34) und älter | Nicht unterstützt. Die App zeigt eine Meldung. |

Auf älteren Versionen zeigt die App „Passwort-PDFs brauchen Android 15“ und erklärt, dass das Gerät sie nicht öffnen kann.

## So öffnest du eines mit Android 15 oder neuer

1. Öffne das PDF aus deinen Dateien, einem E-Mail-Anhang oder einer Cloud-App. Wähle **Öffnen mit** und dann die App, oder wähle es in der App aus.
2. Ein Dialog meldet **Passwort erforderlich**.
3. Gib das Passwort ein und tippe auf **Öffnen**.
4. Ist es falsch, meldet die App **Falsches Passwort**. Versuche es erneut.

Bei Passwörtern zählt die Groß- und Kleinschreibung. Prüfe auf ein Leerzeichen am Ende, wenn du es aus einer Nachricht kopiert hast.

## Wenn du das Passwort nicht hast

- Frage den Absender. Banken, Arbeitgeber und Behörden nutzen oft eine feste Regel, etwa das Geburtsdatum oder die Kundennummer. Die E-Mail oder der Brief nennt meist, welche.
- Suche nicht nach Programmen zum Knacken von Passwörtern für Dateien, die dir nicht gehören. Viele davon sind unsicher, und eine fremde geschützte Datei zu öffnen kann strafbar sein.
- Gehört die Datei dir und das Passwort ist verloren, kann dir die ursprüngliche Quelle (zum Beispiel dein Online-Banking) meist eine neue Kopie geben.

## Wenn es mit einer älteren Android-Version scheitert

Du hast drei Möglichkeiten:

1. Aktualisiere das Handy auf Android 15, wenn der Hersteller es anbietet.
2. Öffne die Datei am Computer, wo die meisten PDF-Programme ein Passwort annehmen.
3. Bitte den Absender um eine Kopie ohne Benutzerpasswort, wenn der Inhalt nicht vertraulich ist.

## Was der PDF Leser Scanner kann, sobald die Datei offen ist

- Durchgehendes vertikales Scrollen und Weiterlesen an der letzten Seite.
- Das Inhaltsverzeichnis, wenn die Datei eines hat.
- Textsuche, wenn das PDF eine Textebene hat. Bei einem Scan legt die Texterkennung (Pro) eine an.
- Nachtseiten, die die Seitenfarben zum Lesen im Dunkeln umkehren.

Die App merkt sich, wo du aufgehört hast, damit du später weiterlesen kannst. Die Liste der zuletzt geöffneten Dateien merkt sich nur, wo ein PDF liegt. Die App lädt das Original nicht hoch und ändert es nicht, und du kannst die Liste in den Einstellungen löschen.

## Privater PDF Leser: Dein Passwort bleibt auf dem Gerät

Das Öffnen passiert auf dem Gerät. Die App hat keine Internetberechtigung, also werden weder die Datei noch das Passwort, das du eingibst, irgendwohin gesendet.

## Fragen

### Warum öffnet sich dasselbe PDF im Browser, aber nicht hier?

Manche Browser und Desktop-Programme bringen eine eigene PDF-Engine mit. Auf Android nutzt die App die Engine des Systems, die Passwörter ab Android 15 unterstützt.

### Hindert mich das Besitzerpasswort am Lesen?

Nein. Eine Datei mit nur einem Besitzerpasswort öffnet sich ohne Abfrage. Die Grenzen gelten für Aktionen wie Drucken.

### Entfernt die App das Passwort?

Nein. Sie öffnet die Datei nur, damit du sie lesen kannst.

## Ausprobieren

Offline PDF reader and scanner ist ein privater PDF Leser Scanner. Öffne ein geschütztes PDF und gib das Passwort ein.
