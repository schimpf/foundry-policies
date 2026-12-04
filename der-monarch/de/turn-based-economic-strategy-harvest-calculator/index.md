# Ernte-Rechner: Wirtschaftsstrategie Der Monarch

> Felder planen in Der Monarch, einer Rundenstrategie: niedrigste und höchste Ernte, Leibeigenen-Grenze und Boden im nächsten Jahr.

- Web: https://apps.schimpf.es/der-monarch/de/turn-based-economic-strategy-harvest-calculator/
- App: Der Monarch: Rundenstrategie, https://apps.schimpf.es/der-monarch/de/index.md
## So wird die Antwort berechnet

In Der Monarch teilst du dein Land auf Kartoffeln, Korn und Hafer auf. Der Rest liegt brach. Jede Frucht bekommt jedes Jahr einen Wurf zwischen einem niedrigen und einem hohen Ertrag pro Morgen, und das Ergebnis wird mit der Bodenkraft geteilt durch 100 multipliziert.

| Frucht | Ertrag pro Morgen | Bodenverbrauch |
|---|---|---|
| Kartoffeln | 2,6 bis 3,5 | 8 |
| Korn | 1,8 bis 5,2 | 6 |
| Hafer | 2,5 bis 2,7 | 3 |

Jeder Leibeigene bestellt höchstens 6 Morgen. Willst du mehr als Leibeigene × 6 bestellen, wird jede Frucht um denselben Faktor verkleinert. Der Rechner addiert den niedrigsten und den höchsten Ertrag des bestellten Landes und vergleicht beide mit dem Bedarf von 7 Scheffel pro Kopf.

Der Boden ändert sich um Brache % × 0,6 minus die Summe aus Anteil der Frucht × Verbrauch / 100, gerundet und zwischen 40 und 100 gehalten.

## Rechenbeispiel

Du hast 12.000 Morgen, 1.500 Leibeigene und 2.140 Untertanen. Der Boden steht bei 80 %. Der Plan lautet 40 % Kartoffeln, 35 % Korn, 15 % Hafer und 10 % Brache.

1. Du willst 10.800 Morgen bestellen, aber 1.500 Leibeigene schaffen nur 9.000. Der Faktor ist 0,833.
2. Bestellt sind 4.000 Morgen Kartoffeln, 3.500 Korn und 1.500 Hafer.
3. Niedrigste Ernte: (4.000 × 2,6 + 3.500 × 1,8 + 1.500 × 2,5) × 0,8 = 16.360 Scheffel.
4. Höchste Ernte: (4.000 × 3,5 + 3.500 × 5,2 + 1.500 × 2,7) × 0,8 = 29.000 Scheffel.
5. Der Bedarf ist 2.140 × 7 = 14.980, also ernährt selbst das schlechteste Jahr alle.
6. Der Bodenverbrauch ist 5,75, die Brache bringt 6, der Boden bleibt also bei 80 %.

## Was der Rechner weglässt

Die App würfelt das Wetter jedes Jahr für dich aus, und Milde, Normal und Hart verschieben die Würfe. Die Ratten fressen dann bis zu 5 %, 10 % oder 16 % des Korns, das du hältst. Ein Krieg senkt deine Ernte um 2 % pro geschickter Kompanie, und ein Überfall kostet den Verteidiger 5 % plus 3 % pro angreifender Kompanie. Die App deckt außerdem Ernährung, Steuern, Handel, Bauen und Seerouten ab, in einem Jahr mit neun Schritten. Der gesamte Text in der App ist Deutsch.

An interactive calculator is on the web page: https://apps.schimpf.es/der-monarch/de/turn-based-economic-strategy-harvest-calculator/
