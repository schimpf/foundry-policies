# 4-Strang-Anschlagmittel Rechner: Hält die Tragfähigkeit?

> Vierstrang-Anschlagmittel Rechner: zählt 4 Stränge als 3, wendet den Faktor der Anschlagart an und vergleicht die Strangkraft mit der Tragfähigkeit.

- Web: https://apps.schimpf.es/sling-angle-calc/de/4-leg-sling-calculator/
- App: Slingr: Anschlagwinkel Rechner, https://apps.schimpf.es/sling-angle-calc/de/index.md
## So kommt das Ergebnis zustande

Ein Vierstrang-Gehänge verteilt die Last selten gleichmäßig, weil eine starre Last auf drei Strängen ruht und der vierte sie nur stabilisiert. Die App folgt der Praxis nach ASME B30.9 und zählt 4 Stränge als 3.

- Strangkraft = Last x Stoßfaktor / (3 x sin(Winkel)).
- Tragfähigkeit je Strang = senkrechte Tragfähigkeit x Faktor der Anschlagart.
- Auslastung = Strangkraft / Tragfähigkeit. Über 100 % besteht der Anschlag nicht.
- Faktoren in diesem Rechner: direkt (senkrecht) 1,0, Schnürgang 0,8, Korbgehänge 2,0. Die App nutzt diese Werte für Kette, Hebeband und Rundschlinge sowie für Drahtseil nach EN 13414. Drahtseil nach ASME B30.9 hat für jede Größe eigene Werte für Schnürgang und Korbgehänge. Gib dann diese Tragfähigkeit direkt mit senkrechtem Anschlag ein.
- Der Winkel wird zur Waagerechten gemessen. Viele deutsche Tabellen nennen den Neigungswinkel zur Senkrechten: 30 Grad zur Senkrechten sind 60 Grad zur Waagerechten. Unter 45 Grad warnt das Ergebnis. Unter 30 Grad steht dort nicht heben.

## Rechenbeispiel

Eine Last von 5000 kg hängt an einem Vierstrang-Kettengehänge. Der Winkel beträgt 45 Grad, jeder Strang hat eine senkrechte Tragfähigkeit von 3000 kg.

1. sin(45) = 0,707.
2. Strangkraft = 5000 / (3 x 0,707) = 2357 kg.
3. Direkter Anschlag, Tragfähigkeit 3000 kg: 79 %, der Anschlag besteht.
4. Schnürgang, Tragfähigkeit 3000 x 0,8 = 2400 kg: 98 %, mit knapper Reserve.

Dieselbe Last bei 60 Grad ergibt 1925 kg je Strang, das sind 64 % beim direkten Anschlag. Ein um 15 Grad steilerer Winkel nimmt 432 kg von jedem Strang.

## Was der Rechner auslässt

- Größen der Anschlagmittel: Die App lässt dich Kette, Drahtseil, Hebeband oder Rundschlinge aus den Tabellen nach ASME B30.9 und EN 13414 wählen, statt einen Grenzwert einzutippen.
- Ungleiche Stranglängen und eine außermittige Last, bei denen jeder Strang seinen eigenen Winkel und Lastanteil hat.
- Die Kippwarnung, wenn die Stranglängen nicht zu einer gemeinsamen Hakenhöhe passen.
- Gespeicherte Pläne und den PDF-Export.

Quelle: ASME B30.9, Slings, und EN 13414-1, Drahtseilstränge. Der Rechner hilft bei der Planung. Eine befähigte Person prüft die Last vor Ort.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/de/4-leg-sling-calculator/
