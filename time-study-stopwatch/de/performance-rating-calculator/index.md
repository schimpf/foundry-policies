# Leistungsgrad-Rechner für die Zeitstudie

> Leistungsgrad-Rechner für die Zeitstudie: gemessene Sekunden und Leistungsgrad in Normalzeit umrechnen, der Schritt vor der Standardzeit.

- Web: https://apps.schimpf.es/time-study-stopwatch/de/performance-rating-calculator/
- App: Zeitstudie Stoppuhr, https://apps.schimpf.es/time-study-stopwatch/de/index.md
## So wird die Antwort berechnet

Die Normalzeit ist die Zeit, die ein eingearbeiteter Mitarbeiter bei normalem Tempo braucht. Jeder Messwert der Stoppuhr wird mit seinem Leistungsgrad multipliziert und durch 100 geteilt. Danach wird der Mittelwert gebildet. Ein Leistungsgrad von 100 % steht für normales Tempo, über 100 % für schneller als normal und unter 100 % für langsamer.

Der Rechner nimmt Leistungsgrade von 50 bis 200 % an, wie die App. Er rundet wie die App auf Millisekunden und zeigt Sekunden mit zwei Nachkommastellen.

Beurteile jede Beobachtung, während du sie siehst. Schätzt du den Leistungsgrad später aus dem Gedächtnis, rücken die Werte Richtung 100 %.

## Rechenbeispiel

Ein Element, „Artikel greifen“, über drei Zyklen gemessen:

| Zyklus | Gemessen (s) | Leistungsgrad (%) | Gemessen × Leistungsgrad (s) |
|---|---|---|---|
| 1 | 20 | 110 | 22,00 |
| 2 | 22 | 100 | 22,00 |
| 3 | 18 | 120 | 21,60 |

- Summe: 22,00 + 22,00 + 21,60 = 65,60 s
- Normalzeit: 65,60 / 3 = 21,87 s
- Mittelwert der gemessenen Zeiten: (20 + 22 + 18) / 3 = 20,00 s

Der Mitarbeiter war in zwei von drei Zyklen schneller als normal, deshalb liegt die Normalzeit 1,87 s über dem Mittelwert der gemessenen Zeiten.

## Was der Rechner nicht abdeckt

- Er rechnet ein Element. Eine Tätigkeit mit mehreren Elementen braucht eine Normalzeit pro Element, die zur normalen Zykluszeit addiert werden.
- Er addiert keinen Zuschlag für persönliche Bedürfnisse, Erholung und Störungen (PF&D). Dieser Schritt macht aus der Normalzeit die Standardzeit.
- Er speichert deine Beobachtungen nicht.

Zeitstudie Stoppuhr misst jedes Element mit einem großen Rundenknopf und speichert zu jeder Beobachtung einen Leistungsgrad. Der Ergebnisbildschirm zeigt die normale Zykluszeit, den Zuschlag und die Standardzeit pro Zyklus, und der CSV-Export listet die Normalzeit jeder Beobachtung auf. Leistungsgrad, Zuschlag und Standardzeit gehören zu Zeitstudie Pro.

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/de/performance-rating-calculator/
