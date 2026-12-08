# Anschlagwinkel Rechner und Tabelle der Strangkraft

> Tabelle der Strangkraft bei Anschlagwinkel für 2-, 3- und 4-Strang-Gehänge, mit Formel und Rechenbeispiel. Winkel zur Waagerechten.

- Web: https://apps.schimpf.es/sling-angle-calc/de/sling-angle-chart/
- App: Slingr: Anschlagwinkel Rechner, https://apps.schimpf.es/sling-angle-calc/de/index.md
Ein Anschlagwinkel Rechner zeigt, welche Kraft jeder Strang trägt, wenn die Stränge nicht senkrecht hängen. Je flacher die Stränge, desto größer die Strangkraft. Diese Seite enthält die Tabelle, die Formel dazu und ein Rechenbeispiel.

## Welchen Winkel die Tabelle nutzt

Der Winkel wird hier zur Waagerechten gemessen, genau wie in der App Sling Angle Calc. Ein senkrechter Strang hat 90 Grad. Viele deutsche Tabellen und Anhänger nennen dagegen den Neigungswinkel zur Senkrechten. Wenn deine Tabelle 30 Grad zur Senkrechten nennt, sind das 60 Grad zur Waagerechten.

## Tabelle der Strangkraft

Der Kraftfaktor ist 1 geteilt durch den Sinus des Winkels. Er sagt, das Wievielfache des senkrechten Lastanteils jeder Strang tragen muss.

| Winkel zur Waagerechten | Kraftfaktor | 2 Stränge, je Strang (% der Last) | 3 oder 4 Stränge, je Strang (% der Last) |
|---|---|---|---|
| 90 | 1,000 | 50,0 | 33,3 |
| 75 | 1,035 | 51,8 | 34,5 |
| 60 | 1,155 | 57,7 | 38,5 |
| 50 | 1,305 | 65,3 | 43,5 |
| 45 | 1,414 | 70,7 | 47,1 |
| 40 | 1,556 | 77,8 | 51,9 |
| 30 | 2,000 | 100,0 | 66,7 |

So liest du die Tabelle: Bei 2 Strängen und 60 Grad trägt jeder Strang 57,7 % des Lastgewichts. Eine Last von 1000 kg erzeugt in jedem Strang 577 kg Strangkraft.

## Die Formel

Für gleich lange Stränge:

**Strangkraft je Strang = Last / (Anzahl der Stränge x sin(Winkel))**

Die App nutzt sie für 2, 3 und 4 Stränge. Ein Vierstrang-Gehänge zählt mit 3 tragenden Strängen, weil sich die Last selten gleichmäßig auf vier Stränge verteilt. Das ist die übliche vorsichtige Regel nach ASME B30.9. Deshalb sind die Spalten für 3 und 4 Stränge in der Tabelle gleich.

Für einen einzelnen Strang oder einen Strang mit bekanntem Lastanteil gilt dieselbe Idee: der senkrechte Anteil geteilt durch sin(Winkel).

## Rechenbeispiel

Eine Last von 6000 kg hängt an einem Vierstrang-Gehänge. Die Stränge liegen bei 60 Grad zur Waagerechten.

1. Tragende Stränge: 3.
2. sin(60) = 0,866.
3. Strangkraft je Strang = 6000 / (3 x 0,866) = 2309 kg.

Ein Drahtseilstrang mit 14 mm hat senkrecht 2,1 t Tragfähigkeit (EN-13414-Tabelle in der App). 2309 kg sind 110 % von 2100 kg, er besteht also nicht. Ein Strang mit 16 mm und 2,75 t kommt auf 84 % und besteht.

Jetzt senkt der Kranführer den Haken, und der Winkel fällt auf 45 Grad:

- sin(45) = 0,707
- Strangkraft je Strang = 6000 / (3 x 0,707) = 2828 kg
- Beim 16-mm-Strang sind das 103 %. Er besteht jetzt nicht mehr.

## Winkelgrenzen in der App

- Unter 45 Grad zeigt die App eine Warnung vor flachem Winkel.
- Unter 30 Grad steht im Ergebnis NICHT HEBEN, egal was die anderen Zahlen sagen. Bei 30 Grad ist der Kraftfaktor 2,0, und er steigt schnell: 2,9 bei 20 Grad und 5,8 bei 10 Grad.
- Das Winkelfeld nimmt 5 bis 90 Grad an. Alles andere zeigt einen Fehler unter dem Feld.

## Wenn die Stränge nicht gleich sind

Die Tabelle setzt gleich lange Stränge und eine waagerecht hängende Last voraus. Liegt der Schwerpunkt außermittig, tragen die Stränge unterschiedliche Anteile und hängen unter verschiedenen Winkeln. Ein Rechner für ungleiche Stränge muss zuerst den Anteil jedes Anschlagpunkts bestimmen und dann die Strangkraft aus dem eigenen Winkel jedes Strangs.

Die App macht das in Pro. Bei 2 Strängen ist der Anteil ein Hebelgesetz: Liegen die Anschlagpunkte bei x1 und x2 und der Schwerpunkt bei cx, trägt der erste Strang (x2 - cx) / (x2 - x1) der Last. Der Strangwinkel folgt aus der Stranglänge und dem waagerechten Abstand vom Schwerpunkt zum Anschlagpunkt. Die Seite [Strangkraft berechnen](../sling-tension-calculator/) hat dazu ein Rechenbeispiel.

## Mit der Tragfähigkeit vergleichen

Die Strangkraft sagt wenig, bis du sie mit der Tragfähigkeit des Anschlagmittels vergleichst. Tabellen und Faktoren der Anschlagarten stehen im [Leitfaden zur Tragfähigkeit von Anschlagmitteln](../sling-wll-calculator/).

## Quellen

- ASME B30.9, Slings (American Society of Mechanical Engineers), für die Praxis bei 4 Strängen und die ASME-Tragfähigkeiten.
- EN 13414-1, Drahtseilstränge. Sicherheit. Anschlagseile für allgemeine Hubzwecke, für die europäischen Werte.

Die Kraftfaktoren folgen aus der Trigonometrie. Eine befähigte Person muss trotzdem jede Last vor Ort prüfen.

## In der App nutzen

Sling Angle Calc rechnet das auf deinem Handy auch ohne Empfang. Wähle 2, 3 oder 4 Stränge, gib Last und Winkel ein, wähle das Anschlagmittel, und die App zeigt die Strangkraft jedes Strangs mit Status: OK, Flacher Winkel, Über Grenzwert oder Nicht heben.
