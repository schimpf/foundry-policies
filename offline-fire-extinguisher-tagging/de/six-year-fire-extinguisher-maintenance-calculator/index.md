# 6-Jahres-Wartung Feuerlöscher: Fälligkeit berechnen

> Braucht ein Feuerlöscher die 6-Jahres-Wartung nach NFPA 10 und wann ist sie fällig? Berechnung aus Typ und Herstellungsdatum oder letzter Wartung.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/six-year-fire-extinguisher-maintenance-calculator/
- App: Feuerlöscher Prüfprotokoll, https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/index.md
## So wird der Termin der 6-Jahres-Wartung berechnet

Der Rechner folgt NFPA 10, Standard for Portable Fire Extinguishers (Ausgabe 2022), so wie die App FETag es anwendet. Zwei Schritte bestimmen das Ergebnis.

1. Braucht der Typ sie? Nur ABC-Pulver, BC-Pulver und Clean-Agent-Löscher. CO2, Wasser, Schaum, Fettbrand (Klasse K, in Deutschland Brandklasse F) und Metallbrandpulver (Klasse D) brauchen sie nicht.
2. Wenn ja, gilt: nächster Termin = Startdatum + 6 Jahre. Das Startdatum ist die letzte 6-Jahres-Wartung. Ist keine erfasst, ist es das Herstellungsdatum.

Ohne beide Daten gibt es kein Ergebnis. Der Status ist überfällig bei weniger als 0 Tagen, bald fällig bei 0 bis 30 Tagen und sonst noch nicht fällig.

## Rechenbeispiel

Ein ABC-Pulverlöscher wurde am 15. September 2018 hergestellt. Eine 6-Jahres-Wartung ist nicht erfasst. Heute ist der 29. November 2026.

1. ABC-Pulver braucht die 6-Jahres-Wartung.
2. 15. September 2018 + 6 Jahre = 15. September 2024.
3. Vom 15. September 2024 bis zum 29. November 2026 sind es 805 Tage.

Die Wartung ist um 805 Tage überfällig. Wenn eine Fachwerkstatt das Gerät am 2. Dezember 2026 entleert und gewartet hat, ist der nächste Termin der 2. Dezember 2032.

## Was der Rechner nicht leistet

- Er beschreibt die Wartung nicht. Eine geschulte Person entleert das Gerät, prüft es und füllt es wieder, und diese Arbeit fließt nicht in die Rechnung ein.
- Er legt den Termin der Druckprüfung nicht fest. Das übernimmt der [Rechner für die Druckprüfung](../hydrostatic-test-fire-extinguisher-due-date/).
- Die zuständige Behörde kann kürzere Fristen verlangen. In Deutschland können ASR A2.2 und DIN 14406 abweichende Fristen vorgeben.

FETag führt den 6-Jahres-Termin neben den Terminen für monatliche Kontrolle, jährliche Wartung und Druckprüfung für jedes Gerät. Die App ermittelt aus dem Typ, welche Termine gelten, und lässt die 6-Jahres-Wartung bei den Typen aus, die sie nicht brauchen. Sie erfasst nur das Datum und hat keine Checkliste für die 6-Jahres-Wartung. Wer den QR-Code am Gerät scannt, öffnet dessen Termine, ohne Empfang.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/six-year-fire-extinguisher-maintenance-calculator/
