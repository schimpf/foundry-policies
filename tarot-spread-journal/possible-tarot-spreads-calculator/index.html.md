# How Many Tarot Spreads Are Possible? Calculator

> Count the different tarot spreads a 78-card deck can make for a 1-card draw, a 3-card spread or a Celtic Cross, with and without reversed cards.

- Web: https://apps.schimpf.es/tarot-spread-journal/possible-tarot-spreads-calculator/
- App: Tarot Journal App: Spreads, https://apps.schimpf.es/tarot-spread-journal/index.md
Every position in a tarot spread gets one card, and a card cannot appear twice. The calculator counts how many different spreads that allows for the number of cards you draw.

## How the answer is worked out

Order matters, because the same cards in different positions tell a different story.

- The first position can hold any of 78 cards, the second any of the remaining 77, and so on.
- For N cards the count of card orders is 78 × 77 × ... × (78 - N + 1).
- With reversed cards on, each card also has two directions, so multiply by 2^N.
- The chance that a new spread repeats one you already have is 1 in the total count.

The numbers use exact whole-number arithmetic, so even the 12-card Year Ahead spread gives a precise result.

## Worked example

A 3-card spread with reversed cards on.

- Card orders = 78 × 77 × 76 = 456,456.
- Directions = 2 × 2 × 2 = 8.
- Total = 456,456 × 8 = 3,651,648 different spreads.

With reversed cards off the total drops to 456,456.

A Celtic Cross has 10 positions. Without reversed cards it allows 78 × 77 × ... × 69 = about 4.57 × 10^18 spreads. With reversed cards on, the total is about 4.68 × 10^21. If you drew one Celtic Cross a day for a century (36,500 readings), the chance that any two of them match is far too small to matter.

## Spread sizes in the app

| Spread | Cards |
|--------|-------|
| One card, Yes/No | 1 |
| Three cards, Past-Present-Future | 3 |
| Relationship, Horseshoe | 7 |
| Celtic Cross | 10 |
| Year Ahead | 12 |

## What the calculator leaves out

The count treats every spread as equally likely and ignores meaning. Two spreads that differ only in one card are counted as different, even though a reader may see the same message in both.

The Tarot Spread Journal app holds all 78 Rider-Waite-Smith cards, draws without repeats, and saves each reading with the date, the spread, your question and your notes. With Pro, its custom spread builder lets you place up to 12 positions of your own on the table. In the journal you can see which cards keep returning in your readings.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/possible-tarot-spreads-calculator/
