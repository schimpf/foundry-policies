# BAS Rechner Australien für Sole Trader (G1, 1A, 1B)

> G1, 1A, 1B und Netto-GST für dein BAS Quartal berechnen, mit Formeln, Rechenbeispiel und einem Rechner für deine eigenen Summen.

- Web: https://werkalio.com/android-bas-worksheet/de/bas-calculator-sole-trader/
- App: BAS Worksheet: GST BAS, https://werkalio.com/android-bas-worksheet/de/index.md
Für die GST, die australische Mehrwertsteuer, braucht ein Sole Trader im vierteljährlichen BAS (Business Activity Statement) vier Zahlen: den Gesamtumsatz (G1), die GST auf diese Verkäufe (1A), die GST-Gutschriften aus geschäftlichen Einkäufen (1B) und die Differenz der letzten beiden. Trag unten deine Summen ein, um sie zu berechnen.

An interactive calculator is on the web page: https://werkalio.com/android-bas-worksheet/de/bas-calculator-sole-trader/

Dieser Rechner deckt nur die GST ab. PAYG-Vorauszahlungen, PAYG-Lohnsteuerabzug und andere BAS-Felder sind nicht enthalten, und er reicht nichts beim Australian Taxation Office (ATO) ein. Lass steuerbefreite (input-taxed) Verkäufe aus den Feldern heraus und lies den Hinweis zu G1 weiter unten.

## Die Formeln

Die GST in Australien beträgt 10 % (A New Tax System (Goods and Services Tax) Act 1999). Welche Rechnung du brauchst, hängt davon ab, ob dein Betrag die GST schon enthält.

| Du hast | GST | Beispiel |
| --- | --- | --- |
| Einen Preis inklusive GST | Betrag ÷ 11 | 550,00 AU$ enthalten 50,00 AU$ GST |
| Einen Preis ohne GST | Betrag × 10 % | 500,00 AU$ plus 50,00 AU$ GST |

Die Ergebnisse werden auf den nächsten Cent gerundet, ein halber Cent wird aufgerundet. 100,00 AU$ inklusive GST enthalten zum Beispiel 9,09 AU$ GST.

## Was in welches Feld gehört

### G1 Gesamtumsatz

G1 sind deine Verkäufe im Quartal inklusive GST. Der Rechner addiert steuerpflichtige und GST-freie Verkäufe.

Die GST-Anleitung des ATO zählt auch steuerbefreite (input-taxed) Verkäufe zu G1, etwa Wohnraummieten oder Finanzdienstleistungen. Wenn du solche hast, addiere sie selbst zum G1-Betrag. Zu 1A tragen sie nichts bei.

### 1A GST auf Verkäufe

1A ist die GST, die in deinen steuerpflichtigen Verkäufen steckt, also ein Elftel der Summe inklusive GST. GST-freie Verkäufe zählen hier nicht.

### 1B GST-Gutschriften

1B ist die GST, die du bei Einkäufen für dein Geschäft bezahlt hast. Du kannst nur den geschäftlichen Anteil geltend machen. Wird eine Telefonrechnung zu 60 % geschäftlich genutzt, machst du 60 % ihrer GST geltend. Laut ATO brauchst du für die Gutschrift aus einem Einkauf über 82,50 AU$ inklusive GST eine Tax Invoice (Steuerrechnung).

GST-freie und steuerbefreite Einkäufe enthalten keine GST, die du geltend machen kannst.

### Netto-GST

Die Netto-GST ist 1A minus 1B. Ein positives Ergebnis musst du zahlen. Ein negatives Ergebnis bekommst du erstattet.

## Ein Rechenbeispiel

Ein Sole Trader hat in diesem Quartal:

- Steuerpflichtige Verkäufe von 13.200,00 AU$ inklusive GST
- GST-freie Verkäufe von 500,00 AU$
- Rein geschäftliche Einkäufe von 2.200,00 AU$ inklusive GST
- Telefonkosten von 110,00 AU$ inklusive GST, zu 60 % geschäftlich genutzt

| Feld | Rechnung | Ergebnis |
| --- | --- | --- |
| G1 | 13.200,00 AU$ + 500,00 AU$ | 13.700,00 AU$ |
| 1A | 13.200,00 AU$ ÷ 11 | 1.200,00 AU$ |
| 1B | 2.200,00 AU$ ÷ 11 = 200,00 AU$, plus 60 % von 10,00 AU$ | 206,00 AU$ |
| Netto-GST | 1.200,00 AU$ − 206,00 AU$ | 994,00 AU$ zu zahlen |

## Bevor du die Zahlen in dein BAS überträgst

- **Ganze Dollar.** Das ATO verlangt die BAS-Beträge ohne Cent. Runde nicht auf.
- **Welches Quartal.** Bei der Ist-Versteuerung (cash) zählt ein Verkauf, wenn du bezahlt wirst. Bei der Soll-Versteuerung (accrual) zählt er in der Regel, wenn du die Rechnung stellst. Die [Anleitung zur GST Buchhaltung](../gst-record-keeping-sole-trader/) zeigt den Unterschied.
- **Rundung.** Wenn du die GST je Rechnung berechnest und addierst, kann das Ergebnis um einige Cent von der Quartalssumme geteilt durch 11 abweichen.
- **Frist.** Siehe die [BAS Fristen je Quartal](../quarterly-bas-due-dates/).

Für deine eigene Situation lies die GST-Seiten auf [ato.gov.au](https://www.ato.gov.au) oder frag einen registrierten Tax Agent oder BAS Agent.

## Ein laufendes BAS Worksheet auf dem Telefon

Wer die Belege eines Quartals erst am Ende addiert, übersieht leicht Buchungen. BAS Worksheet ist eine Android-App für Sole Trader mit GST-Registrierung. Du erfasst jeden Verkauf und Einkauf, wenn er anfällt, wählst GST-Art und geschäftlichen Anteil und siehst, wie sich 1A, 1B und Netto-GST für das Quartal aktualisieren. In G1 lässt die App steuerbefreite Verkäufe weg, addiere sie also wie oben beschrieben selbst. Die App ist ein Arbeitsblatt und reicht nichts beim ATO ein.
