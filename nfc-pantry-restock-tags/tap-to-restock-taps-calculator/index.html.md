# Tap to Restock Calculator for NFC Tags

> How many NFC taps does a delivery take? Enter the units and your tap step to see the taps, the new stock and any overshoot.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/tap-to-restock-taps-calculator/
- App: Pantry: NFC Inventory Tracker, https://apps.schimpf.es/nfc-pantry-restock-tags/index.md
## How the answer is worked out

With NFC Pantry Restock Tags, each tap on a sticker logs a restock of one fixed step. The step is 1 by default and you can set it from 1 to 9,999. The same sticker tapped again within 2 seconds is ignored, so one hold of the phone does not log twice.

- Taps = delivery units / step, rounded up.
- Units logged = taps x step.
- Overshoot = units logged - delivery units.
- New stock = old stock + units logged. The calculator stops at 9,999,999, the largest quantity you can enter for an item.

A tap always adds the full step. The last tap cannot add a partial amount, so a step that does not divide the delivery evenly leaves an overshoot.

## Worked example

A delivery of 24 cans arrives. You have 3 cans in stock and a low stock level of 6.

| Step | Taps | Units logged | Overshoot | New stock |
|---|---|---|---|---|
| 1 | 24 | 24 | 0 | 27 |
| 6 | 4 | 24 | 0 | 27 |
| 10 | 3 | 30 | 6 | 33 |

Of these steps, 6 is the quickest that matches the delivery exactly. With a step of 10 the count would be 6 too high. You can fix that with the quantity edit on the item screen, or undo the last tap from the result sheet.

For a delivery of 20 with a step of 6, the calculator shows 4 taps, 24 units logged and an overshoot of 4.

## What the calculator leaves out

- Use taps work the same way in reverse. The stock never goes below 0.
- The app lets you switch between restock and use, and shows each tap in the history of the item with an undo.
- The app checks the low stock level after each tap and sends an alert when an item crosses it.
- The calculator does not read a sticker. The app does that, and the sticker holds only an item ID while the phone holds all data.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/tap-to-restock-taps-calculator/
