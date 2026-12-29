# Wann ist mein nächster Service fällig? Datum und km

> Berechne die nächste Auto-Wartung aus Kilometern und Monaten, je nachdem, was zuerst eintritt, und lass dich erinnern.

- Web: https://werkalio.com/car-maintenance-digital-service-book/de/car-service-reminder/
- App: Serviceheft: Auto-Wartung, https://werkalio.com/car-maintenance-digital-service-book/de/index.md
Die meisten Serviceintervalle haben zwei Grenzen, etwa „15.000 km oder 12 Monate“. Fällig ist der Service, sobald die erste davon erreicht ist. Wer viel fährt, erreicht zuerst die Kilometer; steht das Auto meistens, kommt zuerst das Datum.

## Nächsten Service berechnen

Nimm das Intervall aus deinem Bordbuch. Gib ein, wann die Arbeit zuletzt gemacht wurde und wie viele Kilometer das Auto heute hat. Ein älterer Kilometerstand ist freiwillig und passt die Schätzung an dein Fahrverhalten an.

An interactive calculator is on the web page: https://werkalio.com/car-maintenance-digital-service-book/de/car-service-reminder/

## So wird das Datum berechnet

**Nach Zeit:** Zum Datum des letzten Service werden die Monate addiert. Gibt es den Tag im Zielmonat nicht, gilt der letzte Tag des Monats. Ein Monat nach dem 31. Januar ist also Ende Februar.

**Nach Strecke:**

1. Fälliger Kilometerstand = Kilometerstand beim letzten Service + Streckenintervall.
2. Verbleibende Strecke = fälliger Kilometerstand − Kilometerstand heute.
3. Verbleibende Tage = verbleibende Strecke ÷ Strecke, die du pro Tag fährst, abgerundet.

Dein Termin ist das frühere der beiden Daten. Hast du den Kilometerstand schon überschritten, ist der Service überfällig, auch wenn das Datum noch in der Zukunft liegt.

## Wie weit fährst du pro Tag?

Nimm zwei Kilometerstände aus dem letzten Jahr, die mindestens 14 Tage auseinanderliegen, und teile die Strecke dazwischen durch die Zahl der Tage. Ohne solche Werte rechnet der Rechner mit 12.000 km im Jahr, also etwa 33 km am Tag. Dieses Datum ist nur eine grobe Schätzung.

Die App Service Book rechnet genauso. Bei mehr als zwei Kilometerständen legt sie eine Trendlinie durch alle Werte der letzten 365 Tage, sodass eine ungewöhnliche Woche weniger ins Gewicht fällt.

### Beispiel

Der letzte Ölwechsel war am 1. März 2026 bei 40.000 km. Das Intervall ist 15.000 km oder 12 Monate. Am 1. September 2026 zeigt das Auto 50.000 km und ist in diesen 184 Tagen 10.000 km gefahren, also etwa 54 km am Tag.

- Nach Zeit: 1. März 2027.
- Nach Strecke: Es bleiben 5.000 km, das sind 92 Tage, also der 2. Dezember 2026.

Die Strecke kommt zuerst, der Ölwechsel ist also am 2. Dezember 2026 fällig.

## Prüftermine für Pkw

Die Termine der Hauptuntersuchung legt das Gesetz fest, unabhängig von deinem Serviceplan.

| Prüfung | Erste Prüfung | Danach | Quelle |
|---|---|---|---|
| HU / TÜV (Deutschland) | 36 Monate nach der Erstzulassung | Alle 24 Monate | § 29 StVZO, Anlage VIII |
| MOT (Großbritannien) | Bis zum 3. Jahrestag der Zulassung | Jedes Jahr | GOV.UK, „Getting an MOT“ |
| ITV (Spanien, private Pkw) | Nach 4 Jahren | Alle 2 Jahre bis 10 Jahre, dann jedes Jahr | Real Decreto 920/2017 |

Für Nordirland, Motorräder, Taxis, Transporter und andere Klassen können andere Regeln gelten. Sieh in deinen Fahrzeugpapieren nach oder frag die oben genannte Stelle.

## Erinnerungen, die funktionieren

Für ein festes Datum reicht ein Kalendereintrag, er verschiebt sich aber nicht, wenn du mehr fährst als sonst. Die Android-App Serviceheft: Auto-Wartung (Service Book) berechnet die Termine aus den eingetragenen Kilometerständen neu.

- Ein neues Fahrzeug bekommt einen typischen Serviceplan, gerechnet ab dem Tag, an dem du es anlegst. Trage für jeden Punkt „Zuletzt erledigt am“ und den Kilometerstand aus deinen Rechnungen ein, sonst liegen die ersten Termine zu spät.
- Erinnerungen kommen 30, 7 und 0 Tage vorher um 9:00 Uhr. Du kannst einen kürzeren Vorlauf oder eine andere Uhrzeit wählen.
- Die Erinnerungen entstehen auf dem Handy und funktionieren offline. Push auf mehreren Geräten und E-Mail brauchen einen bezahlten Tarif.
- Die App verfolgt auch die Hauptuntersuchung und die Verlängerung der Versicherung.

Eine Erinnerung nach Strecke ist nur so genau wie dein Kilometerstand. Jeder eingetragene Tankvorgang zählt als Messwert; siehe [wie du ein Serviceheft fürs Auto führst](../car-maintenance-log/).
