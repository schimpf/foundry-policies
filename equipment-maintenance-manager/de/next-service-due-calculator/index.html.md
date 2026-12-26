# Nächste Wartung berechnen: Stunden oder Datum zuerst?

> Wartungsintervall in Tagen und Stunden oder km eingeben: Was kommt zuerst, an welchem Datum, und ist die Maschine überfällig?

- Web: https://werkalio.com/equipment-maintenance-manager/de/next-service-due-calculator/
- App: Maschinenwartung: Wartungsbuch, https://werkalio.com/equipment-maintenance-manager/de/index.md
## So wird gerechnet

Ein Wartungsintervall wie „alle 100 Stunden oder 180 Tage“ hat zwei Grenzen, und die Wartung ist bei der fällig, die du zuerst erreichst.

- Fälligkeitsdatum = Datum der letzten Wartung + Intervall in Tagen
- Fälliger Zählerstand = Zählerstand gesamt bei der letzten Wartung + Zählerintervall
- Zählerrest = fälliger Zählerstand − Zählerstand gesamt jetzt
- Erwartetes Zählerdatum = heute + (Zählerrest ÷ Durchschnitt pro Tag, aufgerundet)

Die Wartung ist überfällig, sobald das Fälligkeitsdatum vorbei ist oder der Zählerrest null oder kleiner ist. Am Fälligkeitsdatum selbst ist sie heute fällig und noch nicht überfällig.

## Rechenbeispiel

Heute ist der 1. April 2027. Ein Mäher wurde zuletzt am 2. November 2026 bei 400 Stunden gewartet. Das Intervall ist 100 Stunden oder 180 Tage, der Zähler zeigt jetzt 470, und der Mäher läuft im Schnitt 1,5 Stunden pro Tag.

1. Fälligkeitsdatum: 2. November 2026 + 180 Tage = 1. Mai 2027, das ist in 30 Tagen.
2. Fälliger Zählerstand: 400 + 100 = 500 Stunden.
3. Zählerrest: 500 − 470 = 30 Stunden.
4. Tage bis dahin: 30 ÷ 1,5 = 20, also etwa am 21. April 2027.

Die Stunden kommen zuerst, 10 Tage vor der Datumsgrenze. Bei einer Vorwarnung von 7 Tagen ist der Mäher noch im Plan.

## Die drei Arten der Vorwarnung

| Einstellung | Die Arbeit erscheint als bald fällig, wenn |
|---|---|
| Eine feste Zeit vorher | das Fälligkeitsdatum innerhalb deiner Tage liegt oder der Zählerrest innerhalb deiner Stunden oder km |
| Nach der tatsächlichen Nutzung | das erwartete Zählerdatum innerhalb deiner Tage liegt (eine Arbeit mit reiner Datumsgrenze nutzt das Datum) |
| Was früher kommt | eine der obigen Bedingungen zutrifft |

## Was der Rechner weglässt

Er prüft eine Arbeit nach der anderen und übernimmt deinen Durchschnitt, wie du ihn eingibst. Nimm das Intervall aus deiner Betriebsanleitung oder vom Hersteller. Das Ergebnis ist keine Sicherheits- oder Konformitätsgarantie.

Die App Maschinenwartung führt die Arbeiten für jede Maschine, berechnet den Durchschnitt aus den Zählerständen der letzten 60 Tage und zeigt, welche Maschinen überfällig, bald fällig oder im Plan sind. Eine erfasste Wartung setzt das neue Startdatum und den neuen Zählerstand. Arbeiten, die sich nach jeder Wartung wiederholen, brauchen das Pro-Abo.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/de/next-service-due-calculator/
