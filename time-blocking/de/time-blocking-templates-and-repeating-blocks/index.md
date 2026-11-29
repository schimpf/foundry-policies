# Zeitblock Planer: Vorlagen und wiederkehrende Blöcke

> Vorlagen für Zeitblöcke mit Dauer und wie Wiederholungen (täglich, Montag bis Freitag, eigene Tage) im Tagesplaner für Android funktionieren.

- Web: https://apps.schimpf.es/time-blocking/de/time-blocking-templates-and-repeating-blocks/
- App: Tagesplaner Zeitblöcke, https://apps.schimpf.es/time-blocking/de/index.md
## Warum Blöcke wiederverwenden

Die meisten Tage enthalten dieselben Blöcke: ein Planungsfenster, die Mittagspause, eine tägliche Durchsicht. Sie jeden Tag neu zu tippen dauert länger als die Planung selbst. Vorlagen decken Blöcke ab, die du von Hand hinzufügst. Wiederkehrende Blöcke decken Blöcke ab, die nach einem Plan wiederkommen.

Diese Seite listet Vorlagen für Zeitblöcke mit Längen und zeigt, wie jede Wiederholung im Tagesplaner Time Blocking funktioniert.

## Ideen für Zeitblock-Vorlagen mit Längen

Eine Vorlage in der App enthält einen Namen, eine Dauer und eine Farbe. Sie hat keine Startzeit, die Uhrzeit wählst du beim Hinzufügen.

| Vorlage | Länge | Wochensumme bei einmal pro Wochentag |
|---|---|---|
| Tag planen | 15 Min. | 1 Std. 15 Min. |
| Konzentriertes Arbeiten | 2 Std. | 10 Std. |
| Mails | 30 Min. | 2 Std. 30 Min. |
| Mittagspause | 1 Std. | 5 Std. |
| Telefonate | 45 Min. | 3 Std. 45 Min. |
| Rückblick und Feierabend | 15 Min. | 1 Std. 15 Min. |
| Sport | 1 Std. | 5 Std. |

Die Wochensumme ist die Länge mal 5. Zum Beispiel sind 45 Minuten mal 5 gleich 225 Minuten, also 3 Std. 45 Min.

Nimm pro Art von Arbeit eine Farbe, dann hast du farbige Zeitblöcke auf einen Blick. Die Palette hat 12 Farben: Indigo, Blau, Cyan, Petrol, Grün, Limette, Bernstein, Orange, Koralle, Rot, Pink und Violett.

## Vorlage anlegen und nutzen

1. Öffne den Bereich Templates, um Vorlagen anzulegen, zu bearbeiten oder zu löschen. Beim Löschen musst du bestätigen.
2. Oder bearbeite einen Block, den du schon gesetzt hast, und speichere ihn als Vorlage.
3. Wenn du einen Block hinzufügst und mindestens eine Vorlage existiert, bietet eine Auswahl Block (leer) oder eine deiner Vorlagen an.
4. Wähle eine Vorlage und stelle dann die Startzeit ein.

Die App speichert die Dauer, daher erzeugt eine Vorlage Telefonate mit 45 Minuten immer einen Block von 45 Minuten.

## Wiederkehrende Blöcke im Tagesablauf

Ein Block kann sich wiederholen. Das Feld Repeat hat vier Auswahlmöglichkeiten:

- **Never**: ein einzelner Block.
- **Daily**: jeden Tag ab dem Startdatum.
- **Weekdays**: Montag bis Freitag.
- **Custom**: die Wochentage, die du ankreuzt, zum Beispiel Montag, Mittwoch und Freitag.

Du kannst ein Enddatum setzen. Der Block erscheint an jedem passenden Tag ab dem Startdatum bis einschließlich zum Enddatum.

### Rechenbeispiel

Ein Block "Tag planen" von 15 Minuten um 08:00 Uhr, wiederkehrend von Montag bis Freitag, beginnt an einem Montag und endet am Freitag der Folgewoche. Er erscheint an 10 Tagen (zwei Wochen von Montag bis Freitag). Das sind 10 mal 15 Minuten, also 2 Std. 30 Min. Planungszeit insgesamt.

Eine eigene Wiederholung an Montag, Mittwoch und Freitag ergibt für dieselben zwei Wochen 6 Termine.

## Einen Termin oder alle bearbeiten

Wenn du einen wiederkehrenden Block bearbeitest, verschiebst, in der Länge änderst oder löschst, fragt die App: "This occurrence" (dieser Termin) oder "All occurrences" (alle Termine).

- **This occurrence** ändert nur diesen Tag. Der Block wird an diesem Tag zu einem normalen einmaligen Block, und die Serie läuft um ihn herum weiter.
- **All occurrences** ändert die ganze Serie.

Diese Regeln solltest du kennen:

- Verschiebst du einen Termin auf einen anderen Tag, gilt das nur für diesen Termin. Eine ganze Serie kann den Tag nicht wechseln.
- Stellst du eine Serie von einem Termin aus auf Never, endet die Serie am Vortag, und dieser Tag wird zu einem einmaligen Block.
- Löschst du einen Termin, entfällt dieser Tag, und der Rest der Serie bleibt.

## Tagesaktionen und Wiederholungen

- **Tag duplizieren** kopiert ihn als einmalige Blöcke auf ein anderes Datum. Eine Serie, die am Zieldatum schon läuft, wird nicht verdoppelt.
- **Tag leeren** löscht die einmaligen Blöcke. Wiederkehrende Blöcke entfallen nur für diesen Tag und kommen am nächsten passenden Tag wieder.

## Was wann passt

| Du willst | Nimm |
|---|---|
| Denselben Block zur selben Zeit an jedem Wochentag | Repeat: Weekdays |
| Denselben Block an drei festen Tagen | Repeat: Custom |
| Einen Block mit fester Länge, aber an jedem Tag zu anderer Zeit | Vorlage |
| Einen Tag auf ein neues Datum kopiert | Tag duplizieren |

## Grenzen

- Vorlagen haben keine Startzeit und keine Notiz.
- Die App hat keine Erinnerungen oder Benachrichtigungen, ein wiederkehrender Block meldet sich also nicht.
- Ein Update von der ersten Datenbankversion entfernt alte Vorlagen für ganze Tage.

Die Schritte für einen ganzen Tag findest du unter [Tagesablauf planen mit Zeitblöcken](../how-to-time-block-your-day/).

Time Blocking läuft offline und speichert alles auf deinem Gerät. Die App ist derzeit auf Englisch, die Bezeichnungen oben stehen so in der App.
