# Anschlagmittel Tragfähigkeit: WLL nach Anschlagart

> Tragfähigkeit von Anschlagmitteln bestimmen: direkter Anschlag, Schnürgang, Korbgehänge, mit Werten für Drahtseil, Kette, Hebeband und Rundschlinge.

- Web: https://apps.schimpf.es/sling-angle-calc/de/sling-wll-calculator/
- App: Slingr: Anschlagwinkel Rechner, https://apps.schimpf.es/sling-angle-calc/de/index.md
Die Tragfähigkeit (WLL, Working Load Limit) ist die größte Kraft, die ein Anschlagmittel im normalen Einsatz tragen darf. Ein Rechner für die Tragfähigkeit nimmt den Wert für senkrechten Zug aus einer Tabelle und passt ihn an die Anschlagart an. Diese Seite zeigt, wie das geht, mit Werten aus den Tabellen der App Sling Angle Calc.

## So findest du die Tragfähigkeit

1. Wähle Art und Größe des Anschlagmittels: Drahtseil, Kettengehänge Güteklasse 80, Kettengehänge Güteklasse 100, Hebeband oder Rundschlinge.
2. Wähle die Norm: ASME B30.9 oder EN 13414. Die Tabellen unterscheiden sich in den Einheiten und in einigen Werten.
3. Lies die Tragfähigkeit bei senkrechtem Zug für diese Größe ab.
4. Multipliziere sie mit dem Faktor der Anschlagart: direkt (senkrecht), Schnürgang oder Korbgehänge.
5. Vergleiche die Strangkraft in jedem Strang mit diesem Grenzwert.

In der App ist der Grenzwert eines Strangs seine senkrechte Tragfähigkeit mal dem Faktor der Anschlagart aus derselben Tabelle.

## Faktoren der Anschlagart

| Anschlagart | Faktor in den meisten Tabellen |
|---|---|
| Direkt (senkrecht) | 1,0 |
| Schnürgang | 0,8 |
| Korbgehänge | 2,0 |

Drahtseil nach ASME ist die Ausnahme. Die ASME-B30.9-Tabelle für Drahtseil nennt für jede Größe einen eigenen Wert für Schnürgang und Korbgehänge, und die App nutzt diese Werte direkt. Ein Seil mit 1/2 in hat 2,5 US-Tonnen senkrecht, 1,9 Tonnen im Schnürgang und 5,1 Tonnen im Korbgehänge. Der Wert für den Schnürgang ist 76 % des senkrechten Werts.

Die Werte für das Korbgehänge in den Tabellen gelten für senkrechte Stränge. Ein Korbgehänge mit geneigten Strängen braucht die Winkelprüfung aus der [Tabelle der Strangkraft](../sling-angle-chart/).

## Beispielwerte

### EN 13414, Drahtseil (6x19 / 6x36 Faserseele, Güte 1770)

| Durchmesser | Senkrechte Tragfähigkeit | Schnürgang | Korbgehänge |
|---|---|---|---|
| 8 mm | 0,70 t | 0,56 t | 1,40 t |
| 12 mm | 1,55 t | 1,24 t | 3,10 t |
| 16 mm | 2,75 t | 2,20 t | 5,50 t |
| 20 mm | 4,30 t | 3,44 t | 8,60 t |

### ASME B30.9, Kettengehänge aus Legierungskette

Die ASME-Tabellen stehen in lb (1 lb = 0,4536 kg).

| Größe | Güteklasse 80 senkrecht | Güteklasse 100 senkrecht |
|---|---|---|
| 3/8 in | 7100 lb | 8800 lb |
| 1/2 in | 12 000 lb | 15 000 lb |
| 5/8 in | 18 100 lb | 22 600 lb |
| 3/4 in | 28 300 lb | 35 300 lb |

Bei 1/2 in hat ein Kettengehänge der Güteklasse 80 im Schnürgang 80 % von 12 000 lb, das sind 9600 lb (4354 kg). Dieselbe Größe in Güteklasse 100 hat senkrecht 15 000 lb oder 6804 kg.

### Farbcodierte Hebebänder und Rundschlingen (EN 1492)

| Farbe | Senkrechte Tragfähigkeit |
|---|---|
| Violett | 1 t |
| Grün | 2 t |
| Gelb | 3 t |
| Grau | 4 t |
| Rot | 5 t |
| Braun | 6 t |
| Blau | 8 t |
| Orange | 10 t |

Die App listet dieselben Farben für EN-Hebebänder und EN-Rundschlingen. ASME-Rundschlingen nutzen eine eigene Farbliste, von Purpur mit 2600 lb bis Schwarz mit 53 000 lb.

## Rechenbeispiel: Besteht der Anschlag?

Eine Last von 3000 kg hängt an einem Vierstrang-Kettengehänge der Güteklasse 80 bei 60 Grad. Die Strangkraft je Strang ist 3000 / (3 x sin 60) = 1155 kg, weil ein Vierstrang-Gehänge mit 3 Strängen zählt.

| Kette (EN) | Senkrechter Grenzwert | Strangkraft % | Grenzwert Schnürgang | Strangkraft % |
|---|---|---|---|---|
| 7 mm | 1,50 t | 77 % | 1,20 t | 96 % |
| 8 mm | 2,00 t | 58 % | 1,60 t | 72 % |

Die 7-mm-Kette besteht beim direkten Anschlag mit Reserve und im Schnürgang mit 4 % Rest. Mehr Last oder ein flacherer Winkel bringen sie darüber.

## Warum der Tabellenwert nur der Anfang ist

- Die Tragfähigkeit auf dem Anhänger des Anschlagmittels gilt immer vor dem Tabellenwert. Der Anhänger gilt für genau dieses Anschlagmittel mit seinen Endverbindungen und seinem Aufbau.
- Ein beschädigtes Anschlagmittel, eines über einer scharfen Kante oder mit kleinem Biegedurchmesser braucht einen niedrigeren Grenzwert als die Tabelle.
- Die Tabellen der App decken die oben genannten Anschlagmittel ab. Schäkel und andere Anschlagteile sind nicht enthalten.

## Quellen

- ASME B30.9, Slings (American Society of Mechanical Engineers).
- EN 13414-1, Drahtseilstränge. Sicherheit. Anschlagseile für allgemeine Hubzwecke.
- EN 818-4, Kurzgliedrige Rundstahlketten für Hebezwecke. Sicherheit. Kettengehänge. Güteklasse 8.
- EN 1492-1 (Hebebänder aus Gurtband) und EN 1492-2 (Rundschlingen), Textile Anschlagmittel. Sicherheit.
- PAS 1061, für Kettengehänge der Güteklasse 10.
- NACM, für die Tabellen der Legierungskettengehänge.

Die gezeigten Werte sind die in der App gespeicherten. Prüfe sie vor dem Heben am Anhänger des Anschlagmittels und in deiner gültigen Ausgabe der Norm.

## In der App nutzen

Sling Angle Calc speichert diese Tabellen offline. Wähle die Norm und die Anschlagart, wähle die Größe aus der Liste, und jeder Strang wird gegen den Grenzwert geprüft. Der [Leitfaden zur Strangkraft](../sling-tension-calculator/) erklärt die Seite der Strangkraft.
