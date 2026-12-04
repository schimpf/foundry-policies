# Kostenvoranschlag Sanitär: Steuer und Anzahlung

> So rechnet ein Kostenvoranschlag Sanitär die Sales Tax auf steuerpflichtige Positionen, die Anzahlung und den offenen Betrag. Mit Beispiel.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/de/plumbing-quote-sales-tax-and-deposit/
- App: Plumber Invoice: Installateur, https://apps.schimpf.es/offline-plumber-invoice-app/de/index.md
## Die drei Zahlen im Kostenvoranschlag Sanitär

Ein Kostenvoranschlag Sanitär (auch Angebot genannt) endet mit drei Beträgen: Steuer, Gesamtsumme und Anzahlung. Sie hängen in fester Reihenfolge voneinander ab.

1. Addieren Sie alle Positionen. Jede Position ist Menge × Einzelpreis, auf den Cent gerundet. Das ist die Zwischensumme.
2. Addieren Sie nur die Positionen, die als steuerpflichtig markiert sind. Multiplizieren Sie diesen Betrag mit dem Steuersatz. Das ist die Steuer.
3. Zwischensumme plus Steuer ist die Gesamtsumme.
4. Multiplizieren Sie die Gesamtsumme mit dem Anzahlungssatz. Das ist die Anzahlung.
5. Gesamtsumme minus bisherige Zahlungen des Kunden ist der offene Betrag.

Offline Plumber Invoice App folgt genau dieser Reihenfolge. Gerundet wird kaufmännisch auf den Cent, aus 223,797 wird also 223,80.

## Probieren Sie es aus

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/de/plumbing-quote-sales-tax-and-deposit/

Der Rechner nimmt Dezimalzahlen mit Punkt (8.25) und rechnet in US-Dollar mit der Sales Tax, der Verkaufssteuer der US-Bundesstaaten.

## Rechenbeispiel: neue Leitungen im Bad

Der Auftrag hat diese Positionen:

| Position | Menge | Einzelpreis | Steuerpflichtig | Positionssumme |
|----------|-------|-------------|-----------------|----------------|
| PEX-Rohr, 3/4 Zoll | 100 m | 1,20 $ | ja | 120,00 $ |
| Fittings und Ventile | 1 | 292,00 $ | ja | 292,00 $ |
| Arbeitszeit | 6 Std. | 50,00 $ | nein | 300,00 $ |

- Zwischensumme: 120,00 $ + 292,00 $ + 300,00 $ = 712,00 $
- Steuerpflichtige Summe: 120,00 $ + 292,00 $ = 412,00 $
- Steuer 8,25 %: 412,00 $ × 0,0825 = 33,99 $
- Gesamtsumme: 712,00 $ + 33,99 $ = 745,99 $
- Anzahlung 30 %: 745,99 $ × 0,30 = 223,797 $, gerundet 223,80 $
- Offen nach der Anzahlung: 745,99 $ − 223,80 $ = 522,19 $

Der Steuersatz ist ein einzelner Gesamtsatz, wie er in Ihrer örtlichen Steuertabelle steht (Bundesstaat plus Bezirk plus Stadt). Die App nimmt einen Satz pro Dokument.

## Steuer auf die Positionen, nicht auf die Gesamtsumme

Die Steuer gilt für die steuerpflichtige Summe. Im Beispiel ergäbe die Steuer auf die vollen 712,00 $ den Betrag 58,74 $, das sind 24,75 $ zu viel. Ob Arbeitszeit steuerpflichtig ist, hängt vom Bundesstaat und von der Art der Arbeit ab. Manche Staaten besteuern Reparaturarbeit, andere nur Material, und manche behandeln Neubau anders als Reparatur. Schlagen Sie die Regel für Ihren Bundesstaat auf der Website der staatlichen Steuerbehörde nach oder fragen Sie Ihren Steuerberater, bevor Sie Ihre Positionen anlegen.

In der App hat jede Position ein eigenes Kästchen für steuerpflichtig. Artikel der Preisliste, die als Arbeit markiert sind, starten als nicht steuerpflichtig, alle anderen als steuerpflichtig. Beides lässt sich in der Position ändern. Jeder Kostenvoranschlag hat seinen eigenen Steuersatz und Anzahlungssatz, und ein neuer Kostenvoranschlag übernimmt die Standardwerte aus Ihrem Firmenprofil.

## Die Anzahlung ist ein Anteil der Gesamtsumme

Der Anzahlungssatz gilt für die Gesamtsumme inklusive Steuer. 30 % Anzahlung auf 745,99 $ sind 223,80 $. Kassieren Sie sie bei größeren Aufträgen, bevor Sie Material bestellen oder anfangen.

Die Anzahlung hat kein eigenes Dokument. Wenn Sie sie kassieren, erfassen Sie sie als Zahlung auf die Rechnung, mit Datum und Zahlungsart: bar, Scheck oder andere. Die Rechnung zeigt dann den offenen Betrag. Im Beispiel bleiben nach einer zweiten Zahlung von 200,00 $ per Scheck noch 322,19 $.

## Vom Kostenvoranschlag zur Installateur Rechnung

- Ein Kostenvoranschlag ohne Positionen oder mit einer Position ohne Preis lässt sich nicht unterschreiben.
- Steuer und Anzahlung ändern sich beim Tippen.
- Eine Zahlung über dem offenen Betrag lässt sich nicht erfassen.
- Sobald der Kunde mit dem Finger unterschreibt, ist der Kostenvoranschlag gesperrt. Ein Tipp macht daraus eine Rechnung, und die Positionen werden übernommen.
- Der Rechnungsstatus wechselt nach der ersten Zahlung auf Partially paid (teilweise bezahlt) und auf Paid (bezahlt), wenn die Zahlungen die Gesamtsumme decken.

Wie Sie zuerst den Preis eines Teils festlegen, steht unter [Aufschlag-Formel und Tabelle für Sanitärteile](../plumbing-markup-calculator/).

Die App funktioniert ohne Empfang. Sie schreiben den Kostenvoranschlag im Keller, holen dort die Unterschrift und senden das PDF später aus dem Postausgang (Outbox).
