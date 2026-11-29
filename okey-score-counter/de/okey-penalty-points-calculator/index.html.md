# Okey Strafpunkte Rechner für normales Okey

> Okey Punktezähler für eine Runde normales Okey. Gib Ausmachen, Strafe der Verlierer und falsche Okeys ein und sieh die Punkte jedes Spielers.

- Web: https://apps.schimpf.es/okey-score-counter/de/okey-penalty-points-calculator/
- App: 101 Okey Punktezähler, https://apps.schimpf.es/okey-score-counter/de/index.md
## So wird die Runde berechnet

Die niedrigste Summe führt, deshalb ist das Ausmachen eine negative Zahl. Der Rechner folgt denselben Regeln wie die App Okey Score Counter.

1. Wer ausmacht, bekommt den Wert fürs Ausmachen: -2 normal, -4 mit dem Okey-Stein, -4 aus der Hand.
2. Jeder andere Spieler bekommt die Verlierer-Strafe, standardmäßig +2.
3. Nach einem Ausmachen mit Okey verdoppelt sich die Verlierer-Strafe auf +4.
4. Jeder falsch abgelegte Okey oder Joker zählt die Strafe für den falschen Okey dazu, standardmäßig +2, beim Spieler, der ihn abgelegt hat. Das gilt auch für den, der ausmacht.
5. Hat niemand ausgemacht, zählen nur falsch abgelegte Okeys.

Jeder Wert bleibt zwischen -999 und 999. Ein Spieler kann 0 bis 9 falsch abgelegte Okeys pro Runde haben.

## Rechenbeispiel

Spieler 2 macht mit dem Okey aus. Spieler 1 hat einmal einen Okey falsch abgelegt. Es gelten die Standardwerte.

| Spieler | Rechnung | Rundenpunkte |
|---|---|---|
| Spieler 1 | 4 (verdoppelte Verlierer-Strafe) + 2 (falscher Okey) | 6 |
| Spieler 2 | -4 (mit Okey ausgemacht) | -4 |
| Spieler 3 | 4 | 4 |
| Spieler 4 | 4 | 4 |

Spieler 2 gewinnt die Runde mit -4. Spieler 1 zahlt 2 mehr als die anderen Verlierer.

## Was der Rechner nicht übernimmt

Diese Seite wertet eine Runde. Sie führt keine laufende Summe über eine Partie und kennt die Anpassung pro Spieler nicht, die die App für Hausregeln bietet.

Okey Score Counter addiert jede Runde zu einem Okey Spielstand für 2 bis 4 Spieler, einzeln oder als Paare (eşli). Du kannst jede frühere Runde bearbeiten oder rückgängig machen, die Okey Strafpunkte für eine Partie ändern und die Statistik pro Spieler ansehen. Die App ist ein Okey Punktezähler für normales Okey und für 101 Okey.

An interactive calculator is on the web page: https://apps.schimpf.es/okey-score-counter/de/okey-penalty-points-calculator/
