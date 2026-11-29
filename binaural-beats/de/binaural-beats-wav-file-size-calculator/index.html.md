# Binaurale Beats: WAV-Dateigröße berechnen

> Wie groß ist der WAV-Export binauraler Beats? Größe in MB für 5, 10 und 30 Minuten oder die ganze Sitzung, bei 44,1 kHz, 16 Bit, Stereo.

- Web: https://apps.schimpf.es/binaural-beats/de/binaural-beats-wav-file-size-calculator/
- App: Orb: Binaurale Beats Generator, https://apps.schimpf.es/binaural-beats/de/index.md
## So wird die Größe berechnet

Eine WAV-Datei speichert jeden Abtastwert unkomprimiert. Die App Binaural Beats rendert eine Sitzung des Generators für binaurale Beats offline als Audio mit 44,1 kHz, 16 Bit, Stereo. Das ergibt eine feste Datenrate:

- 44.100 Abtastwerte pro Sekunde
- 2 Kanäle (links und rechts)
- 2 Byte pro Abtastwert (16 Bit)

Eine Sekunde braucht also 44.100 × 2 × 2 = 176.400 Byte. Dazu kommt ein Header von 44 Byte. Der Rechner zeigt Megabyte als Byte geteilt durch 1.000.000.

Die App begrenzt den Export außerdem auf die Länge der Sitzung. Läuft eine Sitzung 20 Minuten und du wählst die ersten 30, bekommst du 20.

## Rechenbeispiel

Nimm die Vorlage Tiefschlaf, eine Sitzung von 45 Minuten mit rosa Rauschen:

- 45 Minuten = 2.700 Sekunden
- 2.700 × 176.400 = 476.280.000 Byte
- plus 44 Byte Header = 476,28 MB

Für diese Sitzung stehen die ersten 5, 10 oder 30 Minuten zur Wahl oder alle 45:

| Export | Größe |
|---|---|
| Erste 5 Minuten | 52,92 MB |
| Erste 10 Minuten | 105,84 MB |
| Erste 30 Minuten | 317,52 MB |
| Ganze 45 Minuten | 476,28 MB |

Eine Sitzung ohne Zeitlimit bietet nur 5, 10 und 30 Minuten an, weil es keine volle Länge zum Rendern gibt.

## Warum die Größe nicht vom Beat abhängt

Binaurale Beats, monaurale Beats und isochrone Töne erzeugen alle gleich viele Abtastwerte. Beat-Rate, Trägerton und Rauschart verändern den Klang und lassen die Byte-Zahl gleich. Eine Datei von 90 Minuten ist 952,56 MB groß, ob der Beat 2 Hz oder 40 Hz hat.

## Was der Rechner nicht berücksichtigt

- Ein- und Ausblenden. Die App blendet die ersten und letzten 10 Sekunden ein und aus (bei einem sehr kurzen Export die halbe Länge), und beides liegt innerhalb der gewählten Länge.
- Den Klang selbst. Die App rendert die Vorlage genau, auch Verlaufsschritte, die den Beat von einer Rate zur anderen gleiten lassen, mit den eingestellten Lautstärken für Ton und Rauschen.
- Den Speicherort. Die App lässt dich den Ordner im Dateiauswahldialog des Systems wählen und zeigt beim Rendern den Fortschritt.

Lange Sitzungen brauchen Speicherplatz auf dem Handy. Ein voller Export von 90 Minuten belegt knapp 1 GB.

An interactive calculator is on the web page: https://apps.schimpf.es/binaural-beats/de/binaural-beats-wav-file-size-calculator/
