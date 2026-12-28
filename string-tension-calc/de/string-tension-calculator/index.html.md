# String Tension Rechner für Gitarre und Bass

> String Tension aus Mensur, Saitenstärke und Stimmung berechnen, mit Formel und Beispielen für Drop D in kg.

- Web: https://werkalio.com/string-tension-calc/de/string-tension-calculator/
- App: String Calc: Saitenzug Rechner, https://werkalio.com/string-tension-calc/de/index.md
Die String Tension, also die Saitenspannung, hängt von drei Dingen ab, die du ändern kannst: der Mensur deines Instruments, der Saitenstärke und dem gestimmten Ton. Der Rechner unten zeigt den Zug jeder Saite und die Summe des Satzes. Er startet mit einem Gitarrensatz .010 bis .046 in E-Standard auf 648 mm (25,5 Zoll).

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/de/string-tension-calculator/

Jede Saite ist als locker, ausgewogen oder straff markiert. Locker heißt mehr als 10 % unter dem durchschnittlichen Zug deines Satzes, straff mehr als 10 % darüber. Das ist eine Faustregel zum Vergleich der Saiten innerhalb eines Satzes, kein Industriestandard.

## Die Formel für den Saitenzug

D'Addario veröffentlicht diese Formel im „String Tension Guide“:

**T = UW × (2 × L × F)² / 386,4**

- T ist der Zug in Pfund (lb).
- UW ist das Gewicht der Saite in Pfund je Zoll.
- L ist die Mensur in Zoll, vom Sattel bis zum Steg.
- F ist die Frequenz des Tons in Hertz.
- 386,4 ist die Erdbeschleunigung in Zoll pro Sekunde zum Quadrat.

Der Rechner nimmt die Tonfrequenzen aus der gleichstufigen Stimmung mit A4 = 440 Hz (Kammerton nach ISO 16). Bei einer blanken Saite berechnet er das Gewicht aus dem Durchmesser und einer Stahldichte von 0,2836 lb je Kubikzoll. Bei einer umwickelten Saite nutzt er eine geschätzte Tabelle für Nickelwicklung, die unser eigenes Modell ist und nicht von einem Saitenhersteller stammt.

Für Kilogramm multiplizierst du die Pfund mit 0,4536.

## Saitenzug bei Gitarre mit einem 10-46-Satz

Das sind die Ergebnisse für E-Standard auf 648 mm (25,5 Zoll).

| Saite | Stärke | Art | Zug (kg) | Zug (lb) |
|---|---|---|---|---|
| E4 | .010 | blank | 7,4 | 16,3 |
| B3 (H) | .013 | blank | 7,0 | 15,5 |
| G3 | .017 | blank | 7,6 | 16,6 |
| D3 | .026 | umwickelt | 8,3 | 18,3 |
| A2 | .036 | umwickelt | 8,7 | 19,1 |
| E2 | .046 | umwickelt | 7,7 | 16,9 |
| Summe | | | 46,6 | 102,7 |

## Saitenstärke für Drop Tuning

In Drop D geht die tiefste Saite einen Ganzton nach unten, von E2 auf D2. Ein Ganzton senkt den Zug einer Saite um etwa 21 %, wenn Stärke und Mensur gleich bleiben. Die .046er fällt von 7,7 kg auf 6,1 kg.

| Tiefste Saite in Drop D | Zug (kg) | Zug (lb) |
|---|---|---|
| .046 | 6,1 | 13,4 |
| .048 | 6,6 | 14,5 |
| .050 | 7,1 | 15,7 |
| .052 | 7,6 | 16,9 |

Eine .052er in Drop D hat etwa denselben Zug wie die .046er in Standardstimmung.

Die ganze Gitarre tiefer zu stimmen wirkt genauso. Der 10-46-Satz hat in E-Standard 46,6 kg, einen Halbton tiefer 41,5 kg und einen Ganzton tiefer 37,0 kg. Ein Satz .011, .014, .018 blank, .028, .038, .049 kommt einen Halbton tiefer auf 47,5 kg, nahe an dem, was der 10-46-Satz in Standard hatte.

## Mensur

Der Zug wächst mit dem Quadrat der Mensur. Wechselt der 10-46-Satz von 648 mm auf 629 mm (25,5 auf 24,75 Zoll), sinkt die Summe von 46,6 kg auf etwa 43,9 kg. Für Bariton-Stimmungen und Gitarren mit erweitertem Tonumfang gibt eine längere Mensur mehr Zug bei gleicher Stärke.

Ein Kapodaster ändert den Zug nicht, den du für die leere Saite berechnest. Er ändert, welcher Ton erklingt.

## Saitenzug beim Bass

Ein Basssatz 45 bis 105 in Standardstimmung auf 864 mm (34 Zoll) ergibt diese Schätzungen.

| Saite | Stärke | Zug (kg) | Zug (lb) |
|---|---|---|---|
| G2 | .045 | 18,6 | 40,9 |
| D2 | .065 | 20,3 | 44,8 |
| A1 | .085 | 18,2 | 40,0 |
| E1 | .105 | 14,4 | 31,8 |
| Summe | | 71,4 | 157,5 |

Wird die E-Saite auf D gestimmt, sinkt sie von 14,4 kg auf 11,4 kg. Auf einem Fünfsaiter hat eine .130er H-Saite auf 864 mm 11,2 kg und auf 889 mm (35 Zoll) 11,8 kg.

## Wie genau die Zahlen sind

Behandle die Ergebnisse als Schätzungen. Hersteller verwenden verschiedene Kerne, Wicklungen und Legierungen, deshalb können zwei .046er Saiten unterschiedlich schwer sein. Die Tabelle für umwickelte Saiten gilt für Nickelwicklung und beschreibt weder Phosphorbronze noch Flatwounds oder Nylon. Veröffentlicht dein Hersteller das Gewicht pro Länge, setze es in die Formel oben ein.

## Deine Sätze auf dem Handy

Die Android-App String Calc rechnet genauso ohne Internet, mit Vorlagen für Gitarre mit 6, 7 und 8 Saiten und Bass mit 4, 5 und 6 Saiten. Du kannst bis zu 3 Sätze mit Namen speichern, einen Satz als Text teilen und einen gespeicherten Satz in einem Widget auf dem Startbildschirm zeigen. Pro als Einmalkauf bringt beliebig viele Sätze, den Vergleich zweier Sätze Saite für Saite und Multiscale (Fanned Frets) mit eigenen Mensuren.
