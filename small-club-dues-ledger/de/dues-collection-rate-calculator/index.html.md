# Beitragsquote berechnen: Rechner für Vereinsbeiträge

> Berechnen Sie, wie viel der Vereinsbeiträge eingegangen ist, was offen bleibt und wie hoch die Quote ist, aufgeteilt nach Beitragssatz.

- Web: https://apps.schimpf.es/small-club-dues-ledger/de/dues-collection-rate-calculator/
- App: Dues Ledger: Mitgliedsbeiträge, https://apps.schimpf.es/small-club-dues-ledger/de/index.md
## So wird das Ergebnis berechnet

Der Rechner folgt denselben Regeln wie der Jahresbericht in Dues Ledger. Jeder Beitragssatz hat eine Zahl von Mitgliedern und einen Betrag je Mitglied. Der erwartete Beitrag ist Mitglieder mal Betrag, summiert über alle Sätze.

Ein Mitglied, das voll gezahlt hat, schuldet nichts mehr. Ein Mitglied, das einen Teil gezahlt hat, schuldet den Rest. Der Rechner nimmt den offenen Betrag der Mitglieder, die nicht voll gezahlt haben (ihr Beitrag minus die eingetragenen Teilzahlungen), und lässt ihn nie unter null fallen. Eine Überzahlung verringert nicht, was andere Mitglieder schulden.

Die Beitragsquote ist der erwartete Beitrag minus der offene Betrag, geteilt durch den erwarteten Beitrag, mal 100, auf eine ganze Zahl abgerundet. Wird nichts erwartet, zum Beispiel wenn alle Mitglieder Ehrenmitglieder sind, ist das Ergebnis 100 Prozent.

## Rechenbeispiel

Ein Schachverein hat 12 Familienmitglieder zu 120,00 €, 8 Studenten zu 60,00 € und 3 Ehrenmitglieder zu 0,00 €.

| Beitragssatz | Erwartet | Voll gezahlt | Teilzahlungen | Offen |
|---|---|---|---|---|
| Familie | 1.440,00 € | 9 | 40,00 € | 320,00 € |
| Student | 480,00 € | 6 | 20,00 € | 100,00 € |
| Ehrenmitglied | 0,00 € | 3 | 0,00 € | 0,00 € |

Erwartet werden 1.920,00 €, offen sind 420,00 €, also sind 1.500,00 € eingegangen. (1.920 minus 420) mal 100 geteilt durch 1.920 ergibt 78,125, was die App als 78 Prozent anzeigt.

## Was der Rechner nicht abbildet

Der Rechner arbeitet mit Summen je Beitragssatz. Dues Ledger speichert jede Zahlung mit Datum, Zahlungsart und Notiz, sodass die Beitragsverwaltung namentlich zeigt, wer gezahlt hat, wer teilweise gezahlt hat und wer überfällig ist. Dazu kommen das Geschäftsjahr nach Ihrer Wahl, archivierte Mitglieder, die im Jahr gezahlt haben, und der Bericht als PDF und CSV für den Vorstand.

An interactive calculator is on the web page: https://apps.schimpf.es/small-club-dues-ledger/de/dues-collection-rate-calculator/
