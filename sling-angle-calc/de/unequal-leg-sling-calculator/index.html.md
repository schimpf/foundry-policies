# Ungleiche Stränge: Strangkraft je Strang berechnen

> Strangkraft bei ungleichen Strängen und außermittigem Schwerpunkt berechnen: Lastverteilung auf die Anschlagpunkte und Prüfung der Tragfähigkeit.

- Web: https://apps.schimpf.es/sling-angle-calc/de/unequal-leg-sling-calculator/
- App: Slingr: Anschlagwinkel Rechner, https://apps.schimpf.es/sling-angle-calc/de/index.md
## So kommt das Ergebnis zustande

Dieser Rechner deckt ein Zweistrang-Gehänge an einem Haken ab, der senkrecht über dem Schwerpunkt hängt. Die Anschlagpunkte liegen auf einer Linie, mit 0 in der Mitte. Den Schwerpunkt gibst du als Versatz von dieser Mitte ein (negativ heißt zum linken Punkt hin).

- Anteil des linken Strangs = (rechter Punkt - Schwerpunkt) / (rechter Punkt - linker Punkt). Der rechte Strang trägt den Rest.
- Abstand eines Strangs = waagerechter Abstand vom Schwerpunkt zu seinem Anschlagpunkt.
- Hakenhöhe eines Strangs = Wurzel aus (Stranglänge zum Quadrat - Abstand zum Quadrat).
- Strangwinkel zur Waagerechten = Arkussinus von (Hakenhöhe / Stranglänge).
- Strangkraft = Anteil x Last x Stoßfaktor / sin(Strangwinkel).

Ein Strang besteht, wenn seine Strangkraft höchstens so groß ist wie der Grenzwert, den du eingibst. Unter 45 Grad warnt das Ergebnis vor einem flachen Winkel. Unter 30 Grad steht dort nicht heben. Unterscheiden sich die beiden Hakenhöhen um mehr als 5 %, hängt die Last schief, und das Ergebnis sagt es.

## Rechenbeispiel

Eine Last von 4000 kg hängt an 2 Strängen. Die Anschlagpunkte liegen 2 m auseinander, bei -1 m und +1 m. Der Schwerpunkt liegt bei -0,5 m. Die Stränge sind 2,06 m und 2,5 m lang. Der Grenzwert beträgt 3000 kg je Strang.

1. Linker Anteil = (1 - (-0,5)) / 2 = 0,75. Rechter Anteil = 0,25.
2. Linker Abstand 0,5 m, Hakenhöhe 2,0 m, Winkel 76 Grad.
3. Rechter Abstand 1,5 m, Hakenhöhe 2,0 m, Winkel 53 Grad.
4. Linke Strangkraft = 0,75 x 4000 / sin(76) = 3092 kg, das sind 103 % von 3000 kg.
5. Rechte Strangkraft = 0,25 x 4000 / sin(53) = 1250 kg, also 42 %.

Der kurze Strang trägt fast das 2,5-Fache der Strangkraft des langen und liegt über seinem Grenzwert. Zwei Stränge, die jeweils für die halbe Last ausgelegt sind, würden nicht reichen.

## Was der Rechner auslässt

Die App kann mehr als eine Linie aus zwei Anschlagpunkten.

- Dreistrang-Dreiecke und Vierstrang-Rechtecke, mit Schwerpunkt-Versatz in beide Richtungen.
- Die Regel, die 4 Stränge als 3 zählt, angewendet auf die Anteile einer starren Last auf vier gleich steifen Strängen.
- Größen der Anschlagmittel und Faktoren der Anschlagart aus den Tabellen nach ASME B30.9 und EN 13414, damit du eine Größe wählst, statt einen Grenzwert einzutippen.
- Gespeicherte Pläne und den PDF-Export.

Quelle: ASME B30.9, Slings, und EN 13414-1, Drahtseilstränge. Der Rechner hilft bei der Planung. Eine befähigte Person prüft die Last vor Ort.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/de/unequal-leg-sling-calculator/
