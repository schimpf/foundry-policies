# Gedächtnispalast: Wie viele Wiederholungen pro Tag?

> Wie viele Wiederholungen braucht ein Gedächtnispalast am Tag? Gib neue Stationen pro Tag ein und sieh die Last mit FSRS in Minuten.

- Web: https://apps.schimpf.es/memory-palace-builder/de/memory-palace-daily-reviews-calculator/
- App: Gedächtnispalast: Loci Methode, https://apps.schimpf.es/memory-palace-builder/de/index.md
## So wird das Ergebnis berechnet

Jede Station in Memory Palace Builder hat ihre eigene FSRS-Karte, ein Palast mit 300 Stationen ergibt also 300 getrennte Fälligkeitstermine. Der Rechner lässt einen Stapel Stationen durch FSRS-5 laufen (Standardgewichte, 90 % Ziel-Behaltensrate) und wiederholt diesen Stapel für jeden Tag, an dem du Stationen hinzufügst. Danach zählt er zusammen, wie viele Stationen an jedem Tag fällig sind.

Er nimmt an, dass du jede Station mit der gewählten Bewertung beurteilst und am Fälligkeitstag wiederholst. Die erste Bewertung einer neuen Station zählt als Wiederholung, weil du sie beim Üben abgehst.

Die Zeitschätzung ist deine Zeit pro Station in Sekunden mal die Zahl der Wiederholungen.

## Rechenbeispiel

Du fügst jeden Tag 10 Stationen hinzu. Bei Gut in jeder Wiederholung wird eine Station im Alter von 0, 3 und 14 Tagen wiederholt, danach 35 Tage später noch einmal (siehe den [Wiederholungsplan-Rechner](../spaced-repetition-schedule-calculator/)).

An Tag 14 des Hinzufügens sind diese Stapel fällig:

| Stapel | Alter | Wiederholungen |
|---|---|---|
| Heute hinzugefügt | 0 Tage | 10 |
| Vor 3 Tagen hinzugefügt | 3 Tage | 10 |
| Vor 14 Tagen hinzugefügt | 14 Tage | 10 |

Das sind 30 Wiederholungen. Bei 8 Sekunden pro Station dauert das 4 Minuten. An Tag 13 sind es 20, weil noch kein Stapel das Alter 14 hat.

Die Last wächst mehrere Wochen weiter, weil jeder Stapel im Alter von 3, 14, 49 Tagen und später zurückkommt. Sobald du keine Stationen mehr hinzufügst, sinkt die Last.

## Was der Rechner weglässt

- Stationen, die du vergisst. Nochmal bringt die Station nach 10 Minuten im selben Durchgang zurück und verkürzt ihr nächstes Intervall, deshalb sind echte Tage schwerer, als der Rechner zeigt.
- Zu frühe oder späte Wiederholungen und Tage, die du auslässt.
- Memory Palace Builder zeigt für jeden Palast die Zahl der fälligen Stationen, stellt fällige Stationen beim Üben nach vorn und schickt eine Erinnerung zur gewählten Uhrzeit, nur wenn etwas fällig ist. Wie jedes Intervall entsteht, steht in [FSRS Spaced Repetition erklärt](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/de/memory-palace-daily-reviews-calculator/
