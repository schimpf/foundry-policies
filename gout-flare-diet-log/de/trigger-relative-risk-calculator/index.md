# Gicht Auslöser Rechner: Relatives Risiko

> Berechnen Sie, wie viel öfter ein Essen oder Getränk vor Ihren Gichtanfällen lag als vor anfallsfreien Zeiten, mit Konfidenz.

- Web: https://werkalio.com/gout-flare-diet-log/de/trigger-relative-risk-calculator/
- App: Gicht Tagebuch & Auslöser, https://werkalio.com/gout-flare-diet-log/de/index.md
## So entsteht das Ergebnis

Der Rechner folgt dem Ranking der App für einen Eintrag in einem Zeitfenster (0 bis 24, 24 bis 48 oder 48 bis 72 Stunden vor Beginn eines Anfalls).

1. Anteil der Anfälle: Anfälle mit dem Eintrag im Fenster, geteilt durch alle Anfälle.
2. Basiswert: Die App prüft ab Ihrem ersten Eintrag alle 6 Stunden den Zeitpunkt. Prüfpunkte von 72 Stunden vor einem Anfall bis zu seinem Ende (oder 7 Tage nach dem Beginn, wenn kein Ende eingetragen ist) werden übersprungen. Der Basiswert ist (Prüfpunkte mit dem Eintrag im Fenster + 0,5) / (alle Prüfpunkte + 1). Die 0,5 und die 1 halten den Basiswert über null.
3. Relatives Risiko: Anteil der Anfälle geteilt durch den Basiswert. Über 1 heißt, der Eintrag lag öfter vor Anfällen als vor ruhigen Zeiten.
4. Konfidenz: das 95-%-Wilson-Intervall des Anteils der Anfälle. Hoch braucht 10 oder mehr Anfälle und ein Intervall von höchstens 45 Punkten Breite. Mittel braucht 5 oder mehr Anfälle und höchstens 65 Punkte. Alles andere ist Niedrig.

## Rechenbeispiel

Sie haben 8 Anfälle eingetragen. Bier lag vor 5 davon im Fenster 24 bis 48 Stunden, der Anteil der Anfälle ist also 5 / 8 = 62,5 %. Unter 120 anfallsfreien Prüfpunkten lag Bier bei 20 in diesem Fenster. Der Basiswert ist 20,5 / 121 = 16,9 %. Das relative Risiko ist 0,625 / 0,169 = 3,7.

Das Wilson-Intervall für 5 von 8 reicht von 30,6 % bis 86,3 %, eine Breite von 55,7 Punkten. Bei 8 Anfällen ergibt das Mittel.

## Was der Rechner nicht leistet

Hier müssen Sie die Prüfpunkte selbst zählen. Gout Flare Diet Log macht das aus Ihrem Tagebuch, für alle Essen und Getränke auf einmal und in allen drei Fenstern. Die App braucht mindestens 3 Anfälle und 14 Tage mit Einträgen und überspringt Einträge, die weniger als 4-mal vorkommen. Das Ranking gehört zu Pro, und jeder Eintrag hat eine Detailansicht mit Balken für die Zeitabstände und den passenden Anfällen.

Ein hohes relatives Risiko zeigt ein Muster in Ihrem eigenen Tagebuch. Es beweist nicht, dass das Essen Anfälle auslöst, und es ist kein ärztlicher Rat.

An interactive calculator is on the web page: https://werkalio.com/gout-flare-diet-log/de/trigger-relative-risk-calculator/
