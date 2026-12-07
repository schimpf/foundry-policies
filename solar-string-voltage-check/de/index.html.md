# String Check: Stringrechner

> Stringrechner und Stringauslegung: Leerlaufspannung prüfen, PDF-Bericht

- Android-App, Gerrit Schimpf
- Web: https://apps.schimpf.es/solar-string-voltage-check/de/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.solarstringvoltagecheck&hl=de
- Datenschutz: https://apps.schimpf.es/solar-string-voltage-check/privacy/
- Tools
- Kontakt: apps@schimpf.es
- EN: https://apps.schimpf.es/solar-string-voltage-check/index.md
- ES: https://apps.schimpf.es/solar-string-voltage-check/es/index.md

## Über die App

String Check ist ein Stringrechner für Installateure und Planer. Modul und Wechselrichter wählen, die Modulanzahl pro String für jeden MPPT-Eingang einstellen, Auslegungstemperaturen eintragen und sofort sehen, ob der String passt.

Die App prüft die Stringauslegung direkt auf dem Smartphone: Leerlaufspannung (Voc) bei Kälte gegen die maximale Eingangsspannung des Wechselrichters, Vmp kalt und heiß gegen den MPPT-Bereich. Jede Prüfung zeigt bestanden oder durchgefallen mit der Reserve in Volt und Prozent. Die App ist eine Rechenhilfe. Die Werte mit den Datenblättern und den geltenden Vorschriften abgleichen.

## Funktionen

### Leerlaufspannung kalt, mpp-spannung heiss

- Leerlaufspannung bei Mindesttemperatur gegen die maximale Eingangsspannung des Wechselrichters
- Vmp kalt gegen das Maximum, Vmp heiß gegen das Minimum des MPPT-Bereichs
- Temperaturkorrektur mit den Koeffizienten aus dem Datenblatt (Standard -10 bis 40 °C, Zellerwärmung 30 °C)
- Ein Balken je Prüfung zeigt, wie nah der String am Grenzwert liegt

### Modulanzahl pro string

- Zeigt die minimale und die maximale Modulanzahl pro String für Modul und Wechselrichter
- Mit einem Tipp auf Übernehmen bekommt jeder MPPT-Eingang eine passende Länge
- Passt keine Länge, nennt das Ergebnis den Grenzwert, der sie verhindert
- Bis zu 60 Module pro String und 20 parallele Strings je MPPT-Eingang

### Stringauslegung nach nec 690.7 und iec

- NEC 690.7: Voc-Korrektur mit dem Datenblatt-Koeffizienten, ohne Koeffizient mit der Tabelle 690.7(A) bis -40 °C
- IEC: Koeffizient und optionaler Sicherheitszuschlag auf Voc kalt
- Standardnorm einmal in den Einstellungen festlegen oder je Prüfung ändern

### Modul- und wechselrichtervorlagen

- Eingebaute Module und Wechselrichter von JA Solar, Trina Solar, LONGi, Canadian Solar, Qcells, Jinko, Fronius, SMA, Huawei und Growatt
- Eigene Einträge mit Voc, Vmp, Isc, Imp, Temperaturkoeffizienten, MPPT-Bereich und Startspannung
- Die eingebauten Werte sind typische Datenblattwerte. Vor dem Einbau mit dem Datenblatt des genauen Modells vergleichen

### Pdf-bericht

- PDF mit Geräten, Temperaturen, allen Werten, Grenzen und Reserven teilen oder speichern
- Berichte tragen ein Wasserzeichen. Pro, gekauft in Google Play, entfernt es und setzt Firmenname und Logo in jeden Bericht

### Auf der baustelle

- Gespeicherte Prüfungen mit Suche, um die Stringplanung von letzter Woche wieder zu öffnen
- Widget für den Startbildschirm mit der letzten Prüfung und ihrem Ergebnis
- Temperaturen in °C oder °F, Layouts für Smartphone und Tablet, helles und dunkles Design
- Kein Konto und keine Nutzungsanalyse. Die App hat keine Internetberechtigung

## Screenshots

- [Result with margins](https://apps.schimpf.es/solar-string-voltage-check/screen-1.png)
- [Voltage range per MPPT](https://apps.schimpf.es/solar-string-voltage-check/screen-2.png)
- [Editor with suggestion](https://apps.schimpf.es/solar-string-voltage-check/screen-3.png)
- [Saved checks](https://apps.schimpf.es/solar-string-voltage-check/screen-4.png)
- [Presets](https://apps.schimpf.es/solar-string-voltage-check/screen-5.png)
- [Settings and standard](https://apps.schimpf.es/solar-string-voltage-check/screen-6.png)

## Rechner

- [Wie hoch ist die Leerlaufspannung meines Strings bei Kälte?](https://apps.schimpf.es/solar-string-voltage-check/de/cold-voc-temperature-correction-calculator/index.md): Voc Rechner: Leerlaufspannung bei Kälte berechnen
- [Wie viele Module darf ein String haben?](https://apps.schimpf.es/solar-string-voltage-check/de/max-modules-per-string-calculator/index.md): Maximale Stringgröße: Module pro String berechnen
- [NEC-Tabelle oder Datenblatt-Koeffizient für Voc bei Kälte?](https://apps.schimpf.es/solar-string-voltage-check/de/nec-table-or-coefficient-calculator/index.md): NEC 690.7: Tabelle oder Voc-Koeffizient im Vergleich

## Ratgeber

- [NEC 690.7 Stringauslegung: Voc-Tabelle und Faktoren](https://apps.schimpf.es/solar-string-voltage-check/de/nec-690-7-string-sizing/index.md): NEC 690.7 Korrekturfaktoren für Voc mit Tabelle 690.7(A), Koeffizientenmethode und Rechenbeispiel zur Stringauslegung.
- [Stringrechner PV: Voc, Vmp und MPPT-Spannung prüfen](https://apps.schimpf.es/solar-string-voltage-check/de/pv-string-calculator/index.md): Stringrechner für Photovoltaik: Voc kalt, Vmp heiß und maximale Modulanzahl pro String berechnen, mit Formeln und Rechenbeispiel.

## Häufige Fragen

### Was prüft die App?

Sie prüft einen PV-String gegen den Wechselrichter: Voc kalt gegen die maximale Eingangsspannung, Vmp kalt gegen die Obergrenze des MPPT-Bereichs und Vmp heiß gegen die Untergrenze. Jede Prüfung zeigt bestanden oder durchgefallen mit der Reserve in Volt und Prozent.

### Was macht die App nicht?

Sie dimensioniert keine Kabel, berechnet keinen Spannungsfall und plant keine ganze Anlage. Sie ist eine Rechenhilfe, die Werte mit den Datenblättern und den geltenden Vorschriften abgleichen.

### Funktioniert die App offline, und wo bleiben meine Daten?

Ja. Die App hat keine Internetberechtigung, kein Konto und keine Nutzungsanalyse. Prüfungen, Vorlagen und eigene Einträge bleiben auf dem Gerät, nur ein PDF, das du teilst, verlässt es.

### Was ist kostenlos und was kostet etwas?

Prüfungen, Vorlagen und PDF-Export sind kostenlos, die Berichte tragen aber ein Wasserzeichen. Pro ist ein einmaliger Kauf in Google Play, der das Wasserzeichen entfernt und Firmenname und Logo in jeden Bericht setzt.

### Welche Android-Versionen werden unterstützt?

Android 8.0 (API 26) und neuer, auf Smartphones und Tablets.

### Kann ich eigene Module und Wechselrichter verwenden?

Ja. Aus den eingebauten Vorlagen wählen (JA Solar, Trina Solar, LONGi, Canadian Solar, Qcells, Jinko, Fronius, SMA, Huawei, Growatt) oder eigene Einträge mit Voc, Vmp, Isc, Imp, Temperaturkoeffizienten und MPPT-Bereich anlegen. Die eingebauten Werte sind typische Datenblattwerte, mit dem genauen Modell abgleichen.
