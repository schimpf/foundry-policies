# Sprechen im Takt: Lesezeit nach Silben pro Minute

> Wie lange dauert dein Text im Sprechtakt? Text einfügen, Silben pro Minute wählen und die Zeit nach den Taktregeln der App sehen.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/de/paced-speech-reading-time-calculator/
- App: Stutter Practice: Stottern DAF, https://apps.schimpf.es/android-stutter-practice-offline/de/index.md
## So wird die Zeit berechnet

Beim Sprechen im Takt kommt eine Silbe auf jeden Schlag eines Metronoms. Der Rechner teilt deinen Text in Wörter, zählt die Silben jedes Wortes und fügt nach jedem Satz, der mit Punkt, Fragezeichen oder Ausrufezeichen endet, einen Schlag Pause hinzu. Nach derselben Regel plant der Vorlesemodus in Stutter Practice seine Texte.

- Schlaglänge in ms = 60.000 ÷ SPM
- Schläge = Silben + Zahl der Satzenden
- Zeit = Schläge × Schlaglänge

Das Tempo kann wie in der App zwischen 40 und 200 Silben pro Minute liegen. Die Silben werden mit einfachen Regeln für englische Wörter gezählt, daher kann ein ungewöhnliches Wort um eins danebenliegen. Der Rechner erwartet englischen Text, weil die Texte der App englisch sind.

## Rechenbeispiel

Text: „Good morning, I would like a cup of coffee. Could you tell me the way to the station?“

1. Der erste Satz hat 11 Silben, der zweite 10. Zusammen sind das 21 Silben.
2. Beide Sätze enden mit einem Satzzeichen, also gibt es 2 Pausenschläge. Zusammen sind das 23 Schläge.
3. Bei 110 SPM (dem Startwert des Vorlesemodus) dauert ein Schlag 60.000 ÷ 110 = 545 ms.
4. 23 × 545 ms = 12,5 Sekunden.
5. Bei 80 SPM dauert ein Schlag 750 ms, und derselbe Text braucht 17,3 Sekunden.

## Was der Rechner nicht berücksichtigt

- Pausen, die du selbst machst, zum Atmen oder für einen weichen Einsatz bei einem schweren Wort.
- Zahlen, Abkürzungen und Namen, die die Silbenregel falsch zählt.
- Pausen zwischen Einheiten oder zwischen Texten.

Der Vorlesemodus der App hebt jedes Wort von 30 englischen Texten in deinem gewählten Tempo hervor, und du kannst ihn mit verzögerter Hörrückmeldung kombinieren. Eine Tabelle mit Schlaglängen findest du unter [Silben pro Minute](../syllables-per-minute-chart/). Die Verzögerung für DAF stellst du mit den [DAF-Einstellungen in ms](../daf-delay-settings-ms/) ein.

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/de/paced-speech-reading-time-calculator/
