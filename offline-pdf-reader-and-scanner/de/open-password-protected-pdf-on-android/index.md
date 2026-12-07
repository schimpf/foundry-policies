# Passwortgeschütztes PDF öffnen auf Android

> PDF mit Passwort öffnen auf Android: die zwei PDF-Passwörter und welche Android-Versionen es im privaten PDF Leser Scanner unterstützen.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/open-password-protected-pdf-on-android/
- App: PDF Leser Scanner, https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/index.md
Du tippst auf ein PDF und es verlangt ein Passwort, oder es lässt sich gar nicht öffnen. Ob ein privater PDF Leser es öffnen kann, hängt vom Passwort und von deiner Android-Version ab.

## Zwei Arten von PDF-Passwörtern

Die PDF-Spezifikation (ISO 32000-1:2008, Abschnitt 7.6, und ISO 32000-2:2020 für PDF 2.0) kennt zwei Passwörter:

| Passwort | Wofür es gilt |
| --- | --- |
| **Benutzerpasswort (Öffnen-Passwort)** | Nötig, um die Datei zu öffnen und zu lesen. |
| **Besitzerpasswort (Berechtigungen)** | Legt Einschränkungen fest, zum Beispiel kein Drucken oder kein Kopieren. Die Datei öffnet sich auch ohne es. |

Ein Reader fragt nur dann nach einem Passwort, wenn die Datei ein Benutzerpasswort hat. Den Wert hat der Absender gewählt. Aus der Datei lässt er sich nicht auslesen, und die App kann ein vergessenes Passwort nicht wiederherstellen.

## Welche Android-Versionen ein passwortgeschütztes PDF öffnen

In Offline PDF reader and scanner hängt die Antwort von der PDF-Engine des Systems ab:

| Android-Version | Passwortgeschütztes PDF |
| --- | --- |
| Android 15 (API 35) und neuer | Öffnet sich nach Eingabe des Passworts |
| Android 14 (API 34) und älter | Nicht unterstützt. Die App zeigt einen Hinweis. |

Auf älteren Versionen zeigt die App „Passwort-PDFs brauchen Android 15“ und erklärt, dass das Gerät sie nicht öffnen kann.

## So öffnest du eines ab Android 15

1. Öffne das PDF aus deinen Dateien, einem E-Mail-Anhang oder einer Cloud-App. Wähle **Öffnen mit** und dann die App, oder wähle es in der App aus.
2. Ein Dialog zeigt **Passwort erforderlich**.
3. Gib das Passwort ein und tippe auf **Öffnen**.
4. Ist es falsch, meldet die App **Falsches Passwort**. Versuche es noch einmal.

Bei Passwörtern zählt die Groß- und Kleinschreibung. Prüfe auf ein Leerzeichen am Ende, wenn du es aus einer Nachricht kopiert hast.

## Wenn du das Passwort nicht hast

- Frag den Absender. Banken, Arbeitgeber und Behörden verwenden oft eine feste Regel, etwa das Geburtsdatum oder die Kundennummer. Meist steht in der E-Mail oder im Brief, welche.
- Suche keine Programme zum Knacken von Passwörtern für Dateien, die dir nicht gehören. Viele davon sind unsicher, und eine fremde geschützte Datei zu öffnen kann strafbar sein.
- Gehört die Datei dir und das Passwort ist weg, kann die ursprüngliche Quelle (zum Beispiel das Postfach deiner Bank) meist eine neue Kopie bereitstellen.

## Wenn es auf einer älteren Android-Version scheitert

Du hast drei Möglichkeiten:

1. Aktualisiere das Handy auf Android 15, wenn der Hersteller das anbietet.
2. Öffne die Datei am Computer, wo die meisten PDF-Reader ein Passwort annehmen.
3. Bitte den Absender um eine Kopie ohne Benutzerpasswort, wenn der Inhalt nicht vertraulich ist.

## Was der PDF Leser Scanner kann, sobald die Datei offen ist

- Durchgehendes vertikales Scrollen und Weiterlesen an der zuletzt gelesenen Seite.
- Das Inhaltsverzeichnis, wenn die Datei eines hat.
- Textsuche, wenn das PDF eine Textebene hat. Bei einem Scan ergänzt die Texterkennung (Pro) eine.
- Nachtseiten, die die Seitenfarben zum Lesen im Dunkeln umkehren.

Die App merkt sich, wo du aufgehört hast, damit du später weiterlesen kannst. Die Liste der zuletzt geöffneten Dateien merkt sich nur, wo ein PDF liegt. Die App lädt das Original nicht hoch und ändert es nicht. Die Liste kannst du in den Einstellungen löschen.

## Privater PDF Leser: dein Passwort bleibt auf dem Gerät

Das Öffnen passiert auf dem Gerät. Die App hat keine Internetberechtigung, deshalb werden die Datei und das eingegebene Passwort nirgendwohin gesendet.

## Fragen

### Warum öffnet sich dasselbe PDF im Browser, aber hier nicht?

Manche Browser und Desktop-Reader bringen eine eigene PDF-Engine mit. Auf Android nutzt die App die Engine des Systems, die Passwörter ab Android 15 unterstützt.

### Hindert mich das Besitzerpasswort am Lesen?

Nein. Eine Datei, die nur ein Besitzerpasswort hat, öffnet sich ohne Abfrage. Die Einschränkungen gelten für Aktionen wie Drucken.

### Entfernt die App das Passwort?

Nein. Sie öffnet die Datei nur, damit du sie lesen kannst.

## Ausprobieren

Offline PDF reader and scanner ist ein privater PDF Leser Scanner. Du kannst damit auch Dokumente scannen und PDF unterschreiben. Öffne ein geschütztes PDF und gib das Passwort ein.
