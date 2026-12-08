# Anschlagwinkel Rechner: Winkel und Strangkraft berechnen

> Anschlagwinkel berechnen: Gib Stranglänge und Abstand ein und erhalte Winkel, Strangkraft je Strang und den kleinsten Winkel für deine Tragfähigkeit.

- Web: https://apps.schimpf.es/sling-angle-calc/de/sling-angle-calculator/
- App: Slingr: Anschlagwinkel Rechner, https://apps.schimpf.es/sling-angle-calc/de/index.md
## So kommt das Ergebnis zustande

Der Anschlagwinkel wird zur Waagerechten gemessen. Ein senkrechter Strang hat 90 Grad. Du gibst die Stranglänge und den waagerechten Abstand vom Punkt unter dem Haken bis zum Anschlagpunkt ein. Viele deutsche Tabellen nennen den Neigungswinkel zur Senkrechten: 30 Grad zur Senkrechten sind 60 Grad zur Waagerechten.

- Hakenhöhe = Wurzel aus (Stranglänge zum Quadrat - Abstand zum Quadrat).
- Winkel = Arkussinus von (Hakenhöhe / Stranglänge).
- Strangkraft = Last x Stoßfaktor / (tragende Stränge x sin(Winkel)).
- Tragende Stränge = Anzahl der Stränge, nur 4 Stränge zählen als 3.
- Kleinster Winkel = Arkussinus von (Last x Stoßfaktor / (tragende Stränge x Tragfähigkeit)).

Unter 45 Grad warnt das Ergebnis vor einem flachen Winkel. Unter 30 Grad steht dort nicht heben, egal was der Prozentwert sagt. Die App nimmt Winkel von 5 bis 90 Grad an.

## Rechenbeispiel

Eine Last von 3000 kg hängt an einem Vierstrang-Gehänge. Jeder Strang ist 2,5 m lang, der Abstand beträgt 1,25 m. Ein Strang hat 2000 kg Tragfähigkeit.

1. Hakenhöhe = Wurzel aus (2,5 zum Quadrat - 1,25 zum Quadrat) = 2,17 m.
2. Winkel = Arkussinus von (2,17 / 2,5) = 60 Grad.
3. Strangkraft = 3000 / (3 x sin(60)) = 1155 kg, das sind 58 % von 2000 kg.
4. Kleinster Winkel = Arkussinus von (3000 / (3 x 2000)) = 30 Grad.

Der Anschlag besteht. Kürzt du die Stränge auf 1,8 m bei gleichem Abstand, ergibt das einen Winkel von 46 Grad und einen Kraftfaktor von 1,39. Bei 1,5 m Stranglänge fällt der Winkel auf 34 Grad, und die Strangkraft steigt auf 1809 kg je Strang.

| Winkel | Kraftfaktor (1 / sin) |
|---|---|
| 90 | 1,00 |
| 60 | 1,15 |
| 45 | 1,41 |
| 30 | 2,00 |

## Was der Rechner auslässt

- Ungleiche Stranglängen und eine außermittige Last, bei denen jeder Strang seinen eigenen Winkel und Lastanteil hat.
- Dreistrang-Dreiecke und Vierstrang-Rechtecke mit echten Positionen der Anschlagpunkte.
- Größen der Anschlagmittel sowie die Faktoren für Schnürgang und Korbgehänge aus den Tabellen nach ASME B30.9 und EN 13414.
- Gespeicherte Pläne und den PDF-Export.

Quelle: ASME B30.9, Slings, und EN 13414-1, Drahtseilstränge. Der Rechner hilft bei der Planung. Eine befähigte Person prüft die Last vor Ort.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/de/sling-angle-calculator/
