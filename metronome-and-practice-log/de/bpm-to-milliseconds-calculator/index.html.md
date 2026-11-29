# BPM in Millisekunden umrechnen, Rechner für Metronom

> BPM in Millisekunden pro Schlag umrechnen mit einer Formel, Rechner und Tabelle der Notenlängen. Für Metronom, Übungstagebuch und Click Track.

- Web: https://apps.schimpf.es/metronome-and-practice-log/de/bpm-to-milliseconds-calculator/
- App: Metronom & Übungstagebuch, https://apps.schimpf.es/metronome-and-practice-log/de/index.md
Delay-Zeiten, Click Tracks und tempo-synchrone Effekte verlangen oft Millisekunden, während Musik in Schlägen pro Minute (BPM) notiert wird. Die Umrechnung ist eine Division.

## Die Formel

Eine Minute hat 60.000 Millisekunden. Wenn ein Tempo eine bestimmte Zahl von Schlägen in dieser Minute hat, teilst du:

**Millisekunden pro Schlag = 60.000 / BPM**

Für die Gegenrichtung:

**BPM = 60.000 / Millisekunden pro Schlag**

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/metronome-and-practice-log/de/bpm-to-milliseconds-calculator/

## Rechenbeispiel

Du übst bei 90 BPM und willst die Zeit zwischen den Klicks wissen.

1. Schreibe die Formel auf: 60.000 / 90.
2. Teile: 666,67.
3. Der Abstand zwischen den Schlägen beträgt etwa 667 ms.

Probe: 90 Schläge von je 666,67 ms ergeben 60.000 ms, also eine Minute.

## Häufige Tempi

| BPM | ms pro Schlag |
|---|---|
| 40 | 1500 |
| 60 | 1000 |
| 72 | 833,3 |
| 80 | 750 |
| 100 | 600 |
| 120 | 500 |
| 144 | 416,7 |
| 180 | 333,3 |
| 240 | 250 |
| 300 | 200 |

```
 60 BPM |##########  1000 ms
120 BPM |#####       500 ms
240 BPM |###         250 ms
```

Doppelte BPM halbieren den Abstand.

## Notenlängen bei einem Tempo

Die BPM-Zahl zählt eine Art von Schlag, meist die Viertelnote. Andere Notenwerte sind Bruchteile davon. Bei 100 BPM, mit der Viertelnote als Schlag (600 ms):

| Note | Anteil einer Viertelnote | Länge bei 100 BPM |
|---|---|---|
| Ganze | 4 | 2400 ms |
| Halbe | 2 | 1200 ms |
| Viertel | 1 | 600 ms |
| Achtel | 1/2 | 300 ms |
| Achteltriole | 1/3 | 200 ms |
| Sechzehntel | 1/4 | 150 ms |

Um einen dieser Werte zu bekommen, berechne die Viertelnote mit der Formel und multipliziere mit dem Anteil. Eine punktierte Note ist 1,5-mal so lang wie die einfache. Eine punktierte Viertel bei 100 BPM dauert 600 x 1,5 = 900 ms.

## Was als Schlag zählt

Der Schlag ist nicht immer eine Viertelnote. Im 6/8-Takt kann die Partitur eine punktierte Viertel als Schlag angeben, das ergibt zwei Schläge pro Takt. Wenn ein Metronom jedes Achtel anklickt, ist die eingestellte BPM-Zahl die Zahl der Achtel pro Minute, also dreimal so hoch wie das Tempo in punktierten Vierteln. Eine punktierte Viertel bei 60 BPM entspricht Achteln bei 180 BPM.

Metronom & Übungstagebuch folgt derselben Regel. Die eingestellten BPM sind die Klicks pro Minute, und jeder Schlag des Takts bekommt einen Klick. Im 6/8-Takt sind das sechs Klicks pro Takt. Standardmäßig betont die App den ersten und den vierten Klick, du hörst also zwei punktierte Viertel. Die Betonung kannst du bei jedem Schlag ändern.

## Warum ein Tap-Tempo-Metronom genaues Timing braucht

Bei 120 BPM dauert ein Schlag 500 ms. Ein Fehler von 10 ms sind 2 Prozent des Schlags, und Fehler gewöhnlicher Timer summieren sich über ein oder zwei Takte. Handy-Metronome, die solche Timer nutzen, können abdriften, besonders bei ausgeschaltetem Bildschirm.

Die App zählt Audio-Samples statt Timer. Jeder Schlag wird mit seiner genauen Länge in die Audioausgabe geschrieben, und der Nachkommateil der Länge wird auf den nächsten Schlag übertragen, sodass das Tempo nicht driftet. Bei 48.000 Samples pro Sekunde und 100 BPM hat ein Schlag zum Beispiel 28.800 Samples, eine ganze Zahl. Bei 70 BPM sind es 41.142,857 Samples, und der Rest wird weitergereicht, sodass der Durchschnitt genau bei 70 BPM bleibt. Tempoänderungen gelten ab dem nächsten Schlag.

## Runden

- Für Delay-Plugins auf die nächste ganze Millisekunde runden. Der Fehler liegt unter einer halben Millisekunde.
- Für Click Tracks zwei Nachkommastellen behalten, wenn das Programm es erlaubt.
- Die BPM nicht runden. 666,67 ms entsprechen 90 BPM, 667 ms ergeben 89,96 BPM.

## In der App ausprobieren

Metronom & Übungstagebuch ist ein Metronom mit Übungstagebuch für Android, das offline läuft und jede Übungseinheit automatisch einträgt. Es ist auch ein Tap-Tempo-Metronom, und vier Taps stellen das Tempo ein. Es reicht von 30 bis 300 BPM, also von 2000 ms bis 200 ms pro Schlag. Es hält den Takt im Hintergrund und bei ausgeschaltetem Bildschirm und bietet Blitz und Vibration auf dem Schlag.

Wie die App das Tempo über eine Einheit mittelt, steht unter [Durchschnitts-BPM einer Übungseinheit](../average-bpm-practice-session/). Die Namen wie Andante und Allegro findest du in der [Tabelle der Tempobezeichnungen mit BPM](../tempo-markings-bpm-chart/).
