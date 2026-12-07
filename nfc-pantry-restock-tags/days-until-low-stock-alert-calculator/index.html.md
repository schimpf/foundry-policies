# Days Until Low Stock Alert Calculator

> Work out how many days until your NFC inventory tracker sends a low stock alert, and when the shelf runs empty, from your daily use.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/days-until-low-stock-alert-calculator/
- App: Pantry: NFC Inventory Tracker, https://apps.schimpf.es/nfc-pantry-restock-tags/index.md
## How the answer is worked out

The calculator uses the rule from the NFC Pantry Restock Tags app. An item is low when its low stock level is above 0 and the quantity is at or below that level. The app sends one alert at the moment a change moves the item from above the level to the level or below.

The calculator takes three numbers: units in stock, the low stock level, and the average units you use per day.

- Days until the alert = (stock - level) / use per day, rounded up to the next whole day.
- Days until empty = stock / use per day, rounded up.
- Units to buy when the alert comes = 2 x level - stock at that moment, never less than 1.

A level of 0 turns the alert off, so the calculator only shows the empty date for that item. If the stock is already at or below the level, the item is low now and no alert is coming, because the app alerts only on the move from above to below.

## Worked example

Oat milk, 14 cartons in stock, low stock level 4, 2 cartons used per day.

| Step | Calculation | Result |
|---|---|---|
| Cartons to use before the alert | 14 - 4 | 10 |
| Days until the alert | 10 / 2 | 5 days |
| Days until empty | 14 / 2 | 7 days |
| Stock on day 5 | 14 - 5 x 2 | 4 |
| Amount to buy on day 5 | 2 x 4 - 4 | 4 |

You get the alert on day 5 and have 2 more days to shop before the shelf is empty. With a level of 6 the alert would come after 4 days and leave 3 days of buffer.

## What the calculator leaves out

- Real use varies. Use the average of the last few weeks.
- The app logs the real count. Each tap on an NFC sticker adds or removes 1 or the step you set, and the history for each item shows what you actually used.
- The app sends the alert on the phone when the count crosses the level, so you do not need to watch a date.
- Lead time is not included. If an item takes 3 days to arrive, set the level so that the alert comes at least 3 days before empty.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/days-until-low-stock-alert-calculator/
