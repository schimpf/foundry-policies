# Portscan-Dauer berechnen (TCP-Connect-Scan)

> Gib Ports oder einen Portbereich ein und erhalte die längste Dauer eines TCP-Connect-Scans. Die Liste wird gegen das Limit von 1.024 Ports geprüft.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/de/port-scan-time-calculator/
- App: WLAN-Scanner & Netzwerktools, https://apps.schimpf.es/wifi-manager-and-test-tool/de/index.md
## So kommt die Antwort zustande

Ein TCP-Connect-Scan versucht, zu jedem Port eine Verbindung aufzubauen. Drei Dinge können passieren:

- Offen: Das Gerät nimmt die Verbindung an.
- Abgelehnt: Das Gerät antwortet, dass dort nichts lauscht. Das geht schnell.
- Keine Antwort: Eine Firewall verwirft das Paket, und der Scan wartet bis zum Timeout.

Die App prüft bis zu 32 Ports gleichzeitig und wartet pro Port höchstens 500 ms. Der langsamste Fall ist ein Gerät, das auf keinem Port antwortet. Dann läuft der Scan in Runden zu je 32 Ports, und jede Runde dauert 500 ms:

längste Dauer = aufrunden(Ports / 32) x 0,5 Sekunden

Die App akzeptiert höchstens 1.024 Ports pro Scan. Sie liest einzelne Ports (80), Bereiche (20-25) und Listen (22,80,443) oder eine Mischung, jeweils von 1 bis 65.535. Doppelte Ports zählen einmal. Abgelehnt werden eine Liste mit mehr als 1.024 Ports, ein Bereich, dessen Anfang über dem Ende liegt, und ein Port außerhalb von 1 bis 65.535.

## Rechenbeispiel

Du scannst die Ports 1-1024 auf einem Gerät, das jedes Paket verwirft.

- 1.024 Ports / 32 gleichzeitig = 32 Runden.
- 32 Runden x 0,5 s = höchstens 16 Sekunden.

Die Voreinstellung Common hat 24 Ports. Das ist eine Runde, also höchstens 0,5 Sekunden. Ein Gerät, das geschlossene Ports ablehnt, ist schneller fertig als bei beiden Werten.

## Was der Rechner nicht kann

- Er scannt nichts. Der Bildschirm Tools in der App führt den Scan aus und listet die offenen Ports auf.
- Die echte Dauer hängt vom Gerät ab. Abgelehnte Ports antworten in Millisekunden, und ein langsames Handy oder ein schwaches WLAN-Signal kostet Zeit.
- Er nennt den längsten Fall, ein echter Scan ist meist kürzer.
- Scanne nur deine eigenen Geräte und Netze. Dafür ist die App gebaut, und sie warnt, wenn ein Ziel keine lokale Adresse ist.
- Was jeder offene Port bedeutet, steht in der Liste häufiger Netzwerk-Ports auf dieser Seite.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/de/port-scan-time-calculator/
