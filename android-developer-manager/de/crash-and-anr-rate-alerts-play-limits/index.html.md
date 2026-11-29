# Absturzrate und ANR Rate: Alarm und Play-Grenzwerte

> Die Play-Grenzwerte für Absturzrate (1,09 %) und ANR Rate (0,47 %), so liest du sie und stellst Alarme für deine Apps ein.

- Web: https://apps.schimpf.es/android-developer-manager/de/crash-and-anr-rate-alerts-play-limits/
- App: Dev: Play Console Statistiken, https://apps.schimpf.es/android-developer-manager/de/index.md
## Die Grenzwerte von Google Play

Google Play misst die Stabilität jeder App in Android Vitals. Zwei Werte entscheiden, ob eine App als "schlechtes Verhalten" gilt, was ihre Sichtbarkeit in Google Play verringern kann:

| Messwert | Gesamtgrenze | Grenze pro Gerätemodell |
|---|---|---|
| Vom Nutzer bemerkte Absturzrate | 1,09 Prozent | 8 Prozent |
| Vom Nutzer bemerkte ANR Rate | 0,47 Prozent | 8 Prozent |

Quelle: Android-Entwicklerdokumentation, "Android vitals: bad behavior thresholds". Google kann diese Werte ändern, prüfe deshalb auf dieser Seite die aktuellen Zahlen.

## Was die Raten bedeuten

- Die Absturzrate ist der Anteil der täglich aktiven Nutzer, die mindestens einen für sie spürbaren Absturz in der App hatten.
- Die ANR Rate ist der Anteil der täglich aktiven Nutzer, bei denen mindestens einmal der Dialog "App reagiert nicht" (ANR) erschien. Er erscheint, wenn die App den Hauptthread zu lange blockiert.

Beide Raten zählen Nutzer. Ein Nutzer mit fünf Abstürzen an einem Tag zählt einmal.

## Rechenbeispiel

Eine App hat 20.000 täglich aktive Nutzer.

| Messwert | Betroffene Nutzer | Rate | Gegen den Grenzwert |
|---|---|---|---|
| Abstürze | 250 | 250 / 20.000 = 1,25 Prozent | über 1,09 |
| ANRs | 80 | 80 / 20.000 = 0,40 Prozent | unter 0,47 |

Der Grenzwert in Nutzern liegt bei 218 für Abstürze (1,09 Prozent von 20.000, abgerundet) und bei 94 für ANRs (0,47 Prozent). Diese App liegt bei Abstürzen 32 Nutzer über dem Grenzwert und bei ANRs 14 Nutzer darunter.

```
Absturz  1,25 |##########################| über   (Grenze 1,09)
ANR      0,40 |#########################   | unter  (Grenze 0,47)
```

## So funktioniert der Alarm in der App

Developer Manager liest die vom Nutzer bemerkten Absturz- und ANR-Raten aus der Play Reporting API und vergleicht jede App mit deinen Schwellenwerten.

- Ein Alarm löst aus, wenn die Rate höher als der Schwellenwert ist. Eine Rate gleich dem Schwellenwert löst nicht aus.
- Standard sind die Play-Grenzwerte: 1,09 Prozent bei Abstürzen und 0,47 Prozent bei ANRs.
- Du kannst einen eigenen Schwellenwert zwischen 0,1 und 10 Prozent setzen, zum Beispiel 0,8 Prozent, um ein Problem vor dem Play-Grenzwert zu erfahren.
- Ein Alarm löst einmal pro Berichtsdatum aus und danach erst wieder nach der Sperrzeit (1 bis 72 Stunden, Standard 12).
- Liegt eine Rate über dem Grenzwert, markiert die App sie in der App-Liste und im App-Detail.

Alarme bei Absturzrate und ANR Rate aus einem Abgleich kommen zusammen mit Verkaufsalarmen in einer Zusammenfassung, damit eine schlechte Version deine Benachrichtigungen nicht überflutet.

## Was du nach einem Alarm tust

1. Öffne das App-Detail und sieh nach, welche Rate über dem Grenzwert liegt.
2. Öffne Android Vitals in der Play Console und sieh dir die Cluster an, die ähnliche Stacktraces zusammenfassen.
3. Vergleiche das Datum mit deiner letzten Version.
4. Behebe zuerst den größten Cluster. Oft betrifft ein einzelner Cluster die meisten Nutzer.
5. Prüfe die Rate nach dem nächsten Bericht erneut. Die Play-Daten kommen verzögert, ein Fix kann einige Tage brauchen, bis er sichtbar wird.

## Eigenen Schwellenwert wählen

Der Play-Grenzwert ist der Punkt, an dem Google eingreift. Ein Alarm bei diesem Wert kommt spät. Bei der Beispiel-App hätte ein Schwellenwert von 0,8 Prozent für Abstürze schon bei 160 betroffenen Nutzern ausgelöst, weit vor den 218 Nutzern des Grenzwerts. Ein niedrigerer Schwellenwert bedeutet mehr Alarme bei Apps mit wenigen Nutzern, weil dort schon eine Handvoll Abstürze die Rate stark verschiebt. Bei einer kleinen App bleib bei den Standardwerten und sieh dir den Verlauf im App-Detail an.

## Warum die Daten nicht sofort da sind

Play Vitals sind nicht live. Die Rate eines Tages ist erst vollständig, wenn Google sie verarbeitet hat, und die App gleicht stündlich ab. Ein fehlender Wert erscheint als Strich, wenn Play keine Daten hat, zum Beispiel bei einer App mit sehr wenigen Nutzern.

## Auch Verkaufsalarm

Installationen und Umsatz haben eigene Alarme. Lies dazu [wie der Verkaufsalarm berechnet wird](../sales-spike-alerts-percent-formula/) und [den Nettoumsatz nach Gebühren](../app-revenue-tracker-net-revenue/).

## Alarm bei Absturzrate und ANR Rate auf dem Smartphone

Developer Manager zeigt dir Play Console Statistiken für jede App, die du veröffentlichst, mit Alarm bei Absturzrate und ANR Rate und einer Play-Console-Übersicht in einer Liste. Stell deine Schwellenwerte in den Einstellungen ein, und die App vergleicht jeden neuen Bericht damit.
