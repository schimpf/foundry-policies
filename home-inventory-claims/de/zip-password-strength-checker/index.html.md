# Hausrat Inventar: ZIP-Passwort Stärke prüfen

> Passwort für den verschlüsselten Hausrat-Export prüfen: Bewertung von Home Inventory Claims und was für die nächste Stufe fehlt.

- Web: https://apps.schimpf.es/home-inventory-claims/de/zip-password-strength-checker/
- App: Kept: Hausrat Inventar, https://apps.schimpf.es/home-inventory-claims/de/index.md
## So wird das Passwort bewertet

Die App schützt den verschlüsselten ZIP-Export Ihres Hausrat Inventars mit einem Passwort, das Sie wählen. Sie wendet diese Regeln an:

- Das Passwort braucht mindestens 10 Zeichen und muss zweimal identisch eingegeben werden. Kürzere Passwörter werden abgelehnt.
- Start bei 1 Punkt (schwach).
- +1, wenn es mindestens 2 Zeichenarten und mindestens 6 verschiedene Zeichen enthält.
- +1, wenn es mindestens 3 Zeichenarten enthält oder 16 Zeichen oder länger ist.
- +1, wenn es mindestens 3 Zeichenarten enthält, mindestens 14 Zeichen lang ist und mindestens 10 verschiedene Zeichen hat.

Zeichenarten sind Kleinbuchstaben, Großbuchstaben, Ziffern und Sonderzeichen. Die Stufen heißen schwach (1), mittel (2), gut (3) und stark (4).

## Rechenbeispiel

| Passwort | Länge | Zeichenarten | Verschiedene Zeichen | Bewertung |
|---|---|---|---|---|
| kitchenbox | 10 | 1 | 10 | Schwach |
| kitchen2024 | 11 | 2 | 10 | Mittel |
| Maple#Tree2024 | 14 | 4 | 11 | Stark |

"kitchenbox" bekommt nur den Startpunkt. "kitchen2024" erhält einen Punkt für zwei Zeichenarten und mindestens 6 verschiedene Zeichen. "Maple#Tree2024" erfüllt alle drei Bedingungen.

## Was der Prüfer nicht berücksichtigt

- Die Bewertung zählt Länge und Zeichenarten. Sie prüft nicht auf gängige Wörter oder Namen, deshalb kann ein langer Satz aus Wörterbuchwörtern trotzdem als stark gelten. Eine zufällige Passphrase ist schwerer zu erraten.
- Diese Seite läuft in Ihrem Browser und sendet nichts irgendwohin. Testen Sie trotzdem ein ähnliches Passwort statt Ihres echten.
- Ein verlorenes Passwort kann nicht wiederhergestellt werden. Die App warnt Sie beim Export. Schreiben Sie das Passwort auf und bewahren Sie es getrennt von der Datei auf.
- Die App erinnert Sie außerdem daran, den Export vom Gerät zu kopieren, und teilt ihn über das Android-Teilen-Menü.

An interactive calculator is on the web page: https://apps.schimpf.es/home-inventory-claims/de/zip-password-strength-checker/
