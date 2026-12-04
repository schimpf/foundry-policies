# Schmerzkarte Heatmap: Häufigste Schmerzorte berechnen

> Gib ein, wie oft du jeden Bereich im Schmerztagebuch eingetragen hast, und sieh die Heatmap-Stufe von 1 bis 4 wie in der Körperkarte der App.

- Web: https://apps.schimpf.es/body-pain-map-log/de/body-pain-heatmap-calculator/
- App: Schmerzkarte: Schmerztagebuch, https://apps.schimpf.es/body-pain-map-log/de/index.md
Eine Schmerzkarte zeigt, wo es an einem Tag wehtut. Über Wochen willst du wissen, welche Bereiche immer wiederkommen. Eine Heatmap beantwortet das durch Zählen. Gib pro Zeile einen Bereich und eine Anzahl ein. Der Rechner sortiert die Bereiche und gibt jedem eine Stufe von 1 bis 4.

## So ergeben sich die Stufen

Body Pain Map Log zählt die Einträge, in denen ein Bereich vorkommt, und ignoriert die Stärke:

- Die Anzahl eines Bereichs ist die Zahl der Einträge, die ihn nennen. Zwei Bewertungen desselben Bereichs in einem Eintrag zählen einmal.
- Der Bereich mit der höchsten Anzahl ist die Spitze.
- Stufe = Anzahl × 4 ÷ höchste Anzahl, aufgerundet, nie unter 1 und nie über 4.
- Stufe 4 ist die häufigste Gruppe, Stufe 1 die seltenste.
- Die Bereiche sind nach Anzahl sortiert, der häufigste zuerst. Bei gleicher Anzahl gilt die alphabetische Reihenfolge.

## Rechenbeispiel

Fünf Bereiche über einen Monat, höchste Anzahl 12:

| Bereich | Einträge | Rechnung | Stufe |
|---|---|---|---|
| Unterer Rücken | 12 | 12 × 4 ÷ 12 = 4,0 | 4 |
| Hals | 9 | 9 × 4 ÷ 12 = 3,0 | 3 |
| Rechtes Knie | 5 | 5 × 4 ÷ 12 = 1,67 | 2 |
| Linke Hand | 2 | 2 × 4 ÷ 12 = 0,67 | 1 |
| Kopf | 1 | 1 × 4 ÷ 12 = 0,33 | 1 |

Durch das Aufrunden bekommt jeder Bereich, den du mindestens einmal eingetragen hast, die Stufe 1.

## Was der Rechner weglässt

- Er ignoriert die Schmerzstärke. Ein Bereich, der 10-mal mit Stärke 2 eingetragen wurde, bekommt dieselbe Stufe wie einer mit 10 Einträgen bei Stärke 8.
- Er zeigt keinen Körper. In der App werden die Stufen auf der Körperkarte mit 36 Bereichen vorne und hinten eingezeichnet.
- Er wählt keinen Zeitraum für dich. Die Anzahl hängt von den Tagen ab, die du einbeziehst.
- Er gibt keinen medizinischen Rat. Eine Heatmap zeigt, was du notiert hast, und sagt nichts über die Ursache.

## In Body Pain Map Log nutzen

Die App erstellt die Heatmap aus deinen gespeicherten Einträgen. Sie dient als Fibromyalgie Tagebuch, als Lupus Tagebuch und als Schmerztagebuch bei Multipler Sklerose. Die Heatmap steht im PDF- oder CSV-Bericht für deinen Arzt, und die Daten bleiben auf deinem Handy.

An interactive calculator is on the web page: https://apps.schimpf.es/body-pain-map-log/de/body-pain-heatmap-calculator/
