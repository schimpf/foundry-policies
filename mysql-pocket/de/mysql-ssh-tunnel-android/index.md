# MySQL SSH Tunnel auf Android einrichten

> MySQL SSH Tunnel auf Android einrichten: Hostfelder, Schlüssel, Jump Hosts, TLS und typische Fehler bei MySQL und MariaDB über SSH.

- Web: https://apps.schimpf.es/mysql-pocket/de/mysql-ssh-tunnel-android/
- App: MySQL Pocket: MySQL SSH Tunnel, https://apps.schimpf.es/mysql-pocket/de/index.md
Ein MySQL SSH Tunnel führt dich zu einer Datenbank, die aus dem Internet nicht erreichbar ist. Dein Handy meldet sich an einem SSH-Server an, und dieser Server baut die Verbindung zu MySQL für dich auf. Diese Anleitung zeigt, wie du mit MySQL Pocket einen MySQL Client über SSH auf Android einrichtest, was die Felder bedeuten und wie du die häufigsten Fehler behebst. Für einen MariaDB Client mit MariaDB SSH läuft es genauso.

## So funktioniert der Tunnel

1. Die App öffnet eine SSH-Verbindung zu deinem SSH-Host (Port 22, solange du ihn nicht änderst).
2. Die App öffnet auf dem Handy selbst einen lokalen Port, nur an 127.0.0.1 gebunden, mit einer von Android gewählten Nummer.
3. SSH leitet diesen lokalen Port an den Datenbank-Host und Port weiter, die du eingegeben hast.
4. Der MySQL-Login läuft über den weitergeleiteten Port.

Außerhalb des Handys kann niemand diesen lokalen Port nutzen, weil er nur auf der Loopback-Adresse lauscht. Der Datenbankport (standardmäßig 3306) muss nie aus dem Internet erreichbar sein. Nur der SSH-Port muss es sein.

## Was du brauchst

- Einen SSH-Server, den du vom Handy aus erreichst, mit einem Benutzer, der Ports weiterleiten darf.
- Die Adresse des MySQL- oder MariaDB-Servers, wie der SSH-Server sie sieht.
- Einen MySQL-Benutzer und sein Passwort.
- Ein SSH-Passwort oder einen privaten Schlüssel im OpenSSH- oder PEM-Format (ed25519 oder RSA, mit oder ohne Passphrase).

SSH-Server und Datenbank können dieselbe Maschine sein. Dann ist der Datenbank-Host meist `127.0.0.1`.

## Verbindung ausfüllen

Öffne den Verbindungseditor, tippe auf **New connection** und fülle die Abschnitte in dieser Reihenfolge aus.

### Server

| Feld | Was du einträgst |
|---|---|
| Name | Eine beliebige Bezeichnung, zum Beispiel "Shop DB" |
| Engine | MySQL oder MariaDB |
| Host | Die Datenbank-Adresse aus Sicht des SSH-Servers, etwa `127.0.0.1` oder `10.0.0.5` |
| Port | 3306, sofern dein Server keinen anderen Port nutzt |
| User, Password | Dein Datenbank-Login |
| Default database | Optional. Lass das Feld leer, um nach dem Verbinden eine Datenbank zu wählen |

Der häufigste Fehler ist die öffentliche Adresse des SSH-Servers an dieser Stelle. Läuft die Datenbank auf dem SSH-Server selbst, trage `127.0.0.1` ein. Läuft sie auf einer anderen Maschine im privaten Netz, trage deren private Adresse ein.

Der Editor lehnt einen Host mit URL, Pfad oder Leerzeichen ab, ebenso einen Host mit Port dahinter (`db.example.com:3306`). Trage den Port in das Feld Port ein.

### SSH tunnel

1. Schalte **Use SSH tunnel** ein.
2. Gib SSH-Host, SSH-Port (standardmäßig 22) und SSH-Benutzer ein.
3. Wähle **Password** oder **Private key**.
4. Füge bei einem Schlüssel den Schlüsseltext in das Feld für den privaten Schlüssel ein. Ergänze die Passphrase, falls der Schlüssel eine hat.

Die App speichert SSH-Passwort, Schlüssel und Passphrase im Android Keystore. Nach dem Speichern zeigen die Felder "Stored" und bleiben leer. Lass sie beim Bearbeiten der Verbindung leer, um die gespeicherten Werte zu behalten.

### Jump Hosts

Ist der SSH-Server nur über einen weiteren Server erreichbar, tippe auf **Add jump host**. Jeder Jump Host hat eigene Adresse, eigenen Port, eigenen Benutzer und ein eigenes Passwort oder einen eigenen Schlüssel. Die App verbindet sich in der angezeigten Reihenfolge mit den Jump Hosts und danach mit dem SSH-Host. Der Editor zeigt die Kette an, zum Beispiel `bastion → app-gateway → SSH host`. Ein Jump Host muss Weiterleitung erlauben.

### Security

Der Abschnitt Security bietet **Off**, **TLS 1.3** und **TLS 1.2+**. Eine neue Verbindung startet mit TLS 1.2+. Läuft der ganze Weg in einem SSH-Tunnel, kannst du TLS ausschalten, weil SSH den Verkehr schon verschlüsselt. Der Editor warnt, dass Daten ohne TLS im Klartext fließen, wenn kein SSH-Tunnel sie trägt.

## Testen und speichern

Tippe auf **Test**. Ein funktionierendes Setup zeigt "Connected" mit Engine und Serverversion. Stimmt etwas nicht, nennt die Meldung Ursache und Lösung. Tippe auf **Save**, wenn der Test besteht. Ein fehlgeschlagenes Speichern behält deine Eingaben und sagt, ob der Keystore oder der Speicher versagt hat.

## Warnungen zum Hostschlüssel

Beim ersten Verbinden mit einem SSH-Server speichert die App den Fingerabdruck (SHA-256) des Serverschlüssels. Bei späteren Verbindungen vergleicht sie den Schlüssel mit dem gespeicherten. Weicht er ab, bricht die App mit "SSH host key changed" ab und zeigt den neuen Fingerabdruck. Vertraue dem neuen Schlüssel nur, wenn du weißt, dass der Server neu installiert oder seine Schlüssel getauscht wurden.

## Fehler und Lösungen

| Meldung | Ursache | Lösung |
|---|---|---|
| SSH login failed | Der SSH-Server hat Benutzer, Passwort, Schlüssel oder Passphrase abgelehnt | Prüfe alle vier. Eine falsche Passphrase liefert dieselbe Meldung |
| Jump host unreachable | Ein früherer Server in der Kette hat nicht geantwortet | Prüfe seine Adresse und ob er Weiterleitung erlaubt |
| Connection refused | Auf Host und Port, die du eingegeben hast, lauscht (vom SSH-Server aus gesehen) nichts | Prüfe das Feld Host und den Port sowie ob MySQL läuft |
| Connection timed out | Eine Firewall verwirft den Verkehr | Öffne den SSH-Port für das Netz deines Handys |
| Host not allowed | MySQL akzeptiert deinen Benutzer nicht von der Adresse, von der die Verbindung kommt | Lege den Benutzer für `'%'` oder für die Adresse des SSH-Servers an |
| Login failed | Falscher Datenbank-Benutzer oder falsches Passwort | Prüfe beides |

Bei "Host not allowed" sieht die Datenbank die Adresse des SSH-Servers als Quelle der Verbindung. Ein Benutzer, der als `'app'@'10.0.0.5'` angelegt wurde, funktioniert, wenn 10.0.0.5 der SSH-Server ist. MySQL meldet das als Fehler 1130 und ein falsches Passwort als Fehler 1045 (MySQL 8.4 Reference Manual, "Error Messages Reference").

## Den Tunnel für Widgets nutzen

Startbildschirm-Widgets und die Hintergrundaktualisierung nutzen dieselben Verbindungseinstellungen, deshalb funktioniert ein Datenbank Widget hinter einem Tunnel. Die App öffnet den Tunnel, wenn eine Aktualisierung ihn braucht. Die SSH-Zugangsdaten liest die App ohne Abfrage aus dem Keystore, auch wenn die Verbindung eine Biometrie-Sperre hat.

MySQL Pocket enthält den SSH-Tunnel in der Basisversion, zusammen mit 2 Verbindungen, 1 Widget und 3 Berichten.
