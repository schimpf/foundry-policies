# WLAN-Scanner & Netzwerktools

> Sieh, wer in deinem WLAN ist. Ping, Traceroute, DNS und Port-Checks.

- Android-App, Gerrit Schimpf
- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/de/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.wifimanagerandtesttool&hl=de
- Datenschutz: https://apps.schimpf.es/wifi-manager-and-test-tool/privacy/
- Tools
- Kontakt: apps@schimpf.es
- EN: https://apps.schimpf.es/wifi-manager-and-test-tool/index.md
- ES: https://apps.schimpf.es/wifi-manager-and-test-tool/es/index.md

## Über die App

Wer ist in meinem WLAN? Warum ist es so langsam? WLAN-Scanner & Netzwerktools hilft dir, das herauszufinden, und lässt die Ergebnisse auf deinem Handy.

## Funktionen

### Geräte in deinem netzwerk

- Scanne dein Heimnetz und sieh jedes Gerät, das antwortet
- Namen stammen aus mDNS, UPnP/SSDP, NetBIOS und deinem Router, dazu eine eingebaute Herstellerdatenbank
- Gib Geräten eigene Namen und markiere sie als vertrauenswürdig oder verdächtig
- Erstmals gesehene Geräte werden markiert, damit Unbekannte auffallen
- Liste durchsuchen, filtern und sortieren

### Netzwerktools

- Ping mit Latenzdiagramm. Ist ICMP blockiert, nutzt die App stattdessen einen TCP-Test
- Traceroute
- DNS-Abfrage: A-, AAAA- und PTR-Einträge
- Port-Scan mit Voreinstellungen oder eigenen Ports, bis zu 1024 pro Durchlauf
- Die Tools zielen standardmäßig auf dein lokales Netz. Bei öffentlichen Adressen wird vorher nachgefragt

### Wlan-info

- Netzwerkname, Signalstärke, Band, Kanal, Verbindungsgeschwindigkeit und WLAN-Standard
- Deine IP-Adresse, Gateway, DNS-Server und Subnetz

### Homescreen-widget

- Geräteanzahl und letzter Scan auf einen Blick

### Pro (EIN KAUF IN DER APP)

Scan, Gerätenamen, Vertrauensmarkierungen, WLAN-Info und alle Tools funktionieren ohne Kauf. Pro lässt sich auf jedem Gerät mit demselben Google-Konto wiederherstellen.

- Warnungen bei neuen Geräten, wenn du dich mit dem WLAN verbindest und etwa alle 15 Minuten
- Geräteverlauf: sieh, wann jedes Gerät online war
- Berichte als CSV oder PDF exportieren, am Ort deiner Wahl

### Datenschutz

- Kein Konto, keine Werbung, keine Analyse, kein Tracking
- Gerätelisten bleiben auf deinem Handy und sind vom Cloud-Backup ausgenommen
- Es wird nichts hochgeladen. Kontakt gibt es nur zu Google Play, für den Pro-Kauf
- Exporte passieren nur auf deinen Wunsch, an einen Ort, den du wählst
- In den Einstellungen kannst du alle Daten löschen

### Grenzen

Funktioniert im hellen und dunklen Modus, auf Handys und Tablets, mit TalkBack. Scanne nur Netzwerke und Hosts, die du testen darfst.

- Scannt IPv4-/24-Netze, zum Beispiel 192.168.1.0/24. Kein IPv6. Nicht für Firmennetzwerke gedacht
- Android 10 und neuer verbergen MAC-Adressen vor Apps, daher werden Geräte wenn möglich über den Namen erkannt. Geräte mit zufälliger MAC können beim erneuten Verbinden als neu erscheinen
- Hintergrundprüfungen laufen etwa alle 15 Minuten oder später. Energiesparmodus und manche Hersteller können sie verzögern oder stoppen, und ein Gerät, das zwischen zwei Prüfungen kommt und geht, kann unbemerkt bleiben
- Der WLAN-Name erfordert die Standortberechtigung. Das ist eine Android-Vorgabe. Die App nutzt oder speichert deinen Standort nicht

## Screenshots

- [Devices](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-1.png)
- [Ping](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-2.png)
- [Ports](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-3.png)
- [WiFi](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-4.png)
- [Alerts](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-5.png)
- [Settings](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-6.png)

## Rechner

- [Ist mein Ping gut, mittel oder schlecht?](https://apps.schimpf.es/wifi-manager-and-test-tool/de/ping-test-results-calculator/index.md): Ping-Rechner: Ist mein Ping gut? Auswertung in ms
- [Wie lange dauert mein Portscan?](https://apps.schimpf.es/wifi-manager-and-test-tool/de/port-scan-time-calculator/index.md): Portscan-Dauer berechnen (TCP-Connect-Scan)
- [Wie viele Geräte passen in mein Subnetz und welcher Block wird gescannt?](https://apps.schimpf.es/wifi-manager-and-test-tool/de/subnet-mask-and-cidr-calculator/index.md): Subnetzmaske und CIDR Rechner für dein Heimnetz

## Ratgeber

- [Häufige Netzwerk-Ports: Liste und Bedeutung](https://apps.schimpf.es/wifi-manager-and-test-tool/de/common-network-ports-list/index.md): Liste häufiger TCP-Ports im Heimnetz, wofür jeder Dienst da ist und wie du in deinem eigenen WLAN prüfst, welche Ports ein Gerät offen hat.
- [WLAN-Kanäle und Frequenzen: Tabelle (2,4, 5, 6 GHz)](https://apps.schimpf.es/wifi-manager-and-test-tool/de/wifi-channel-and-frequency-chart/index.md): WLAN-Frequenz in MHz in die Kanalnummer umrechnen, mit Tabelle für 2,4, 5 und 6 GHz und Tipps, wie du den besten Kanal wählst.
- [WLAN-Signalstärke-Tabelle (dBm und Signalqualität)](https://apps.schimpf.es/wifi-manager-and-test-tool/de/wifi-signal-strength-chart/index.md): Was WLAN-Werte von -30 bis -100 dBm bedeuten: Tabelle, Schnellprüfung und was du bei schwachem Signal tun kannst.

## Häufige Fragen

### Was kann die App?

Sie scannt dein Heimnetz und listet jedes Gerät auf, das antwortet, mit Namen und Hersteller, soweit sie diese findet. Dazu kommen Ping, Traceroute, DNS-Abfrage, ein Port-Scan mit bis zu 1024 Ports pro Durchlauf und ein Bildschirm mit WLAN-Info zu Signal, Band, Kanal und Verbindungsgeschwindigkeit.

### Was kann die App nicht?

Sie scannt IPv4-/24-Netze, zum Beispiel 192.168.1.0/24, und unterstützt kein IPv6. Sie ist nicht für Firmennetzwerke gedacht, sperrt keine Geräte und ändert nichts an deinem Router.

### Wo bleiben meine Daten?

Gerätelisten, Namen und Verlauf bleiben auf deinem Handy und sind vom Cloud-Backup ausgenommen. Es gibt kein Konto, keine Werbung und keine Analyse. Kontakt gibt es nur zu Google Play, für den Pro-Kauf, und in den Einstellungen kannst du alle Daten löschen.

### Was kostet etwas?

Scan, Gerätenamen, Vertrauensmarkierungen, WLAN-Info und alle Tools sind kostenlos. Warnungen bei neuen Geräten, Geräteverlauf und CSV- oder PDF-Export gehören zu Pro, einem einmaligen Kauf in der App, den du mit demselben Google-Konto wiederherstellen kannst.

### Welche Android-Versionen werden unterstützt?

Android 8 (API 26) und neuer. Android 10 und neuer verbergen MAC-Adressen vor Apps, daher erkennt die App Geräte wenn möglich am Namen, und ein Gerät mit zufälliger MAC kann beim erneuten Verbinden als neu erscheinen.

### Warum fragt die App nach der Standortberechtigung?

Android verlangt sie, bevor eine App den WLAN-Namen lesen darf. Die App nutzt oder speichert deinen Standort nicht und funktioniert ohne die Berechtigung, nur ohne Netzwerknamen.
