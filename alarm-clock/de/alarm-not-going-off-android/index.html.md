# Wecker klingelt nicht auf Android: Ursachen und Lösungen

> Der Android-Wecker bleibt stumm oder klingelt zu spät? Prüfe Lautstärke, genaue Wecker und Akku-Optimierung. Mit Tipps für Schwerschläfer.

- Web: https://apps.schimpf.es/alarm-clock/de/alarm-not-going-off-android/
- App: Wecker für Schwerschläfer, https://apps.schimpf.es/alarm-clock/de/index.md
Ein Wecker, der nicht klingelt, wird meist von einer Einstellung blockiert. Wer außerdem tief schläft, überhört einen leisen Wecker leicht. Diese Seite nennt die häufigsten Ursachen auf Android und zeigt, wie du jede prüfst.

## Kurze Checkliste

1. Der Wecker ist eingeschaltet und die richtigen Wochentage sind gewählt.
2. Die Uhrzeit stimmt (6:30 Uhr ist nicht 18:30 Uhr).
3. Die Weckerlautstärke ist hoch (nicht die Medienlautstärke).
4. Benachrichtigungen der Wecker-App sind erlaubt.
5. Die Berechtigung für genaue Wecker ist erlaubt, falls deine Android-Version danach fragt.
6. Die Akku-Optimierung schränkt die App nicht ein.
7. Die Hintergrundlimits deines Herstellers stoppen die App nicht.
8. Du hast einen Wecker getestet, der eine Minute später klingelt.

## Ursache 1: Die Weckerlautstärke ist niedrig (so wird es ein lauter Wecker)

Android hat getrennte Lautstärken für Medien, Klingelton und Wecker. Wenn du die Medienlautstärke senkst, ändert sich die Weckerlautstärke nicht. Öffne das Lautstärkefenster, klappe es auf und prüfe den Regler für den Wecker. Wecker spielt über den Wecker-Kanal und klingelt deshalb auch im Lautlos-Modus. Die App wird außerdem langsam lauter, über eine Zeit, die du einstellst: 0 bis 120 Sekunden (Standard ist 30). Bei einer langen Rampe sind die ersten Sekunden absichtlich leise. Stelle 0 ein, damit der Wecker sofort mit voller Lautstärke startet.

## Ursache 2: Berechtigung für genaue Wecker

Android 12 und 12L (API 31 und 32) können Apps daran hindern, genaue Wecker zu setzen, bis du es erlaubst. Ab Android 13 bekommen Wecker-Apps die Berechtigung automatisch. Siehe *Schedule alarms* in der Android-Entwicklerdokumentation. Bei Android 12 oder 12L öffnest du die Spezialzugriffe der App und erlaubst „Wecker und Erinnerungen“.

## Ursache 3: Benachrichtigungen sind aus

Sind Benachrichtigungen blockiert, erscheint der Klingelbildschirm unter Umständen nicht. Öffne die Benachrichtigungseinstellungen der App und schalte sie ein. Ab Android 13 muss die App die Berechtigung für Benachrichtigungen zusätzlich anfragen.

## Ursache 4: Vollbild-Benachrichtigungen

Ab Android 14 braucht eine App die Berechtigung für Vollbild-Benachrichtigungen, um den Klingelbildschirm über dem Sperrbildschirm zu zeigen. Wecker-Apps erfüllen die Bedingungen dafür. Prüfe die Berechtigung in den App-Einstellungen, wenn der Bildschirm beim Klingeln dunkel bleibt.

## Ursache 5: Akku-Optimierung

Android spart Strom, indem es Apps im Hintergrund einschränkt. Nimmst du deine Wecker-App von der Akku-Optimierung aus, sinkt das Risiko, dass das System sie verzögert oder stoppt. Öffne die Akkueinstellungen der App und wähle die Option ohne Einschränkung.

## Ursache 6: Akkusparer der Handyhersteller

Manche Hersteller setzen eigene Limits auf Android obendrauf. Üblich sind Xiaomi, Redmi, Poco, Samsung, Huawei, Honor, OnePlus, Oppo, Vivo und Realme. Sie beenden Apps, die du aus den letzten Apps wegwischst, oder schicken sie schlafen. Die Community-Seite *Don't kill my app* (dontkillmyapp.com) listet, was jeder Hersteller macht. Die Einrichtung von Wecker enthält Schritte für diese Marken.

## Ursache 7: Neustarts und Zeitänderungen

Ein Wecker muss nach einem Neustart, nach einer Zeitänderung und nach einem Zeitzonenwechsel neu gesetzt werden. Wecker macht das von selbst. Nutzt du eine andere App, öffne sie nach einem Update oder Neustart einmal und prüfe, ob der nächste Wecker noch angezeigt wird.

## Wecker testen

Warte nicht bis morgen, um es herauszufinden. Stelle einen Testwecker auf eine Minute später und sperre den Bildschirm. Klingelt er und geht der Bildschirm an, funktionieren die Einstellungen.

## Ein Wecker für Schwerschläfer: So hilft Wecker

- Ein Einrichtungsassistent beim ersten Start führt durch die Einstellungen für genaue Wecker, Benachrichtigungen, Vollbild und Akku und zeigt herstellerspezifische Schritte.
- Ein Testwecker klingelt eine Minute später.
- Du kannst den Assistenten jederzeit in den Einstellungen erneut öffnen.
- Der Wecker wird über die System-Schnittstelle für Weckeruhren gesetzt, die Android als sichtbaren Wecker für den Nutzer behandelt.
- Verschiebst oder löschst du deine eigene Tondatei, spielt stattdessen ein mitgelieferter Ton.
- Verlässt du eine Weck-Aufgabe, klingelt der Wecker nach einer Minute erneut, und er klingelt auch nach einem Neustart wieder, wenn er gerade geklingelt hat.
- Eine Weck-Aufgabe hält den Wecker an, bis du auf den Beinen bist. Wähle einen Wecker mit Rechenaufgaben, Schütteln, einen Wecker mit QR-Code (QR-Code oder Barcode) oder Schritte. Siehe [Rechenaufgaben für den Wecker](../math-alarm-problems-examples/).

Wecker hat keine Internet-Berechtigung, kein Konto und keine Analyse. Die App ist Open Source unter der GNU GPL v3 oder neuer. Öffne die App, schließe den Einrichtungsassistenten einmal ab und starte den Selbsttest.
