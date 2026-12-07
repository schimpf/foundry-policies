# Subnetzmaske und CIDR Rechner für dein Heimnetz

> Gib eine IPv4-Adresse und das Präfix ein und erhalte Subnetzmaske, nutzbare Hosts und den Adressblock, den ein LAN-Scan abdeckt. Für /16 bis /30.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/de/subnet-mask-and-cidr-calculator/
- App: WLAN-Scanner & Netzwerktools, https://apps.schimpf.es/wifi-manager-and-test-tool/de/index.md
## So kommt die Antwort zustande

Das Präfix ist die Zahl der festen Bits in der Adresse. Ein /24 legt 24 Bits fest und lässt 8 für Hosts, der Block enthält also 2^8 = 256 Adressen. Zwei davon sind reserviert: die Netzadresse (die erste) und die Broadcast-Adresse (die letzte). Es bleiben 254 nutzbare Hostadressen.

Die Subnetzmaske ergibt sich aus dem Präfix. Ein /24 ist 255.255.255.0. Ein /22 ist 255.255.252.0. Die Netzadresse ist die IP, bei der die Host-Bits auf null stehen.

Die App scannt IPv4-Netze von /16 bis /30. Ein Präfix außerhalb dieses Bereichs wird abgelehnt. Ein Netz, das größer ist als ein /20 (4.094 Hosts), wird nicht vollständig gescannt. Die App scannt den /20-Block, der die Adresse des Handys enthält, damit ein Scan unter einer Minute bleibt.

Der Rechner wendet dieselben Regeln an. Er sagt dir außerdem, ob die Adresse in einem privaten Bereich liegt: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, Loopback oder Link-Local 169.254.0.0/16 (RFC 1918 und RFC 3927). Eine Fritz!Box vergibt zum Beispiel Adressen aus 192.168.178.0/24.

## Rechenbeispiel

Dein Handy hat 10.0.20.5 in einem /16-Netz (255.255.0.0).

- Ein /16 enthält 65.536 Adressen, davon sind 65.534 nutzbar.
- Das ist größer als ein /20, also wird das Scan-Präfix /20.
- Maske des /20: 255.255.240.0. Das dritte Oktett 20 wird auf 16 maskiert (20 AND 240), der Block ist also 10.0.16.0/20.
- Der Scan deckt 4.094 Hosts ab, von 10.0.16.1 bis 10.0.31.254.

Ein Gerät unter 10.0.40.9 im selben /16 liegt außerhalb dieses Blocks und taucht nicht auf.

## Was der Rechner nicht kann

- Er sieht dein Netz nicht an. Die App ermittelt per Ping-Sweep, welche Geräte antworten, liest dann Namen über mDNS, SSDP und NetBIOS und sucht den Hersteller in einer eingebauten Liste.
- Heimnetze sind fast immer ein /24, die Blockregel spielt zu Hause also selten eine Rolle.
- IPv6 und Präfixe außerhalb von /16 bis /30 deckt weder die App noch diese Seite ab.
- Er zeigt nicht, welche Adressen belegt sind. Das zeigt die Geräteliste in der App, mit Namen und den Markierungen vertrauenswürdig oder verdächtig.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/de/subnet-mask-and-cidr-calculator/
