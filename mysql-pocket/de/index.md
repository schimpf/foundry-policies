# MySQL Pocket: MySQL SSH Tunnel

> MySQL SSH Tunnel, MySQL Widget und MariaDB Client für Abfragen am Handy

- Android-App, Gerrit Schimpf
- Web: https://apps.schimpf.es/mysql-pocket/de/
- Bald bei Google Play
- Datenschutz: https://apps.schimpf.es/mysql-pocket/privacy/
- Tools
- Kontakt: apps@schimpf.es
- EN: https://apps.schimpf.es/mysql-pocket/index.md
- ES: https://apps.schimpf.es/mysql-pocket/es/index.md

## Über die App

MySQL Pocket ist ein MySQL Client für Android-Smartphones, Tablets und Foldables. Als MariaDB Client in derselben App liest er Tabellen, führt Abfragen aus und zeigt dir eine Zahl, ohne dass du einen Laptop aufklappen musst.

## Funktionen

### Verbindung zum server

- Direkte Verbindung oder MySQL SSH Tunnel, einstellbar pro Verbindung
- SSH-Login mit Passwort oder mit ed25519- oder RSA-Schlüssel (mit Passphrase), dazu Jump Hosts
- TLS 1.2 und 1.3, mit Zertifikat-Pinning für Server mit selbst signiertem Zertifikat. Ein fehlgeschlagener Test zeigt den Fingerabdruck des Zertifikats und die Schaltfläche "Trust this certificate"
- Fehlermeldungen nennen Ursache und Lösung, etwa bei "Host not allowed" oder geändertem SSH-Hostschlüssel
- Auch als MariaDB Client mit MariaDB SSH-Tunnel nutzt du denselben Editor, denselben Schema-Browser und dieselben Widgets. Passwörter und Schlüssel liegen verschlüsselt im Android Keystore

### Sql-editor und schema-browser

- Editor mit Syntaxhervorhebung und einer Tastenzeile für Anführungszeichen, Klammern und Semikolons
- Ergebnistabelle mit Spaltentypen, NULL-Markierung und Detailansicht für die ganze Zeile
- Datenbank wählen, dann Tabellen, Views, Prozeduren und Funktionen durchsuchen, jeweils 100 Zeilen
- Gespeicherte Abfragen, ein Verlauf der letzten 200 Ausführungen und Export der Ergebnisse als CSV
- Schreibgeschützter Modus pro Verbindung und eine Rückfrage vor UPDATE oder DELETE ohne WHERE

### Mysql dashboard und berichte

- Baue aus gespeicherten Abfragen ein MySQL Dashboard
- Jedes Diagramm ist eine Zahl, Tabelle, Linie, Balken- oder Kreisgrafik
- Parameter wie Zeitraum oder Land ändern alle Diagramme auf einmal, auch im Datenbank Dashboard mit mehreren MySQL Berichten
- Jedes Diagramm hat eine Textzusammenfassung für Screenreader und eine Tabellenansicht

### Mysql widget für den startbildschirm

- Ein MySQL Widget zeigt eine Zahl, eine kleine Tabelle oder eine Sparkline aus einer gespeicherten Abfrage
- Du wählst Abfrage, Anzeige und Intervall (mindestens 15 Minuten) und kannst die Aktualisierung auf WLAN beschränken
- Schlägt eine Aktualisierung fehl, bleibt der letzte Wert stehen und wird als veraltet markiert
- Das Datenbank Widget läuft auch über einen MySQL SSH Tunnel
- Schwellenwert-Alarme senden eine Benachrichtigung, wenn ein Widget-Wert deine Grenze überschreitet (Pro)

### Smartphone, tablet und foldable

- Zuerst fürs Smartphone gebaut, mit zwei Bereichen auf Tablets und aufgeklappten Foldables
- Helles und dunkles Design folgen der Systemeinstellung
- Beschriftungen für Screenreader und große Touchflächen

### Deine daten bleiben auf dem gerät

- Dieser MySQL Client braucht kein Konto und kein Backend
- Optionale Biometrie-Sperre für die App und für einzelne Verbindungen
- Widgets und Hintergrundaktualisierung lesen die Zugangsdaten ohne Abfrage, deshalb bleiben Widget-Werte auch bei gesperrter App sichtbar
- Verschlüsselter Export und Import von Verbindungen und Dashboards mit einer Passphrase deiner Wahl
- Das Android-Backup ist für die App abgeschaltet

### Basisversion und pro

- Die Basisversion enthält 2 Verbindungen, 1 Widget, 3 Berichte, den vollen SQL-Editor, SSH-Tunnel, TLS und Export
- Pro ist ein In-App-Kauf über Google Play
- Pro hebt die Grenzen für Verbindungen, Widgets und Berichte auf und ergänzt Schwellenwert-Alarme

## Screenshots

- [connections-list](https://apps.schimpf.es/mysql-pocket/screen-1.png)
- [ssh-tunnel](https://apps.schimpf.es/mysql-pocket/screen-2.png)
- [tls-readonly](https://apps.schimpf.es/mysql-pocket/screen-3.png)
- [settings](https://apps.schimpf.es/mysql-pocket/screen-4.png)

## Ratgeber

- [MySQL Widget für den Android Startbildschirm](https://apps.schimpf.es/mysql-pocket/de/mysql-home-screen-widget-android/index.md): MySQL Widget für Android: Zeige das Ergebnis einer Abfrage als Zahl, Tabelle oder Sparkline auf dem Startbildschirm. Einrichtung, Intervall und Alarme.
- [MySQL SSH Tunnel auf Android einrichten](https://apps.schimpf.es/mysql-pocket/de/mysql-ssh-tunnel-android/index.md): MySQL SSH Tunnel auf Android einrichten: Hostfelder, Schlüssel, Jump Hosts, TLS und typische Fehler bei MySQL und MariaDB über SSH.

## Häufige Fragen

### Welche Datenbanken unterstützt der MySQL Client?

MySQL und MariaDB, direkt oder über einen SSH-Tunnel mit TLS 1.2 oder 1.3. Postgres, SQL Server und SQLite werden nicht unterstützt.

### Wo liegen meine Daten und Passwörter?

Nur auf deinem Gerät. Die App hat kein Konto und kein Backend, Passwörter und SSH-Schlüssel sind mit dem Android Keystore verschlüsselt. Das Android-Backup ist für die App abgeschaltet.

### Kann ich vom Handy aus Daten oder das Schema ändern?

Der SQL-Editor führt jede Anweisung aus, die du schreibst, und ein schreibgeschützter Modus pro Verbindung blockiert Schreibzugriffe. Vor UPDATE oder DELETE ohne WHERE fragt die App nach. Das Schema bearbeiten kannst du nicht, nur Tabellen, Views, Prozeduren und Funktionen durchsuchen.

### Was kostet etwas?

Die Basisversion enthält 2 Verbindungen, 1 Widget, 3 Berichte, den vollen SQL-Editor, SSH-Tunnel, TLS und Export. Pro ist ein einmaliger In-App-Kauf über Google Play, hebt diese Grenzen auf und ergänzt Schwellenwert-Alarme.

### Ab welcher Android-Version läuft die App?

Ab Android 10 (API 29), auf Smartphones, Tablets und Foldables.

### Wie oft aktualisiert sich ein Widget auf dem Startbildschirm?

Frühestens alle 15 Minuten, alternativ alle 30 Minuten, 1 Stunde oder 6 Stunden. Widgets führen nur SELECT-Abfragen aus, und bei einer fehlgeschlagenen Aktualisierung bleibt der letzte Wert als veraltet markiert stehen.
