# Hamurabi Spiel: Ernte und Volk ernähren in Der Monarch

> Wie viel Getreide braucht dein Volk in Der Monarch, einer Herrscher Simulation? Anbau, Boden, Ernährung und Bevölkerung mit Rechenbeispielen.

- Web: https://apps.schimpf.es/der-monarch/de/der-monarch-feeding-and-harvest-guide/
- App: Der Monarch: Rundenstrategie, https://apps.schimpf.es/der-monarch/de/index.md
Der Monarch ist ein Spiel für alle, die Hamurabi kennen, und eine Wirtschaftsstrategie als Rundenstrategie. Wie viel Korn du an dein Volk verteilst und was du anbaust, entscheidet die meisten Jahre, und die Steuern bestimmen, wer bleibt. Diese Seite zeigt die Formeln aus dem Spiel und rechnet die Startposition durch.

## Wie viel Korn dein Volk braucht

Der Bedarf liegt bei 7 Scheffel pro Kopf. Gezählt werden Leibeigene, Händler, Klerus und Adel.

**Bedarf = Untertanen × 7**

Am Anfang hast du 2.140 Untertanen, der Bedarf beträgt also 2.140 × 7 = 14.980 Scheffel. Im Lager liegen 18.000.

Auf dem Bildschirm Volk ernähren gibt es einen Regler und Schnellwahltasten für 80 %, den Bedarf und 125 %. Korn, das du für die Ernährung zurücklegst, kannst du nicht verkaufen.

## Ernte und Steuern: was die Ernährung mit dem Volk macht

Verhältnis = verteiltes Korn / Bedarf. Das Spiel schätzt die Änderung pro Jahr so:

- **Geburten:** Leibeigene × 3 % × Verhältnis, das Verhältnis zählt höchstens bis 1,2
- **Sterbefälle:** Untertanen × 1,5 %
- **Verhungert:** liegt das Verhältnis unter 1, Untertanen × (1 − Verhältnis) × 25 %
- **Wanderung:** (Verhältnis, höchstens 1,5, − 1) × Untertanen × 8 %, plus (30 − Steuerdruck) × Untertanen × 0,15 %, plus Stimmung der Justiz × Untertanen

Der Steuerdruck ist (Zoll + Einkommensteuer) / 2. Die Stimmung der Justiz ist +0,01 bei Milde, 0 bei Gerecht, −0,01 bei Streng und −0,03 bei Grausam. Ein positives Wanderungsergebnis sind Zuwanderer, ein negatives sind Menschen, die fortziehen.

### Rechenbeispiel: drei Ernährungsstufen

Startposition: 1.820 Leibeigene, 2.140 Untertanen, Zoll 20 %, Einkommensteuer 25 %, Justiz Gerecht. Der Steuerdruck ist 22,5, der Steueranteil der Wanderung also 7,5 × 2.140 × 0,0015 = 24.

| Verteilt | Verhältnis | Geburten | Sterbefälle | Verhungert | Wanderung | Änderung gesamt |
|---|---|---|---|---|---|---|
| 80 % (11.984) | 0,8 | 44 | 32 | 107 | −10 | **−105** |
| 100 % (14.980) | 1,0 | 55 | 32 | 0 | +24 | **+47** |
| 125 % (18.725) | 1,25 | 66 | 32 | 0 | +67 | **+101** |

Für 125 % brauchst du 18.725 Scheffel, mehr als die 18.000 im Lager. Am Anfang kommst du also nur mit zugekauftem Korn dorthin. Der Regler endet bei dem Korn, das du hast. Zum Jahresende wird das verteilte Korn auf das begrenzt, was nach den Ratten plus Ernte im Lager liegt.

Über 120 % gibt es keine zusätzlichen Geburten mehr, aber die Wanderung steigt weiter bis 150 %.

## Was du anbaust

Du teilst dein Land auf Kartoffeln, Korn und Hafer auf. Der Rest liegt brach. Jede Frucht wird einmal im Jahr zwischen einem niedrigen und einem hohen Ertrag pro Morgen ausgewürfelt.

| Frucht | Ertrag pro Morgen | Risiko | Bodenverbrauch |
|---|---|---|---|
| Kartoffeln | 2,6–3,5 | wenig | 8 |
| Korn | 1,8–5,2 | hoch | 6 |
| Hafer | 2,5–2,7 | keins | 3 |

Die Bodenkraft liegt zwischen 40 und 100 %. Jeder Ertrag wird mit Boden / 100 multipliziert. Die Schwierigkeit verschiebt den Wurf: Milde bringt bessere Jahre, Hart schlechtere und höhere Verluste durch Ratten.

### Leibeigene begrenzen deine Felder

Jeder Leibeigene bestellt höchstens 6 Morgen. Willst du mehr Land bestellen als Leibeigene × 6, werden alle Früchte gleichmäßig verkleinert. Mit 1.820 Leibeigenen kannst du 10.920 Morgen bestellen.

### Rechenbeispiel: der Standardplan

Land 10.000 Morgen, Plan 40 % Kartoffeln, 35 % Korn, 15 % Hafer, 10 % Brache, Boden 100 %.

1. Bestellt: 4.000 Kartoffeln, 3.500 Korn, 1.500 Hafer. Zusammen 9.000 Morgen, unter der Grenze von 10.920.
2. Niedrigste Ernte: 4.000 × 2,6 + 3.500 × 1,8 + 1.500 × 2,5 = 10.400 + 6.300 + 3.750 = 20.450 Scheffel
3. Höchste Ernte: 4.000 × 3,5 + 3.500 × 5,2 + 1.500 × 2,7 = 14.000 + 18.200 + 4.050 = 36.250 Scheffel
4. Dein Bedarf ist 14.980, also ernährt selbst das schlechteste Jahr alle, vor den Ratten.

Die Ratten fressen dann einen Teil des Korns, das du hältst: bis zu 5 % bei Milde, 10 % bei Normal und 16 % bei Hart.

## Boden

Jedes Jahr ändert sich der Boden um:

**Brache % × 0,6 − Σ(Anteil der Frucht % × Verbrauch / 100)**, gerundet

Für den Standardplan: Verbrauch = 0,40 × 8 + 0,35 × 6 + 0,15 × 3 = 5,75. Die Brache bringt 10 × 0,6 = 6. Die Änderung ist +0,25, das rundet auf 0, der Boden bleibt bei 100.

Bestellst du alles (0 % Brache) mit 100 % Kartoffeln, sinkt der Boden um 8 Punkte im Jahr. Nach 5 Jahren steht er bei 60, und jeder Ertrag ist 40 % niedriger. Unter 40 fällt der Boden nie.

## Tipps

- Hafer ist die sichere Frucht. Korn bringt zwischen 1,8 und 5,2 pro Morgen.
- Lass etwas Land brach, wenn du hart wirtschaftest. Brache gibt 0,6 Bodenpunkte pro Prozent zurück.
- Korn lässt sich auch verkaufen. Eine gute Ernte wird zu Talern für Bauten. Siehe die [Rangvoraussetzungen](../der-monarch-rank-requirements/).
- Krieg kostet Ernte. Jede Kompanie, die du schickst, senkt deine Ernte um 2 %.

## Spielen

Der Monarch ist ein Android-Spiel mit Hotseat Strategie für einen bis vier Herrscher auf einem Gerät, reihum gespielt. Öffne die Bildschirme Volk ernähren und Felder bestellen, um diese Zahlen auszuprobieren.
