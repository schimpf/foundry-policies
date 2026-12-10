# Umgangsprotokoll: CSV-Hash prüfen (SHA-256)

> Prüfe, ob eine exportierte Umgangsprotokoll-CSV noch zur SHA-256-Zeile darin passt. Datei einfügen und den Hash des Textes vergleichen.

- Web: https://apps.schimpf.es/co-parent-exchange-log/de/custody-log-hash-checker/
- App: Exchange Log: Umgangsprotokoll, https://apps.schimpf.es/co-parent-exchange-log/de/index.md
## So funktioniert die Prüfung

Jeder CSV-Export aus dem Umgangsprotokoll von Exchange Log endet mit Kommentarzeilen, die mit # beginnen. Eine davon lautet Body SHA-256, gefolgt von 64 Hex-Zeichen. Dieser Wert ist der SHA-256-Hash des gesamten Textes über der ersten Zeile, die mit # Range beginnt.

Der Prüfer wiederholt dieselben Schritte in deinem Browser:

- Er schneidet den eingefügten Text an der ersten Zeile ab, die mit # Range beginnt.
- Er bildet den Hash über alles über dieser Zeile, einschließlich der Kopfzeile und des letzten Zeilenumbruchs.
- Er liest die Zeile Body SHA-256 oder den Hash, den du im zweiten Feld eingibst, und vergleicht beide.

Der PDF-Bericht druckt denselben Hash der Einträge. Du kannst ihn also aus dem PDF abtippen, um eine CSV für denselben Zeitraum zu prüfen.

Nichts verlässt die Seite. Ein Skript auf der Seite berechnet den Hash lokal.

## Rechenbeispiel

SHA-256 ist in NIST FIPS 180-4 (Secure Hash Standard, 2015) festgelegt. Der Testvektor dieses Dokuments sind die drei Buchstaben abc, deren Hash lautet:

ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad

Ändert sich ein Buchstabe, ändert sich der ganze Wert. In einer CSV ergibt es einen anderen Body SHA-256, wenn aus einer Zeile mit 12 Minuten Verspätung eine mit 21 Minuten wird, und der Prüfer zeigt eine Abweichung.

Der vorausgefüllte Text ist ein kurzes Beispiel ohne Zeile Body SHA-256. Das Ergebnis zeigt daher den berechneten Hash und meldet, dass nichts verglichen wurde. Füge einen echten Export ein, um eine Übereinstimmung oder eine Abweichung zu sehen.

## Was eine Übereinstimmung bedeutet

Eine Übereinstimmung zeigt, dass der Text über der Zeile # Range derselbe ist, den die App beim Erstellen der Datei gehasht hat. Tabellenprogramme, die eine CSV neu speichern, ändern oft Anführungszeichen, Datumsformate oder Zeilenumbrüche, was ebenfalls zu einer Abweichung führt. Prüfe die Datei, bevor du sie in einem solchen Programm öffnest.

## Was der Rechner auslässt

Der Rechner prüft den Kettenanfang nicht. In der App ist jede gespeicherte Fassung jedes Eintrags mit der davor verknüpft, und die App kann diese ganze Kette gegen die gespeicherten Einträge und Fotos prüfen. Der Export enthält den Kettenanfang außerdem in einer Zeile # Chain head, die der Prüfer nicht testet.

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/de/custody-log-hash-checker/
