# FSRS Rechner: Intervall für Nochmal, Schwer, Gut, Leicht

> Gib Stabilität, Schwierigkeit und Tage seit der letzten Wiederholung ein. Du siehst das Spaced-Repetition-Intervall jedes Knopfs in FSRS.

- Web: https://apps.schimpf.es/memory-palace-builder/de/fsrs-interval-calculator/
- App: Gedächtnispalast: Loci Methode, https://apps.schimpf.es/memory-palace-builder/de/index.md
## So wird das Ergebnis berechnet

Der Rechner nutzt FSRS-5 mit den Standardgewichten und 90 % Ziel-Behaltensrate. Memory Palace Builder arbeitet bei jeder Station mit denselben Einstellungen. Das Projekt open-spaced-repetition beschreibt den Algorithmus auf seiner Wiki-Seite "The Algorithm".

Für eine Karte, die du schon wiederholt hast, braucht er deine Stabilität (S, in Tagen), deine Schwierigkeit (D, 1 bis 10) und die Tage seit der letzten Wiederholung. Daraus berechnet er die Wahrscheinlichkeit, dass du die Karte jetzt noch weißt, R = (1 + 19/81 × t / S) ^ -0,5, und für jede Bewertung eine neue Stabilität. Bei 90 % Ziel ist das nächste Intervall die neue Stabilität, auf ganze Tage gerundet und mindestens 1.

Zwei Regeln halten die Knöpfe auseinander: Schwer ergibt nie mehr Tage als Gut, und Gut ergibt immer mindestens einen Tag mehr als Schwer. Leicht ergibt mindestens einen Tag mehr als Gut. Nochmal ergibt keine Tageszahl und legt die Karte nach 10 Minuten zurück.

## Rechenbeispiel

Eine Station hat S = 3,173 und D = 5,28. Du hast sie vor 3 Tagen zuletzt wiederholt, also ist R = 0,905.

| Knopf | Nächste Wiederholung |
|---|---|
| Nochmal | 10 Minuten |
| Schwer | 5 Tage |
| Gut | 11 Tage |
| Leicht | 26 Tage |

Gut macht aus 3 Tagen 11, weil die Formel für den Abruf die Stabilität etwa mit 3,4 multipliziert, wenn R nahe 90 % liegt und D in der Mitte der Skala.

Wiederholst du dieselbe Karte nach 20 statt nach 3 Tagen, ist R niedriger und der Stabilitätsgewinn bei jeder Bewertung größer.

## Was der Rechner weglässt

- Der Rechner speichert Stabilität und Schwierigkeit nicht. Memory Palace Builder führt für jede Station eine FSRS-Karte und aktualisiert sie nach jeder Bewertung, du tippst diese Werte also nie ein.
- Die App zeigt das Intervall auf jedem der vier Knöpfe an, bevor du tippst, mit denselben Formeln.
- Fehler, Wiederholungsprotokoll, tägliche Erinnerung und Reihenfolge beim Üben übernimmt die App. Die Formeln Schritt für Schritt stehen in [FSRS Spaced Repetition erklärt](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/de/fsrs-interval-calculator/
