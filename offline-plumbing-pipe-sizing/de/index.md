# Rohrgröße berechnen

> Rohrgröße berechnen: Hazen-Williams, Druckverlust Rohr nach IPC und UPC

- Android-App, Gerrit Schimpf
- Web: https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.offlineplumbingpipesizing&hl=de
- Datenschutz: https://apps.schimpf.es/offline-plumbing-pipe-sizing/privacy/
- Tools
- Kontakt: apps@schimpf.es
- EN: https://apps.schimpf.es/offline-plumbing-pipe-sizing/index.md
- ES: https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/index.md

## Über die App

Mit dieser App können Installateure, Auszubildende und Kalkulatoren die Rohrgröße berechnen. Sie geben die Summe der WSFU oder den Durchfluss in GPM ein, wählen den Rohrwerkstoff und lesen die kleinste Größe ab, bei der die Geschwindigkeit unter dem Grenzwert bleibt.

Beispiel: 24 WSFU bei Spülkasten ergeben 21,1 GPM. In Kupfer Typ L mit 8 fps Grenzwert (kalt) läuft 1 Zoll mit 8,20 fps und liegt darüber. 1-1/4 Zoll läuft mit 5,39 fps und 4,96 psi Druckverlust je 100 ft. Bei 60 ft gerader Leitung sind es 2,98 psi.

## Funktionen

### Von wsfu auf gpm

Die App rechnet WSFU mit der gemeinfreien Hunter-Kurve in GPM um. Sie wählen Spülkasten oder Druckspüler. Kennen Sie den Durchfluss schon, geben Sie GPM direkt ein.

### Rohrdimensionierung nach ipc und upc

- IPC und UPC, Ausgaben 2024 und 2021
- Bei jedem Ergebnis stehen die Abschnittsnummern für Methode, Hunter-Kurve, Geschwindigkeitsgrenze und C-Wert
- UPC rechnet nach Anhang A (Hunter-Kurve plus Geschwindigkeit)
- Ein Hinweis, wenn die Größe unter einem Code-Minimum liegt, zum Beispiel 3/4 Zoll Hausanschluss
- Rohrdurchmesser berechnen von 1/2 bis 4 Zoll

### Druckverlust rohr

- Hazen-Williams Rechner mit C-Werten von 130 für Kupfer und 150 für Kunststoff, Ergebnis in psi je 100 ft
- Tabelle aller Größen mit Fließgeschwindigkeit Rohr in fps und Druckverlust. Überschreitungen sind mit Symbol und Text markiert
- Gesamtverlust in psi, sobald Sie eine Länge eingeben (gerades Rohr, ohne Formstücke)
- Die Geschwindigkeitsgrenze kommt aus dem Code oder aus Herstellerangaben, die als nicht Code gekennzeichnet sind
- Kalt oder warm ändert die Standardgrenze, bei Kupfer zum Beispiel 8 fps kalt und 5 fps warm
- Sie können die Grenze ändern und auf den Standard zurücksetzen

### Werkstoffe

- Enthalten: Kupfer Typ L und PEX (CTS, SDR 9)
- Mit Pro: Kupfer Typ K und M, CPVC (CTS), PEX-AL-PEX und PE-RT
- Jeder Werkstoff rechnet mit seinen veröffentlichten Innendurchmessern

### Gespeicherte aufträge (PRO)

Sie benennen einen Auftrag und legen Code, Ausgabe und Spülart einmal fest. Für jede Leitung fügen Sie einen Abschnitt hinzu, mit eigenem Werkstoff, Temperatur, Geschwindigkeitsgrenze und Länge. Der Druckverlust steht je Abschnitt, eine Gesamtsumme gibt es nicht. Pro wird über Google Play gekauft und funktioniert danach ohne Verbindung.

### Widget

Ein Widget auf dem Startbildschirm zeigt die letzte Berechnung: Größe, Werkstoff, GPM, Geschwindigkeit, Druckverlust, Code und Ausgabe. Auftragsnamen zeigt es nie.

### Datenschutz

Die App hat kein Konto, keine Analyse und keine Internetberechtigung. Letztes Ergebnis und Aufträge bleiben auf dem Handy und sind vom Cloud-Backup ausgenommen.

### Wichtig zu wissen

- Nur US-Einheiten (GPM, psi, Fuß, Zoll). Die App ist auf Englisch
- Die Werte werden aus gemeinfreien Daten und veröffentlichten Innendurchmessern berechnet. Sie können leicht von gedruckten Code-Tabellen abweichen
- Formstücke, Wasserzähler, Höhenunterschied, Netzdruck und lokale Änderungen sind nicht enthalten
- Die App ist ein Nachschlagewerk. Sie ersetzt weder den gültigen Code noch die zuständige Behörde

## Screenshots

- [result](https://apps.schimpf.es/offline-plumbing-pipe-sizing/screen-1.png)
- [size-table](https://apps.schimpf.es/offline-plumbing-pipe-sizing/screen-2.png)
- [calculator](https://apps.schimpf.es/offline-plumbing-pipe-sizing/screen-3.png)
- [settings](https://apps.schimpf.es/offline-plumbing-pipe-sizing/screen-4.png)

## Ratgeber

- [Rohrgröße berechnen: Kupfer und PEX Tabelle nach GPM](https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/copper-and-pex-pipe-size-chart-gpm/index.md): Rohrdimensionierung Trinkwasser: Tabelle für Kupfer Typ L und PEX, 1/2 bis 4 Zoll, max. GPM bei 5 und 8 fps, Innendurchmesser, Rechenbeispiel.
- [Druckverlust Rohr berechnen: Hazen-Williams Formel](https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/hazen-williams-friction-loss-formula/index.md): Hazen-Williams Rechner für den Druckverlust im Rohr: Formel in psi je 100 ft, C-Werte für Kupfer und PEX, Rohrgröße berechnen mit Beispiel.
- [WSFU in GPM umrechnen: Hunter Kurve und Rohrgröße](https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/wsfu-to-gpm-conversion-chart/index.md): WSFU in GPM umrechnen für die Rohrdimensionierung: Tabelle der Hunter Kurve für Spülkasten und Druckspüler, mit Rechenbeispiel von Hand.

## Häufige Fragen

### Was berechnet die App?

Sie rechnet WSFU mit der Hunter-Kurve in GPM um (Spülkasten oder Druckspüler) und berechnet die Rohrgröße von 1/2 bis 4 Zoll. Jedes Ergebnis zeigt die kleinste Größe innerhalb der Geschwindigkeitsgrenze, die Fließgeschwindigkeit in fps und den Druckverlust nach Hazen-Williams in psi je 100 ft, mit Abschnittsnummern aus IPC oder UPC.

### Was kann die App nicht?

Formstücke, Wasserzähler, Höhenunterschied, Netzdruck, lokale Änderungen und die Dimensionierung von Abwasser und Entlüftung sind nicht enthalten. Code-Mindestgrößen, zum Beispiel 3/4 Zoll für einen Hausanschluss, erzwingt sie nicht, sie zeigt einen Hinweis.

### Braucht die App Internet und wo bleiben meine Daten?

Die App hat keine Internetberechtigung, kein Konto und keine Analyse. Letztes Ergebnis und gespeicherte Aufträge bleiben auf Ihrem Handy und sind vom Cloud-Backup ausgenommen.

### Was ist kostenlos und was braucht einen Kauf?

Der Rechner für einen Abschnitt, Kupfer Typ L, PEX, IPC und UPC (2024 und 2021) und das Widget sind kostenlos. Der einmalige Pro-Kauf über Google Play bringt gespeicherte Aufträge mit mehreren Abschnitten und fünf weitere Werkstoffe: Kupfer Typ K und M, CPVC (CTS), PEX-AL-PEX und PE-RT.

### Welche Android-Versionen und Einheiten unterstützt die App?

Sie läuft ab Android 8.0 (API 26) auf Handys und Tablets. Die App ist auf Englisch und rechnet nur in US-Einheiten (GPM, psi, Fuß, Zoll).
