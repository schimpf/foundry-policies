# Durchschnitts-BPM einer Übungseinheit berechnen

> Durchschnittstempo einer Übungseinheit im Metronom Übungstagebuch berechnen, mit zeitgewichteter Formel, Beispielen und typischen Fehlern.

- Web: https://apps.schimpf.es/metronome-and-practice-log/de/average-bpm-practice-session/
- App: Metronom & Übungstagebuch, https://apps.schimpf.es/metronome-and-practice-log/de/index.md
Wenn du das Tempo des Metronoms beim Üben änderst, ist eine Zahl für die ganze Einheit nützlich: die Durchschnitts-BPM. Der einfache Mittelwert der Tempi liefert ein falsches Ergebnis, nimm deshalb den zeitgewichteten Durchschnitt. Diese Seite zeigt die Formel und wie ein Metronom mit Übungstagebuch sie für dich aufzeichnet.

## Die Formel

**Durchschnitts-BPM = (BPM1 x Zeit1 + BPM2 x Zeit2 + ...) / (Zeit1 + Zeit2 + ...)**

Jedes Tempo zählt so stark, wie lange du dabei geblieben bist. Nimm für alle Teile dieselbe Zeiteinheit. Minuten oder Sekunden funktionieren beide.

Diese Formel nutzt Metronom & Übungstagebuch. Beim Spielen addiert die App Tempo mal verstrichene Zeit und teilt beim Pausieren durch die gesamte Zeit.

## Rechenbeispiel

Du übst ein Stück 20 Minuten lang:

1. 10 Minuten bei 80 BPM.
2. 5 Minuten bei 100 BPM.
3. 5 Minuten bei 120 BPM.

Schritt für Schritt:

1. Multipliziere jedes Tempo mit seiner Zeit: 80 x 10 = 800, 100 x 5 = 500, 120 x 5 = 600.
2. Addiere die Ergebnisse: 800 + 500 + 600 = 1.900.
3. Addiere die Zeiten: 10 + 5 + 5 = 20 Minuten.
4. Teile: 1.900 / 20 = 95 BPM.

```
80 BPM  |##########  10 Min.
100 BPM |#####        5 Min.
120 BPM |#####        5 Min.
Durchschnitt: 95 BPM
```

Der einfache Mittelwert aus 80, 100 und 120 ist 100. Das ist zu hoch, weil du die Hälfte der Einheit im langsamsten Tempo gespielt hast.

## Durchschnitts-BPM und letzte BPM sind verschieden

Eine Einheit hat zwei Tempozahlen, die sich zu merken lohnen:

- Die letzten BPM sind das Tempo, bei dem du aufgehört hast. Im Beispiel sind es 120.
- Die Durchschnitts-BPM sind der zeitgewichtete Wert. Im Beispiel sind es 95.

Die letzten BPM sagen dir, wo du aufgehört hast. Die Durchschnitts-BPM sagen dir das Tempo der ganzen Einheit. Wenn du langsam einspielst und schnell endest, wirken die letzten BPM hoch, während der Durchschnitt niedriger bleibt. Metronom & Übungstagebuch speichert beide Werte für jede Einheit.

## Ein zweites Beispiel mit Sekunden

Du spielst 45 Sekunden bei 60 BPM und dann 15 Sekunden bei 90 BPM.

1. 60 x 45 = 2.700.
2. 90 x 15 = 1.350.
3. Summe: 4.050, geteilt durch 60 Sekunden = 67,5 BPM.

## Typische Fehler

- Die Tempi ohne Gewichtung mitteln. Gewichte immer nach Zeit.
- Pausen mitzählen. Zeit bei gestopptem Metronom gehört nicht in die Rechnung. Die App startet eine Einheit mit Play und beendet sie mit Pause, deshalb zählt nur die Spielzeit.
- Einheiten mischen. Nimm nicht Minuten für einen Teil und Sekunden für einen anderen.
- Erwarten, dass eine späte Tempoänderung viel ausmacht. Eine Änderung kurz vor Schluss bewegt den Durchschnitt kaum, und das ist richtig so.

## Mit einem Übungstagebuch Fortschritte verfolgen

Eine Einheit sagt wenig. Führe deshalb über mehrere Wochen ein Übungstagebuch zum selben Stück und beobachte, wie der Durchschnitt steigt:

| Woche | Durchschnitts-BPM |
|---|---|
| 1 | 72 |
| 2 | 80 |
| 3 | 88 |
| 4 | 96 |

Etwa 8 BPM mehr pro Woche sind ein klarer Trend. Wenn die Zahl stehen bleibt, halte das Tempo noch ein paar Tage, bevor du weitergehst.

## Was das Metronom mit Übungstagebuch aufzeichnet

- Eine Einheit startet mit Play und endet mit Pause.
- Einheiten unter 30 Sekunden werden ignoriert, damit ein kurzer Tempotest das Tagebuch nicht füllt.
- Jede Einheit speichert das Stück (oder "General"), die Taktart, das letzte Tempo und das zeitgewichtete Durchschnittstempo.
- Du kannst jede Einheit bearbeiten oder löschen, mit Rückgängig.
- Jeder Tag mit mindestens einer Minute Übung zählt für deine tägliche Übungsserie. In der Statistik kannst du die Übungszeit erfassen und siehst die Wochensumme neben der Vorwoche.
- Der Tempo-Verlauf pro Stück und die 12-Wochen-Ansicht gehören zum Pro-Kauf. Das 7-Tage-Diagramm funktioniert ohne.

Alle Daten bleiben auf deinem Gerät. Die App hat keine Internetberechtigung und kein Konto.

## In der App ausprobieren

Metronom & Übungstagebuch ist eine Android-App mit Metronom, Tap Tempo und Übungstagebuch. Sie protokolliert dein Üben automatisch, du musst also nicht von Hand rechnen.

Wie du ein Tempo in die Zeit zwischen zwei Klicks umrechnest, steht unter [BPM in Millisekunden](../bpm-to-milliseconds-calculator/). Die Namen der Tempobezeichnungen findest du in der [Tabelle der Tempobezeichnungen mit BPM](../tempo-markings-bpm-chart/).
