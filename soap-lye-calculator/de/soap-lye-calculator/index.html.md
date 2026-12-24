# Seifenrechner: Lauge und Wasser für dein Seifenrezept

> Berechne Lauge und Wasser für die Kaltverseifung aus Ölen, Verseifungszahlen und Überfettung. Mit Formeln, Rechenbeispiel und Rechner.

- Web: https://werkalio.com/soap-lye-calculator/de/soap-lye-calculator/
- App: Seifenrechner: Laugenrechner, https://werkalio.com/soap-lye-calculator/de/index.md
Ein Rezept für die Kaltverseifung braucht drei Mengen, die du vor dem Mischen ausrechnest: das Gewicht der Lauge, das Gewicht des Wassers und die Öle, mit denen die Lauge reagiert. Diese Seite zeigt die Formeln, die ein Seifenrechner nutzt, ein Rechenbeispiel und einen kleinen Rechner, den du gleich hier benutzen kannst.

## Der Rechner

An interactive calculator is on the web page: https://werkalio.com/soap-lye-calculator/de/soap-lye-calculator/

Die Ölliste in diesem Rechner ist eine kurze Auswahl. Die App hat 55 Öle und Butterarten. Die Werte sind in Gramm, und die Lauge ist Natronlauge (NaOH), sofern du nicht Kalilauge (KOH) oder eine Mischung aus beiden wählst.

## So funktioniert ein Laugenrechner

Jedes Öl hat eine Verseifungszahl, auch SAP-Wert genannt. Sie ist das Gewicht an Lauge, das mit 1 Gramm dieses Öls vollständig reagiert. Olivenöl braucht 0,135 g NaOH pro Gramm, Kokosöl (76°) braucht 0,183 g.

Die Schritte sind in jedem Seifenrezept-Rechner gleich:

1. Multipliziere jedes Ölgewicht mit seiner Verseifungszahl.
2. Addiere die Ergebnisse. Das ist die Lauge, die jeden Tropfen Öl verbrauchen würde.
3. Multipliziere mit (1 minus Überfettung). Bei 5 % Überfettung nimmst du 95 % dieser Lauge, sodass 5 % des Öls unverseift in der Seife bleiben.
4. Berechne das Wasser aus der gewählten Wassermenge.

Für das Wasser gibt es zwei gängige Wege.

- Wasser als Prozent der Öle: Wasser = Ölgewicht × Prozent ÷ 100. Bei 33 % Wasser und 1000 g Öl nimmst du 330 g Wasser.
- Laugenkonzentration: Wasser = Lauge × (100 − Konzentration) ÷ Konzentration. Bei 30 % Konzentration brauchen 100 g Lauge 233,3 g Wasser.

Die Laugenkonzentration ist Lauge ÷ (Lauge + Wasser) × 100. Die App zeigt sie für jedes Rezept an, egal welchen Weg du wählst.

## Rechenbeispiel

Das Rezept hat 700 g Olivenöl und 300 g Kokosöl (76°), 5 % Überfettung, NaOH und Wasser mit 33 % der Öle.

| Schritt | Rechnung | Ergebnis |
| --- | --- | --- |
| Olivenöl | 700 × 0,135 | 94,5 g |
| Kokosöl | 300 × 0,183 | 54,9 g |
| Lauge ohne Überfettung | 94,5 + 54,9 | 149,4 g |
| Lauge mit 5 % Überfettung | 149,4 × 0,95 | 141,9 g |
| Wasser | 1000 × 33 ÷ 100 | 330 g |
| Laugenkonzentration | 141,9 ÷ (141,9 + 330) | 30,1 % |
| Ansatzgewicht | 1000 + 141,9 + 330 | 1471,9 g |

## Ölanteile in Prozent statt Gewicht

Steht im Rezept eine Prozentangabe, gib das Gesamtgewicht der Öle und den Anteil jedes Öls ein. Das Gewicht jedes Öls ist die Gesamtmenge × sein Prozentwert ÷ 100. Die Prozente müssen zusammen 100 ergeben. Die App akzeptiert eine Abweichung bis 0,05 und zeigt darüber eine Warnung.

## Prüfungen der App

Die App warnt dich, bevor eine falsche Zahl im Topf landet.

- Eine Überfettung unter 0 % zeigt einen Fehler, weil die Seife mehr Lauge enthalten würde, als die Öle verbrauchen können.
- Eine Überfettung über 30 % zeigt einen Hinweis.
- Eine Laugenkonzentration außerhalb von 20 % bis 50 % zeigt einen Hinweis.
- Wasser außerhalb von 25 % bis 50 % der Öle zeigt einen Hinweis.
- Ein Gesamtgewicht der Öle über 20.000 g oder bei 0 g wird als unplausibel abgelehnt.
- Fehlt einem Öl die Verseifungszahl für die gewählte Lauge, stoppt die App die Berechnung und nennt das Öl.

## Qualität der Ölmischung

Jedes Öl in der App hat Werte für Härte, Reinigung, Schaum, Cremigkeit und INS. Die App mittelt sie nach Gewicht. Für das Beispiel oben ergibt sich Härte 35,6, Reinigung 20,1, Schaum 20,1, Cremigkeit 15,5 und INS 153,7.

Die App vergleicht sie mit den Bereichen, die SoapCalc (soapcalc.net) veröffentlicht: Härte 29 bis 54, Reinigung 12 bis 22, Schaum 14 bis 46, Cremigkeit 16 bis 48 und INS 136 bis 170. Im Beispiel liegt die Cremigkeit mit 15,5 knapp unter ihrem Bereich. Diese Zahlen beschreiben die Öle und sagen nicht voraus, wie sich ein bestimmtes Stück anfühlt.

## Sicherheit und Genauigkeit

Natriumhydroxid ist ätzend für Haut und Augen (siehe den Eintrag Sodium hydroxide im NIOSH Pocket Guide to Chemical Hazards). Trage Handschuhe und Schutzbrille, gib die Lauge ins Wasser und niemals umgekehrt, und mach einen kleinen Testansatz, bevor du hochskalierst.

Verseifungszahlen unterscheiden sich je nach Lieferant und zwischen Chargen desselben Öls. Steht auf dem Etikett oder im Datenblatt deines Lieferanten eine Verseifungszahl, nimm diese. In der App kannst du eigene Öle mit den Werten deines Lieferanten anlegen.

Den Unterschied zwischen NaOH und KOH findest du unter [Natronlauge und Kalilauge im Seifenrechner](../naoh-koh-soap-calculator/). Den Überfettungsschritt im Detail beschreibt [Seifenrechner Überfettung](../superfat-calculator-soap/).

## In der App nutzen

Soap Lye Calculator für Android rechnet das für jedes Rezept, das du speicherst. Die App hält Öle, Überfettung, Wasser und Laugenart zusammen, rechnet zwischen Gramm, Unzen und Pfund um und funktioniert in der Werkstatt ohne Empfang. Sie braucht kein Konto, und deine Rezepte bleiben auf deinem Handy.
