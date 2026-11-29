# Feuerlöscher Fälligkeit berechnen: Prüffrist-Rechner

> Wann ist die Feuerlöscher Inspektion fällig? Monatliche Kontrolle, jährliche und 6-Jahres-Wartung, Druckprüfung nach NFPA 10, mit Beispiel.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/fire-extinguisher-due-date-calculator/
- App: Feuerlöscher Prüfprotokoll, https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/index.md
## Die nächsten Termine berechnen

Wählen Sie den Löschertyp und tragen Sie die Daten ein, die Sie haben. Lassen Sie ein Feld leer, wenn es keinen Eintrag gibt. Der Rechner nutzt dieselben Regeln wie die App und folgt NFPA 10, Standard for Portable Fire Extinguishers (Ausgabe 2022).

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/fire-extinguisher-due-date-calculator/

## Formeln für die monatliche und jährliche Feuerlöscher Kontrolle

Jeder nächste Termin geht vom letzten erfassten Datum aus.

| Punkt | Nächster Termin | Ersatzweise Herstellungsdatum? |
|---|---|---|
| Monatlich | letzte monatliche Prüfung + 31 Tage | nein |
| Jährlich | letzte jährliche Wartung + 12 Monate | nein |
| 6-Jahres-Wartung | letzte 6-Jahres-Wartung + 6 Jahre | ja |
| Druckprüfung | letzte Druckprüfung + 5 oder 12 Jahre | ja |

- Die 6-Jahres-Wartung gilt für ABC-Pulver, BC-Pulver und Clean-Agent-Löscher. Bei den anderen Typen steht in der Zeile "nicht erforderlich".
- Das Intervall der Druckprüfung beträgt 12 Jahre für ABC-Pulver, BC-Pulver, Clean Agent und Metallbrandpulver (Klasse D) und 5 Jahre für CO2, Wasser, Schaum und Fettbrand (Klasse K, in Deutschland Brandklasse F).
- Für den monatlichen und den jährlichen Termin gibt es keinen Ersatz. Ohne letzte monatliche oder jährliche Prüfung lautet das Ergebnis "nicht erfasst".

Die vollständige Liste nach Typ steht in der [Fristentabelle](../fire-extinguisher-maintenance-and-hydrostatic-test-intervals/).

## So wird der Status bestimmt

Der Rechner zählt die Tage zwischen heute und dem Fälligkeitsdatum.

- **Überfällig:** weniger als 0 Tage übrig.
- **Bald fällig:** 0 bis 7 Tage bei der monatlichen Prüfung, 0 bis 30 Tage bei den anderen Punkten.
- **OK:** mehr Tage als das.

## Rechenbeispiel

Ein Wasserlöscher wurde am 14. Mai 2019 hergestellt. Die letzte monatliche Prüfung war am 1. November 2026, die letzte jährliche Wartung am 20. Dezember 2025, eine Druckprüfung ist nicht erfasst. Heute ist der 27. November 2026.

1. **Monatlich:** 1. November 2026 + 31 Tage = 2. Dezember 2026. Das sind 5 Tage, also bald fällig (7 Tage oder weniger).
2. **Jährlich:** 20. Dezember 2025 + 12 Monate = 20. Dezember 2026. Das sind 23 Tage, also bald fällig (30 Tage oder weniger).
3. **6 Jahre:** Wasserlöscher brauchen sie nicht, also nicht erforderlich.
4. **Druckprüfung:** kein Datum erfasst, also 14. Mai 2019 + 5 Jahre = 14. Mai 2024. Das liegt in der Vergangenheit, die Prüfung ist um 927 Tage überfällig.

Das Gerät erscheint als überfällig, weil die Druckprüfung überfällig ist und "überfällig" vor "bald fällig" steht.

## Sonderfälle

- **Monatsenden:** 31. August + 6 Monate ergibt den letzten Tag des Zielmonats, den 28. Februar oder in einem Schaltjahr den 29. Ein 29. Februar + 1 Jahr ergibt den 28. Februar.
- **Durchgefallene Prüfung:** In der App steht eine durchgefallene letzte Prüfung im Gerätestatus über "überfällig". Der Rechner hier zeigt nur Termine.
- **Strengere Vorgaben vor Ort:** Die zuständige Behörde kann kürzere Fristen verlangen. Nehmen Sie dann die kürzere. In Deutschland können ASR A2.2 und DIN 14406 abweichende Fristen vorgeben, denn die App rechnet nach NFPA 10.

## Feuerlöscher Prüfung und Fälligkeit für einen ganzen Standort

Termine in einen Rechner zu tippen reicht für ein Gerät. Bei einem Standort mit 40 Feuerlöschern speichert FETag die Termine auf dem Handy, berechnet jeden nächsten Termin mit diesen Formeln aus dem Typ und zeigt überfällige Geräte zuerst. Mit dem QR-Code-Scanner öffnen Sie ein Gerät, indem Sie den QR-Code oder Barcode auf dem Etikett scannen. Das geht ohne Empfang und ohne Konto. Ohne Pro fasst die App 25 Feuerlöscher, ein Standort mit 40 Geräten braucht also Pro.

Die [NFPA-10-Checkliste](../nfpa-10-monthly-annual-inspection-checklist/) beschreibt die monatliche und jährliche Prüfung, die diese Termine fortschreiben.
