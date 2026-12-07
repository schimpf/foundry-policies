# FSRS Spaced Repetition erklärt, mit Rechenbeispiel

> So plant FSRS die Wiederholungen: Abruf-Formel, Intervalle für Nochmal, Schwer, Gut und Leicht und ein Rechenbeispiel zum Nachrechnen.

- Web: https://apps.schimpf.es/memory-palace-builder/de/fsrs-spaced-repetition-explained/
- App: Gedächtnispalast: Loci Methode, https://apps.schimpf.es/memory-palace-builder/de/index.md
FSRS ist ein Spaced-Repetition-Algorithmus. Er schätzt, wie wahrscheinlich du dich an eine Karte erinnerst, und plant die nächste Wiederholung für den Zeitpunkt, an dem diese Wahrscheinlichkeit auf ein Ziel fällt. Das Projekt open-spaced-repetition entwickelt ihn. Das Modell beschreiben Ye, Su und Cao in "A Stochastic Shortest Path Algorithm for Optimizing Spaced Repetition Scheduling" (KDD 2022), und die hier verwendete Version FSRS-5 ist auf der Wiki-Seite "The Algorithm" des Projekts dokumentiert.

Memory Palace Builder nutzt FSRS-5 mit den Standardgewichten, 90 % Ziel und einer Karte pro Station. Diese Seite zeigt die Zahlen, mit denen die App rechnet.

## Die drei Werte, die FSRS verfolgt

| Wert | Bedeutung | Bereich |
|---|---|---|
| Stabilität (S) | Tage, bis die Abrufwahrscheinlichkeit auf 90 % sinkt | mindestens 0,01 |
| Schwierigkeit (D) | Wie schwer die Station für dich ist | 1 bis 10 |
| Abrufwahrscheinlichkeit (R) | Chance, dass du dich jetzt erinnerst | 0 bis 1 |

## Die Vergessenskurve

Die Abrufwahrscheinlichkeit nach t Tagen bei der Stabilität S ist:

R(t, S) = (1 + 19/81 × t / S) ^ -0,5

Ist t gleich S, ist R gleich 0,9. So ist die Stabilität definiert: S ist die Zahl der Tage, in denen R von 100 % auf 90 % sinkt.

Das nächste Intervall ist die Zahl der Tage, nach denen R die Ziel-Behaltensrate erreicht. Bei einem Ziel von 0,9 ist das Intervall gleich S, auf ganze Tage gerundet, mit mindestens 1 Tag und höchstens 36.500.

## Erste Bewertung einer neuen Station

Bei der ersten Bewertung setzt die App die Stabilität nach dem Knopf. Die ersten vier Gewichte liefern die Startwerte.

| Knopf | Start-Stabilität | Nächste Wiederholung |
|---|---|---|
| Nochmal | 0,40 Tage | 10 Minuten, im selben Durchgang |
| Schwer | 1,18 Tage | 1 Tag |
| Gut | 3,17 Tage | 3 Tage |
| Leicht | 15,69 Tage | 16 Tage |

Nochmal legt die Station nach festen 10 Minuten zurück und ignoriert die 0,40 Tage als Intervall. Schwer, Gut und Leicht ergeben immer drei verschiedene Tageszahlen in dieser Reihenfolge, damit jeder Knopf ein eigenes Intervall zeigt.

Die Start-Schwierigkeit ist D0 = 7,1949 − e^(0,5345 × (Bewertung − 1)) + 1, mit der Bewertung von 1 (Nochmal) bis 4 (Leicht). Gut ergibt D = 5,28.

## Rechenbeispiel: eine Station, zweimal mit Gut bewertet

Du legst "Hirnnerv III: Okulomotorius" an die Garderobenhaken und bewertest sie an Tag 0 mit Gut.

1. **Tag 0, Gut.** S = 3,173, D = 5,28. Nächste Wiederholung in 3 Tagen.
2. **Tag 3, du erinnerst dich.** Die vergangene Zeit beträgt 3 Tage, also R = (1 + 19/81 × 3 / 3,173) ^ -0,5 = 0,905.
3. **Wieder Gut.** Die Formel für den Abruf lautet:

   S' = S × (1 + e^1,54575 × (11 − D) × S^-0,1192 × (e^(1,01925 × (1 − R)) − 1))

   Mit S = 3,173, D = 5,28 und R = 0,905 ergibt der innere Teil etwa 2,38, also S' = 3,173 × 3,38 = 10,7.
4. **Nächste Wiederholung in 11 Tagen.**

Das Intervall wuchs von 3 auf 11 Tage, um den Faktor 3,4. Mit Schwer an Tag 3 wären es 5 Tage, mit Leicht 26 Tage.

Eine Wiederholung vor Ablauf des Intervalls hat ein höheres R und bringt weniger Gewinn. Eine späte Wiederholung, bei der du dich noch erinnerst, hat ein niedrigeres R und bringt mehr.

## Was nach Nochmal passiert

Vergisst du eine Station, die schon in der Wiederholung war, sinkt die Stabilität. Der neue Wert ist das kleinere von zwei Ergebnissen: einer Langzeitformel aus D, S und R und S geteilt durch e^(0,51655 × 0,6621), das ist etwa S geteilt durch 1,41. Die Station zählt außerdem einen Fehler. Wiederholst du eine Station weniger als einen Tag nach ihrer letzten Wiederholung, nutzt die App statt der Abruf-Formel eine Kurzzeit-Formel für die Stabilität.

## Was die App mit dem Ergebnis macht

- Jede Station hat ihren eigenen Fälligkeitstermin. Die tägliche Erinnerung kommt zur gewählten Uhrzeit und nur, wenn Stationen fällig sind.
- Eine Station gilt als gemeistert, sobald ihre Stabilität 21 Tage erreicht. Die Karte zum Teilen kann zeigen, wie viele Stationen du gemeistert hast.
- Beim Üben stehen fällige Stationen vorn, in der Reihenfolge der Route. Ist nichts fällig, gehst du die ganze Route ab.
- Eine Serie zählt Tage in Folge mit mindestens einer Wiederholung. Sie bleibt bis zum Ende des Tages nach deiner letzten Wiederholung bestehen.

## Warum pro Station

Stationen in einem Gedächtnispalast sind unterschiedlich schwer. Die erste Station ist leicht, weil du sie zuerst siehst, und eine Station mit blassem Bild ist schwer. Würde der ganze Palast als eine Karte geplant, müsstest du die leichten Stationen so oft wiederholen wie die schweren. Deshalb führt die App für jede Markierung eine eigene FSRS-Karte.

Wie du die Stationen baust, steht in [Gedächtnispalast aus Fotos erstellen](../memory-palace-from-photos/).
