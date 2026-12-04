# Hinterachslast Zugfahrzeug berechnen (Stützlast)

> Hinterachslast beim Bootsanhänger berechnen: Stützlast, Kugelabstand und Zuladung addieren und mit der zulässigen Hinterachslast vergleichen.

- Web: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/de/tow-vehicle-rear-axle-load-calculator/
- App: Stützlast: Bootsanhänger, https://apps.schimpf.es/offline-boat-trailer-tongue-weight/de/index.md
## So wird die Antwort berechnet

Die Stützlast addiert nicht nur ihr eigenes Gewicht auf die Hinterachse. Die Kupplung sitzt hinter der Achse, also wirkt die Stützlast als Hebel um die Vorderachse. Das Fahrzeug wird vorn leichter, und die Hinterachse trägt mehr als die Stützlast allein.

- Hebelfaktor = (Radstand + Abstand der Kugel hinter der Hinterachse) / Radstand
- Hinterachslast = Hinterachslast des leeren Fahrzeugs + Stützlast x Hebelfaktor + die Hälfte von Personen und Zuladung

Die App rechnet die Hälfte von Personen und Zuladung auf die Hinterachse. Das ist eine Annahme und zu hoch, wenn die meiste Last auf den Vordersitzen liegt.

Die zulässige Hinterachslast steht auf dem Typenschild des Fahrzeugs. Das Ergebnis ist Bestanden unter 90 Prozent davon, Warnung von 90 bis 100 Prozent und Durchgefallen über 100 Prozent. Die Warnstufe bei 90 Prozent ist der eigene Puffer der App.

## Rechenbeispiel

Ein Pickup hat 300 cm Radstand, die Kupplungskugel sitzt 110 cm hinter der Hinterachse, und die leere Hinterachse wiegt 1.250 kg. Zwei Erwachsene und Gepäck bringen 180 kg. Die Stützlast beträgt 136 kg. Die zulässige Hinterachslast ist 1.650 kg.

| Schritt | Wert |
| --- | --- |
| Hebelfaktor | (300 + 110) / 300 = 1,367 |
| Stützlast auf der Hinterachse | 136 x 1,367 = 185,9 kg |
| Hälfte der Zuladung | 90 kg |
| Hinterachslast | 1.250 + 185,9 + 90 = 1.525,9 kg |
| Anteil der zulässigen Hinterachslast | 1.525,9 / 1.650 = 92,5 Prozent |

Das Ergebnis ist Warnung. Die Stützlast addiert wegen des Hebels etwa 50 kg mehr als ihr eigenes Gewicht.

## Was der Rechner auslässt

- Du brauchst die Hinterachslast des leeren Fahrzeugs. Eine geeichte Waage liefert sie. Betriebsanleitungen nennen sie selten.
- Er prüft weder die Stützlast der Kupplung noch Nutzlast, zulässiges Gesamtgewicht, Zuggesamtgewicht oder Anhängelast.
- Er prüft weder die Vorderachse noch die Tragfähigkeit der Reifen.
- Lastverteilungsanlagen verschieben Last zwischen den Achsen, und die App rechnet sie nicht.

Die Android-App prüft die zulässige Hinterachslast zusammen mit allen anderen Grenzwerten für jedes gespeicherte Gespann. Fehlt eine Eingabe, zeigt sie die Prüfung der Hinterachse als nicht geprüft an, statt sie bestehen zu lassen. Sie funktioniert an der Slipanlage ohne Netz. Diese Seite ist eine Planungshilfe und ersetzt keine geeichte Waage.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/de/tow-vehicle-rear-axle-load-calculator/
