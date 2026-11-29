# DAF Verzögerung in ms einstellen: Werte beim Stottern

> Verzögerte Hörrückmeldung (DAF) beim Stottern: übliche Werte in ms, Latenz des Handys, Formel und Rechenbeispiel mit Rechner.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/de/daf-delay-settings-ms/
- App: Stutter Practice: Stottern DAF, https://apps.schimpf.es/android-stutter-practice-offline/de/index.md
Bei der verzögerten Hörrückmeldung (DAF) hörst du deine eigene Stimme einen Bruchteil einer Sekunde später. Für Stottern-Übungen mit DAF stellst du die Verzögerung in Millisekunden (ms) ein. Auf dem Handy kommt aber eine eigene Verzögerung der Audiokette dazu, deshalb ist die eingestellte Zahl nicht immer die Verzögerung, die du hörst. Diese Seite zeigt die Formel und zwei Rechenbeispiele. Zum Tempo beim Sprechen im Takt siehe die [Tabelle Silben pro Minute](../syllables-per-minute-chart/).

## Was DAF beim Stottern ist

Du sprichst ins Mikrofon, und die App spielt deine Stimme nach einer kurzen Verzögerung auf deine Kopfhörer. DAF (verzögerte Hörrückmeldung, englisch delayed auditory feedback) ist eine Technik aus der Sprachtherapie bei Stottern. Wie stark sie hilft, ist von Person zu Person verschieden, und die passende Einstellung findest du am besten mit einer Logopädin oder einem Logopäden. Diese Seite ist eine allgemeine Information und keine medizinische Beratung.

## Übliche DAF-Werte in ms

Stutter Practice stellt die Verzögerung von 25 bis 250 ms ein. Der Startwert ist 75 ms, dazu gibt es vier Schnellwahl-Werte:

| Schnellwahl | Verzögerung |
|---|---|
| 1 | 50 ms |
| 2 | 75 ms (auch der Startwert) |
| 3 | 100 ms |
| 4 | 150 ms |

Ändere den Wert in kleinen Schritten und behalte den, der sich angenehm anfühlt.

## Warum das Handy Verzögerung hinzufügt

Jedes Android-Handy hat eine Verzögerung zwischen Mikrofon und Kopfhörer. Sie entsteht durch den Eingangspuffer, die Verarbeitung und den Ausgangspuffer und heißt Geräte-Latenz. Wenn du 100 ms in einer App einstellst, die sie nicht beachtet, hörst du womöglich 100 ms plus die Geräte-Latenz.

Stutter Practice liest die Geräte-Latenz bei einer kurzen Kalibrierung aus. Danach justierst du sie nach Gehör, indem du im Takt von Klicks tippst. Der gespeicherte Wert ist:

- Geräte-Latenz = gemessene Grundlatenz + Feinabstimmung
- Die Feinabstimmung ist die mittlere Verspätung deiner letzten Tipps, zwischen 0 und 60 ms.

## Die Formel

- Verzögerung, die die App hinzufügt = Zielverzögerung − Geräte-Latenz
- Der Wert geht nie unter null.
- Liegt das Ziel unter der Geräte-Latenz, hörst du nur die Geräte-Latenz, und die App zeigt eine Warnung.

## Rechenbeispiele

Die Kalibrierung hat eine Geräte-Latenz von 40 ms ergeben.

1. Du willst 100 ms. Die App fügt 100 − 40 = 60 ms hinzu. Du hörst insgesamt etwa 100 ms.
2. Du willst 75 ms. Die App fügt 75 − 40 = 35 ms hinzu.
3. Du willst 25 ms. 25 − 40 ist negativ, also fügt die App 0 ms hinzu. Du hörst etwa 40 ms, mehr als gewünscht. Die App warnt dich, dass deine Einstellung unter der Geräte-Latenz liegt.

Jetzt eine Geräte-Latenz von 70 ms:

| Ziel | Von der App hinzugefügt | Gehört (etwa) |
|---|---|---|
| 50 ms | 0 ms | 70 ms |
| 75 ms | 5 ms | 75 ms |
| 100 ms | 30 ms | 100 ms |
| 150 ms | 80 ms | 150 ms |

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/de/daf-delay-settings-ms/

## Kopfhörer sind wichtig

- Nimm Kopfhörer mit Kabel oder USB. Sie fügen die geringste Verzögerung hinzu und halten sie gleichmäßig.
- Bluetooth fügt eine zusätzliche Verzögerung hinzu, die von Gerät zu Gerät verschieden ist. Deshalb zeigt die App eine Warnung, wenn ein Bluetooth-Ausgang aktiv ist.
- Auch der Handy-Lautsprecher bekommt eine Warnung, weil er zusätzliche Verzögerung hinzufügt.
- Die Kalibrierung gilt für den Ausgang, den du benutzt hast. Wechselst du die Kopfhörer, kalibriere neu.

## Stottern DAF in der App

Stutter Practice ist eine Android-App für DAF, Sprechen im Takt und [Übungen für den weichen Stimmeinsatz](../easy-onset-exercises-stuttering/). Sie läuft ohne Internetverbindung, hat keine Netzwerkberechtigung und verarbeitet deine Stimme live, ohne sie aufzunehmen. Die Verzögerung änderst du per Schieberegler, Plus- und Minus-Tasten oder Schnellwahl, auch während DAF läuft. DAF lässt sich außerdem mit den Vorlesetexten kombinieren.
