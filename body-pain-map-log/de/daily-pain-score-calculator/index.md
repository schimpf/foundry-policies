# Tageswert-Rechner für dein Schmerztagebuch

> So macht ein Schmerztagebuch aus mehreren Körperkarten-Bewertungen einen Tageswert: 0,6 mal die höchste plus 0,4 mal die durchschnittliche Stärke.

- Web: https://apps.schimpf.es/body-pain-map-log/de/daily-pain-score-calculator/
- App: Schmerzkarte: Schmerztagebuch, https://apps.schimpf.es/body-pain-map-log/de/index.md
Ein Schmerzprotokoll bei chronischen Schmerzen hat oft mehrere Bewertungen pro Tag: einen steifen Hals am Morgen, ein schmerzendes Knie am Mittag, einen schlimmeren Rücken am Abend. Um Wochen darzustellen oder dem Arzt zu zeigen, welche Tage schlecht waren, brauchst du eine Zahl pro Tag. Diese Seite erklärt die Formel von Body Pain Map Log und lässt dich sie ausprobieren.

## Die Formel

Der Tageswert nutzt jede Bereichsbewertung, die du an dem Tag eingetragen hast, über alle Einträge hinweg:

Tageswert = gerundet(0,6 × höchste Stärke + 0,4 × durchschnittliche Stärke)

- Höchste Stärke: die größte einzelne Bereichsbewertung des Tages.
- Durchschnittliche Stärke: der Mittelwert aller Bereichsbewertungen des Tages. Jede Bereichsbewertung zählt, ein Bereich, der in zwei Einträgen bewertet wurde, zählt also zweimal.
- Auf die nächste ganze Zahl runden, bei ,5 wird aufgerundet.
- Das Ergebnis liegt zwischen 0 und 10.

Die höchste Stärke hat mehr Gewicht, weil dein schlimmster Moment prägt, wie sich der Tag angefühlt hat. Der Durchschnitt verhindert, dass eine einzelne Spitze verdeckt, dass viele Bereiche wehtun.

## Rechenbeispiel

Du trägst an einem Tag zwei Einträge ein.

| Eintrag | Bereich | Stärke |
|---|---|---|
| Morgens | Unterer Rücken | 6 |
| Morgens | Rechtes Knie | 4 |
| Abends | Unterer Rücken | 7 |
| Abends | Hals | 3 |

1. Alle Bewertungen: 6, 4, 7, 3.
2. Höchste Stärke: 7.
3. Durchschnitt: (6 + 4 + 7 + 3) ÷ 4 = 5.
4. 0,6 × 7 = 4,2 und 0,4 × 5 = 2,0.
5. 4,2 + 2,0 = 6,2, das ergibt gerundet 6.

Ein zweites Beispiel mit Rundung: Bewertungen 8 und 2. Höchste Stärke 8, Durchschnitt 5. 0,6 × 8 = 4,8 und 0,4 × 5 = 2,0. Die Summe ist 6,8, das ergibt gerundet 7.

Ein Tag mit nur einem bewerteten Bereich ergibt genau diese Bewertung. Eine einzelne 5 ergibt 0,6 × 5 + 0,4 × 5 = 5.

## Ausprobieren

An interactive calculator is on the web page: https://apps.schimpf.es/body-pain-map-log/de/daily-pain-score-calculator/

## Was der Wert bedeutet

Die App benennt einen Tag mit denselben Spannen wie eine einzelne Bewertung: 0 ist kein Schmerz, 1 bis 3 leicht, 4 bis 6 mittel, 7 bis 8 stark und 9 bis 10 sehr stark. Das sind die Bezeichnungen der App und keine klinische Einstufung. Die numerische Rating-Skala von 0 bis 10 selbst ist beschrieben in Hawker GA et al., „Measures of adult pain“, Arthritis Care & Research, 2011, Band 63, Supplement 11, Seiten S240 bis S252.

## Wenn die Zahl nicht passt

Eine Formel kann nicht wissen, dass eine schlimme Stunde den Tag ruiniert hat oder dass eine hohe Bewertung nur kurz galt. In der App kannst du den Wert des Tages selbst setzen. Ein Tag mit gesetztem Wert ist als manuell markiert, und das Diagramm nutzt deine Zahl statt der berechneten.

## Wohin der Wert fließt

In der App speist der Tageswert das Diagramm für die letzten 7, 30 oder 90 Tage, das Widget auf dem Startbildschirm und den PDF- oder CSV-Bericht für deinen Arzt. Die Bereiche hinter jedem Wert stehen in der Heatmap und in den Einträgen des Berichts. Wie die 36 Bereiche und vier Schmerzarten funktionieren, steht in der [Körperkarte für Schmerzen](../body-pain-map-chart/).

## In Body Pain Map Log nutzen

Die App rechnet das bei jedem Speichern eines Eintrags für dich. Sie dient als Schmerztagebuch bei Fibromyalgie, Lupus oder MS, und die Daten bleiben auf deinem Handy.
