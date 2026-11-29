# Zeitblock verschieben: Rechner für das 15-Minuten-Raster

> Gib Start, Länge und Ziehstrecke eines Blocks ein und sieh, wo er im Tagesplaner nach dem Einrasten auf 15 Minuten landet.

- Web: https://apps.schimpf.es/time-blocking/de/drag-and-drop-planner-snap-calculator/
- App: Tagesplaner Zeitblöcke, https://apps.schimpf.es/time-blocking/de/index.md
## So wird die Antwort berechnet

Der Tagesplaner rastet jedes Ziehen in 15-Minuten-Schritten ein. Die Zeit wird in Minuten seit Mitternacht gezählt, und ein Tag hat 1.440 Minuten.

**Block verschieben.** Der neue Start ist der alte Start plus die Ziehstrecke, gerundet auf das nächste Vielfache von 15. Halbe Schritte werden aufgerundet. Danach wird der Start auf 0 bis 1.440 minus Blocklänge begrenzt, damit der Block den Tag nicht verlässt. Die Länge bleibt gleich.

**Untere Kante ziehen.** Das neue Ende ist das alte Ende plus die Ziehstrecke, gerundet auf das nächste Vielfache von 15. Der Start bleibt. Die neue Länge ist das Ende minus der Start. Sie liegt mindestens bei 15 Minuten und höchstens bei den Minuten bis Mitternacht.

## Rechenbeispiel

Ein Block läuft von 13:00 bis 14:30 Uhr (90 Minuten). Du hältst ihn gedrückt und ziehst ihn 37 Minuten nach hinten.

| Schritt | Minuten seit Mitternacht | Uhrzeit |
|---|---|---|
| Alter Start | 780 | 13:00 |
| Start plus Ziehstrecke | 817 | 13:37 |
| 817 / 15 | 54,47 Schritte | |
| Gerundet auf 54 Schritte | 810 | 13:30 |

Der Block landet bei 13:30 bis 15:00 Uhr. Ein Zug um 37 Minuten verschob ihn um 30 Minuten, weil 54,47 auf 54 abgerundet wird. Bei 38 Minuten sind es 54,53 Schritte, aufgerundet 55, und der Block landet um 13:45 Uhr.

Stelle die Geste auf "Untere Kante ziehen" und lass die Zahlen gleich. Das alte Ende ist 14:30 Uhr, plus 37 Minuten sind 15:07 Uhr, gerundet 15:00 Uhr. Der Block dauert jetzt 2 Std. und endet um 15:00 Uhr.

## Wo ein Tipp einen neuen Block anlegt

Ein Tipp auf eine freie Stelle folgt einer eigenen Regel. Der Start rundet auf die halbe Stunde ab, und der Block dauert 1 Stunde. Ein Tipp um 14:40 Uhr legt einen Block von 14:30 bis 15:30 Uhr an. Der Rechner deckt Tipps nicht ab.

## Was der Rechner nicht kann

- Andere Blöcke. In der App stehen überlappende Blöcke nebeneinander, und nichts hindert dich daran, einen Block auf einen anderen zu legen.
- Die Wochenansicht. Auf einem Tablet oder aufgeklappten Foldable ziehst du einen Block auch auf einen anderen Tag.
- Das Gefühl beim Ziehen. Die App rundet, während der Finger sich bewegt, und der Block springt auf der 24-Stunden-Zeitleiste von Schritt zu Schritt.
- Wiederkehrende Blöcke. Beim Verschieben eines Termins fragt die App, ob die Änderung für diesen Termin oder für alle gilt.

An interactive calculator is on the web page: https://apps.schimpf.es/time-blocking/de/drag-and-drop-planner-snap-calculator/
