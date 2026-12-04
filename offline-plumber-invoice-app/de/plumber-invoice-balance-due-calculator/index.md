# Offener Betrag: Installateur Rechnung mit Teilzahlung

> Sehen Sie, was der Kunde nach Anzahlung und Teilzahlungen noch schuldet, und ob die Installateur Rechnung teilweise oder ganz bezahlt ist.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/de/plumber-invoice-balance-due-calculator/
- App: Plumber Invoice: Installateur, https://apps.schimpf.es/offline-plumber-invoice-app/de/index.md
## So wird der offene Betrag berechnet

Der offene Betrag einer Installateur Rechnung ist die Rechnungssumme minus alle bisher erfassten Zahlungen.

1. Zwischensumme = Summe aller Positionen (Menge × Einzelpreis, auf den Cent gerundet).
2. Steuer = steuerpflichtige Positionen × Steuersatz, kaufmännisch gerundet.
3. Gesamtsumme = Zwischensumme + Steuer.
4. Offener Betrag = Gesamtsumme − Summe der Zahlungen.

Der Status folgt den Zahlungen. Ohne Zahlung ist die Rechnung offen. Jede Zahlung unter der Gesamtsumme ergibt Partially paid (teilweise bezahlt). Erreichen die Zahlungen die Gesamtsumme, ist die Rechnung Paid (bezahlt).

Eine Anzahlung ist eine ganz normale Zahlung. Haben Sie beim Kostenvoranschlag 30 % vorab kassiert, ist sie die erste Zahlung auf der Rechnung.

## Probieren Sie es aus

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/de/plumber-invoice-balance-due-calculator/

Der Rechner nimmt Dezimalzahlen mit Punkt (223.80) und rechnet in US-Dollar.

## Rechenbeispiel: neue Leitungen im Bad

- Steuerpflichtige Positionen: 412,00 $. Steuerfreie Arbeitszeit: 300,00 $.
- Steuer 8,25 %: 33,99 $
- Rechnungssumme: 745,99 $
- Zahlung 1, 30 % Anzahlung per Scheck: 223,80 $. Offen: 522,19 $
- Zahlung 2, bar am zweiten Tag: 200,00 $. Offen: 322,19 $, Status Partially paid.
- Zahlung 3, der letzte Scheck: 322,19 $. Offen: 0,00 $, Status Paid.

Eine Zahlung über dem offenen Betrag lehnt die App ab. Gibt der Kunde Ihnen 350,00 $ bei 322,19 $ offen, weist die App die Eingabe von 350,00 $ zurück, und Sie erfassen 322,19 $.

## Was der Rechner nicht berücksichtigt

- Er nimmt die Zwischensummen der Positionen, nicht die Positionen selbst. Diese Summen liefert der [Rechner für die Gesamtsumme](../plumbing-estimate-total-calculator/).
- Er nimmt drei Zahlungen. Eine Rechnung in der App kann beliebig viele enthalten.
- Er speichert weder Zahlungsdatum noch Zahlungsart (bar, Scheck oder andere) noch eine Schecknummer.
- Er kennt das Fälligkeitsdatum nicht und verschickt keine Erinnerung.
- Er speichert nichts.

## Offener Betrag in der Rechnungs-App

In Offline Plumber Invoice App hat jede Zahlung auf einer Rechnung einen Betrag, ein Datum, eine Zahlungsart und eine optionale Referenz wie eine Schecknummer. Die Rechnungsansicht zeigt die Zahlungsliste und den offenen Betrag, und die Auftragsliste zeigt den Status Invoiced, Partially paid oder Paid. Das Widget auf dem Startbildschirm zeigt den offenen Betrag und die Zahl der unbezahlten Rechnungen über alle Aufträge.

Alles liegt auf dem Gerät. Eine Barzahlung erfassen Sie also auch auf der Baustelle ohne Empfang.
