# Ruhepuls Verlauf berechnen für deinen Pulsbericht

> Ruhepuls Verlauf berechnen: Vergleiche die ersten und die letzten 7 Tage deines Berichts und sieh die Veränderung in bpm, so wie die App rechnet.

- Web: https://apps.schimpf.es/health-connect-pdf-reports/de/resting-heart-rate-trend-calculator/
- App: BP: Blutdruck PDF Bericht, https://apps.schimpf.es/health-connect-pdf-reports/de/index.md
## So wird der Verlauf berechnet

Der Rechner vergleicht zwei kurze Fenster eines Berichts: die ersten 7 Tage und die letzten 7 Tage. Jedes Fenster bekommt eine Zahl, den Durchschnitt der täglichen Ruhepulswerte darin, auf ganze bpm gerundet. Der Verlauf ist der letzte Durchschnitt minus der erste Durchschnitt.

- Eine negative Veränderung heißt, dass der Ruhepuls am Ende niedriger war.
- Eine positive Veränderung heißt, dass er am Ende höher war.
- Tage ohne Ruhepulswert werden aus dem Durchschnitt weggelassen und zählen nicht als null.

Die Fenster dürfen sich nicht überlappen. Für einen Verlauf braucht ein Bericht mindestens 14 Tage, ein Bericht über 7 Tage zeigt also keinen.

## Rechenbeispiel

Ein Bericht über 30 Tage. In den ersten 7 Tagen liegt der Ruhepuls bei 64, 63, 65, 62, 64, 63 und 66 bpm. In den letzten 7 Tagen sind es 61, 62, 60, 63, 61, 62 und 60 bpm.

| Fenster | Summe | Tage | Durchschnitt | Gerundet |
|---|---|---|---|---|
| Erste 7 Tage | 447 | 7 | 63,86 | 64 bpm |
| Letzte 7 Tage | 429 | 7 | 61,29 | 61 bpm |

Veränderung: 61 minus 64 ergibt -3 bpm. Das Runden passiert vor der Subtraktion, deshalb ist das Ergebnis immer eine ganze Zahl.

## Was der Rechner nicht abdeckt

Du tippst die Tageswerte von Hand ein. Die App Health Connect PDF Reports liest sie aus Health Connect, nimmt den Ruhepuls für jeden Tag und führt doppelte Werte zusammen, wenn zwei Apps denselben Tag geschrieben haben. Außerdem zeigt sie:

- den täglichen niedrigsten, höchsten und durchschnittlichen Puls
- den Ruhepuls-Durchschnitt für den ganzen Zeitraum
- ein Diagramm des Ruhepuls Verlaufs im Pulsbericht
- Blutdruck und Schlaf im selben PDF, wenn du sie auswählst

Die App zeigt nur aufgezeichnete Werte. Sie stellt keine Diagnose und gibt keinen Rat. Eine Veränderung von wenigen bpm kann von Krankheit, Kaffee, Training, Stress oder einer neuen Smartwatch kommen. Bring den Bericht zu deinem Arzt und lass ihn einordnen.

An interactive calculator is on the web page: https://apps.schimpf.es/health-connect-pdf-reports/de/resting-heart-rate-trend-calculator/
