# Beitrag überfällig? Rechner für Tage im Rückstand

> Prüfen Sie, ob ein Vereinsmitglied bezahlt, teilweise bezahlt, offen oder überfällig ist, wie viele Tage der Beitrag im Rückstand ist und was fehlt.

- Web: https://apps.schimpf.es/small-club-dues-ledger/de/overdue-dues-days-late-calculator/
- App: Dues Ledger: Mitgliedsbeiträge, https://apps.schimpf.es/small-club-dues-ledger/de/index.md
## So wird das Ergebnis berechnet

Der Rechner nutzt die Status-Regeln von Dues Ledger, in dieser Reihenfolge geprüft:

1. Bezahlt: Der gezahlte Betrag ist gleich dem Beitrag oder höher. Ehrenmitglieder mit Beitrag 0 sind immer bezahlt.
2. Teilweise bezahlt: Es ist etwas gezahlt, aber weniger als der Beitrag.
3. Überfällig: Es ist nichts gezahlt, und heute liegt nach dem Fälligkeitsdatum.
4. Offen: Es ist nichts gezahlt, und heute ist das Fälligkeitsdatum oder liegt davor.

Die Tage im Rückstand sind die Tage zwischen Fälligkeitsdatum und heute. Vor dem Fälligkeitsdatum und an diesem Tag ist das Ergebnis 0. Der offene Betrag ist der Beitrag minus der gezahlte Betrag, nie unter null.

## Rechenbeispiel

Ein Familienmitglied schuldet 120,00 € für 2026. Das Fälligkeitsdatum ist der 31. Januar 2026, gezahlt ist nichts. Am 15. Februar 2026 liegen laut Kalender 15 Tage nach dem Fälligkeitsdatum, das Mitglied ist also überfällig, 15 Tage im Rückstand, mit 120,00 € offen.

Hätte das Mitglied bis dahin 40,00 € gezahlt, wäre der Status teilweise bezahlt mit 80,00 € offen. Die Tage im Rückstand zählen weiter, weil das Fälligkeitsdatum vorbei ist. Bei 120,00 € oder mehr wäre der Status bezahlt mit 0,00 € offen.

| Gezahlt | Heute | Status | Offen |
|---|---|---|---|
| 0,00 € | 31. Januar 2026 | Offen | 120,00 € |
| 0,00 € | 15. Februar 2026 | Überfällig | 120,00 € |
| 40,00 € | 15. Februar 2026 | Teilweise bezahlt | 80,00 € |
| 120,00 € | 15. Februar 2026 | Bezahlt | 0,00 € |

## Was der Rechner nicht abbildet

Diese Seite prüft ein Mitglied nach dem anderen. Dues Ledger prüft die ganze Mitgliederliste auf einmal, filtert sie nach Status und listet jedes überfällige Mitglied mit den Tagen im Rückstand auf. Tippen Sie ein Mitglied an, und die Mahnung für überfällige Mitgliedsbeiträge ist mit Vorname, Beitragssatz, offenem Betrag, Zeitraum und Vereinsname gefüllt und bereit zum Senden per SMS, WhatsApp oder E-Mail. Der Kassenwart erhält außerdem eine lokale Benachrichtigung mit der Zahl der überfälligen Mitglieder und dem offenen Gesamtbetrag.

An interactive calculator is on the web page: https://apps.schimpf.es/small-club-dues-ledger/de/overdue-dues-days-late-calculator/
