# Nettoumsatz: Play Console Statistiken nach Gebühren

> So berechnest du den Nettoumsatz deiner Google-Play-App nach Steuer, Servicegebühr und Umrechnung, mit Rechenbeispiel und Rechner.

- Web: https://apps.schimpf.es/android-developer-manager/de/app-revenue-tracker-net-revenue/
- App: Dev: Play Console Statistiken, https://apps.schimpf.es/android-developer-manager/de/index.md
## Was Nettoumsatz bei einer Google-Play-App bedeutet

Der Verkaufsbericht in der Play Console listet jede Bestellung mit dem Betrag auf, den der Käufer bezahlt hat. Du behältst weniger als diesen Betrag. Zuerst geht die Steuer ab, dann Googles Servicegebühr, und der Rest kommt in deiner Auszahlungswährung an.

Eine Umsatzübersicht sollte die letzte Zahl zeigen. Developer Manager macht das für jede App in deinem Konto: Von jedem Verkauf gehen Steuer und Gebühr ab, danach rechnet die App in die Währung um, die du gewählt hast. Der Nettoumsatz in der App ist das, was nach beidem übrig bleibt.

## Die Formel

Pro App, pro Tag und pro Verkaufswährung addiert die App die Bestellungen und Erstattungen des Tages und rechnet dann so:

1. Netto ohne Steuer = berechneter Betrag minus eingezogene Steuern.
2. Servicegebühr = Netto ohne Steuer mal 15 Prozent, gerundet auf die kleinste Währungseinheit (Rundung zur geraden Zahl).
3. Nettoumsatz = Netto ohne Steuer minus Servicegebühr.
4. Umgerechneter Nettoumsatz = Nettoumsatz mal Referenzkurs der Europäischen Zentralbank vom Verkaufstag.

Der Verkaufsbericht hat keine Spalte für die Gebühr, deshalb ist der Wert von 15 Prozent eine Schätzung. Es ist die Play-Servicegebühr für die ersten 1 Million USD Jahreseinnahmen (Quelle: Google Play Console Hilfe, "Servicegebühren"). Darüber oder bei anderen Produktarten kann deine tatsächliche Gebühr abweichen. Den endgültigen Wert findest du in den Auszahlungsberichten der Play Console.

Beträge liegen als ganze Cent (kleinste Währungseinheit) vor, damit ein Tag mit vielen kleinen Bestellungen exakt aufgeht.

## Rechenbeispiel

Eine Bestellung über 11,90 EUR, darin 1,90 EUR Umsatzsteuer (19 Prozent), und du siehst deine Statistiken in USD zum Kurs von 1,10 USD pro EUR.

| Schritt | Rechnung | Ergebnis |
|---|---|---|
| Berechneter Betrag | aus dem Verkaufsbericht | 11,90 EUR |
| Eingezogene Steuern | aus dem Verkaufsbericht | 1,90 EUR |
| Netto ohne Steuer | 11,90 - 1,90 | 10,00 EUR |
| Servicegebühr | 10,00 x 15 % | 1,50 EUR |
| Nettoumsatz | 10,00 - 1,50 | 8,50 EUR |
| Umgerechnet | 8,50 x 1,10 | 9,35 USD |

Der Kurs im Beispiel ist erfunden. Die App nimmt den echten EZB-Kurs vom Tag der Bestellung, damit ein Verkauf seinen Wert in deiner Währung behält, auch wenn sich der Wechselkurs später ändert.

## Selbst ausprobieren

An interactive calculator is on the web page: https://apps.schimpf.es/android-developer-manager/de/app-revenue-tracker-net-revenue/

Der Rechner geht dieselben Schritte wie die App. Ändere die Gebühr, wenn dein Konto einen anderen Satz hat.

## Erstattungen

Eine Erstattung zieht ihren Betrag an dem Tag ab, an dem der Bericht sie aufführt. Das kann ein anderer Tag sein als der des ursprünglichen Verkaufs. Die Erstattung mindert den berechneten Betrag und die Steuer um dieselben Beträge, die der Bericht zeigt. Ein Tag kann deshalb unter null enden, wenn eine große Erstattung auf einen ruhigen Tag fällt.

## Welche Währungen möglich sind

In den Einstellungen kannst du eine von 31 Währungen wählen: AUD, BGN, BRL, CAD, CHF, CNY, CZK, DKK, EUR, GBP, HKD, HUF, IDR, ILS, INR, ISK, JPY, KRW, MXN, MYR, NOK, NZD, PHP, PLN, RON, SEK, SGD, THB, TRY, USD und ZAR. Das sind die Währungen, die die EZB über Frankfurter veröffentlicht. Die App startet mit der Währung deiner Geräteregion und nimmt USD, wenn die Region kein Land enthält.

Währungen ohne Nachkommastellen, wie JPY und KRW, rechnet die App mit null Dezimalstellen.

## Woher die Zahlen von heute kommen

Google aktualisiert die Verkaufsberichte etwa einmal am Tag. "Heute" in der App ist der neueste Tag in den Berichten. Die Zahl für den aktuellen Kalendertag kann deshalb bis zum nächsten Bericht unvollständig sein. Die App prüft jede Stunde auf neue Berichte.

## Alle deine Apps im Blick

Developer Manager liest deine Play-Berichte, berechnet den Nettoumsatz pro App und für das ganze Portfolio und zeigt heute, die letzten 30 Tage und die Veränderung gegenüber dem 7-Tage-Schnitt. Die App ist eine Entwickler-Übersicht für Play Console Statistiken auf dem Smartphone, und das Widget zeigt Nettoumsatz und Installationen von heute. Wie ein Verkaufsalarm funktioniert, erfährst du unter [Verkaufsalarm und Prozentformel](../sales-spike-alerts-percent-formula/).
