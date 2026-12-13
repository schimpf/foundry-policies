# Jahresbericht Verein: Kassenbericht Beispiel und Formeln

> Was ein Jahresbericht des Kassenwarts für Mitgliedsbeiträge enthält und wie Soll, Eingang, offener Betrag und Quote berechnet werden.

- Web: https://apps.schimpf.es/small-club-dues-ledger/de/annual-treasurer-report-example/
- App: Dues Ledger: Mitgliedsbeiträge, https://apps.schimpf.es/small-club-dues-ledger/de/index.md
## Was der Jahresbericht des Kassenwarts zu den Mitgliedsbeiträgen enthält

Bei der Mitgliederversammlung erwarten Vorstand und Mitglieder vom Kassenwart, dass er zeigt, was eingegangen ist und was noch aussteht. Für Mitgliedsbeiträge genügt eine Tabelle mit einer Zeile pro Mitglied und jedes Jahr denselben Spalten:

| Spalte | Bedeutung |
|---|---|
| Mitglied | Name, alphabetisch sortiert |
| Beitragssatz | Familie, Student, Ehrenmitglied oder ein eigener Satz |
| Soll | Beitrag für das Geschäftsjahr in diesem Satz |
| Gezahlt | Alle Zahlungen, die im Geschäftsjahr eingetragen sind |
| Offen | Soll minus gezahlt, nie unter 0 |

Die letzte Zeile enthält die Summen für Soll, Gezahlt und Offen. So sieht auch der Jahresbericht in Dues Ledger aus, als PDF und als CSV-Datei.

## Wer in den Bericht gehört

Der Bericht führt jedes aktive Mitglied auf. Ein archiviertes Mitglied erscheint nur, wenn es im Geschäftsjahr etwas gezahlt hat. Wer im März ausgetreten ist und im Januar gezahlt hat, steht also mit seiner Zahlung im Bericht. Ein archiviertes Mitglied ohne Zahlung bleibt draußen. So sind die Einnahmen vollständig, und ehemalige Mitglieder tauchen nicht als offene Beiträge auf.

## Die Formeln

Vier Zahlen fassen die Tabelle zusammen:

1. Erwartet ist die Summe der Spalte Soll.
2. Eingenommen ist die Summe der Spalte Gezahlt.
3. Offen ist die Summe der offenen Beträge aller Mitglieder, wobei der offene Betrag je Mitglied Soll minus gezahlt ist, mindestens aber 0.
4. Die Beitragsquote ist (erwartet minus offen) mal 100, geteilt durch erwartet, auf eine ganze Zahl abgerundet. Ist erwartet gleich 0, ist das Ergebnis 100.

Weil der offene Betrag nie unter 0 fällt, kann die Überzahlung eines Mitglieds die Schuld eines anderen nicht ausgleichen. Sie kann die Quote auch nicht über 100 treiben.

## Rechenbeispiel

Geschäftsjahr 2026, fünf Mitglieder. Der Satz Familie beträgt 120 Euro, Student 40 Euro, Ehrenmitglied 0 Euro.

| Mitglied | Beitragssatz | Soll | Gezahlt | Offen |
|---|---|---|---|---|
| Anna | Familie | 120 | 120 | 0 |
| Ben | Student | 40 | 20 | 20 |
| Clemens | Familie | 120 | 0 | 120 |
| Dana | Ehrenmitglied | 0 | 0 | 0 |
| Eva | Student | 40 | 50 | 0 |
| Summe | | 320 | 190 | 140 |

- Erwartet: 120 + 40 + 120 + 0 + 40 = 320
- Eingenommen: 120 + 20 + 0 + 0 + 50 = 190
- Offen: 0 + 20 + 120 + 0 + 0 = 140
- Beitragsquote: (320 - 140) x 100 / 320 = 56,25, angezeigt als 56

Die Einnahmen (190) liegen über erwartet minus offen (180), weil Eva 10 Euro zu viel gezahlt hat. Der Bericht nennt beide Zahlen so, wie sie sind. Sagen Sie der Versammlung, dass 56 Prozent der erwarteten Beiträge eingegangen sind und 140 Euro noch offen stehen, und nennen Sie die 10 Euro als Überzahlung, die der Verein auf das nächste Jahr anrechnen oder zurückzahlen kann.

## Was Sie bei der Versammlung vortragen

Beschränken Sie die Seite auf drei Dinge: die Summenzeile, die Liste der Mitglieder mit offenem Betrag und die Quote. Die vollständige Tabelle geben Sie dem Vorstand als PDF oder CSV-Datei. Eine CSV-Datei öffnet sich in jeder Tabellenkalkulation, sodass die Kassenprüfer jede Zeile nachrechnen können.

## Den Bericht in Dues Ledger erstellen

Dues Ledger ist eine Kassenwart-App, die diesen Bericht mit einem Fingertipp erstellt. Öffnen Sie „Reports“, wählen Sie das Geschäftsjahr und prüfen Sie die Vorschau auf dem Bildschirm. Danach exportieren Sie den Bericht als PDF (A4, mit Titel, Summen und einer Zeile pro Mitglied) oder als CSV und schicken ihn vom Handy an den Vorstand. Der Export braucht Pro. Bis zu 15 aktive Mitglieder und die Vorschau gehen ohne Kauf. Die App ist auf Englisch.

Das alte Jahr bleibt in „Reports“, wenn Sie das nächste Geschäftsjahr starten, sodass Sie die Zahlen des Vorjahrs später noch einmal ausdrucken können. Geld wird in ganzen kleinsten Einheiten (Cent) gespeichert, deshalb gehen die Summen ohne Rundungsfehler auf.

Prüfen Sie vor dem Bericht, ob jede Zahlung im richtigen Jahr steht und die Status stimmen. [Die Vorlage zur Beitragsübersicht im Verein](../club-dues-tracker-template/) erklärt die Spalten und Status, auf denen der Bericht aufbaut.
