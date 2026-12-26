# Wartungsbuch für Maschinen: was hineingehört

> Welche Felder ein Wartungsbuch für die Maschinenwartung braucht, ein Beispieleintrag, Wartungsintervalle festlegen und die Historie nutzbar halten.

- Web: https://werkalio.com/equipment-maintenance-manager/de/equipment-maintenance-log/
- App: Maschinenwartung: Wartungsbuch, https://werkalio.com/equipment-maintenance-manager/de/index.md
Ein Wartungsbuch für Maschinen ist eine Historie pro Maschine. Sie zeigt, was wann, bei welchem Zählerstand, von wem und zu welchen Kosten gemacht wurde. Du kannst es auf Papier, in einer Tabelle oder in einer App führen. Die Felder unten passen für alle drei.

## Die Maschine einmal erfassen

Schreib diese Angaben auf, wenn die Maschine in deinen Bestand kommt. Dann musst du sie nicht bei jedem Eintrag wiederholen:

- Ein Name, den dein Team benutzt, zum Beispiel „Mäher 2“ oder „Minibagger“
- Typ und Seriennummer
- Welchen Zähler sie hat: Betriebsstunden, Kilometer oder keinen
- Den aktuellen Zählerstand
- Wo sie steht und wer für sie verantwortlich ist

## Was jeder Eintrag braucht

| Feld | Beispiel | Wozu es dient |
|---|---|---|
| Datum | 14. April 2026 | Intervalle nach Datum zählen ab hier |
| Art | Wartung, Reparatur oder Prüfung | Trennt geplante Arbeit von Ausfällen |
| Ausgeführte Arbeit | Motoröl und Ölfilter gewechselt | Die nächste Person weiß, was erledigt ist |
| Zählerstand | 438 h | Intervalle nach Stunden oder Kilometern zählen ab hier |
| Teile | 1 Ölfilter, 2 l Öl | Teilenummern musst du nicht erneut suchen |
| Kosten | 46,50 € | Zeigt, welche Maschine teuer im Unterhalt ist |
| Erledigt von | Kürzel oder Name | Jemand, den du fragen kannst |
| Notizen und Fotos | „Linker Riemen ist rissig“, Beleg | Nachweis und offene Punkte |

Trag die Arbeit direkt an der Maschine ein. Einem Ölwechsel, den jemand am Freitag aus dem Gedächtnis notiert, fehlt oft der Zählerstand, und dann hat die nächste Wartung nach Stunden keinen Ausgangspunkt.

## Wartungsintervalle für jede wiederkehrende Arbeit

Übernimm die Intervalle aus der Betriebsanleitung des Herstellers für genau dein Modell. Jede Arbeit kann nach Datum, nach Zähler oder nach dem, was zuerst eintritt, fällig werden. Ein selten genutzter Kompressor erreicht sein Datum oft lange vor seinen Betriebsstunden, ein Mäher in der Mähsaison erreicht zuerst die Stunden.

Notiere zu jeder Arbeit das Intervall und wann sie zuletzt erledigt wurde. So rechnest du die nächste Fälligkeit aus:

- Nächster fälliger Zählerstand = Zählerstand bei der letzten Wartung + Intervall in Stunden oder Kilometern
- Nächstes Fälligkeitsdatum = Datum der letzten Wartung + Intervall in Tagen

Wurde das Öl bei 400 h gewechselt und ist alle 50 h fällig, steht der nächste Wechsel bei 450 h an. Bei 438 h bleiben dir 12 Stunden.

## Das Wartungsbuch nutzbar halten

- Führe eine Historie pro Maschine. In einer einzigen Liste für den ganzen Fuhrpark findest du schwer etwas, wenn ein Käufer oder Versicherer nach einem bestimmten Bagger fragt.
- Trag neben geplanten Wartungen auch Reparaturen ein, damit ein wiederkehrender Fehler auffällt.
- Notiere, wenn ein Zähler getauscht wird oder überläuft, sonst wirken spätere Stände falsch. Die [Anleitung zum Erfassen der Betriebsstunden](../hour-meter-log/) zeigt die Rechnung.
- Sieh dir die Fälligkeiten an einem festen Tag in der Woche an.

Für manche Maschinen gelten zusätzlich gesetzliche Prüfungen, etwa die UVV-Prüfung oder die Hauptuntersuchung beim Anhänger. Welche, hängt vom Land und vom Gerät ab. Ein Wartungsbuch ersetzt sie nicht.

## Das Wartungsbuch in der App Maschinenwartung führen

Maschinenwartung ist eine Android-App, die dieses Wartungsbuch für jede Maschine führt. Du scannst ein QR-Etikett oder einen vorhandenen Barcode, tippst auf „Wartung erfassen“, hakst die erledigten Arbeiten ab und gibst den Zählerstand ein. Teile, Kosten, Belegfoto und Notizen sind optional. Einträge werden zuerst auf dem Handy gespeichert, du kannst also ohne Empfang erfassen, und bei Verbindung auf den Server der App geladen.

Die Startseite zählt die Maschinen, die überfällig, bald fällig oder im Plan sind. Für jeden Wartungsplan wählst du Datum, Zähler oder was zuerst kommt. Der Zähler kann Stunden oder Kilometer zählen (eine Einstellung für Meilen hat die App nicht).

Du kannst für eine Maschine die Wartungshistorie als PDF erstellen (mit Datum, Art, Arbeit, Zählerstand, Kosten und wer sie erledigt hat), alle Wartungen als CSV exportieren und deine Maschinenliste aus einer CSV-Datei mit den Spalten name, category, serial, location, meter_unit, meter_value und notes importieren.

Ohne das Pro-Abo fasst die App bis zu 3 Maschinen für eine Person, und ein Wartungsplan ist abgeschlossen, sobald du die Arbeit einträgst. Pro umfasst bis zu 100 Maschinen, Pläne, die sich nach jeder Wartung wiederholen, und die Synchronisierung für dein Team.

Intervalle und Anleitungen kommen von dir oder vom Hersteller. Die App gibt keine Sicherheits- oder Konformitätsgarantie.
