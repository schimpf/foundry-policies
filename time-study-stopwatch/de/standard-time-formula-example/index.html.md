# Standardzeit berechnen: Formel und Beispiel

> Standardzeit berechnen aus Zeitaufnahme mit Stoppuhr, Leistungsgrad und PF&D-Zuschlag: Formel, Rechenbeispiel mit Zahlen und Rechner.

- Web: https://apps.schimpf.es/time-study-stopwatch/de/standard-time-formula-example/
- App: Zeitstudie Stoppuhr, https://apps.schimpf.es/time-study-stopwatch/de/index.md
Die Standardzeit ist die Zeit, die ein eingearbeiteter Mitarbeiter für eine Tätigkeit bei normalem Tempo braucht, plus Zeit für Erholung und unvermeidbare Störungen. Sie ist die Zahl hinter Arbeitsvorgaben, Taktabstimmung und Kapazitätsplanung in der Arbeitsmessung. Diese Seite zeigt die Formel, ein Rechenbeispiel mit echten Zahlen und einen Standardzeit-Rechner, den du direkt nutzen kannst. Wie du die Messwerte vorher erhebst, steht in der Anleitung [Zeitstudie mit der Stoppuhr durchführen](../how-to-do-a-time-study/).

## Die Formel für die Standardzeit

Die Standardzeit entsteht in zwei Schritten.

1. Normalzeit = gemessene Zeit × Leistungsgrad ÷ 100
2. Standardzeit = Normalzeit × (1 + Zuschlag ÷ 100)

Dabei gilt:

- Die gemessene Zeit ist der Wert, den die Stoppuhr für ein Element zeigt.
- Der Leistungsgrad ist deine Einschätzung des Arbeitstempos. 100 % ist normales Tempo. Über 100 % ist schneller als normal, unter 100 % langsamer.
- Der Zuschlag ist die zusätzliche Zeit für persönliche Bedürfnisse, Ermüdung und Störungen (PF&D), in Prozent der Normalzeit.

Die Methode folgt den klassischen Werken zur Arbeitsmessung, zum Beispiel Niebel und Freivalds, *Methods, Standards, and Work Design* (McGraw-Hill, 12. Auflage, 2009), und dem International Labour Office, *Introduction to Work Study* (4. Auflage, 1992).

### Regeln in der App und auf dieser Seite

- Die Normalzeit wird pro Element berechnet. Jede Beobachtung wird mit ihrem Leistungsgrad multipliziert, danach wird der Mittelwert gebildet.
- Die Normalzeiten aller Elemente werden zur normalen Zykluszeit addiert.
- Der Zuschlag ist ein Aufschlag auf die Normalzeit. Ein Zuschlag von 15 % multipliziert die Normalzeit mit 1,15.
- Der Zuschlag wird von 0 bis 100 % angenommen.
- Der Leistungsgrad wird von 50 bis 200 % angenommen.

Manche Quellen definieren den Zuschlag als Anteil an der gesamten Arbeitszeit. Dann gilt Standardzeit = Normalzeit ÷ (1 − Zuschlag ÷ 100), und die Ergebnisse weichen ab. Die Formel auf dieser Seite ist die Aufschlag-Variante.

## Rechenbeispiel

Eine Packerin wird bei einer Tätigkeit mit zwei Elementen über drei Zyklen gemessen. Jede Beobachtung hat einen Leistungsgrad.

| Element | Zyklus | Gemessen (s) | Leistungsgrad (%) | Gemessen × Leistungsgrad (s) |
|---|---|---|---|---|
| 1. Artikel greifen | 1 | 20 | 110 | 22,00 |
| 1. Artikel greifen | 2 | 22 | 100 | 22,00 |
| 1. Artikel greifen | 3 | 18 | 120 | 21,60 |
| 2. Verpacken und verschließen | 1 | 40 | 90 | 36,00 |
| 2. Verpacken und verschließen | 2 | 44 | 100 | 44,00 |
| 2. Verpacken und verschließen | 3 | 42 | 95 | 39,90 |

### Schritt 1: Normalzeit pro Element

- Element 1: (22,00 + 22,00 + 21,60) ÷ 3 = 21,87 s
- Element 2: (36,00 + 44,00 + 39,90) ÷ 3 = 39,97 s

### Schritt 2: normale Zykluszeit

- 21,87 + 39,97 = 61,83 s

Zum Vergleich der einfache Mittelwert der gemessenen Zeiten: 20 s + 42 s = 62 s. Der Leistungsgrad verschiebt das Ergebnis hier nur wenig, weil sich hohe und niedrige Werte teilweise ausgleichen. Bei einem Mitarbeiter, der durchgehend schnell oder langsam arbeitet, ist der Abstand größer.

### Schritt 3: Zuschlag anwenden

Bei einem Zuschlag von 15 %:

- 61,83 × 1,15 = 71,11 s

Die Standardzeit für einen Packzyklus beträgt etwa 71,1 Sekunden. Bei dieser Vorgabe schafft ein Mitarbeiter etwa 50 Zyklen pro Stunde (3600 ÷ 71,11 = 50,6).

## Standardzeit-Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/de/standard-time-formula-example/

## Häufige Fehler bei Leistungsgrad und Zuschlag

- Die Person bewerten. Bewerte Tempo und Einsatz der Arbeit, die du siehst, und bewerte jede Beobachtung, während du sie siehst.
- Den Leistungsgrad weglassen. Ohne ihn erhältst du den Durchschnitt dessen, wie dieser Mitarbeiter an diesem Tag gearbeitet hat. Das ist noch keine Vorgabe.
- Zuschlagsmethoden mischen. Prüfe, ob dein Betrieb den Zuschlag auf die Normalzeit oder auf die ganze Schicht bezieht, bevor du Zahlen vergleichst.
- Zu wenige Zyklen. Drei Zyklen reichen für eine Demo. Für eine echte Vorgabe brauchst du mehr Zyklen und einen Blick auf die Streuung. Eine große Standardabweichung heißt, dass Methode oder Elemente noch nicht stabil sind.
- Unvollständige Zyklen messen. Zähle nur Zyklen, in denen jedes Element gemessen wurde, sonst fällt die Zykluszeit zu niedrig aus.

## Zeitstudie-App mit Standardzeit: Zeitstudie Stoppuhr

Zeitstudie Stoppuhr wendet dieselbe Formel auf dem Ergebnisbildschirm an. Du legst die Arbeitselemente einmal an, tippst auf den großen Rundenknopf, sobald ein Element endet, und stellst pro Beobachtung einen Leistungsgrad ein. Trage den Zuschlag im Studien-Setup ein, dann zeigt die App die normale Zykluszeit und die Standardzeit pro Zyklus.

Mittelwert, Minimum, Maximum und Standardabweichung pro Element sind in der App enthalten. Leistungsgrad (50 bis 200 %), Zuschlag und Standardzeit gehören zu Zeitstudie Pro, einem einmaligen Kauf über Google Play. Deine Daten bleiben auf dem Gerät, und der CSV-Export bringt die Zahlen in eine Tabellenkalkulation.
