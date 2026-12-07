# Ping-Rechner: Ist mein Ping gut? Auswertung in ms

> Gib deine Ping-Zeiten ein und erhalte Minimum, Durchschnitt, Maximum und Paketverlust. Jede Antwort wird als gut, mittel oder schlecht bewertet.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/de/ping-test-results-calculator/
- App: WLAN-Scanner & Netzwerktools, https://apps.schimpf.es/wifi-manager-and-test-tool/de/index.md
## So kommt die Antwort zustande

Gib die Laufzeiten eines Ping-Durchlaufs in Millisekunden ein. Eine verlorene Antwort schreibst du als x. Der Rechner ermittelt:

- Antworten und verlorene Antworten sowie den Verlust in Prozent (verloren geteilt durch gesendet).
- Minimum, Durchschnitt und Maximum der Antworten, die angekommen sind.
- Eine Bewertung für jede Antwort, mit denselben Grenzen wie das Latenzdiagramm in der App: unter 30 ms ist gut, 30 bis unter 100 ms ist mittel, ab 100 ms ist schlecht.

Die Gesamtbewertung nutzt den Durchschnitt. Verlorene Antworten gehen nicht in den Durchschnitt ein, deshalb zählt der Verlust für sich.

## Rechenbeispiel

Ein Durchlauf mit 10 Pings: 12, 14, 11, 13, 95, 12, x, 15, 120, 13.

- Gesendet 10, Antworten 9, verloren 1, also 10 % Verlust.
- Minimum 11 ms, Maximum 120 ms.
- Durchschnitt: (12 + 14 + 11 + 13 + 95 + 12 + 15 + 120 + 13) / 9 = 305 / 9 = 33,9 ms.
- Bewertung: 7 Antworten gut, 1 mittel (95 ms), 1 schlecht (120 ms).

Der Durchschnitt von 33,9 ms ist mittel, obwohl die meisten Antworten schnell waren. Zwei Ausreißer und ein Verlust sind das eigentliche Ergebnis, und sie deuten auf Störungen oder ein ausgelastetes Netz hin.

## Was der Rechner nicht kann

- Er sendet keine Pings. Das macht der Bildschirm Tools in der App. Er zeichnet die Antworten als Live-Diagramm mit der Durchschnittslinie und einer roten Markierung für jede verlorene Antwort.
- Er kann nicht sagen, woher die Verzögerung kommt. Ein Ping auf den Router (bei der Fritz!Box meist 192.168.178.1) zeigt den WLAN-Abschnitt, ein Ping auf eine öffentliche Adresse den ganzen Weg, und Traceroute zeigt jeden Sprung dazwischen.
- Die Grenzen von 30 und 100 ms sind der eigene Richtwert der App. Ein Videoanruf oder ein Online-Spiel braucht eventuell weniger, eine Webseite lädt auch mit mehr problemlos.
- Signalstärke und überfüllte Kanäle erklären Ausreißer oft. Siehe die WLAN-Signalstärke-Tabelle und die WLAN-Kanaltabelle.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/de/ping-test-results-calculator/
