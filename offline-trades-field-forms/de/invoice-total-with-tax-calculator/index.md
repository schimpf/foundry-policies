# Handwerker Rechnung mit MwSt berechnen: Rechner

> Gesamtbetrag von Angebot und Rechnung berechnen, mit Zwischensumme, MwSt, Rabatt und Runden, einem Rechenbeispiel und einem kleinen Rechner.

- Web: https://apps.schimpf.es/offline-trades-field-forms/de/invoice-total-with-tax-calculator/
- App: Field Forms: Arbeitsberichte, https://apps.schimpf.es/offline-trades-field-forms/de/index.md
Rechnungen gehen oft im Kleinen schief, etwa wenn die Steuer auf die falsche Summe gerechnet wird, ein Rabatt doppelt abgezogen wird oder ein Rundungscent dafür sorgt, dass der Gesamtbetrag von der Rechnung des Kunden abweicht. Diese Seite zeigt die genauen Schritte, ein Rechenbeispiel und einen Rechner, den Sie direkt hier benutzen können.

## Formel für Angebot und Rechnung

Ein Angebot oder eine Rechnung mit einem Steuersatz folgt drei Schritten:

1. **Positionssumme** = Menge × Einzelpreis, für jede Position.
2. **Zwischensumme** = die Summe aller Positionssummen.
3. **Steuer** = Zwischensumme × Steuersatz. **Gesamtbetrag** = Zwischensumme + Steuer.

Die Preise in den Positionen geben Sie ohne Steuer ein. Die Steuer wird einmal unten auf die Zwischensumme gerechnet. So lässt sich die Rechnung leicht prüfen, mit einem Satz und einem Steuerbetrag.

## Rechenbeispiel

Ein Heizungsbauer stellt Arbeitszeit, eine Pumpe und einen Kulanzrabatt in Rechnung. Der Steuersatz ist 19 %.

| Beschreibung | Menge | Einzelpreis | Positionssumme |
|---|---|---|---|
| Arbeitszeit (Stunden) | 2,5 | 48,00 | 120,00 |
| Pumpe | 1 | 86,40 | 86,40 |
| Rabatt | 1 | -20,00 | -20,00 |

- Zwischensumme: 120,00 + 86,40 − 20,00 = 186,40
- Steuer bei 19 %: 186,40 × 0,19 = 35,416, gerundet 35,42
- Gesamtbetrag: 186,40 + 35,42 = 221,82

Der Rabatt ist eine Position mit negativem Preis. Weil er in der Zwischensumme steckt, wird die Steuer auf den verminderten Betrag berechnet. Eine Anzahlung, die schon bezahlt wurde, behandeln Sie genauso: als negative Position eintragen.

## Rechner

An interactive calculator is on the web page: https://apps.schimpf.es/offline-trades-field-forms/de/invoice-total-with-tax-calculator/

## Rundungsregeln

Geld hat keine Bruchteile eines Cents, deshalb wird jeder Schritt auf die kleinste Einheit der Währung gerundet. Die App rundet kaufmännisch: Ein Wert, der genau auf halber Einheit endet, wird von null weg aufgerundet.

- Gerundet wird jede Positionssumme, danach einmal die Steuer.
- Beispiel: 1,5 × 3,33 = 4,995, gerundet 5,00.
- Beispiel: Die Steuer auf eine Zwischensumme von 10,50 bei 19 % ist 1,995, gerundet 2,00.

Die App speichert alle Beträge als ganze Cent und rechnet nie mit Fließkommazahlen, deshalb ist das Ergebnis jedes Mal gleich. Die Steuer wird einmal auf die Zwischensumme gerundet und nicht je Position, sodass Positionen und Gesamtbetrag nicht auseinanderlaufen.

Manche Währungen, etwa der japanische Yen, haben keine Untereinheit. Die App liest die Zahl der Nachkommastellen aus dem Währungscode, deshalb werden solche Beträge auf ganze Einheiten gerundet.

## Häufige Fehler

- **Steuer auf Steuer.** Schlagen Sie keine Steuer auf Preise, die sie schon enthalten. Geben Sie Preise ohne Steuer ein und lassen Sie den Gesamtbetrag die Steuer addieren.
- **Rabatt nach der Steuer.** Wenn Sie einen Rabatt vom Gesamtbetrag statt von der Zwischensumme abziehen, zahlt der Kunde Steuer auf den Rabatt.
- **Gemischte Steuersätze.** Wird ein Teil der Arbeit mit einem anderen Satz besteuert, teilen Sie ihn auf zwei Rechnungen auf oder fragen Sie Ihren Steuerberater, wie Sie ihn ausweisen. Die App nutzt einen Satz pro Dokument.
- **Menge in Minuten.** Rechnen Sie Stunden als Dezimalzahl: 90 Minuten sind 1,5, 20 Minuten sind 0,333.

## Welcher Steuersatz gilt

Der Satz hängt davon ab, wo Sie arbeiten und was Sie verkaufen. Fragen Sie Ihr Finanzamt oder Ihren Steuerberater. Diese Seite nennt keinen Satz für ein Land. Die 19 % oben sind nur ein Beispiel.

## Angebot und Rechnung vor Ort mit einer Handwerker App

In der Android-App **Offline Trades Field Forms**, einer App für Arbeitsberichte und Handwerker Rechnungen, fügen Sie Positionen mit Beschreibung, Menge und Einzelpreis hinzu. Die App rechnet wie oben, addiert die Steuer mit dem Satz, den Sie einmal in den Einstellungen festlegen, und nummeriert das Dokument automatisch (INV-0001, INV-0002 usw., mit einem Präfix, das Sie ändern können). Die Oberfläche ist auf Englisch.

- Stellen Sie einen Standard-Steuersatz ein und ändern Sie ihn bei Bedarf je Dokument.
- Rabatte und Anzahlungen tragen Sie als negative Positionen ein.
- Ein Handwerker Angebot wird mit einem Tipp zur Rechnung, nachdem der Kunde auf dem Display unterschrieben hat.
- Rechnungen bekommen ein Fälligkeitsdatum, einen Schalter für bezahlt und eine Markierung für überfällig.
- Alles läuft offline, und die Rechnung verlässt Ihr Handy als PDF über das Teilen-Menü.
