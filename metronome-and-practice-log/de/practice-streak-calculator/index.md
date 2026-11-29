# Übungsserie berechnen, Rechner für dein Übungstagebuch

> Trag deine letzten 14 Tage ein und sieh deine aktuelle und beste tägliche Übungsserie, nach den Regeln von Metronom & Übungstagebuch.

- Web: https://apps.schimpf.es/metronome-and-practice-log/de/practice-streak-calculator/
- App: Metronom & Übungstagebuch, https://apps.schimpf.es/metronome-and-practice-log/de/index.md
Eine Übungsserie zählt, wie viele Tage in Folge du geübt hast. Die Regeln bestimmen die Zahl: wie viel als Tag zählt und wann ein verpasster Tag die Kette bricht. Dieser Rechner nutzt die Regeln der Übungsserie in Metronom & Übungstagebuch.

## So wird das Ergebnis berechnet

1. Ein Tag zählt, wenn mindestens 60 Sekunden an diesem Tag protokolliert sind.
2. Die Zeit mehrerer Einheiten am selben Tag wird addiert.
3. Die aktuelle Serie zählt von heute rückwärts. Hat heute bisher weniger als eine Minute, zählt sie ab gestern. Heute kann die Serie nicht brechen, bevor der Tag zu Ende ist.
4. Die beste Serie ist die längste Folge gezählter Tage im Zeitraum, den du eingibst.

In der App gehört eine Einheit zu dem lokalen Tag, an dem sie begonnen hat.

## Rechenbeispiel

Die letzten 14 Tage, älteste zuerst, in Minuten: 20, 15, 0, 10, 25, 30, 0,5, 12, 15, 20, 0, 18, 22 und 0 für heute.

- Heute gibt es noch keine Übung, also beginnt die Zählung bei gestern.
- Gestern (22) und vorgestern (18) zählen. Der Tag davor hat 0, die Kette endet.
- Aktuelle Serie: 2 Tage. Eine Minute heute macht daraus 3.
- Folgen gezählter Tage: 2, dann 3 (10, 25, 30), dann 3 (12, 15, 20), dann 2.
- Der Tag mit 0,5 Minuten zählt nicht, weil er unter 60 Sekunden liegt.
- Beste Serie: 3 Tage.

## Was der Rechner weglässt

- Er liest 14 Tage, die du eingibst. Die App liest dein ganzes Tagebuch, die beste Serie umfasst also deine gesamte Zeit.
- Die App erfasst die Zeit selbst. Eine Einheit startet mit Play und endet mit Pause, und Einheiten unter 30 Sekunden werden ignoriert.
- Die App teilt die Zeit nach Stück auf und zeigt in der Statistik ein 7-Tage-Diagramm.
- Du kannst eine Einheit bearbeiten oder löschen, wenn das Tagebuch falsch ist, und die Serie aktualisiert sich.

An interactive calculator is on the web page: https://apps.schimpf.es/metronome-and-practice-log/de/practice-streak-calculator/
