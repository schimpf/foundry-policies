# Kostenvoranschlag Sanitär: Summe, Steuer, Anzahlung

> Positionen eines Kostenvoranschlags Sanitär addieren, nur steuerpflichtige besteuern und Gesamtsumme und Anzahlung sehen. Rundet wie die App.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/de/plumbing-estimate-total-calculator/
- App: Plumber Invoice: Installateur, https://apps.schimpf.es/offline-plumber-invoice-app/de/index.md
## So wird die Gesamtsumme berechnet

Ein Kostenvoranschlag Sanitär ist eine Liste von Positionen. Jede Position ist eine Menge mal Einzelpreis, und Sie markieren jede Position als steuerpflichtig oder nicht. Die Gesamtsumme ergibt sich in vier Schritten.

1. Positionssumme = Menge × Einzelpreis, kaufmännisch auf den Cent gerundet.
2. Zwischensumme = Summe aller Positionssummen.
3. Sales Tax = Summe der steuerpflichtigen Positionssummen × Steuersatz, kaufmännisch auf den Cent gerundet.
4. Gesamtsumme = Zwischensumme + Steuer. Anzahlung = Gesamtsumme × Anzahlung in Prozent, kaufmännisch gerundet.

Mengen können bis zu 3 Nachkommastellen haben, also gehen 2,5 Stunden ebenso wie 12,375 m. Die Steuer wird einmal auf die ganze steuerpflichtige Summe gerechnet und deshalb nur einmal gerundet.

## Probieren Sie es aus

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/de/plumbing-estimate-total-calculator/

Der Rechner nimmt Dezimalzahlen mit Punkt (1.20) und rechnet in US-Dollar mit der Sales Tax, der Verkaufssteuer der US-Bundesstaaten.

## Rechenbeispiel: neue Leitungen im Bad

| Position | Menge | Einzelpreis | Steuerpflichtig | Positionssumme |
|----------|-------|-------------|-----------------|----------------|
| PEX-Rohr, 3/4 Zoll | 100 m | 1,20 $ | ja | 120,00 $ |
| Fittings und Ventile | 1 | 292,00 $ | ja | 292,00 $ |
| Arbeitszeit | 6 Std. | 50,00 $ | nein | 300,00 $ |

- Zwischensumme: 712,00 $
- Steuerpflichtige Summe: 120,00 $ + 292,00 $ = 412,00 $
- Steuer 8,25 %: 412,00 $ × 0,0825 = 33,99 $
- Gesamtsumme: 745,99 $
- Anzahlung 30 %: 223,797 $, gerundet 223,80 $
- Offen nach der Anzahlung: 522,19 $

Markieren Sie die Arbeitszeit als steuerpflichtig, steigt die Steuer auf 58,74 $ und die Gesamtsumme auf 770,74 $. Ob Arbeitszeit steuerpflichtig ist, hängt vom Bundesstaat und von der Art der Arbeit ab. Fragen Sie die Steuerbehörde Ihres Bundesstaates.

## Was der Rechner nicht berücksichtigt

- Er hat drei Positionen. Ein echter Kostenvoranschlag hat oft zehn oder mehr.
- Er wählt keine Preise aus einer Liste und schlägt keinen Aufschlag auf Ihren Einkaufspreis.
- Er nimmt einen gemeinsamen Steuersatz (Bundesstaat, Bezirk und Stadt zusammen).
- Er speichert weder Kunde noch Adresse noch Unterschrift.
- Er speichert nichts. Schließen Sie die Seite, sind die Zahlen weg.

## Vom Kostenvoranschlag zur Rechnung in der App

Offline Plumber Invoice App erstellt den Kostenvoranschlag Sanitär für Installateure, die allein arbeiten, und nutzt diese Regeln. Sie fügen Positionen aus Ihrer Preisliste Sanitär hinzu oder tippen freien Text. Steuer und Anzahlung ändern sich beim Tippen. Der Kunde unterschreibt mit dem Finger auf dem Bildschirm, und ein Tipp macht aus dem unterschriebenen Kostenvoranschlag eine Rechnung mit denselben Positionen.

Die App funktioniert ohne Empfang. Sie erstellen den Kostenvoranschlag im Keller und senden das PDF später aus dem Postausgang.
