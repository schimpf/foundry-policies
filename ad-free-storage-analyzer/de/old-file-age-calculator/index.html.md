# Alte Dateien finden: Rechner für das Alter einer Datei

> Prüfe, ob eine Datei als alt gilt. Gib das Änderungsdatum ein und sieh die Tage, wie bei einer App, die alte Dateien nach 90 Tagen findet.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/de/old-file-age-calculator/
- App: Analyzer: Speicher analysieren, https://apps.schimpf.es/ad-free-storage-analyzer/de/index.md
## So wird das Ergebnis berechnet

Android speichert für jede Datei ein Datum der letzten Änderung. Storage Analyzer nennt eine Datei alt, wenn seit diesem Datum mehr als 90 Tage vergangen sind.

In Zahlen: 90 Tage × 24 Stunden × 60 Minuten × 60 Sekunden × 1.000 Millisekunden = 7.776.000.000 ms. Eine Datei, die genau 90 Tage alt ist, ist noch nicht alt. Sie zählt ab Tag 91.

Der Rechner nimmt die ganzen Tage zwischen den beiden Daten, die du eingibst. Er zeigt auch den ersten Tag, an dem die Datei als alt zählt.

## Rechenbeispiel

Eine Datei wurde zuletzt am 1. März 2026 geändert, heute ist der 1. Juni 2026.

- Nach dem 1. hat der März noch 30 Tage, der April 30 und der Mai 31, also liegt der 1. Juni 92 Tage später.
- 92 ist mehr als 90, die Datei ist also alt.
- Alt wurde sie einen Tag vor dem 1. Juni, am 31. Mai 2026 (Tag 91).

Eine Datei, die am 15. April 2026 geändert wurde, ist am 1. Juni 47 Tage alt und zählt nicht.

## Was der Rechner nicht kann

Die Altersregel ist nur der erste Schritt. Die App sortiert alte Dateien auf dem Bildschirm "Alte Dateien" außerdem in Gruppen:

- Downloads
- Screenshots
- WhatsApp-Medien
- APKs
- Weitere alte Dateien

Alte Fotos, Videos und Musik in Ordnern wie DCIM, Pictures, Movies und Music bleiben aus "Weitere alte Dateien" heraus, denn ein altes Urlaubsfoto ist kein Datenmüll. Die App braucht außerdem einen Scan, um die echten Daten zu lesen, und sie verschiebt gelöschte Dateien für 7 Tage in den Papierkorb.

Kopieren oder Bearbeiten ändert das Datum einer Datei, deshalb kann eine alte Datei neu aussehen. Für exakte Kopien siehe [doppelte Dateien auf Android finden](../find-duplicate-files-on-android/).

An interactive calculator is on the web page: https://apps.schimpf.es/ad-free-storage-analyzer/de/old-file-age-calculator/
