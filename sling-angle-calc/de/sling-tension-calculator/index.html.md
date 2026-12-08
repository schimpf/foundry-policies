# Strangkraft berechnen für 2-, 3- und 4-Strang-Gehänge

> Strangkraft berechnen für Vierstrang-Gehänge und ungleiche Stränge: Rechenbeispiele, Formeln und ein kleiner Rechner mit Tragfähigkeitsprüfung.

- Web: https://apps.schimpf.es/sling-angle-calc/de/sling-tension-calculator/
- App: Slingr: Anschlagwinkel Rechner, https://apps.schimpf.es/sling-angle-calc/de/index.md
Diese Seite berechnet die Strangkraft in jedem Strang eines Anschlagmittels und vergleicht sie mit dem Grenzwert des Anschlagmittels. Sie nutzt dieselben Formeln wie die App Sling Angle Calc.

## Strangkraft Rechner

Gib die Last, die Anzahl der Stränge, den Winkel zur Waagerechten und die Tragfähigkeit eines Strangs ein (die Tragfähigkeit, WLL, für deine Anschlagart). Werte in kg.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/de/sling-tension-calculator/

Der Rechner arbeitet mit gleich langen Strängen. Ungleiche Stränge und eine außermittige Last folgen weiter unten.

## Gleich lange Stränge: die Formel

**Strangkraft je Strang = Last / (tragende Stränge x sin(Winkel))**

- Der Winkel wird zur Waagerechten gemessen. Ein senkrechter Strang hat 90 Grad. Viele deutsche Tabellen nennen den Neigungswinkel zur Senkrechten, 30 Grad dort sind 60 Grad hier.
- Bei 2 und 3 Strängen zählen alle Stränge.
- Ein Vierstrang-Gehänge zählt mit 3 tragenden Strängen. Das ist die vorsichtige Regel nach ASME B30.9, und die App wendet sie immer an.
- Die Last ist das volle Gewicht, plus ein Stoßfaktor, den du ansetzt.

Der Strang besteht, wenn seine Strangkraft höchstens so groß ist wie sein Grenzwert. Der Prozentwert in der App ist Strangkraft geteilt durch Grenzwert.

## Beispiel für ein Vierstrang-Gehänge

Eine Last von 3000 kg hängt an einem Vierstrang-Kettengehänge der Güteklasse 80 unter 60 Grad zur Waagerechten.

1. Tragende Stränge: 3.
2. sin(60) = 0,866.
3. Strangkraft je Strang = 3000 / (3 x 0,866) = 1155 kg.

Vergleich mit der EN-Tabelle für Kette der Güteklasse 8 in der App, direkter Anschlag:

| Kettengröße | Tragfähigkeit | Strangkraft in % der Tragfähigkeit | Ergebnis |
|---|---|---|---|
| 6 mm | 1,12 t | 103 % | Über Grenzwert |
| 7 mm | 1,5 t | 77 % | OK |
| 8 mm | 2,0 t | 58 % | OK |

Die 6-mm-Kette liegt 3 % über ihrem Grenzwert. Die 7-mm-Kette ist die kleinste, die besteht.

## Warnungen bei flachen Winkeln

- Unter 45 Grad warnt die App vor einem flachen Winkel.
- Unter 30 Grad steht in der App NICHT HEBEN. Ein Strang bei 30 Grad trägt das Doppelte seines senkrechten Anteils, und der Wert wächst darunter schnell.
- Die Ergebniskarte nennt den höchstbelasteten Strang und seine Auslastung in Prozent. Die Details listen jeden Strang.

## Rechner für ungleiche Stränge

Bei ungleichen Strängen oder einem Schwerpunkt, der nicht in der Mitte liegt, hat jeder Strang seinen eigenen Lastanteil und seinen eigenen Winkel. Die Formel je Strang lautet dann:

**Strangkraft = Anteil x Last x Stoßfaktor / sin(Strangwinkel)**

Bei 2 Strängen folgt der Anteil aus dem Hebelgesetz. Für Anschlagpunkte bei x1 und x2 und einen Schwerpunkt bei cx gilt:

- Anteil von Strang 1 = (x2 - cx) / (x2 - x1)
- Anteil von Strang 2 = 1 minus dieser Wert

Der Haken hängt direkt über dem Schwerpunkt. Der Strangwinkel folgt aus der Stranglänge L und dem waagerechten Abstand r vom Schwerpunkt zum Anschlagpunkt: Die Hakenhöhe ist die Wurzel aus L zum Quadrat minus r zum Quadrat, und der Winkel ist der Arkussinus von Höhe geteilt durch L.

### Rechenbeispiel

Eine Last von 4000 kg hängt an 2 Strängen. Die Anschlagpunkte liegen 2 m auseinander, bei -1 m und +1 m. Der Schwerpunkt liegt bei -0,5 m, näher am linken Punkt. Der Haken sitzt 2 m über den Anschlagpunkten.

1. Linker Anteil = (1 - (-0,5)) / 2 = 0,75. Rechter Anteil = 0,25.
2. Linker Abstand 0,5 m, der linke Strang ist also 2,06 m lang und liegt bei 76 Grad.
3. Rechter Abstand 1,5 m, der rechte Strang ist also 2,5 m lang und liegt bei 53 Grad.
4. Linke Strangkraft = 0,75 x 4000 / sin(76) = 3092 kg.
5. Rechte Strangkraft = 0,25 x 4000 / sin(53) = 1250 kg.

Der kurze Strang trägt fast das 2,5-Fache der Strangkraft des langen. Beide Stränge für 2000 kg auszulegen wäre nicht sicher.

In Sling Angle Calc rechnet Pro das für 2, 3 und 4 Stränge. Bei 4 Strängen lassen sich die Anteile nicht allein aus dem Gleichgewicht bestimmen. Die App nimmt deshalb eine starre Last auf vier gleich steifen Strängen an und wendet danach die Regel 4 Stränge als 3 an. Passen die Stranglängen nicht zu einer gemeinsamen Hakenhöhe, warnt die App, dass die Last kippt.

## Stoßfaktor

Pro nimmt außerdem einen Stoßfaktor von 1,00 bis 3,00. Er multipliziert die Last vor der Berechnung. Ein Faktor von 1,5 hebt im ersten Beispiel 1155 kg auf 1732 kg je Strang.

## Größe des Anschlagmittels prüfen

Den Grenzwert für das Feld oben findest du auf dem Anhänger des Anschlagmittels oder in der Tabelle. Im [Leitfaden zur Tragfähigkeit von Anschlagmitteln](../sling-wll-calculator/) steht, wie Schnürgang und Korbgehänge ihn ändern. Für den schnellen Blick auf den Kraftfaktor bei einem Winkel nutze die [Tabelle der Strangkraft](../sling-angle-chart/).

## Quellen

- ASME B30.9, Slings (ASME), für die Praxis bei 4 Strängen.
- EN 818-4, Kurzgliedrige Rundstahlketten für Hebezwecke. Sicherheit. Kettengehänge. Güteklasse 8, für die gezeigten Kettenwerte.

Der Rechner hilft bei der Planung. Eine befähigte Person prüft die Last vor Ort.
