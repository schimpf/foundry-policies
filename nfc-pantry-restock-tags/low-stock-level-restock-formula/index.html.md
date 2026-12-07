# Low Stock Level and Restock Amount Formula

> How to set a low stock level and work out how much to buy. Formula, worked examples and a small calculator for pantry restock.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/low-stock-level-restock-formula/
- App: Pantry: NFC Inventory Tracker, https://apps.schimpf.es/nfc-pantry-restock-tags/index.md
A low stock level is the count at which you want a warning. A restock amount is how much to buy once you get it. This page gives the formulas that the NFC Pantry Restock Tags app uses for both, with worked examples and a calculator.

## Low stock level: the rule

An item is low when two things are true:

1. You set a low stock level above 0.
2. The current quantity is equal to or below that level.

Written as a formula: **low = level > 0 and quantity <= level**.

A level of 0 turns the warning off for that item. The quantity can be any whole number from 0 to 9,999,999, and so can the level.

## Restock amount: the formula

The suggested amount brings the item back up to twice its low stock level:

**amount to buy = 2 x level - quantity**, never less than 1.

The factor of 2 means a restock leaves you with a buffer of one full level above the warning point.

### Worked examples

| Item | Level | In stock | Calculation | Buy |
|---|---|---|---|---|
| Olive oil (bottles) | 2 | 2 | 2 x 2 - 2 | 2 |
| Rice (bags) | 3 | 1 | 2 x 3 - 1 | 5 |
| Coffee (packs) | 4 | 0 | 2 x 4 - 0 | 8 |
| Tape (rolls) | 1 | 1 | 2 x 1 - 1 | 1 |
| Flour (bags) | 2 | 3 | not low, 2 x 2 - 3 = 1 | 1 |

The last row shows the floor of 1. The app only puts an item on the restock list when it is low, so this case appears only if you ask for an amount by hand.

## Calculator

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/low-stock-level-restock-formula/

## When the alert fires

The app sends one alert when a change moves an item from above its level to the level or below. Example: level 2, quantity 3. A use tap takes the quantity to 2 and you get an alert. A second use tap takes it to 1 and sends nothing, because the item was already low. A restock to 5 and a later drop to 2 sends a new alert.

If your lock screen hides private content, the alert does not show the item name until you unlock the phone.

## The stock bar

Each item row shows a bar. The bar is full at twice the level and empty at 0:

**fill = quantity / (2 x level)**, capped between 0 and 1.

For level 4:

| Quantity | Fill | Status |
|---|---|---|
| 8 or more | 100% | not low |
| 6 | 75% | not low |
| 4 | 50% | low, at the level |
| 2 | 25% | low |
| 0 | 0% | low, empty |

The bar sits next to a text label, so you never need to judge by color. An item with level 0 always shows a full bar, because it has no warning point.

## Two more examples

- **Shop shelf:** phone cases, level 5, 3 in stock. 2 x 5 - 3 = 7, so the list suggests 7. After you buy 7 and tap restock, the count is 10 and the bar is full.
- **Large counts:** printer paper, level 500, 120 sheets left. 2 x 500 - 120 = 880. The suggested amount can be changed on the list, up to 9,999 per entry.

## Choosing a level

- Count how many units you use between two shopping trips, and set the level at or just above that number.
- For items that take days to arrive, add the units you use during the wait.
- Start with the default level of 2 and change it per item once you see how fast stock drops.

## Log the counts with NFC stickers

Counting by hand works, but a tap is faster. With NFC Pantry Restock Tags you put a sticker on the shelf, hold your phone to it, and the count changes by 1 or by an amount you set. The app checks the level on every change and builds the restock list for you. See [how to set up an NFC inventory tracker](../nfc-inventory-tracker-setup/) for the steps, and [which NFC tag to buy](../nfc-tag-types-for-inventory/) for sticker types.
