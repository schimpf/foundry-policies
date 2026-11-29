# Feuerlöscher Druckprüfung: Fälligkeit berechnen

> Wann ist die Druckprüfung eines Feuerlöschers fällig? Nach NFPA 10 aus Typ und Herstellungsdatum oder letzter Prüfung berechnen.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/hydrostatic-test-fire-extinguisher-due-date/
- App: Feuerlöscher Prüfprotokoll, https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/index.md
## So wird der Termin der Druckprüfung berechnet

Der Rechner folgt NFPA 10, Standard for Portable Fire Extinguishers (Ausgabe 2022), so wie die App FETag es anwendet. Die nächste Prüfung ist das Startdatum plus das Intervall des Typs.

| Typ | Intervall |
|---|---|
| ABC-Pulver, BC-Pulver, Clean Agent, Metallbrandpulver (Klasse D) | 12 Jahre |
| CO2, Wasser, Schaum, Fettbrand (Klasse K, in Deutschland Brandklasse F) | 5 Jahre |

- Das Startdatum ist die letzte Druckprüfung. Ist keine erfasst, gilt das Herstellungsdatum.
- Ohne beide Daten gibt es kein Ergebnis.
- Ein Startdatum am 29. Februar plus ganze Jahre landet auf dem 28. Februar.
- Der Status ist überfällig bei weniger als 0 Tagen, bald fällig bei 0 bis 30 Tagen und sonst noch nicht fällig.

## Rechenbeispiel

Ein CO2-Löscher wurde am 2. März 2016 hergestellt, eine Druckprüfung ist nicht erfasst. Heute ist der 29. November 2026.

1. Das Intervall für CO2 beträgt 5 Jahre.
2. 2. März 2016 + 5 Jahre = 2. März 2021.
3. Vom 2. März 2021 bis zum 29. November 2026 sind es 2.098 Tage.

Die Prüfung ist um 2.098 Tage überfällig. Wurde der Behälter am 10. Juni 2024 geprüft, wäre die nächste Prüfung am 10. Juni 2029 und das Ergebnis "noch nicht fällig".

## Was der Rechner nicht leistet

- Er kennt Ihre örtlichen Vorgaben nicht. Die zuständige Behörde kann ein kürzeres Intervall verlangen. In Deutschland können ASR A2.2 und DIN 14406 abweichende Fristen vorgeben.
- Er prüft weder den Behälter noch den Prüfdruck oder das Prüfprotokoll. Die Prüfung führt eine Fachwerkstatt durch.
- Er rechnet ein Gerät nach dem anderen und speichert nichts.

FETag speichert Herstellungs- und Prüfdatum jedes Geräts auf dem Handy. Die App berechnet jeden nächsten Termin aus dem Typ und zeigt überfällige Geräte zuerst. Der Feuerlöscher QR-Code Scanner öffnet ein Gerät über QR-Code oder Barcode ohne Empfang. Die App erfasst nur Termine der Druckprüfung und hat keine Checkliste dafür. Der [vollständige Fälligkeitsrechner](../fire-extinguisher-due-date-calculator/) deckt alle vier Termine ab.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/hydrostatic-test-fire-extinguisher-due-date/
