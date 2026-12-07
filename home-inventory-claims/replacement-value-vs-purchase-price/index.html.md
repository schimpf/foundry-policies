# Replacement Value vs Purchase Price: Calculator

> How a personal property inventory totals item values: replacement value, purchase price, quantity and room totals, with a worked example and calculator.

- Web: https://apps.schimpf.es/home-inventory-claims/replacement-value-vs-purchase-price/
- App: Kept: Home Inventory Insurance, https://apps.schimpf.es/home-inventory-claims/index.md
When you build an insurance claim inventory, each item can have two numbers: the purchase price (what you paid) and the replacement value (what a new equivalent costs today). This page shows which number Kept, the Home Inventory Claims app, uses in its totals and how it adds them up.

## The two values

- **Purchase price:** what you paid, from the receipt. It does not change.
- **Replacement value:** the cost to buy a comparable new item now. It goes up or down with the market.

A laptop bought for 1,200 two years ago may cost 900 new today. A vintage chair bought for 50 may cost 300 to replace. Neither number is the right one in every case. How much your insurer pays depends on the wording of your policy, so check whether it pays replacement cost or the depreciated value of the item.

Kept lets you store both, plus a depreciation note such as "Bought 2021, light wear". The note is plain text. Kept does not calculate depreciation.

## The formula Kept uses

For each item:

**line value = (replacement value, or purchase price if there is no replacement value, or 0) x quantity**

Then:

- **room total** = sum of the line values of all items in the room
- **grand total** = sum of all room totals

Details:

1. If an item has a replacement value, Kept uses it and ignores the purchase price in the total.
2. If it has no replacement value but has a purchase price, Kept uses the purchase price.
3. If it has neither, the line value is 0.
4. The value you type is the price of one unit. Kept multiplies it by the quantity.

The PDF report and the home screen use the same numbers. The spreadsheet in the encrypted ZIP has the purchase price, replacement value and line value as separate columns.

## Worked example

A living room and a kitchen.

| Room | Item | Qty | Purchase price | Replacement value | Used | Line value |
|---|---|---|---|---|---|---|
| Living room | TV | 1 | 800 | 700 | 700 | 700 |
| Living room | Dining chairs | 4 | 85 | none | 85 | 340 |
| Living room | Laptop | 1 | 1,200 | 900 | 900 | 900 |
| Kitchen | Blender | 1 | 60 | none | 60 | 60 |

Room totals:

- Living room: 700 + 340 + 900 = 1,940
- Kitchen: 60
- Grand total: 1,940 + 60 = 2,000

The TV shows the first rule: Kept counts 700 and ignores the 800. The chairs show the second and fourth rules: 85 is the purchase price of one chair, and Kept multiplies by 4.

## Calculator

An interactive calculator is on the web page: https://apps.schimpf.es/home-inventory-claims/replacement-value-vs-purchase-price/

## How to enter values in the app

- Type the price of one unit and set the quantity separately. Do not enter 340 for four chairs and also set quantity 4.
- You can type amounts as "2,799.00", "2.799,00" or "12,5". Kept reads the separator the way you meant it. Negative amounts are not accepted.
- Money uses your phone's currency and locale.
- Fill in the replacement value when you can. Without it, an old purchase price can understate what you would pay today.

Without Premium, Kept holds 50 items and the totals cover those. Premium removes the limit and adds the PDF report with a subtotal per room. For the full process, see [home inventory for insurance](../home-inventory-for-insurance/). For the yearly value update, see the [home inventory checklist](../home-inventory-checklist/).
