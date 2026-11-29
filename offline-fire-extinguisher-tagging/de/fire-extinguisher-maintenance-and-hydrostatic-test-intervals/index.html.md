# Feuerlöscher Prüfung: Fristen für Wartung und Druckprüfung

> Feuerlöscher Prüfung nach NFPA 10: Fristen für monatliche Kontrolle, jährliche und 6-Jahres-Wartung und Druckprüfung je Typ, mit Tabelle.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/fire-extinguisher-maintenance-and-hydrostatic-test-intervals/
- App: Feuerlöscher Prüfprotokoll, https://apps.schimpf.es/offline-fire-extinguisher-tagging/de/index.md
## Fristentabelle für die Feuerlöscher Inspektion nach Typ

NFPA 10, Standard for Portable Fire Extinguishers (Ausgabe 2022), legt fest, wie oft jeder tragbare Feuerlöscher geprüft, gewartet und druckgeprüft werden muss. Die Fristen hängen vom Typ ab. Die Tabelle zeigt die Fristen, die die App verwendet.

| Typ | Monatliche Kontrolle | Jährliche Wartung | 6-Jahres-Wartung | Druckprüfung |
|---|---|---|---|---|
| ABC-Pulver | alle 31 Tage | 12 Monate | ja | alle 12 Jahre |
| BC-Pulver | alle 31 Tage | 12 Monate | ja | alle 12 Jahre |
| Clean Agent (Gaslöscher) | alle 31 Tage | 12 Monate | ja | alle 12 Jahre |
| Metallbrandpulver (Klasse D) | alle 31 Tage | 12 Monate | nein | alle 12 Jahre |
| CO2 | alle 31 Tage | 12 Monate | nein | alle 5 Jahre |
| Wasser / Wassernebel | alle 31 Tage | 12 Monate | nein | alle 5 Jahre |
| Schaum (AFFF/FFFP) | alle 31 Tage | 12 Monate | nein | alle 5 Jahre |
| Fettbrand (Klasse K, in Deutschland Brandklasse F) | alle 31 Tage | 12 Monate | nein | alle 5 Jahre |

Quellen: NFPA 10 (2022), Abschnitt 7.2 für die monatliche Kontrolle, Abschnitt 7.3 für jährliche und 6-Jahres-Wartung und Abschnitt 8.3 für die Druckprüfung. Die zuständige Behörde kann kürzere Fristen verlangen. In Deutschland können ASR A2.2 und DIN 14406 abweichende Fristen vorgeben.

## Was jede Frist bedeutet

### Monatliche Feuerlöscher Kontrolle: alle 31 Tage

Eine kurze Sichtprüfung von Standort, Plombe, Manometer, Zustand und Prüfplakette. Die App zählt 31 Tage ab dem letzten monatlichen Datum.

### Jährliche Feuerlöscher Inspektion: 12 Monate

Eine gründlichere Wartungsprüfung mit mechanischen Teilen, Zustand des Löschmittels sowie Schlauch und Düse. Der nächste Termin liegt 12 Monate nach dem letzten jährlichen Datum. Die [Checkliste](../nfpa-10-monthly-annual-inspection-checklist/) nennt jeden Punkt.

### 6-Jahres-Wartung

Gilt für die Typen ABC-Pulver, BC-Pulver und Clean Agent in der Tabelle oben. Das Gerät wird entleert und innen geprüft. Der nächste Termin liegt 6 Jahre nach der letzten 6-Jahres-Wartung. Ist keine erfasst, zählt die App 6 Jahre ab dem Herstellungsdatum.

### Druckprüfung: 5 oder 12 Jahre

Der Behälter wird unter Druck geprüft, ob er noch dicht hält. Der nächste Termin liegt um die Prüffrist nach der letzten Druckprüfung. Ist keine erfasst, zählt die App ab dem Herstellungsdatum.

## Rechenbeispiel

Ein ABC-Pulverlöscher wurde am 2. März 2016 hergestellt. Erfasst sind nur eine monatliche Prüfung am 10. Januar 2026 und eine jährliche Wartung am 15. Juni 2025.

- **Nächste monatliche Prüfung:** 10. Januar 2026 plus 31 Tage ist der 10. Februar 2026.
- **Nächste jährliche Wartung:** 15. Juni 2025 plus 12 Monate ist der 15. Juni 2026.
- **Nächste 6-Jahres-Wartung:** kein Datum erfasst, also 2. März 2016 plus 6 Jahre ist der 2. März 2022. Das liegt lange zurück, das Gerät ist überfällig.
- **Nächste Druckprüfung:** kein Datum erfasst, also 2. März 2016 plus 12 Jahre ist der 2. März 2028.

Nun ein CO2-Löscher, hergestellt am 20. August 2021, ohne weitere Daten. CO2 hat keine 6-Jahres-Wartung, die Zeile lautet also nicht erforderlich. Die Druckprüfung ist am 20. August 2021 plus 5 Jahre, also am 20. August 2026 fällig.

Die Datumsrechnung nutzt Kalendermonate und -jahre. Ein Datum, das auf einen Tag fällt, den der Zielmonat nicht hat, rutscht auf den letzten Tag dieses Monats. So ergibt der 31. August plus 6 Monate den 28. Februar (oder den 29. im Schaltjahr).

## So kennzeichnet die App den Status

Für jeden Termin vergleicht die App das Datum mit heute:

- **Überfällig:** Der Termin ist vorbei.
- **Bald fällig:** Monatliche Termine in 7 Tagen oder weniger, alle anderen in 30 Tagen oder weniger.
- **OK:** alles, was später liegt.
- **Nicht erfasst:** Es gibt kein Datum, von dem aus gezählt werden kann.

Ein Feuerlöscher zeigt seinen schlechtesten Punkt. Eine durchgefallene letzte Prüfung steht über "überfällig", danach folgen überfällig, bald fällig und OK. Ein Gerät ohne Einträge erscheint als neu.

## Für ein Gerät berechnen

Auf der [Seite des Fälligkeitsrechners](../fire-extinguisher-due-date-calculator/) tragen Sie die Daten eines Feuerlöschers ein und sehen alle vier nächsten Termine.

## Feuerlöscher Fälligkeit für einen ganzen Standort

FETag speichert für jeden Feuerlöscher die letzten Termine für monatliche Kontrolle, jährliche Wartung, 6-Jahres-Wartung und Druckprüfung und berechnet die nächsten Termine mit den obigen Regeln aus dem Typ. Jedes Gerät, jeder Standort und jeder Kunde zeigt OK, bald fällig oder überfällig. Die App erinnert einmal am Tag mit einer Meldung pro Standort, und das Widget auf dem Startbildschirm zeigt die Zahl der überfälligen und bald fälligen Geräte sowie den nächsten Standort. Sie hält nur die Termine fest. Für die 6-Jahres-Wartung und die Druckprüfung gibt es keine Checklisten.
