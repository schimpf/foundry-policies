# Sauerteig Hydration Rechner: Wasser für Ziel-Hydration

> Sauerteig Hydration Rechner, der das Wasser in Gramm für eine Ziel-Hydration (echt oder Formel) liefert, mit dem Anstellgut eingerechnet.

- Web: https://apps.schimpf.es/sourdough-hydration-journal/de/water-for-target-sourdough-hydration-calculator/
- App: Sauerteig Rechner & Journal, https://apps.schimpf.es/sourdough-hydration-journal/de/index.md
## So wird gerechnet

Du wählst ein Ziel, und der Rechner löst nach dem Rezeptwasser auf. Es gibt zwei Ziele.

- Formel-Hydration ist Rezeptwasser durch Rezeptmehl. Das Anstellgut bleibt draußen. Wasser = Mehl x Ziel / 100.
- Echte Hydration ist das gesamte Wasser durch das gesamte Mehl, Anstellgut eingeschlossen. Mehl und Wasser im Anstellgut zählen auf beiden Seiten.

Für die echte Hydration:

1. Mehl im Anstellgut = Gewicht des Anstellguts / (1 + Hydration des Anstellguts / 100).
2. Wasser im Anstellgut = Gewicht des Anstellguts - Mehl im Anstellgut.
3. Gesamtmehl = Rezeptmehl + Mehl im Anstellgut.
4. Gesamtwasser = Gesamtmehl x Ziel / 100.
5. Rezeptwasser = Gesamtwasser - Wasser im Anstellgut.

Das Ergebnis ist auf 1 g gerundet.

## Rechenbeispiel

Du nimmst 500 g Mehl und 100 g Anstellgut mit 100 % Hydration. Das Ziel sind 75 % echte Hydration.

| Schritt | Ergebnis |
|---|---|
| Mehl im Anstellgut | 100 / 2 = 50 g |
| Wasser im Anstellgut | 100 - 50 = 50 g |
| Gesamtmehl | 500 + 50 = 550 g |
| Gesamtwasser | 550 x 0,75 = 412,5 g |
| Rezeptwasser | 412,5 - 50 = 362,5 g |

Das Rezept braucht etwa 363 g Wasser. Die Formel-Hydration ist 362,5 / 500 = 72,5 %. Ein Rezept, das 75 % ohne das Anstellgut meint, würde 375 g verlangen.

## Wenn das Ziel zu niedrig ist

Ein Anstellgut enthält schon Wasser. Ist das Anstellgut allein feuchter als dein Ziel, läge das Rezeptwasser unter null. Der Rechner sagt das und zeigt die Hydration, die du ohne zugegebenes Wasser bekommst. Bei 100 g Anstellgut mit 100 % und 500 g Mehl liegt diese Untergrenze bei 50 / 550 = 9,1 % und damit weit unter jedem Brotteig. Das spielt also nur bei sehr festen Teigen oder sehr viel Anstellgut eine Rolle.

## Was der Rechner auslässt

Milch und andere Flüssigkeiten, die als Wasser zählen, fehlen in diesem Formular. Salz und Zutaten wie Saaten ändern das Ergebnis für Mehl und Wasser nicht.

Das Sauerteig-Journal rechnet dasselbe in seinem Rechner. Du gibst mehrere Mehle und Zutaten ein, markierst eine Zutat als Wasser, und liest Gesamtmehl, Gesamtwasser, echte Hydration und Formel-Hydration nebeneinander mit den Bäckerprozenten ab. Du kannst zwischen Gramm und Unzen wechseln und den Ansatz als Rezept speichern.

An interactive calculator is on the web page: https://apps.schimpf.es/sourdough-hydration-journal/de/water-for-target-sourdough-hydration-calculator/
