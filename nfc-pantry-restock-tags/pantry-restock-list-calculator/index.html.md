# Pantry Restock List Calculator

> Enter your pantry items with stock and low stock level. See which are low and how much to buy, like the restock tracker in the app.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/pantry-restock-list-calculator/
- App: Pantry: NFC Inventory Tracker, https://apps.schimpf.es/nfc-pantry-restock-tags/index.md
## How the list is built

The calculator follows the restock list of the NFC Pantry Restock Tags app. Each row has a name, the units in stock and a low stock level.

1. An item is low when its level is above 0 and its stock is at or below the level.
2. Only low items go on the list. Items above their level are left out, and so are items with level 0.
3. The suggested amount for a low item is 2 x level - stock, never less than 1.
4. The total is the sum of the suggested amounts.

Leave a row empty to skip it. Names are only labels and do not change the result.

## Worked example

Five pantry items, as filled in above.

| Item | Stock | Level | Low? | Calculation | Buy |
|---|---|---|---|---|---|
| Pasta | 3 | 4 | yes | 2 x 4 - 3 | 5 |
| Canned tomatoes | 12 | 6 | no | | |
| Coffee | 0 | 3 | yes | 2 x 3 - 0 | 6 |
| Rice | 5 | 2 | no | | |
| Olive oil | 1 | 2 | yes | 2 x 2 - 1 | 3 |

Three of five items are low, and the shopping total is 14 units. Each purchase brings an item back to twice its level, so the next alert is a full level of use away.

## What the calculator leaves out

- The app tracks the stock for you. A tap on the NFC sticker on the shelf adds or removes 1 or the step you set, so you do not type counts.
- The app builds the restock list by itself and sends a notification when an item crosses its level.
- You can change an amount on the list before you buy, up to 9,999 per entry.
- The history log of each item shows every restock and use, with the time of each change.
- The calculator does not remember your rows. The app keeps the items on the phone and works without internet.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/pantry-restock-list-calculator/
