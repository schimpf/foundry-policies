# NFC Tag Types for Inventory: NTAG213 vs 215

> Which NFC tag to buy for an NFC tag inventory: NTAG213, NTAG215 and NTAG216 memory compared, and how much space a pantry sticker needs.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/nfc-tag-types-for-inventory/
- App: Pantry: NFC Inventory Tracker, https://apps.schimpf.es/nfc-pantry-restock-tags/index.md
Any NFC sticker you buy for an NFC tag inventory must be big enough for the data you write. The NFC Pantry Restock Tags app writes very little, so the smallest common type is enough. This page compares the three NTAG types and shows the size of the data the app writes.

## NTAG memory compared

Source: NXP Semiconductors, "NTAG213/215/216 NFC Forum Type 2 Tag compliant IC" datasheet. Check the current revision when you buy.

| Type | User memory | Fits the pantry record |
|---|---|---|
| NTAG213 | 144 bytes | Yes |
| NTAG215 | 504 bytes | Yes |
| NTAG216 | 888 bytes | Yes |

All three are NFC Forum Type 2 tags, and Android phones with NFC read and write them.

## How much data the app writes

The app writes one NDEF record of the external type `schimpf.es:pantry`. The payload is the item's random 16-byte ID.

| Part | Bytes |
|---|---|
| Record header, type length, payload length | 3 |
| Type name `schimpf.es:pantry` | 17 |
| Payload (item ID) | 16 |
| Total record | 36 |

The tag format adds a few more bytes for its wrapper, so the whole message stays under 45 bytes. NTAG213 has about three times that space.

## Which one to buy

- **NTAG213:** the smallest size the app supports. Use it for shelves, jars and bins.
- **NTAG215 or NTAG216:** work the same in the app. They are a fit when a sticker pack in that type is easier to find in the size or finish you want.
- Locked or too small stickers cannot be written. The app tells you when that happens, and you can use another sticker.

## Reusing a sticker

A sticker that holds data from another app asks for your OK before the app writes over it. A blank sticker needs no confirmation. If you delete an item, its sticker is not erased, but a tap on it logs nothing and shows an unknown-tag message.

## Test before you stick

1. Write the sticker and hold it to the phone once.
2. Check that the item count changes by the step you set.
3. Peel and stick it on the shelf, then tap again.

This takes a minute per sticker and finds dead stickers and bad spots on metal before they are on the wall.

## Sticker choices for a pantry or shop

- **Metal shelves and tins:** metal blocks the NFC signal. Buy stickers marked "on-metal" or put a spacer under a normal sticker.
- **Cold and damp:** pick laminated or epoxy stickers for freezers and fridges.
- **Size:** 25 to 30 mm round stickers are easy to find with the phone. Place each one where you can reach it with one hand.
- **Glass jars:** stick the sticker on the lid or the side where the back of your phone rests.

## Where to hold the phone

The NFC antenna sits on the back of most phones, often near the camera or the middle. Hold that spot against the sticker for about a second. If the count does not change, move the phone slowly until it does.

## Next steps

After the stickers are on the shelf, write one per item and tap to restock. The steps are in [how to set up an NFC inventory tracker](../nfc-inventory-tracker-setup/). To decide when each item counts as low, see [the low stock level and restock formula](../low-stock-level-restock-formula/).
