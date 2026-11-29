# Binaurale Beats Generator: Frequenzrechner

> Binaurale Beats selbst erstellen: Formel für den linken und rechten Ton, ein Rechenbeispiel und ein kleiner Rechner für eigene binaurale Beats.

- Web: https://apps.schimpf.es/binaural-beats/de/binaural-beat-frequency-calculator/
- App: Orb: Binaurale Beats Generator, https://apps.schimpf.es/binaural-beats/de/index.md
Ein binauraler Beat entsteht aus zwei reinen Tönen, einem pro Ohr. Den Beat, den du wahrnimmst, bildet der Unterschied zwischen beiden. Diese Seite zeigt die Formel, ein Rechenbeispiel und einen Rechner für eigene binaurale Beats. Danach geht es darum, wie ein Generator für binaurale Beats den Beat von einer Rate zur anderen gleiten lässt.

## Die Formel für binaurale Beats

- Ton links = Trägerfrequenz
- Ton rechts = Trägerfrequenz + Beat-Frequenz
- Beat-Frequenz = Ton rechts − Ton links

Alle Werte sind in Hertz (Hz). Der Träger ist der Grundton, den du hörst. Der Beat ist das langsame Pulsieren, das du aus dem Unterschied wahrnimmst.

So legt es auch die App Binaural Beats an: Links liegt der Träger, rechts der Träger plus der Beat.

## Rechenbeispiel

Du willst einen 10-Hz-Beat auf einem 400-Hz-Träger.

1. Linkes Ohr: 400 Hz.
2. Rechtes Ohr: 400 + 10 = 410 Hz.
3. Probe: 410 − 400 = 10 Hz, du nimmst also 10 Schläge pro Sekunde wahr.

Bei 10 Hz liegt der Beat im Alpha-Bereich (8 bis unter 12 Hz). Die Standardvorlage der App, Ruhiger Fokus, nutzt genau diese Zahlen.

Noch ein Beispiel: Ein 4-Hz-Beat auf einem 250-Hz-Träger ergibt 250 Hz links und 254 Hz rechts. Vier Hz gehören zu Theta (4 bis unter 8 Hz).

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/binaural-beats/de/binaural-beat-frequency-calculator/

## Eigene binaurale Beats: die Zahlen wählen

### Trägerfrequenz

Binaurale Beats nutzen meist Träger unter etwa 1000 Hz. Die App nimmt 100 bis 1000 Hz an und empfiehlt 200 bis 500 Hz als angenehmen Bereich. Tiefere Träger klingen dunkler, höhere heller. Der Träger bestimmt den Ton, den du hörst, und lässt die Beat-Rate unverändert.

### Beat-Frequenz

Die App nimmt 0,25 bis 45 Hz an. Binaurale Beats sind über etwa 30 Hz schwer wahrnehmbar. Für höhere Raten schlägt die App deshalb einen monauralen oder isochronen Beat vor.

| Beat (Hz) | Band |
|---|---|
| unter 4 | Delta |
| 4 bis unter 8 | Theta |
| 8 bis unter 12 | Alpha |
| 12 bis unter 30 | Beta |
| 30 und mehr | Gamma |

### Kopfhörer

Ein binauraler Beat entsteht nur, wenn jedes Ohr seinen eigenen Ton hört. Nimm Stereo-Kopfhörer oder In-Ear-Kopfhörer. Über Lautsprecher mischen sich die beiden Töne in der Luft, und du hörst stattdessen einen monauralen Beat. Das ist ein anderer Effekt, aber ebenfalls ein echtes Pulsieren.

## Monaurale Beats, isochrone Töne und bilaterale Beats

Die Beat-Rate bedeutet in allen vier Modi dasselbe, deshalb gelten die Zahlen aus dem Rechner auch hier:

- **Monaural:** Beide Töne, Träger und Träger plus Beat, werden addiert und auf beiden Ohren abgespielt. Das Pulsieren steckt im Klang.
- **Isochron:** Ein Ton auf der Trägerfrequenz, der im Takt des Beats ein- und ausgeschaltet wird.
- **Bilateral:** Ein Ton auf der Trägerfrequenz, der pro Beat-Zyklus einmal zwischen den Ohren wechselt.

Bei isochronen und bilateralen Beats kann der Puls weich als Sinus oder als weiches Rechteck mit steileren Flanken verlaufen.

## Den Beat über die Zeit gleiten lassen

Eine Sitzung aus mehreren Schritten kann den Beat langsam verändern. Die App lässt die Rate geometrisch gleiten: Jeder gleich lange Zeitabschnitt multipliziert die Rate mit demselben Faktor.

Formel: Beat zur Zeit t = Start × (Ende ÷ Start)^t, wobei t im Schritt von 0 bis 1 läuft.

Rechenbeispiel: Ein Schritt gleitet von 12 Hz auf 6 Hz.

1. In der Mitte ist t = 0,5.
2. Das Verhältnis Ende ÷ Start = 6 ÷ 12 = 0,5.
3. 0,5 hoch 0,5 ergibt etwa 0,707.
4. Beat = 12 × 0,707 ≈ 8,49 Hz.

Ein gerader Verlauf würde in der Mitte 9 Hz ergeben. Die geometrische Variante verbringt für jede Verdopplung oder Halbierung gleich viel Zeit, 12 auf 6 Hz dauert also so lange wie 6 auf 3 Hz. Auch der Beat-Regler in der App ist logarithmisch.

Sind beide Enden eines Schritts gleich, bleibt der Beat konstant. Nach dem letzten Schritt gelten die Endwerte bis zum Ende der Sitzung weiter.

## Helfen binaurale Beats beim Schlafen, Konzentrieren und Meditieren?

Die Belege dafür, dass binaurale Beats Stimmung, Konzentration, Meditation oder Schlaf verändern, sind uneinheitlich. Die Metaanalyse von Garcia-Argibay, Santed und Reales aus dem Jahr 2019 ("Efficacy of binaural auditory beats in cognition, anxiety, and pain perception: a meta-analysis", Psychological Research) fand kleine bis mittlere Effekte, mit großen Unterschieden zwischen den Studien. Sieh Beats als Hilfe zur Entspannung. Halte die Lautstärke niedrig und hör nicht beim Autofahren. Frag vorher deine Ärztin oder deinen Arzt, wenn du Epilepsie, einen Herzschrittmacher oder eine andere Erkrankung hast.

## Binaurale Beats in der App erzeugen

Binaural Beats für Android ist ein Generator für binaurale Beats, der diese Töne live erzeugt. So kannst du jeden Träger und jeden Beat aus den Beispielen oben ausprobieren. Acht Vorlagen decken binaurale Beats zum Schlafen, zur Konzentration und zur Meditation ab.

1. Wähle den binauralen Modus, stelle Träger und Beat ein und lies das Band ab.
2. Füge optional weißes, rosa oder braunes Rauschen mit eigener Lautstärke hinzu.
3. Starte eine Sitzung von 5 bis 90 Minuten oder baue eine Sitzung aus Schritten und sieh den Beat in einem Diagramm.

Die App läuft im Hintergrund, hat Steuerung auf dem Sperrbildschirm und funktioniert offline. Eine Sitzung kannst du auch als WAV-Datei speichern.
