# Hamurabi Spiel: Getreide-Rechner für Der Monarch

> Wie viel Korn solltest du in Der Monarch verteilen? Gib Untertanen, Steuern und Justiz ein und sieh Geburten, Tote, Hunger und Wanderung für das Jahr.

- Web: https://apps.schimpf.es/der-monarch/de/feed-your-people-game-grain-calculator/
- App: Der Monarch: Rundenstrategie, https://apps.schimpf.es/der-monarch/de/index.md
## So wird die Antwort berechnet

Der Monarch ist eine Rundenstrategie, in der die Ernährung entscheidet, wie viele deiner Untertanen bleiben. Der Bedarf liegt bei 7 Scheffel pro Kopf, gezählt werden Leibeigene, Händler, Klerus und Adel. Der Rechner teilt das verteilte Korn durch diesen Bedarf und erhält so ein Verhältnis. Dann wendet er dieselbe Jahresvorschau an, die das Spiel auf dem Bildschirm Volk ernähren zeigt.

- Geburten: Leibeigene × 3 % × Verhältnis, das Verhältnis zählt höchstens bis 1,2
- Sterbefälle: Untertanen × 1,5 %
- Verhungert: nur unter einem Verhältnis von 1, Untertanen × (1 − Verhältnis) × 25 %
- Wanderung: (Verhältnis, höchstens 1,5, − 1) × Untertanen × 8 %, plus (30 − Steuerdruck) × Untertanen × 0,15 %, plus Stimmung der Justiz × Untertanen

Der Steuerdruck ist (Zoll + Einkommensteuer) / 2. Die Stimmung der Justiz ist +0,01 bei Milde, 0 bei Gerecht, −0,01 bei Streng und −0,03 bei Grausam. Ein positives Wanderungsergebnis bedeutet Zuwanderer, ein negatives bedeutet, dass Menschen fortziehen.

## Rechenbeispiel

Nimm die Startposition: 1.820 Leibeigene, 196 Händler, 88 Klerus und 36 Adel, das sind 2.140 Untertanen und ein Bedarf von 14.980 Scheffel. Der Zoll liegt bei 20 %, die Einkommensteuer bei 25 %, die Justiz ist Gerecht. Bei 100 % sind es 55 Geburten und 32 Sterbefälle, die Wanderung beträgt +24, das Volk wächst also um 47.

Hebe jetzt den Zoll auf 40 % und die Einkommensteuer auf 50 %. Der Steuerdruck wird 45, und der Steueranteil der Wanderung fällt auf −48. Geburten und Sterbefälle bleiben gleich, bei 100 % schrumpft das Volk also um 25. Auch gut ernährte Menschen ziehen fort, wenn die Steuern hoch sind.

## Was der Rechner weglässt

Das Spiel rechnet die Ernährung zum Jahresende ab, nach den Ratten und der Ernte. Das verteilte Korn wird auf das begrenzt, was nach den Ratten plus neuer Ernte im Lager liegt, und die Ratten nehmen bis zu 5 % bei Milde, 10 % bei Normal und 16 % bei Hart. Schiffe können Siedler bringen, die zur Änderung dazukommen, und Krieg kann Korn kosten. Die App würfelt außerdem jedes Jahr Wetter und Preise aus und spielt das ganze Jahr in neun Schritten für einen bis vier Herrscher auf einem Gerät. Der gesamte Text in der App ist Deutsch.

An interactive calculator is on the web page: https://apps.schimpf.es/der-monarch/de/feed-your-people-game-grain-calculator/
