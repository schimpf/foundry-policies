# NFC Inventory Tracker: Tap to Restock Setup

> Set up an NFC inventory tracker for your pantry or shop. Write stickers, tap to restock, log usage and get low stock alerts. Steps and limits.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/nfc-inventory-tracker-setup/
- App: Pantry: NFC Inventory Tracker, https://apps.schimpf.es/nfc-pantry-restock-tags/index.md
An NFC inventory tracker lets you change a stock count by holding your phone to a sticker. This guide shows how to set one up for a pantry, storage room or small shop with NFC Pantry Restock Tags. You need an NFC phone with Android and a few NFC stickers.

## What you need

- An Android phone or tablet with NFC switched on.
- One NFC sticker per item. Use type NTAG213 or larger (see [which NFC tag to buy](../nfc-tag-types-for-inventory/)).
- The app. It needs no account and has no internet permission.

Without NFC on your phone, you can still keep the list and change counts by hand.

## Step 1: add the items

1. Open the app and add an item with a name (up to 60 characters), an optional unit such as "bottles", the current quantity and a low stock level.
2. Repeat for each product.

You can keep up to 10 items without Pro. Pro removes that limit.

The low stock level decides when you get an alert and what goes on the restock list. See [the low stock level and restock formula](../low-stock-level-restock-formula/) for how it works.

## Step 2: write a sticker for each item

1. Open the item and choose the write option for a sticker.
2. Hold the back of your phone to a blank sticker.
3. Stick it on the shelf, jar or bin.

The sticker holds a random 16-byte code and nothing else. It never contains the item name or a count, so anyone who scans it with another phone sees no stock data. All data stays in the app.

If a sticker already holds someone else's data, the app asks before it writes over it. Locked or too small stickers are rejected with a message.

## Step 3: tap to restock

1. Hold the back of your phone to the sticker.
2. The count goes up by your step size at once.
3. An undo option stays open for 8 seconds.

The step can be 1, 5, 10 or your own amount up to 9,999. The same sticker counts once within 2 seconds, so a long hold logs one change.

## Step 4: tap to log usage

When you take something out, switch the tap to Use and the count goes down by the step. In Settings you choose whether a tap restocks or uses by default.

A tap never creates or deletes an item. A sticker whose item was deleted shows an unknown-tag message and changes nothing.

## Step 5: get low stock alerts

When an item drops to its low stock level, the app sends one alert. More taps while it stays low send no more alerts. Turn alerts off in Settings if you do not want them.

## Step 6: shop from the restock list

- Every low item appears in one list with a suggested amount: twice the level minus what you have.
- Change any amount before you shop.
- Check off what you bought and log it as restocked in one step.
- Share the list as text with any app you choose.

## Check the history

Each item keeps a history of every restock, use and manual change with its time. This shows how fast an item runs down and helps you set a better level.

## Export and backup

CSV export for spreadsheets and encrypted backup and restore need Pro. The backup file uses a password you choose, and the app cannot recover a lost password.
