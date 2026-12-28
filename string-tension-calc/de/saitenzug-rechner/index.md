# Saitenzug Rechner für Gitarre und Bass

> Saitenspannung aus Mensur, Saitenstärke und Stimmung berechnen, mit Formel und Beispielen für Drop D, Halbton tiefer und Bass.

- Web: https://werkalio.com/string-tension-calc/de/saitenzug-rechner/
- App: String Calc: Saitenzug Rechner, https://werkalio.com/string-tension-calc/de/index.md
Der Saitenzug hängt von der Mensur, der Saitenstärke und dem gestimmten Ton ab. Der Rechner zeigt die Saitenspannung jeder Saite und die Summe des Satzes. Voreingestellt ist ein Gitarrensatz .010 bis .046 in E-Standard mit 648 mm (25,5 Zoll) Mensur.

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/de/saitenzug-rechner/

Jede Saite ist als locker, ausgewogen oder straff markiert. Locker heißt mehr als 10 % unter dem Durchschnitt deines Satzes, straff mehr als 10 % darüber. Das ist eine Faustregel zum Vergleich der Saiten eines Satzes, keine Norm.

## Formel für die Saitenzugkraft

D'Addario veröffentlicht in seinem „String Tension Guide“ diese Formel:

**T = UW × (2 × L × F)² / 386,4**

- T ist die Zugkraft in Pfund (lb).
- UW ist das Gewicht der Saite pro Länge in Pfund je Zoll.
- L ist die Mensur in Zoll, gemessen vom Sattel bis zum Steg.
- F ist die Frequenz des Tons in Hertz.
- 386,4 ist die Erdbeschleunigung in Zoll pro Sekunde zum Quadrat.

Die Tonfrequenzen folgen der gleichstufigen Stimmung mit A4 = 440 Hz (Kammerton nach ISO 16). Bei blanken Saiten ergibt sich das Gewicht aus dem Durchmesser und einer Stahldichte von 0,2836 lb je Kubikzoll. Für umwickelte Saiten nutzt der Rechner eine geschätzte Tabelle für Nickelwicklung. Sie ist ein eigenes Modell und stammt nicht von einem Saitenhersteller.

Für Kilogramm multiplizierst du die Pfund mit 0,4536. Gemeint ist Kilogramm-Kraft, 1 kg entspricht etwa 9,81 Newton.

## Saitenspannung eines 10-46-Satzes

E-Standard, Mensur 648 mm:

| Saite | Stärke | Art | Zug (kg) | Zug (lb) |
|---|---|---|---|---|
| E4 | .010 (0,25 mm) | blank | 7,4 | 16,3 |
| B3 | .013 (0,33 mm) | blank | 7,0 | 15,5 |
| G3 | .017 (0,43 mm) | blank | 7,6 | 16,6 |
| D3 | .026 (0,66 mm) | umwickelt | 8,3 | 18,3 |
| A2 | .036 (0,91 mm) | umwickelt | 8,7 | 19,1 |
| E2 | .046 (1,17 mm) | umwickelt | 7,7 | 16,9 |
| Summe | | | 46,6 | 102,7 |

Saitenstärken werden meist in Tausendstel Zoll angegeben. Eine „10er“ Saite hat .010 Zoll, also 0,254 mm Durchmesser. Rechner, Tabelle und App schreiben B für den Ton, der im Deutschen H heißt.

## Saitenstärke für Drop-Stimmungen

Bei Drop D geht die tiefe E-Saite einen Ganzton nach unten. Ein Ganzton senkt den Zug bei gleicher Saite und Mensur um etwa 21 %. Die .046er fällt von 7,7 kg auf 6,1 kg.

| Tiefste Saite in Drop D | Zug (kg) | Zug (lb) |
|---|---|---|
| .046 | 6,1 | 13,4 |
| .048 | 6,6 | 14,5 |
| .050 | 7,1 | 15,7 |
| .052 | 7,6 | 16,9 |

Eine .052er in Drop D hat also fast denselben Zug wie die .046er in Standardstimmung.

Stimmst du alle Saiten tiefer, sinkt der ganze Satz. Der 10-46-Satz hat in Standard 46,6 kg, einen Halbton tiefer 41,5 kg und einen Ganzton tiefer 37,0 kg. Ein Satz .011, .014, .018 blank, .028, .038, .049 kommt einen Halbton tiefer auf 47,5 kg und liegt damit nahe am 10-46-Satz in Standard.

## Einfluss der Mensur

Der Saitenzug wächst mit dem Quadrat der Mensur. Ziehst du den 10-46-Satz auf eine Gitarre mit 629 mm (24,75 Zoll) statt 648 mm, sinkt die Summe von 46,6 auf etwa 43,9 kg. Für Bariton-Stimmungen bringt eine längere Mensur mehr Zug bei gleicher Saitenstärke.

Ein Kapodaster ändert den so berechneten Zug der leeren Saite nicht, nur den klingenden Ton.

## Saitenzug beim Bass

Ein Satz 45 bis 105 in Standardstimmung auf 864 mm (34 Zoll):

| Saite | Stärke | Zug (kg) | Zug (lb) |
|---|---|---|---|
| G2 | .045 | 18,6 | 40,9 |
| D2 | .065 | 20,3 | 44,8 |
| A1 | .085 | 18,2 | 40,0 |
| E1 | .105 | 14,4 | 31,8 |
| Summe | | 71,4 | 157,5 |

Stimmst du die E-Saite auf D, sinkt ihr Zug von 14,4 auf 11,4 kg. Beim Fünfsaiter hat eine .130er B-Saite (deutsch H) auf 864 mm 11,2 kg und auf 889 mm (35 Zoll) 11,8 kg.

## Wie genau die Werte sind

Die Ergebnisse sind Schätzungen. Kern, Wicklung und Legierung unterscheiden sich je nach Hersteller, deshalb wiegen zwei .046er Saiten nicht unbedingt gleich viel. Die Tabelle für umwickelte Saiten gilt für Nickelwicklung, nicht für Phosphorbronze, Flatwounds oder Nylonsaiten. Nennt dein Hersteller das Gewicht pro Länge (Unit Weight), kannst du es in die Formel oben einsetzen.

## Sätze auf dem Handy speichern

Die Android-App String Calc rechnet genauso, auch ohne Internet, mit Vorlagen für Gitarre mit 6, 7 und 8 Saiten und Bass mit 4, 5 und 6 Saiten. Du kannst bis zu 3 Sätze mit Namen speichern, einen Satz als Text teilen und einen gespeicherten Satz als Widget auf den Startbildschirm legen. Pro als Einmalkauf bringt beliebig viele Sätze, den Vergleich zweier Sätze Saite für Saite und Multiscale (Fanned Frets).
