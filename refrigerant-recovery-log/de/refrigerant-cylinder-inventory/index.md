# Kältemittel Flaschen Verwaltung: Tara und Netto

> Jede Rückgewinnungsflasche mit ID, Tara und Nettogewicht führen, das Logbuch mit der Waage abgleichen und Kältemittel nicht mischen.

- Web: https://werkalio.com/refrigerant-recovery-log/de/refrigerant-cylinder-inventory/
- App: Kältemittel Logbuch & Nachweis, https://werkalio.com/refrigerant-recovery-log/de/index.md
Eine Flaschenliste zeigt, was in jeder Flasche im Fahrzeug und in der Werkstatt ist, ohne dass Sie erst alle wiegen. Damit prüfen Sie auch, ob die Kilogramm in Ihrem Kältemittel Logbuch zu den Kilogramm in den Flaschen passen.

## Die drei Gewichte

| Gewicht | Bedeutung |
|---|---|
| Tara (TW) | Die leere Flasche, wie auf ihr eingeschlagen |
| Brutto | Was die Waage jetzt anzeigt |
| Netto | Das Kältemittel darin, also Brutto minus Tara |

Eine Flasche mit 7,50 kg Tara, die auf der Waage 11,30 kg wiegt, enthält 3,80 kg Kältemittel.

## Was Sie zu jeder Flasche festhalten

- **Flaschen-ID**, passend zum Anhänger an der Flasche
- **Kältemittel**
- **Taragewicht**
- **Nettoinhalt** zu Beginn der Erfassung
- **Status**, zum Beispiel in Gebrauch, voll, leer oder ausgemustert

Danach notieren Sie bei jedem Auftrag mit dieser Flasche Datum, Anlage, hineingefüllte und entnommene Kilogramm.

## Das Nettogewicht laufend führen

**Netto jetzt = Netto zu Beginn + hinein abgesaugte kg − daraus eingefüllte kg**

| Vorgang | Änderung | Netto in der Flasche |
|---|---|---|
| Start, leere Flasche | | 0,00 kg |
| Abgesaugt bei Auftrag 1 | +2,80 kg | 2,80 kg |
| Abgesaugt bei Auftrag 2 | +2,00 kg | 4,80 kg |
| Zurückgefüllt bei Auftrag 3 | −0,90 kg | 3,90 kg |

Eine negative Summe bedeutet, dass etwas fehlt oder falsch ist, etwa eine nicht eingetragene Rückgewinnung, eine falsche Flaschen-ID oder ein falsches Anfangsgewicht.

## Mit der Waage abgleichen

Wiegen Sie die Flasche regelmäßig und immer, bevor Sie sie abgeben. Ziehen Sie die Tara ab und vergleichen Sie mit dem laufenden Netto.

Im Beispiel stehen 3,90 kg im Logbuch. Zeigt die Waage 11,30 kg bei 7,50 kg Tara, sind wirklich 3,80 kg darin. Kleine Abweichungen können durch Schlauchverluste oder die Genauigkeit der Waage entstehen. Größere sollten Sie klären, solange Sie die Aufträge noch im Kopf haben. Notieren Sie Datum und Anzeige, wenn Sie den Wert korrigieren.

## Kältemittel nicht mischen

Saugen Sie jedes Kältemittel nur in eine Flasche ab, die für dieses Kältemittel verwendet wird. Ein Gemisch kann bei der Aufarbeitung abgelehnt werden oder mehr kosten. Beschriften Sie die Flaschen deutlich und prüfen Sie ID und Kältemittel vor dem Anschließen.

## Füllgrenzen und Zustand der Flasche

Das laufende Nettogewicht ist ein Buchwert und keine Sicherheitsprüfung. Eine Rückgewinnungsflasche darf nicht überfüllt werden. Die sichere Höchstmenge hängt vom Wasserinhalt der Flasche und von der Dichte des Kältemittels ab. Halten Sie die Angaben des Flaschenherstellers und die Vorschriften für Druckgasflaschen ein, einschließlich der Prüffristen. Wiegen Sie immer während des Füllens.

## Die Flaschenliste mit dem Logbuch verbinden

Die Flaschen-ID bei jedem Auftrag verbindet beide Aufzeichnungen. So lässt sich der Inhalt einer Flasche auf jede Anlage zurückführen. Welche weiteren Angaben sinnvoll sind, steht unter [Kältemittel Logbuch](../refrigerant-recovery-log/). Kilogramm, die aus einer Flasche in eine Anlage gehen, zählen auch für deren [Leckrate](../refrigerant-leak-rate-calculator/).

Nachweise über Kältemittel, das zur Aufarbeitung oder Entsorgung geht, sind davon getrennt. In den USA verlangt 40 CFR 82.156(a)(3) bei der Außerbetriebnahme von Anlagen Menge, Empfänger und Datum, 3 Jahre aufbewahrt. Für Deutschland gelten eigene Regeln, unter anderem die F-Gase-Verordnung (EU) 2024/573.

## Flaschenverwaltung in Refrigerant Recovery Log

Refrigerant Recovery Log ist eine Android-App, die die Flaschenliste neben Ihrem Auftragslogbuch führt:

- Jede Flasche einmal mit ID, Kältemittel, Tara und aktuellem Nettoinhalt anlegen
- Jeder erfasste Auftrag ändert das Nettogewicht der Flasche
- Nach dem Wiegen setzen Sie mit Volver a pesar (spanisch) bzw. Reweigh (englisch) das Netto auf den Stand der Waage
- Eine Warnung erscheint, wenn die Flasche eines Auftrags ein anderes Kältemittel enthält
- Status in Gebrauch, voll, leer oder ausgemustert

Die App gibt es auf Englisch und Spanisch, und die Gewichte sind in Pfund (1 kg = 2,2046 lb). Sie berechnet keine Füllgrenzen, verfolgt keine Prüffristen und erfasst keine Lieferungen an einen Aufarbeiter. Führen Sie das getrennt.
