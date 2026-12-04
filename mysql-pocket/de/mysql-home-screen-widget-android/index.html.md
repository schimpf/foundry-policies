# MySQL Widget für den Android Startbildschirm

> MySQL Widget für Android: Zeige das Ergebnis einer Abfrage als Zahl, Tabelle oder Sparkline auf dem Startbildschirm. Einrichtung, Intervall und Alarme.

- Web: https://apps.schimpf.es/mysql-pocket/de/mysql-home-screen-widget-android/
- App: MySQL Pocket: MySQL SSH Tunnel, https://apps.schimpf.es/mysql-pocket/de/index.md
Ein MySQL Widget zeigt das Ergebnis einer gespeicherten Abfrage auf dem Android Startbildschirm, damit du eine Anzahl oder eine Summe siehst, ohne eine App zu öffnen. Diese Anleitung erklärt, wie ein MySQL Widget in MySQL Pocket funktioniert, wie du es einrichtest und welche Grenzen gelten. Es funktioniert auch mit MariaDB.

## Was ein Widget zeigt

Ein Widget führt eine gespeicherte Abfrage auf einer Verbindung aus. Du wählst, wie es das Ergebnis anzeigt:

| Anzeige | Zeigt | Geeignet für |
|---|---|---|
| Number | Einen großen Wert | Bestellungen heute, offene Tickets, Nutzer online |
| Small table | Wenige Zeilen mit Bezeichnung und Wert | Top-Produkte, Anzahl pro Status |
| Sparkline | Den neuesten Wert und eine kleine Linie | Ein Verlauf wie Registrierungen pro Tag |

Bei der Anzeige als Zahl nutzt das Widget die erste Zeile des Ergebnisses. Du kannst die **Value column** benennen. Mit **Auto** nimmt das Widget die erste numerische Spalte. Mit einem optionalen **Label** ersetzt du den Abfragenamen auf dem Widget.

## Eine Abfrage für das Widget schreiben

Widgets führen nur `SELECT`-Abfragen aus. Eine Abfrage mit `UPDATE`, `DELETE` oder `INSERT` lehnt die App mit "Widgets only run SELECT queries." ab. Die Aktualisierung im Hintergrund schreibt nie in deine Datenbank.

Gute Widget-Abfragen liefern wenige Zeilen. Die App speichert für das Widget höchstens 50 Zeilen eines Ergebnisses.

Beispiele:

- Zahl: `SELECT COUNT(*) AS orders_today FROM orders WHERE created_at >= CURDATE();`
- Kleine Tabelle: `SELECT status, COUNT(*) AS total FROM orders GROUP BY status;`
- Sparkline: `SELECT DATE(created_at) AS day, COUNT(*) AS signups FROM users GROUP BY DATE(created_at) ORDER BY day;`

## Ein Widget einrichten

1. Lege eine Verbindung an und führe deine Abfrage im Tab Query aus.
2. Tippe auf die Lesezeichen-Schaltfläche, um die Abfrage zu speichern.
3. Halte den Android Startbildschirm gedrückt, öffne die Widget-Liste und wähle das MySQL Pocket Widget.
4. Wähle im Konfigurationsbildschirm die gespeicherte Abfrage.
5. Wähle Number, Small table oder Sparkline. Die Vorschau zeigt echte Daten von deinem Server.
6. Wähle die Value column und optional ein Label.
7. Wähle das Aktualisierungsintervall.
8. Tippe auf **Add widget**.

Ist die Liste der gespeicherten Abfragen leer, fordert dich der Bildschirm auf, zuerst eine Abfrage zu speichern.

## Aktualisierungsintervall

Die App bietet 15 Minuten, 30 Minuten, 1 Stunde und 6 Stunden an. Die Aktualisierung läuft über den Android WorkManager, dessen kürzeste Periode für wiederkehrende Aufgaben 15 Minuten beträgt (Android-Entwicklerdokumentation, "Define work requests"). Android kann eine Aktualisierung später ausführen als geplant, wenn der Akku schwach ist oder das Handy im Ruhezustand liegt.

Schalte **Only on Wi-Fi** ein, um Aktualisierungen über mobile Daten zu überspringen. Das Widget wartet dann auf ein unbegrenztes Netz (WLAN).

## Wenn eine Aktualisierung fehlschlägt

Ist der Server nicht erreichbar, behält das Widget den letzten Wert und markiert ihn als veraltet (stale). Es zeigt einen kurzen Fehlertitel wie "Connection timed out". Die App versucht es nicht früher als nach dem eingestellten Intervall erneut, um Akku zu sparen. Das Widget meldet außerdem "The saved query was deleted.", wenn du die verwendete Abfrage löschst.

## Widgets hinter einem SSH-Tunnel

Ein Widget nutzt dieselbe Verbindung wie die App, auch mit MySQL SSH Tunnel und Jump Hosts. Die Verbindungsfelder erklärt [MySQL SSH Tunnel auf Android](../mysql-ssh-tunnel-android/).

## Zugangsdaten und App-Sperre

Widgets und die Hintergrundaktualisierung lesen die Zugangsdaten ohne Abfrage aus dem Android Keystore. Auch eine Verbindung mit Biometrie-Sperre aktualisiert ihre Widgets weiter, die Werte bleiben also sichtbar, während die App gesperrt ist. Wer deinen Startbildschirm sieht, sieht den Widget-Wert, wähle die Abfragen entsprechend. Bei einem Datenbank Widget auf einer sensiblen Datenbank begrenzt ein schreibgeschützter Benutzer auf dem Server, worauf die Abfrage zugreifen kann.

## Schwellenwert-Alarme

Ein Alarm sendet eine Benachrichtigung, wenn der Widget-Wert eine von dir gesetzte Grenze überschreitet. Alarme gehören zu Pro. Eine Alarmregel enthält:

- eine zu beobachtende Spalte
- einen Operator: größer, mindestens, kleiner, höchstens, gleich oder ungleich
- eine Schwellenzahl
- eine Wartezeit (Cooldown), damit derselbe Alarm nicht bei jeder Aktualisierung auslöst

Die Prüfung läuft nach jeder erfolgreichen Aktualisierung auf der ersten Zeile des Ergebnisses. Eine Meldung sieht so aus: `Orders today: 120 > 100`. Ist der Wert keine Zahl, löst kein Alarm aus.

## Grenzen

| | Basisversion | Pro |
|---|---|---|
| Widgets | 1 | Unbegrenzt |
| Schwellenwert-Alarme | Nein | Ja |

Erreichst du die Grenze, zeigt der Konfigurationsbildschirm einen Hinweis, statt ein zweites Widget anzulegen.
