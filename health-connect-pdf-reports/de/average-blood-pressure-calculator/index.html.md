# Blutdruck Durchschnitt berechnen für deinen Bericht

> Blutdruck Durchschnitt aus Messwerten berechnen: niedrigster, höchster Wert und AHA-Kategorie, mit Formel und Rechenbeispiel für den Arzt.

- Web: https://apps.schimpf.es/health-connect-pdf-reports/de/average-blood-pressure-calculator/
- App: BP: Blutdruck PDF Bericht, https://apps.schimpf.es/health-connect-pdf-reports/de/index.md
Ärztinnen und Ärzte wollen bei einem Blutdruck Bericht meist den Durchschnitt mehrerer Messwerte von zu Hause sehen. Diese Seite bietet einen kleinen Rechner für eine Liste von Messwerten. Danach folgen die Formel und ein Rechenbeispiel, damit du das Ergebnis von Hand nachprüfen kannst.

## Rechner

Gib pro Zeile einen Messwert als systolisch/diastolisch ein, zum Beispiel `122/78`. Nichts, was du eingibst, verlässt deinen Browser.

An interactive calculator is on the web page: https://apps.schimpf.es/health-connect-pdf-reports/de/average-blood-pressure-calculator/

## Die Formel

Systolischer und diastolischer Wert werden getrennt gemittelt.

- Durchschnitt systolisch = Summe aller systolischen Werte ÷ Anzahl der Messwerte
- Durchschnitt diastolisch = Summe aller diastolischen Werte ÷ Anzahl der Messwerte

Jedes Ergebnis wird auf eine ganze Zahl gerundet, wobei .5 aufgerundet wird. Der niedrigste und der höchste Messwert sind die mit dem niedrigsten und dem höchsten systolischen Wert. Haben zwei Messwerte denselben systolischen Wert, entscheidet der diastolische Wert.

Der Durchschnitt wird danach mit den AHA-Grenzen einer Kategorie zugeordnet.

| Kategorie | Systolisch | | Diastolisch |
|---|---|---|---|
| Normal | unter 120 | und | unter 80 |
| Erhöht | 120–129 | und | unter 80 |
| Stufe 1 | 130–139 | oder | 80–89 |
| Stufe 2 | 140 oder höher | oder | 90 oder höher |
| Über 180/120 | über 180 | und/oder | über 120 |

Quelle: Whelton PK, et al. *2017 ACC/AHA/AAPA/ABC/ACPM/AGS/APhA/ASH/ASPC/NMA/PCNA Guideline for the Prevention, Detection, Evaluation, and Management of High Blood Pressure in Adults*. Hypertension, 2018; 71(6): e13–e115.

Die Werte sind in mmHg angegeben, wie auf deinem Blutdruckmessgerät. Die europäischen Leitlinien (ESC/ESH), nach denen viele Ärztinnen und Ärzte in Deutschland arbeiten, nennen die Stufen anders. Die App und der Rechner verwenden die AHA-Grenzen aus der Tabelle.

## Rechenbeispiel

Sieben Messwerte vom Morgen in einer Woche:

| Tag | Messwert |
|---|---|
| Montag | 128/82 |
| Dienstag | 122/78 |
| Mittwoch | 135/85 |
| Donnerstag | 126/80 |
| Freitag | 131/84 |
| Samstag | 120/76 |
| Sonntag | 124/79 |

### Schritt 1: systolische Werte addieren

128 + 122 + 135 + 126 + 131 + 120 + 124 = 886

### Schritt 2: diastolische Werte addieren

82 + 78 + 85 + 80 + 84 + 76 + 79 = 564

### Schritt 3: durch die Anzahl der Messwerte teilen

- 886 ÷ 7 = 126,57, gerundet 127
- 564 ÷ 7 = 80,57, gerundet 81

Der Durchschnitt ist 127/81.

### Schritt 4: niedrigsten und höchsten Wert finden

- Niedrigster systolischer Wert: 120/76
- Höchster systolischer Wert: 135/85

### Schritt 5: den Durchschnitt einer Kategorie zuordnen

Systolisch 127 liegt in der Zeile 120–129. Diastolisch 81 liegt in der Zeile 80–89. Die beiden Zahlen zeigen auf verschiedene Zeilen, deshalb gilt die höhere: Stufe 1.

Dieselbe Woche läge bei Erhöht, wenn der diastolische Durchschnitt 79 oder niedriger gewesen wäre. Ein oder zwei Punkte können einen Durchschnitt über eine Grenze schieben. Sieh dir deshalb die ganze Liste an und nicht nur den Durchschnitt.

## Kategorie des Durchschnitts und Kategorie jedes Messwerts

Der Rechner mittelt zuerst die Zahlen und ordnet danach die Kategorie zu. Du kannst auch jeden Messwert einzeln einordnen. Im Beispiel ergibt das:

- Stufe 1: 128/82, 135/85, 126/80, 131/84 (4 Messwerte)
- Erhöht: 122/78, 120/76, 124/79 (3 Messwerte)
- Normal, Stufe 2 und Über 180/120: 0 Messwerte

Die Kategorie des Durchschnitts und die Anzahl pro Kategorie können voneinander abweichen. Beides ist für den Arzt nützlich.

## Tipps für einen brauchbaren Durchschnitt

- Miss über mehrere Tage.
- Nimm denselben Arm, dasselbe Gerät und eine ähnliche Tageszeit.
- Nimm jeden gültigen Messwert auf. Wer die hohen weglässt, bekommt einen wertlosen Durchschnitt.
- Mittle Messwerte verschiedener Geräte nicht ohne Hinweis. Messgeräte können um einige mmHg abweichen.

Ein Rechner kann nicht beurteilen, ob eine Zahl für dich ein Problem ist. Bring die Liste und den Durchschnitt zu deinem Arzt.

## Blutdruck aus Health Connect in einen Bericht exportieren

Die Android-App Health Connect PDF Reports übernimmt diese Arbeit für die Blutdruckwerte, die in Health Connect gespeichert sind. Ihre Übersichtsseite zeigt durchschnittlichen, niedrigsten und höchsten Blutdruck, den Ruhepuls Verlauf, die durchschnittliche Schlafdauer und wie viele Messwerte in jede AHA-Kategorie fallen. Die Detailseiten listen jeden Messwert mit Uhrzeit und Quell-App. Der Durchschnitt nutzt dieselbe Methode wie oben: systolisch und diastolisch getrennt gemittelt und auf ganze Zahlen gerundet. Messwerte, die zwei Apps für dasselbe Ereignis aufgezeichnet haben, werden vorher zusammengeführt und zählen nur einmal.

In der App kannst du auch einen Messwert von Hand eintragen. Er wird in Health Connect gespeichert. Die App zeigt nur aufgezeichnete Werte und stellt keine Diagnose und gibt keine medizinischen Ratschläge. Die Oberfläche und die Kategorienamen im PDF sind auf Englisch.

Siehe auch: [Blutdruck Tabelle mit AHA-Kategorien](../blood-pressure-categories-chart/) und [Health Connect PDF: Blutdruck Bericht exportieren](../health-connect-blood-pressure-pdf/).
