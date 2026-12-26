# Betriebsstundenzähler Überlauf und Tausch: Rechner

> Gesamte Betriebsstunden oder km nach Überlauf oder Tausch des Zählers berechnen und sehen, wie viel bis zur nächsten Wartung bleibt.

- Web: https://werkalio.com/equipment-maintenance-manager/de/hour-meter-rollover-calculator/
- App: Maschinenwartung: Wartungsbuch, https://werkalio.com/equipment-maintenance-manager/de/index.md
## So wird die Summe berechnet

Nach einem Überlauf oder Zählertausch weichen die Zahl auf dem Zähler und die Gesamtsumme der Maschine voneinander ab. Der Rechner merkt sich einen Zuschlag und addiert ihn zu jedem späteren Stand.

- Gesamtsumme = Zahl auf dem Zähler jetzt + Zuschlag
- Übergelaufen: Zuschlag = frühere Zuschläge + die Zahl, bei der der Zähler neu beginnt
- Getauscht: Zuschlag = frühere Zuschläge + letzte Zahl des alten Zählers

Lässt du die Überlaufzahl leer oder gibst eine ein, die nicht über dem letzten Stand liegt, nimmt der Rechner die nächste Zehnerpotenz über diesem Stand: 10.000 nach 9.940 oder 100.000 nach 99.980.

## Rechenbeispiel

Der vierstellige Zähler eines Häckslers zeigte 9.940 Stunden. Jetzt zeigt er 35. Frühere Überläufe gab es nicht, und bei einer Gesamtsumme von 10.050 ist eine Wartung fällig.

1. Nächste Zehnerpotenz über 9.940: 10.000.
2. Zuschlag: 0 + 10.000 = 10.000.
3. Gesamtsumme: 35 + 10.000 = 10.035 Stunden.
4. Rest bis zur Wartung: 10.050 − 10.035 = 15 Stunden.

Wäre der Zähler stattdessen getauscht worden, wäre der Zuschlag 9.940 und die Summe 35 + 9.940 = 9.975 Stunden, mit 75 Reststunden.

## Prüfe das, bevor du dich auf die Summe verlässt

- Bei einem Ersatzzähler wird angenommen, dass er bei null begonnen hat. Bei einem gebrauchten Zähler zieh die Zahl ab, die er beim Einbau gezeigt hat.
- Manche Zähler springen bei einer Zahl um, die keine Zehnerpotenz ist. Schlag sie in der Betriebsanleitung nach und gib sie ein.
- Eine niedrigere Zahl kann auch ein Tippfehler sein. Lies den Zähler noch einmal ab, bevor du Tausende Stunden addierst.
- Ein Ersatzzähler, der schon eine höhere Zahl als der alte zeigt, sieht wie normale Nutzung aus. Diesen Fall korrigierst du von Hand.

## Was die App darüber hinaus abdeckt

Die App Maschinenwartung fragt „Übergelaufen“ oder „Getauscht“, wenn du einen niedrigeren Stand als den letzten speicherst, und behält den Zuschlag für diese Maschine. Du tippst also nur ein, was der Zähler zeigt. Sie kann zum Zählerstand ein Foto vom Zähler speichern und vergleicht die Gesamtsumme mit dem Zählerintervall jeder Arbeit.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/de/hour-meter-rollover-calculator/
