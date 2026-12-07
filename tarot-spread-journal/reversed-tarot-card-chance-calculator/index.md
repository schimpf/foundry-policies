# Reversed Tarot Cards Calculator: How Many to Expect

> Find the chance of getting a set number of reversed cards in a tarot spread, from a 3-card draw to a Celtic Cross, and log them in a tarot journal.

- Web: https://apps.schimpf.es/tarot-spread-journal/reversed-tarot-card-chance-calculator/
- App: Tarot Journal App: Spreads, https://apps.schimpf.es/tarot-spread-journal/index.md
If you read reversed cards, each card in a spread is either upright or reversed. With a fair shuffle that is a coin flip for every card, and the flips do not depend on each other. The calculator shows how many reversed cards a spread of a given size usually holds.

## How the answer is worked out

The number of reversed cards follows a binomial distribution with a chance of 0.5 per card.

- N is the number of cards in the spread.
- The chance of exactly r reversed cards = C(N, r) / 2^N.
- The chance of at least k reversed cards is the sum of those values for r = k up to N.
- The expected number of reversed cards is N / 2.

C(N, r) is the count of ways to pick which r of the N positions are reversed.

## Worked example

You lay a Celtic Cross with 10 cards and want to know how likely it is that 5 or more are reversed.

| Reversed cards | Ways | Chance |
|----------------|------|--------|
| 5 | 252 | 24.6 % |
| 6 | 210 | 20.5 % |
| 7 | 120 | 11.7 % |
| 8 | 45 | 4.4 % |
| 9 | 10 | 1.0 % |
| 10 | 1 | 0.1 % |

The sum is 638 out of 1,024 combinations, so 5 or more reversed cards happen in 62.3 % of Celtic Cross spreads. The average is 5 reversed cards. All 10 upright happens in 1 spread out of 1,024.

For a 3-card spread, none reversed has a chance of 12.5 %, and two or more reversed has a chance of 50 %.

## What the calculator leaves out

The calculator assumes each card has an even chance of being reversed. When you shuffle a physical deck, the way you cut and turn the cards changes that chance. If you keep all cards upright on purpose, you get 0 reversed cards every time.

The calculator cannot tell you what a reversed card means. The Tarot Spread Journal app has an upright and a reversed meaning for all 78 Rider-Waite-Smith cards, condensed from A. E. Waite, The Pictorial Key to the Tarot (1911). When you draw cards in the app, a checkbox turns reversed cards on or off, and each card flips with a 50 % chance when it is on. You can also tap a single card to flip it. Each saved reading keeps the cards, their direction, your question and your notes.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/reversed-tarot-card-chance-calculator/
