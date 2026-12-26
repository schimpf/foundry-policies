# Subnautica Basis-Strom-Rechner

> Subnautica Basis Strom berechnen mit Solar, Thermalkraftwerk, Bioreaktor und Atomreaktor gegen den Verbrauch, auch für Below Zero.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/de/subnautica-base-power-calculator/
- App: Deep Dive Calc: Tauchplaner, https://werkalio.com/deep-sea-survival-calc-subnautica/de/index.md
Eine Basis hat genug Strom, wenn ihre Quellen pro Sekunde mindestens so viel Energie erzeugen, wie ihre Geräte verbrauchen. Gib ein, was du gebaut hast, und der Rechner zeigt den Überschuss oder das Defizit, während alle eingetragenen Geräte gleichzeitig laufen.

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/de/subnautica-base-power-calculator/

Die Zahlen auf dieser Seite sind die Tabellen, die in Deep Dive Calc eingebaut sind (Datenversion 1). Sie stammen aus Tests der Community und können sich mit Spiel-Updates ändern. Dies ist ein inoffizielles Fan-Tool. Es steht in keiner Verbindung zu Unknown Worlds Entertainment oder KRAFTON und wird von ihnen nicht unterstützt.

## Erzeugte Energie pro Quelle

| Quelle | Leistung pro Stück, Energie pro Sekunde | Abhängig von |
|---|---|---|
| Solarpanel | bis 0,25 | Tiefe und Tageslicht |
| Thermalkraftwerk | bis 1,65 | Wassertemperatur |
| Bioreaktor | 0,84 | fest |
| Atomreaktor | 4,16 | fest |

Die Werte für Bioreaktor und Atomreaktor gelten, solange der Reaktor läuft. Der Rechner berechnet nicht, wie lange sein Brennstoff oder ein Brennstab reicht.

### Solarpanels nach Tiefe

Die Leistung eines Solarpanels sinkt gleichmäßig von 0,25 an der Oberfläche auf null in einer maximalen Tiefe. Diese Tiefe ist 250 m im ersten Spiel und 200 m in Below Zero.

`Leistung = 0,25 × (maximale Tiefe − Tiefe) ÷ maximale Tiefe × Tageslichtanteil`

| Tiefe | Erstes Spiel | Below Zero |
|---|---|---|
| 0 m | 0,25 | 0,25 |
| 50 m | 0,20 | 0,19 |
| 100 m | 0,15 | 0,13 |
| 150 m | 0,10 | 0,06 |
| 200 m | 0,05 | 0,00 |
| 250 m | 0,00 | 0,00 |

Die Tabelle gilt für volles Tageslicht. Bei 50 % Tageslicht halbierst du den Wert.

### Thermalkraftwerke nach Temperatur

Ein Thermalkraftwerk erzeugt bei 25 °C oder weniger nichts und erreicht bei 100 °C seine vollen 1,65. Dazwischen steigt die Leistung gleichmäßig.

`Leistung = 1,65 × (Temperatur − 25) ÷ 75`

| Wassertemperatur | Leistung |
|---|---|
| 30 °C | 0,11 |
| 40 °C | 0,33 |
| 50 °C | 0,55 |
| 70 °C | 0,99 |
| 100 °C | 1,65 |

## Verbrauch der Geräte in der Basis

| Gerät | Verbrauch, Energie pro Sekunde |
|---|---|
| Energiezellen-Ladegerät | 1,25 |
| Wasserfilter | 0,85 |
| Batterieladegerät | 0,75 |
| Scannerraum (beim Scannen) | 0,50 |
| Mondbecken (lädt ein Fahrzeug) | 0,25 |
| Scheinwerfer | 0,05 |
| Flutlicht | 0,05 |

Von jedem Gerät eines ergibt zusammen 3,70 pro Sekunde. Ein einziger Atomreaktor (4,16) deckt das und lässt 0,46 übrig.

## Rechenbeispiel

Du hast im ersten Spiel eine Basis in 100 m Tiefe mit einem Wasserfilter, einem scannenden Scannerraum und einem Energiezellen-Ladegerät. Sie verbrauchen 0,85 + 0,50 + 1,25 = 2,60 pro Sekunde.

1. Vier Solarpanels in 100 m bei vollem Tageslicht erzeugen 4 × 0,15 = 0,60.
2. Zwei Bioreaktoren erzeugen 2 × 0,84 = 1,68.
3. Zusammen sind das 2,28, ein Defizit von 0,32 pro Sekunde.
4. Ein Thermalkraftwerk in 50 °C warmem Wasser bringt 0,55 dazu. Die Basis erzeugt jetzt 2,83, ein Überschuss von 0,23.

Dieselbe Basis erzeugt in Below Zero weniger mit ihren Panels (zusammen 0,50). Ohne das Thermalkraftwerk fehlen 0,42, mit ihm bleibt ein Überschuss von 0,13.

## Wie viele Solarpanels für einen Wasserfilter

Der Wasserfilter verbraucht 0,85 pro Sekunde. Bei vollem Tageslicht brauchst du an der Oberfläche in beiden Spielen 4 Panels. In 100 m brauchst du 6 im ersten Spiel und 7 in Below Zero. Nachts liefern Solarpanels nichts. Plane also den Tageslichtanteil ein oder ergänze eine Quelle, die ohne Sonne auskommt.

## Deine Basen auf dem Handy

Deep Dive Calc ist eine Android-App mit derselben Rechnung. Du kannst für jedes Spiel mehrere Basen mit Namen speichern, eigene Quellen und Geräte mit deinen Werten ergänzen und den Überschuss oder das Defizit einer Basis als Widget auf den Startbildschirm legen. Die Rechner funktionieren ohne Internetverbindung, und die App ist auf Englisch.

Vor einem langen Ausflug weg von der Basis kannst du auch [deinen Sauerstoff mit dem Sauerstoff-Rechner prüfen](../subnautica-oxygen-calculator/).
