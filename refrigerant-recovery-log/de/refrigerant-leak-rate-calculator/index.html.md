# Leckrate berechnen: Kältemittel Rechner mit Formel

> Jährliche Leckrate aus Nachfüllmenge, Füllmenge und Tagen seit dem letzten Nachfüllen berechnen, mit den US-Grenzwerten der EPA und Beispielen.

- Web: https://werkalio.com/refrigerant-recovery-log/de/refrigerant-leak-rate-calculator/
- App: Kältemittel Logbuch & Nachweis, https://werkalio.com/refrigerant-recovery-log/de/index.md
Die Leckrate rechnet eine Nachfüllung in einen jährlichen Prozentsatz der Füllmenge um. So können Sie eine kleine Nachfüllung nach zwei Monaten mit einer größeren nach einem Jahr vergleichen und beide an einem Grenzwert messen.

## Rechner

An interactive calculator is on the web page: https://werkalio.com/refrigerant-recovery-log/de/refrigerant-leak-rate-calculator/

Der Rechner verwendet dieselbe Rechnung wie die App Refrigerant Recovery Log und folgt den US-Regeln der EPA. Er rechnet in Pfund (1 kg = 2,2046 lb). Er ist eine Hilfe und entscheidet nicht, ob Sie die Vorschriften einhalten. Prüfen Sie jedes Ergebnis anhand der aktuellen Regel. Die F-Gase-Verordnung (EU) 2024/573, die in Deutschland gilt, bildet er nicht ab.

## Die Formel

Dies ist die Hochrechnung auf ein Jahr aus den EPA-Regeln (40 CFR 84.102 für HFKW und Ersatzstoffe, 40 CFR 82.152 für ozonschichtschädigende Kältemittel):

**Leckrate % = (nachgefüllte Menge ÷ Füllmenge) × (365 ÷ Tage) × 100**

- **Nachgefüllte Menge** ist, was Sie bei diesem Einsatz eingefüllt haben.
- **Füllmenge** ist die vollständige Kältemittelfüllung der Anlage in derselben Einheit.
- **Tage** sind die Tage seit dem letzten Nachfüllen, höchstens 365.

Zwei Details entsprechen dem Verhalten der App. Ohne früheres Nachfüllen rechnet sie mit 365 Tagen. War das letzte Nachfüllen am selben Tag, rechnet sie mit 1 Tag und teilt so nie durch null.

Die Regeln erlauben auch eine Methode mit gleitendem Durchschnitt. Dieser Rechner und die App verwenden nur die Hochrechnung auf ein Jahr. Beide berücksichtigen weder saisonale Schwankungen noch Nachfüllungen, die Sie nach der Regel weglassen dürfen.

## US-Grenzwerte nach Anlagentyp

| Anlagentyp | Grenzwert | Als nahe angezeigt ab |
|---|---|---|
| Komfortklima | 10 % | 8 % |
| Gewerbekälte | 20 % | 16 % |
| Industrielle Prozesskälte | 30 % | 24 % |

Die Grenzwerte stammen aus 40 CFR 84.106 und 40 CFR 82.157. Die Spalte „nahe“ gehört zu keiner Regel. Sie ist eine Vorwarnung bei 80 % des Grenzwerts.

Die Regel greift, wenn eine Rate den Grenzwert **überschreitet**. Die App und dieser Rechner werten schon eine Rate **gleich** dem Grenzwert als darüber, was die vorsichtigere Lesart ist.

## Welche Anlagen erfasst sind

Das hängt vom Kältemittel ab.

- **HFKW und Ersatzstoffe mit einem GWP über 53** (etwa R-410A, R-404A, R-32 oder R-454B): 40 CFR 84.106 gilt seit dem 1. Januar 2026 für Anlagen mit einer Füllmenge ab **15 lb** (etwa 6,8 kg). Klimaanlagen und Wärmepumpen für Wohngebäude und kleines Gewerbe sind ausgenommen.
- **Ozonschichtschädigende Kältemittel** (etwa R-22 oder R-12): 40 CFR 82.157 gilt für Anlagen mit einer Füllmenge ab **50 lb** (etwa 22,7 kg).

Die App wendet die Prüfung auf 15 lb und GWP über 53 auf jedes Kältemittel ihrer Liste an, auch auf R-22 und R-12, und fragt den Sektor nicht ab. Sie kann deshalb eine Anlage markieren, die von der US-Reparaturpflicht nicht erfasst ist. Regeln einzelner Bundesstaaten oder Kommunen können strenger sein.

## Rechenbeispiele

### Dachklimagerät, zweimal nachgefüllt

Ein Komfortklimagerät enthält 40 lb (etwa 18,1 kg) R-410A. Sie füllen 2 lb (etwa 0,9 kg) nach, das letzte Nachfüllen war vor 90 Tagen.

2 ÷ 40 × 365 ÷ 90 × 100 = etwa **20 %**, über dem Grenzwert von 10 %.

Dieselben 2 lb ohne Nachfüllung im vergangenen Jahr ergeben **5,0 %**.

### Verbundanlage im Gewerbe

Eine gewerbliche Kälteanlage enthält 120 lb (etwa 54,4 kg) R-404A. Sie füllen 150 Tage nach dem letzten Nachfüllen 6 lb (etwa 2,7 kg) nach.

6 ÷ 120 × 365 ÷ 150 × 100 = etwa **12,2 %**, unter dem Grenzwert von 20 %.

## Was zu tun ist, wenn die Rate darüber liegt

Nach 40 CFR 84.106 und 82.157 muss der Eigentümer oder Betreiber das Leck in der Regel innerhalb von 30 Tagen reparieren, oder innerhalb von 120 Tagen, wenn dafür ein industrieller Prozess stillgelegt werden muss, und die Reparatur danach mit Prüfungen bestätigen. Dichtheitskontrollen können folgen. Es gibt Verlängerungen und Alternativen, lesen Sie daher den Abschnitt zu Ihrer Anlage.

Verliert eine Anlage in einem Kalenderjahr 125 % ihrer Füllmenge oder mehr, muss das außerdem bis zum 1. März des Folgejahres an die EPA gemeldet werden. Die App rechnet diese Jahressumme nicht für Sie aus.

## Die Zahlen hinter der Rate festhalten

Die Rate hängt von den Daten und Gewichten ab, die Sie notieren. Erfassen Sie jede Nachfüllung, auch eine kleine, mit Datum und Anlage. Siehe [was in ein Kältemittel Logbuch gehört](../refrigerant-recovery-log/).

## Leckraten in Refrigerant Recovery Log

Refrigerant Recovery Log ist eine Android-App für Kältetechniker. Sie tragen Kategorie, Kältemittel und Füllmenge jeder Anlage einmal ein. Wenn Sie eine Nachfüllung erfassen, sucht die App die vorherige Nachfüllung dieser Anlage und zeigt die Rate vor dem Speichern. Der Tab Alerts listet Anlagen über oder nahe am Grenzwert. Die App gibt es auf Englisch und Spanisch, sie rechnet in Pfund und speichert die Einträge auf Ihrem Telefon.

Es ist eine private App. Sie ist weder mit der EPA verbunden noch von ihr geprüft und bescheinigt keine Konformität.
