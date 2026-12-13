# Mitgliedsbeiträge verwalten: Vorlage mit Spalten und Status

> Beitragsübersicht für den Verein anlegen: die Spalten, die vier Status eines Mitglieds und ein Rechenbeispiel mit vollen und Teilzahlungen.

- Web: https://apps.schimpf.es/small-club-dues-ledger/de/club-dues-tracker-template/
- App: Dues Ledger: Mitgliedsbeiträge, https://apps.schimpf.es/small-club-dues-ledger/de/index.md
## Was die Beitragsverwaltung festhalten muss

Eine Beitragsverwaltung beantwortet für den Kassenwart eine Frage: Wer hat gezahlt, und wie viel ist noch offen? Eine Tabelle oder ein Heft reicht dafür, wenn es für jedes Mitglied dieselben Angaben enthält. Führen Sie für jedes Mitglied und jedes Geschäftsjahr diese Spalten:

| Spalte | Inhalt | Beispiel |
|---|---|---|
| Mitglied | Vollständiger Name | Anna Weber |
| Beitragssatz | Die Beitragsgruppe des Mitglieds | Familie |
| Soll | Der Jahresbeitrag in diesem Satz | 120,00 |
| Gezahlt | Die Summe aller Zahlungen im Jahr | 120,00 |
| Offen | Soll minus gezahlt, nie unter 0 | 0,00 |
| Zuletzt gezahlt am | Datum der letzten Zahlung | 3. März |
| Status | Bezahlt, teilweise bezahlt, überfällig oder offen | Bezahlt |

Legen Sie eine zweite Tabelle für die Zahlungen selbst an: Mitglied, Datum, Betrag, Zahlungsart (Bar, Überweisung, Karte, Scheck) und Notiz. Die Spalte Gezahlt ist immer die Summe dieser Tabelle für ein Mitglied und ein Jahr. Wer eine Summe von Hand in Gezahlt tippt, hat nach einem Jahr zwei Zahlen, die nicht mehr zusammenpassen.

## Beitragssätze einrichten

Die meisten kleinen Vereine verlangen mehr als einen Beitrag. Dues Ledger bringt drei Beitragssätze mit, die Sie ändern oder ergänzen können: Familie, Student und Ehrenmitglied. Jeder Satz hat einen Betrag pro Jahr. Ehrenmitglieder haben den Beitrag 0, sie gelten deshalb immer als bezahlt und nie als überfällig.

Jedes Geschäftsjahr hat außerdem ein Fälligkeitsdatum. Beiträge gelten erst nach diesem Datum als überfällig. Beginn und Ende des Geschäftsjahres legen Sie selbst fest, sodass ein Verein mit einem Jahr von September bis August genauso funktioniert wie einer mit Kalenderjahr.

## Die vier Status eines Mitglieds

Der Status ergibt sich aus drei Angaben: was das Mitglied schuldet, was es gezahlt hat und ob heute nach dem Fälligkeitsdatum liegt. Die App wendet diese Regeln in dieser Reihenfolge an:

1. Bezahlt: Das Mitglied hat den vollen Betrag oder mehr gezahlt (gezahlt ist mindestens so hoch wie Soll).
2. Teilweise bezahlt: Das Mitglied hat etwas gezahlt, aber weniger als den vollen Betrag.
3. Überfällig: Das Mitglied hat nichts gezahlt, und heute liegt nach dem Fälligkeitsdatum.
4. Offen: Das Mitglied hat nichts gezahlt, und das Fälligkeitsdatum ist noch nicht vorbei.

Ein Mitglied mit Teilzahlung bleibt auch nach dem Fälligkeitsdatum teilweise bezahlt. Überfällig wird es nur, wenn gar nichts gezahlt ist. Der offene Betrag zeigt trotzdem, was fehlt.

## Rechenbeispiel

Ein Verein hat fünf Mitglieder und das Fälligkeitsdatum 31. Januar. Heute ist der 15. Februar.

| Mitglied | Beitragssatz | Soll | Gezahlt | Offen | Status |
|---|---|---|---|---|---|
| Anna | Familie | 120 | 120 | 0 | Bezahlt |
| Ben | Student | 40 | 20 | 20 | Teilweise bezahlt |
| Clemens | Familie | 120 | 0 | 120 | Überfällig |
| Dana | Ehrenmitglied | 0 | 0 | 0 | Bezahlt |
| Eva | Student | 40 | 50 | 0 | Bezahlt |

Eva hat 10 Euro mehr als den Studentensatz gezahlt. Offen ist Soll minus gezahlt mit der Untergrenze 0, deshalb zeigt Eva 0, und die 10 Euro mehr verringern nicht, was ein anderes Mitglied schuldet. Der offene Gesamtbetrag ist 20 + 120 = 140. Clemens ist seit 15 Tagen überfällig, gezählt ab dem Fälligkeitsdatum.

Zahlt Ben am 16. Februar weitere 20 Euro, beträgt die Summe 40, also mindestens den Soll-Betrag, und Ben wechselt auf bezahlt.

## Jedes Jahr getrennt führen

Jedes Geschäftsjahr beginnt bei null. Eine Zahlung gehört zu genau einem Jahr, und die Zahlungen des Vorjahrs zählen nie für den Beitrag dieses Jahres. Beginnt ein neues Jahr, schieben Sie die Daten um genau ein Jahr weiter und behalten die alte Tabelle für den Jahresbericht. Dues Ledger macht das mit einem Tipp: Das nächste Geschäftsjahr übernimmt Beginn, Ende und Fälligkeitsdatum des aktuellen, um ein Jahr verschoben, und das alte Jahr bleibt in „Reports“ erhalten.

## Dieselben Regeln in Dues Ledger

Dues Ledger ist eine Beitragsverwaltung für Android, die die obigen Regeln auf Ihrem Handy anwendet. Sie legen Mitglieder an, ordnen jedem einen Beitragssatz zu und tragen ganze oder teilweise Zahlungen mit Datum, Zahlungsart und Notiz ein. Vor dem Speichern zeigt der Bildschirm, wie viel vom Beitrag des Mitglieds noch offen bleibt. Die Mitgliederliste lässt sich nach Status filtern und nach Namen durchsuchen, sodass Sie schnell sehen, wer seinen Beitrag gezahlt hat.

Alles bleibt auf dem Gerät. Die App hat kein Konto und keine Internetberechtigung. Bis zu 15 aktive Mitglieder gehen ohne Kauf, archivierte Mitglieder zählen dabei nicht mit. Pro bringt unbegrenzt viele Mitglieder, PDF- und CSV-Export und eine Sicherungsdatei. Die App ist auf Englisch.

Wie aus der Liste ein Bericht für den Vorstand wird, lesen Sie im [Beispiel für den Jahresbericht des Kassenwarts](../annual-treasurer-report-example/). Wie Sie säumige Zahler erinnern, steht in der [Mahnung für überfällige Mitgliedsbeiträge](../overdue-dues-reminder-message/).
