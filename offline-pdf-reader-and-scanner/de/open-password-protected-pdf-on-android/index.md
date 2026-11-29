# PDF mit Passwort öffnen auf Android: PDF Leser Scanner

> Warum ein PDF ein Passwort verlangt, ab welcher Android-Version der PDF Leser Scanner passwortgeschützte PDFs öffnet, und die zwei Passwörter.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/open-password-protected-pdf-on-android/
- App: PDF Leser Scanner, https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/index.md
Du tippst auf ein PDF und es verlangt ein Passwort, oder es lässt sich gar nicht öffnen. Ob ein privater PDF Leser es öffnen kann, hängt vom Passwort und von deiner Android-Version ab. Diese Seite behandelt beides.

## Zwei Arten von PDF-Passwort

Die PDF-Spezifikation (ISO 32000-1:2008, Abschnitt 7.6, und ISO 32000-2:2020 für PDF 2.0) kennt zwei Passwörter:

| Passwort | Was es bewirkt |
| --- | --- |
| **Benutzerpasswort (Öffnen)** | Wird gebraucht, um die Datei zu öffnen und zu lesen. |
| **Besitzerpasswort (Berechtigungen)** | Setzt Grenzen, etwa kein Drucken oder kein Kopieren. Die Datei öffnet sich auch ohne es. |

Ein Reader fragt nur dann nach einem Passwort, wenn die Datei ein Benutzerpasswort hat. Der Absender hat es gewählt. Aus der Datei lässt es sich nicht auslesen, und die App kann ein verlorenes Passwort nicht wiederherstellen.

## Welche Android-Versionen passwortgeschützte PDFs öffnen

In Offline PDF reader and scanner hängt die Antwort von der PDF-Engine des Systems ab:

| Android-Version | Passwortgeschütztes PDF |
| --- | --- |
| Android 15 (API 35) und neuer | Öffnet sich nach Eingabe des Passworts |
| Android 14 (API 34) und älter | Nicht unterstützt. Die App zeigt eine Meldung. |

Auf älteren Versionen zeigt die App „Passwort-PDFs brauchen Android 15“ und erklärt, dass das Gerät sie nicht öffnen kann.

## So öffnest du eins ab Android 15

1. Öffne das PDF aus deinen Dateien, einem E-Mail-Anhang oder einer Cloud-App. Wähle **Öffnen mit** und dann die App, oder wähle es in der App aus.
2. Ein Dialog zeigt **Passwort erforderlich**.
3. Gib das Passwort ein und tippe auf **Öffnen**.
4. Ist es falsch, meldet die App **Falsches Passwort**. Versuche es erneut.

Bei Passwörtern zählt die Groß- und Kleinschreibung. Prüfe auf ein Leerzeichen am Ende, wenn du es aus einer Nachricht kopiert hast.

## Wenn du das Passwort nicht hast

- Frage den Absender. Banken, Arbeitgeber und Behörden verwenden oft eine feste Regel, etwa das Geburtsdatum oder die Kundennummer. Die E-Mail oder der Brief nennt meist, welche. Bei Gehaltsabrechnungen vergibt oft die Personalabteilung das Passwort.
- Suche nicht nach Programmen zum Knacken von Passwörtern für Dateien, die dir nicht gehören. Viele davon sind unsicher, und eine fremde geschützte Datei zu öffnen kann strafbar sein.
- Gehört die Datei dir und das Passwort ist verloren, kann die ursprüngliche Quelle (zum Beispiel dein Online-Banking) dir meist eine neue Kopie geben.

## Wenn es auf einer älteren Android-Version scheitert

Du hast drei Möglichkeiten:

1. Aktualisiere das Handy auf Android 15, wenn der Hersteller es anbietet.
2. Öffne die Datei am Computer, wo die meisten PDF-Reader ein Passwort annehmen.
3. Bitte den Absender um eine Kopie ohne Benutzerpasswort, wenn der Inhalt nicht vertraulich ist.

## Was nach dem Öffnen noch geht

- Fortlaufendes Scrollen nach unten und Weiterlesen an der letzten Seite.
- Das Inhaltsverzeichnis, wenn die Datei eines hat.
- Die Textsuche, wenn das PDF eine Textebene hat. Bei einem Scan fügt die Texterkennung (Pro) eine hinzu.
- Nachtseiten, die die Seitenfarben zum Lesen im Dunkeln umkehren.

Die App speichert, wo du aufgehört hast, und du kannst später weiterlesen. Die Liste der zuletzt geöffneten Dateien merkt sich nur, wo ein PDF liegt. Die App lädt das Original nicht hoch und ändert es nicht, und du kannst die Liste in den Einstellungen löschen.

## Datenschutz bei geschützten Dateien

Das Öffnen passiert auf dem Gerät. Die App hat keine Internetberechtigung, deshalb werden die Datei und das eingegebene Passwort nirgends hingesendet.

## Fragen

### Warum öffnet sich dasselbe PDF in meinem Browser, aber hier nicht?

Manche Browser und Desktop-Reader bringen eine eigene PDF-Engine mit. Auf Android nutzt die App die System-Engine, die Passwörter ab Android 15 unterstützt.

### Hindert mich das Besitzerpasswort am Lesen?

Nein. Eine Datei nur mit Besitzerpasswort öffnet sich ohne Abfrage. Die Grenzen gelten für Aktionen wie Drucken.

### Entfernt die App das Passwort?

Nein. Sie öffnet die Datei nur, damit du sie lesen kannst.

## Ausprobieren

Offline PDF reader and scanner ist ein privater PDF Leser Scanner. Öffne ein geschütztes PDF und gib das Passwort ein.
