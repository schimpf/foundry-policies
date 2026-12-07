# Tarot Card Probability Calculator for Any Spread

> Work out the chance that a card, a suit or the major arcana shows up in your tarot spread, from a 1-card draw to a Celtic Cross.

- Web: https://apps.schimpf.es/tarot-spread-journal/tarot-card-probability-calculator/
- App: Tarot Journal App: Spreads, https://apps.schimpf.es/tarot-spread-journal/index.md
A tarot deck has 78 cards. When you draw a spread, each card comes out once, so no card can repeat. The calculator uses that rule to give the chance that at least one card from a group lands in your spread.

## How the answer is worked out

The calculator first finds the chance that none of the group appears, then subtracts it from 1.

- N is the number of cards you draw.
- K is the number of cards in the group (1 for a single card, 22 for the major arcana, 14 for a suit, 16 for court cards).
- Chance of none = (78 - K) / 78 × (77 - K) / 77 × ... for N factors in total.
- Chance of at least one = 1 - chance of none.

The expected count is N × K / 78. A 10-card spread holds 2.8 major arcana cards on average.

## Groups in the deck

| Group | Cards |
|-------|-------|
| One specific card | 1 |
| Major arcana | 22 |
| One suit (Wands, Cups, Swords or Pentacles) | 14 |
| Court cards (Page, Knight, Queen, King in four suits) | 16 |
| Minor arcana | 56 |
| Ace to 10 in all suits | 40 |

## Worked example

You lay a Celtic Cross, which has 10 positions, and ask how likely at least one major arcana card is.

- N = 10 and K = 22.
- Chance of no major arcana = 56/78 × 55/77 × 54/76 × ... × 47/69 = 2.8 %.
- Chance of at least one = 100 % - 2.8 % = 97.2 %.
- Expected major arcana cards = 10 × 22 / 78 = 2.8.

A Celtic Cross without a single major arcana card is rare. It happens about once in 35 readings.

For one named card, such as The Sun, the chance in 10 cards is 10 / 78 = 12.8 %. In a 3-card spread it is 3 / 78 = 3.8 %.

## What the calculator leaves out

The calculator assumes a fair shuffle. A physical deck that is shuffled a few times can keep clumps of cards together, so real draws can differ.

It also cannot tell you what a card means in a position, or whether it came up reversed. The Tarot Spread Journal app draws cards without repeats from all 78 Rider-Waite-Smith cards, flips each one to reversed with a 50 % chance if you leave reversed cards on, and shows the Waite meaning next to every card. It stores each reading with its question and notes, so you can check over a few months how often your suspected favorite card really came up.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/tarot-card-probability-calculator/
