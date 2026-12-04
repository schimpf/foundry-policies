# Wire Gauge: AWG Rechner

> AWG Rechner: Kabelquerschnitt berechnen, Spannungsfall berechnen nach NEC

- Android-App, Gerrit Schimpf
- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/de/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.offlinewiregaugecalculator&hl=de
- Datenschutz: https://apps.schimpf.es/offline-wire-gauge-calculator/privacy/
- Tools
- Kontakt: apps@schimpf.es
- EN: https://apps.schimpf.es/offline-wire-gauge-calculator/index.md
- ES: https://apps.schimpf.es/offline-wire-gauge-calculator/es/index.md

## Über die App

Dieser AWG Rechner ermittelt die Leitergröße für einen Stromkreis nach den NEC-Regeln für Strombelastbarkeit, Spannungsfall und Leitungsschutz. Jedes Ergebnis nennt die Regel, die den Querschnitt bestimmt hat, sowie die NEC-Tabelle und die Ausgabe.

Sie können den Kabelquerschnitt berechnen, wo Sie ihn brauchen: am Verteiler, auf der Baustelle oder in der Werkstatt. Die Tabellen stecken in der App, deshalb funktioniert sie ohne Empfang. Voreingestellt ist NEC 2023, NEC 2020 ist einen Fingertipp entfernt. Die App merkt sich Ihre Wahl.

## Funktionen

### Querschnitt, maximale länge, maximale last

- Den Kabelquerschnitt berechnen Sie aus Last, Leitungslänge und Bedingungen. Das Ergebnis zeigt den Leiter und die nächste Standardgröße des Schutzschalters.
- Die maximale Länge zeigt, wie weit ein gewählter Leiter bei Ihrem Spannungsfall-Ziel reicht (Kabellänge maximal).
- Die maximale Last zeigt, wie viel Last ein gewählter Leiter über eine bestimmte Länge trägt.

### Was der nec rechner prüft

- Strombelastbarkeit der Leitung nach NEC Tabelle 310.16 (Rohr oder Kabel) und Tabelle 310.17 (freie Luft), für Kupfer und Aluminium. Das ergibt einen NEC Ampacity Rechner.
- Abminderung für Umgebungstemperatur und Anzahl stromführender Leiter.
- 125 Prozent bei Dauerlast, Grenzwerte für kleine Leiter nach 240.4(D) und Anschlusstemperatur nach 110.14(C).
- Nächste Standardgröße des Schutzschalters nach 240.6(A). Sie können eine eigene Größe eingeben oder einen vorhandenen Schalter gegen den Leiter prüfen.
- Den Spannungsfall berechnen Sie nach Kapitel 9 Tabelle 9 für AC, mit Leistungsfaktor und Rohr aus PVC, Aluminium oder Stahl, und nach Tabelle 8 für DC. Das Ziel ist auf 3 Prozent voreingestellt und lässt sich ändern.

### Für ac und dc

- AC einphasig oder dreiphasig, von 120 V bis 480 V.
- DC mit Voreinstellungen für 12 V und 24 V oder mit jeder Spannung, die Sie eingeben. So wird die App zum 12V 24V Kabel Rechner für Wohnmobil, Solaranlage und Batterie.
- Last in Ampere oder in Watt und Volt.
- Kupfer oder Aluminium, von 14 AWG bis 1000 kcmil. 18 und 16 AWG gibt es für DC.
- THHN, XHHW-2, NM-B und weitere Isolierungen, mit manueller Wahl der Temperaturspalte.
- Fuß oder Meter, Fahrenheit oder Celsius.

### Ihre ergebnisse

- Ergebnisse als Text teilen.
- Der Verlauf speichert Ihre letzten 10 Berechnungen. Antippen öffnet sie erneut.
- Ein Widget für den Startbildschirm zeigt die letzten 3 Ergebnisse.
- Die Referenztabelle rechnet AWG in mm² um und nennt den Widerstand, berechnet aus öffentlichen Formeln. Sie zeigt auch den AWG Kabelquerschnitt und die AWG Leitungsgröße.

### Datenschutz

Die App hat keine Internetberechtigung und fordert keine Berechtigungen an. Es gibt kein Konto und keine Analyse. Einstellungen und die letzten 10 Ergebnisse bleiben auf Ihrem Gerät.

### Nicht enthalten

Parallele Leitungen, die 83-Prozent-Regel für Wohnräume nach 310.12, Rohr- und Dosenfüllung, Motorlasten (PS) sowie ABYC- und Schiffstabellen.

Die Ergebnisse sind Schätzwerte. Prüfen Sie sie anhand der örtlichen Vorschriften und der zuständigen Behörde (AHJ).

NEC und NFPA 70 sind Marken der NFPA. Diese App steht in keiner Verbindung zur NFPA.

## Screenshots

- [max-length](https://apps.schimpf.es/offline-wire-gauge-calculator/screen-1.png)
- [history](https://apps.schimpf.es/offline-wire-gauge-calculator/screen-2.png)
- [reference](https://apps.schimpf.es/offline-wire-gauge-calculator/screen-3.png)

## Rechner

- [Wie lang darf mein 24V Kabel sein?](https://apps.schimpf.es/offline-wire-gauge-calculator/de/24v-wire-gauge-calculator/index.md): 24V Kabel Rechner: Kabellänge maximal je AWG Größe
- [Welche Schutzschaltergröße braucht meine Last?](https://apps.schimpf.es/offline-wire-gauge-calculator/de/breaker-size-calculator/index.md): Leitungsschutzschalter Größe berechnen nach NEC
- [Welcher Leitungsquerschnitt hält den Spannungsfall unter meinem Zielwert?](https://apps.schimpf.es/offline-wire-gauge-calculator/de/voltage-drop-calculator/index.md): Spannungsfall berechnen: Rechner für Leitungsquerschnitt

## Ratgeber

- [12V 24V Kabel Rechner: Kabelquerschnitt und Spannungsfall](https://apps.schimpf.es/offline-wire-gauge-calculator/de/12v-wire-size-voltage-drop/index.md): Kabelquerschnitt für 12V und 24V berechnen: Formel für den Spannungsfall, ein Rechenbeispiel und die maximale Kabellänge je AWG Größe.
- [AWG Kabelquerschnitt: AWG in mm² Tabelle und Rechner](https://apps.schimpf.es/offline-wire-gauge-calculator/de/awg-to-mm2-chart/index.md): AWG in mm² umrechnen: Tabelle mit Querschnitt, nächster Normgröße und Kupferwiderstand, dazu ein AWG Rechner für jede Größe und ein Rechenbeispiel.

## Häufige Fragen

### Was macht der AWG Rechner und NEC Rechner?

Er bestimmt den Kabelquerschnitt nach NEC Strombelastbarkeit (Tabellen 310.16 und 310.17), Spannungsfall und Schutzschalter-Regeln und zeigt, welche Grenze die Größe bestimmt hat. Dazu gibt er die nächste Standardgröße des Schutzschalters, die maximale Kabellänge für einen gewählten Leiter und die maximale Last für einen gewählten Leiter und eine Länge.

### Funktioniert die App ohne Internet?

Ja. Die NEC-Tabellen stecken in der App, und die App hat keine Internetberechtigung. Voreingestellt ist NEC 2023, NEC 2020 ist einen Fingertipp entfernt.

### Was ist nicht enthalten?

Nicht enthalten sind parallele Leitungen, die 83-Prozent-Regel für Wohnräume nach 310.12, Rohr- und Dosenfüllung, Motorlasten (PS) und ABYC-Schiffstabellen. Die Ergebnisse sind Schätzwerte und gelten nach NEC, nicht nach DIN VDE 0100. Prüfen Sie sie anhand der örtlichen Vorschriften und der zuständigen Behörde.

### Wo werden meine Daten gespeichert?

Ihre Einstellungen und die letzten 10 Berechnungen bleiben auf Ihrem Gerät. Die App hat kein Konto, keine Analyse und keine Werbung und sendet nichts an den Entwickler. Die Android-Sicherung kann Einstellungen und Verlauf enthalten, je nach Ihren Geräteeinstellungen.

### Muss ich etwas kaufen?

Nein. Alle Funktionen sind kostenlos, es gibt keine Werbung und kein Abo.

### Welche Android-Versionen werden unterstützt?

Android 8.0 (API 26) und neuer, auf Smartphones und Tablets.
