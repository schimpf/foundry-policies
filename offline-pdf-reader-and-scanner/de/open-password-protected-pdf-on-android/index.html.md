# Passwortgeschütztes PDF auf Android öffnen, privat

> Warum ein PDF ein Passwort verlangt, ab welcher Android-Version ein privater PDF Leser es öffnet, was bei Fehlern hilft und welche Passwörter es gibt.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/open-password-protected-pdf-on-android/
- App: Schimpf: PDF Leser Scanner, https://apps.schimpf.es/offline-pdf-reader-and-scanner/de/index.md
Du tippst auf ein PDF und es verlangt ein Passwort, oder es lässt sich gar nicht öffnen. Ob ein privater PDF Leser es öffnen kann, hängt vom Passwort und von deiner Android-Version ab. Diese Seite behandelt beides.

## Zwei Arten von PDF-Passwörtern

Die PDF-Spezifikation (ISO 32000-1:2008, Abschnitt 7.6, und ISO 32000-2:2020 für PDF 2.0) kennt zwei Passwörter:

| Passwort | Was es bewirkt |
| --- | --- |
| **Benutzerpasswort (Öffnungspasswort)** | Nötig, um die Datei zu öffnen und zu lesen. |
| **Besitzerpasswort (Berechtigungspasswort)** | Setzt Einschränkungen, etwa kein Drucken oder kein Kopieren. Die Datei öffnet sich auch ohne. |

Ein Reader fragt nur dann nach einem Passwort, wenn die Datei ein Benutzerpasswort hat. Der Absender hat es festgelegt. Niemand kann es aus der Datei auslesen, und die App kann ein vergessenes Passwort nicht wiederherstellen.

## Welche Android-Versionen sie öffnen können

In Offline PDF reader and scanner hängt die Antwort von der PDF-Engine des Systems ab:

| Android-Version | Passwortgeschütztes PDF |
| --- | --- |
| Android 15 (API 35) und neuer | Öffnet sich nach Eingabe des Passworts |
| Android 14 (API 34) und älter | Nicht unterstützt. Die App zeigt eine Meldung. |

Auf älteren Versionen zeigt die App „Passwort-PDFs brauchen Android 15“ und erklärt, dass das Gerät sie nicht öffnen kann.

## So öffnest du eines ab Android 15

1. Öffne das PDF aus deinen Dateien, einem E-Mail-Anhang oder einer Cloud-App. Wähle **Öffnen mit** und dann die App, oder wähle es in der App aus.
2. Ein Dialog zeigt **Passwort erforderlich**.
3. Gib das Passwort ein und tippe auf **Öffnen**.
4. Bei falscher Eingabe meldet die App **Falsches Passwort**. Versuche es erneut.

Bei Passwörtern zählt die Groß- und Kleinschreibung. Achte auf ein Leerzeichen am Ende, wenn du es aus einer Nachricht kopiert hast.

## Wenn du das Passwort nicht hast

- Frag den Absender. Banken, Arbeitgeber und Behörden nutzen oft eine Regel wie Geburtsdatum oder Kundennummer. In ihrer E-Mail oder ihrem Brief steht meist, welche.
- Suche keine Programme zum Knacken von Passwörtern für Dateien, die dir nicht gehören. Viele davon sind unsicher, und fremde geschützte Dateien zu öffnen kann strafbar sein.
- Gehört dir die Datei und das Passwort ist weg, kann die ursprüngliche Quelle (zum Beispiel dein Online-Banking-Postfach) meist eine neue Kopie bereitstellen.

## Wenn es auf einer älteren Android-Version scheitert

Du hast drei Möglichkeiten:

1. Aktualisiere das Handy auf Android 15, falls der Hersteller das anbietet.
2. Öffne die Datei am Computer, wo die meisten PDF-Reader ein Passwort akzeptieren.
3. Bitte den Absender um eine Kopie ohne Benutzerpasswort, wenn der Inhalt nicht sensibel ist.

## Was nach dem Öffnen noch geht

- Durchgehendes vertikales Scrollen und Weiterlesen an der letzten Seite.
- Das Inhaltsverzeichnis, wenn die Datei eines hat.
- Textsuche, wenn das PDF eine Textebene hat. Bei einem Scan ergänzt die Texterkennung (Pro) eine.
- Nachtseiten, die die Seitenfarben zum Lesen im Dunkeln umkehren.

Die App speichert, wo du aufgehört hast, damit du später weiterlesen kannst. Die Liste der zuletzt geöffneten Dateien merkt sich nur, wo ein PDF liegt. Die App lädt das Original nicht hoch und ändert es nicht. Die Liste kannst du in den Einstellungen löschen.

## Datenschutz bei geschützten Dateien

Das Öffnen passiert auf dem Gerät. Die App hat keine Internetberechtigung, deshalb werden weder die Datei noch das eingegebene Passwort irgendwohin gesendet.

## Fragen

### Warum öffnet sich dasselbe PDF im Browser, aber nicht hier?

Manche Browser und Desktop-Reader bringen eine eigene PDF-Engine mit. Auf Android nutzt die App die Engine des Systems, die Passwörter ab Android 15 unterstützt.

### Hindert mich das Besitzerpasswort am Lesen?

Nein. Eine Datei nur mit Besitzerpasswort öffnet sich ohne Abfrage. Die Einschränkungen gelten für Aktionen wie Drucken.

### Entfernt die App das Passwort?

Nein. Sie öffnet die Datei nur, damit du sie lesen kannst.

## Ausprobieren

Offline PDF reader and scanner ist eine PDF-Leser-Scanner-App bei Google Play. Öffne ein geschütztes PDF und gib das Passwort ein.
