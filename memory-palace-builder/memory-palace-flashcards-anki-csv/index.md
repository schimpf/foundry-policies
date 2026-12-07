# Memory Palace Flashcards from Anki and CSV

> Turn an Anki deck or a CSV file into memory palace flashcards: file limits, column mapping, where stations land, and how to prepare your list.

- Web: https://apps.schimpf.es/memory-palace-builder/memory-palace-flashcards-anki-csv/
- App: Memory Palace Builder: Loci, https://apps.schimpf.es/memory-palace-builder/index.md
If you already have a deck of flashcards, you do not need to retype it to use a memory palace. Memory Palace Builder can fill a palace from an Anki package (.apkg) or a CSV file. The cards become stations, and each station gets its own FSRS schedule. Import is part of Pro.

## What you need

- An Anki .apkg export or a CSV file.
- A palace with at least one photo. Imported stations go on the last photo of the palace.
- Time to move the stations afterward. The app lays imported markers out in a grid of 5 per row at the top of the photo, so you drag each one to a landmark.

## Limits

| Limit | Value |
|---|---|
| File size | 20 MB |
| Rows | 5,000 |
| Columns read per row | 20 |
| Text per cell | 500 characters |
| Emoji | up to 8 characters |

A file over the size or row limit is rejected with an error and nothing is imported. Control characters are removed from cells, and HTML in Anki fields is stripped to plain text.

## Export from Anki

1. In Anki on a computer, open the deck and choose Export.
2. Pick the .apkg format for a package, or Notes in Plain Text (.txt) for a text file with one note per line.
3. Copy the file to your phone. The CSV import detects a comma, semicolon or tab between fields, so a tab-separated text export works.
4. Keep decks at 5,000 notes or fewer. Split a larger deck into several files.

## Import steps

1. Open the palace and choose import.
2. Pick the .apkg or CSV file.
3. Choose which column becomes the station text. You can add a second column, which is joined to the first on a new line.
4. Choose which column becomes the emoji, or none. The app suggests a column when the first rows are short and contain no letters or digits.
5. Check the preview of the first three stations.
6. Confirm. Stations are added after the last existing station, in file order.

## Prepare a CSV

A CSV with two columns works well:

| text | emoji |
|---|---|
| Cranial nerve III: oculomotor | 👁 |
| Cranial nerve IV: trochlear | 🪢 |
| Cranial nerve V: trigeminal | 🔱 |

- If the first row holds column names, tick the first-row-header option in the mapping step. The app then skips that row.
- Keep each cell to 500 characters or fewer. Longer text is cut.
- Use one item per row. A row becomes one station.

## Place the stations

An imported list has an order. Its markers sit in a grid at the top of the photo, away from any landmark. This step turns the list into a memory palace.

1. Open the palace editor and find the first imported station.
2. Drag it onto a landmark in the photo.
3. Give the item a vivid image. The text from the card is the cue, and the picture is yours.
4. Work down the list in order, so the route matches the order of the deck.

For 30 imported cards, plan on two or three photos with 10 to 15 markers each, and move the stations to the other photos by dragging them in the editor. A crowded photo makes neighboring markers hard to tell apart. See [memory palace from photos](../memory-palace-from-photos/) for tips on spacing.

## Differences from Anki

- The app reads the card fields only. Every station starts as a new card with no review history.
- If you map a second column, the station text has both lines. Reveal shows the whole text.
- Scheduling uses FSRS-5 with a 90% target. [How FSRS spaced repetition works](../fsrs-spaced-repetition-explained/) explains the intervals.

## After import

Start a drill. New stations come in route order. After you grade each one, the app shows the next interval on the button, such as 10 min or 3 d. Your progress stays on your phone, and you can back it up to a file you choose, with an optional password. Backup and restore are also part of Pro.
