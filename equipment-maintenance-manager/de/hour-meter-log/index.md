# Betriebsstunden erfassen: Zählerstand und Fälligkeit

> Betriebsstunden dokumentieren, Zählerüberlauf oder Zählertausch richtig rechnen und den Termin der nächsten Wartung schätzen.

- Web: https://werkalio.com/equipment-maintenance-manager/de/hour-meter-log/
- App: Maschinenwartung: Wartungsbuch, https://werkalio.com/equipment-maintenance-manager/de/index.md
Ein Betriebsstundenbuch ist eine Liste von Zählerständen mit Datum für eine Maschine. Damit siehst du, wie viele Stunden bis zur nächsten Wartung bleiben und, aus der jüngsten Nutzung, an welchem Tag das etwa so weit ist.

## Was du bei jedem Zählerstand notierst

| Datum | Zähler zeigt | Gesamtstunden | Notiz |
|---|---|---|---|
| 3. März | 392 | 392 | |
| 17. März | 415 | 415 | |
| 2. April | 440 | 440 | Foto vom Zähler |

„Zähler zeigt“ ist die Zahl an der Maschine. „Gesamtstunden“ ist die fortlaufende Summe der Maschine, die nach einem Überlauf oder Zählertausch davon abweicht. Ein Foto vom Zähler klärt später Fragen zu einer vertippten Zahl.

Lies den Zähler immer zum gleichen Anlass ab, zum Beispiel bei jedem Tanken oder am Ende jeder Woche.

## Reststunden bis zur Wartung

Reststunden = Stunden bei der letzten Wartung + Wartungsintervall − aktuelle Gesamtstunden

Bei einer letzten Wartung bei 400 h, einem Intervall von 50 h und aktuell 440 h bleiben 400 + 50 − 440 = 10 Stunden. Bei null oder darunter ist die Wartung überfällig.

## Den Termin schätzen

Nimm zwei Zählerstände aus den letzten Wochen und rechne die durchschnittliche Nutzung pro Tag aus:

Durchschnitt pro Tag = (neuerer Gesamtstand − älterer Gesamtstand) ÷ Tage dazwischen

Tage bis fällig = Reststunden ÷ Durchschnitt pro Tag, aufgerundet

Von 392 h am 3. März bis 440 h am 2. April sind es 48 Stunden in 30 Tagen, also 1,6 Stunden pro Tag. Bei 10 Reststunden ergibt 10 ÷ 1,6 = 6,25, die Wartung ist also in etwa 7 Tagen fällig. Das sind Kalendertage, Wochenenden stecken schon im Durchschnitt. Mit der Saison verschiebt sich die Schätzung, deshalb solltest du nur aktuelle Zählerstände verwenden.

## Wenn der Zähler überläuft

Ein Zählwerk mit begrenzter Stellenzahl beginnt wieder bei null. Ein vierstelliger Zähler, der 9.985 zeigte und jetzt 12 zeigt, hat die 10.000 überschritten. Die Summe ist also 10.000 + 12 = 10.012 Stunden. Addiere die 10.000 auch zu jedem späteren Stand.

## Wenn der Zähler getauscht wird

Addiere den letzten Gesamtstand des alten Zählers zu jedem Stand des neuen. Blieb der alte bei 3.240 stehen und der neue zeigt 5, ist die Summe 3.245. Das setzt voraus, dass der neue Zähler bei null begonnen hat. Ist der Ersatz ein gebrauchter Zähler, notiere seinen Anfangsstand und zieh ihn ab, sonst wird die Summe zu hoch.

Ohne diese Notiz sieht eine niedrigere Zahl wie ein Tippfehler aus, und eine Wartung, die bei 3.250 h fällig ist, scheint Tausende Stunden entfernt.

## Das Betriebsstundenbuch in der App Maschinenwartung

In dieser Android-App scannst du das QR-Etikett der Maschine, tippst auf „Zählerstand“ und gibst die Zahl ein, auf Wunsch mit einem Foto vom Zähler als Nachweis. Ein Zählerwert, den du bei einer Wartung einträgst, wird ebenfalls als Zählerstand gespeichert.

Ist eine Zahl niedriger als die letzte, fragt die App „Übergelaufen“ oder „Getauscht“:

- Übergelaufen: Sie addiert die höchste Zahl, die du für diesen Zähler hinterlegt hast. Ist das Feld leer, nimmt sie die nächste Zehnerpotenz über dem letzten Stand (10.000 nach 9.985).
- Getauscht: Sie addiert den letzten Stand des alten Zählers, du gibst also die Zahlen des neuen so ein, wie er sie zeigt. Sie geht davon aus, dass der neue Zähler bei null begonnen hat.

Die App fragt nur, wenn die Zahl niedriger ist. Ein Ersatzzähler, der eine höhere Zahl als der alte zeigt, zählt als normale Nutzung.

Die durchschnittliche Tagesnutzung berechnet sie aus den Zählerständen der letzten 60 Tage, mit dem ersten und dem letzten davon. Dafür braucht sie zwei Stände an verschiedenen Tagen mit Nutzung dazwischen. Eine Arbeit kann eine feste Zahl von Tagen vorher (voreingestellt sind 7), eine feste Zahl von Stunden vorher oder nach dem vorhergesagten Datum als bald fällig markiert werden.

Der Zähler kann auch Kilometer zählen, zum Beispiel an einem Anhänger. Pläne, die sich nach jeder Wartung wiederholen, brauchen das Pro-Abo, das auch die Grenze von 3 auf 100 Maschinen anhebt.

Welche Felder sich sonst noch lohnen, steht unter [was in ein Wartungsbuch gehört](../equipment-maintenance-log/).
