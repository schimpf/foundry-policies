# Tap Tempo Metronom, BPM durch Tippen ermitteln

> Tippe den Beat eines Songs oder gib Tipp-Zeiten ein und erhalte die BPM mit dem Median-Verfahren des Tap Tempo in Metronom & Übungstagebuch.

- Web: https://apps.schimpf.es/metronome-and-practice-log/de/tap-tempo-metronome-calculator/
- App: Metronom & Übungstagebuch, https://apps.schimpf.es/metronome-and-practice-log/de/index.md
Ein Tap-Tempo-Metronom macht aus deinen Taps ein Tempo. Ein einzelner Tap sagt nichts, und ein ungleichmäßiger Tap kann einen einfachen Mittelwert verfälschen. Dieser Rechner nutzt das Median-Verfahren des Tap Tempo in Metronom & Übungstagebuch.

## So wird das Ergebnis berechnet

1. Jeder Tap ist eine Zeit in Millisekunden.
2. Nur die letzten 4 Taps zählen, du bekommst also 3 Abstände.
3. Liegen zwei Taps mehr als 2 Sekunden auseinander, beginnt die Messung von vorn.
4. Der Median der Abstände ist die typische Schlaglänge. Bei einer geraden Zahl von Abständen ist es der Mittelwert der beiden mittleren.
5. BPM = 60.000 / Median-Abstand in ms, auf eine ganze Zahl gerundet.
6. Das Ergebnis bleibt zwischen 30 und 300 BPM.

Der Median ignoriert einen unsauberen Tap. Ein einfacher Mittelwert würde sich mit ihm verschieben.

## Rechenbeispiel

Taps bei 0, 510, 995, 1500 und 2010 ms.

- Die letzten 4 Taps sind 510, 995, 1500 und 2010.
- Abstände: 485, 505 und 510 ms.
- Median: 505 ms.
- 60.000 / 505 = 118,8, gerundet 119 BPM.

Der erste Tap bei 0 ms fällt weg, weil das Fenster 4 Taps enthält.

## Tipps zum Tippen

- Tippe auf den Schlag, den du zählst, meist die Viertelnote.
- Tippe mindestens 4-mal, bevor du der Zahl traust.
- Pausiere länger als 2 Sekunden, um bei einem neuen Song neu zu beginnen.
- Ein Tap im Browser hängt vom Timing des Geräts ab, eine eingetippte Liste von Zeiten ist deshalb genauer.

## Was der Rechner weglässt

- Die App spielt das Tempo sofort ab, mit Klick, Holz oder Piepton, Betonungen und Taktarten.
- Jede Einheit, die du spielst, wird nach Stück protokolliert, mit letzten BPM und zeitgewichteten Durchschnitts-BPM.
- Die App führt deine tägliche Übungsserie und ein 7-Tage-Diagramm der Übungszeit.

An interactive calculator is on the web page: https://apps.schimpf.es/metronome-and-practice-log/de/tap-tempo-metronome-calculator/
