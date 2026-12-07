# Home Inventory Total Calculator by Room

> Add up a room by room inventory for insurance. Enter quantity, purchase price and replacement value to see each room total and the grand total.

- Web: https://apps.schimpf.es/home-inventory-claims/home-inventory-total-calculator/
- App: Kept: Home Inventory Insurance, https://apps.schimpf.es/home-inventory-claims/index.md
## How the total is worked out

Home Inventory Claims values each item line the same way this calculator does:

- Line value = value of one unit x quantity.
- The value of one unit is the replacement value. If that is empty, the purchase price is used. If both are empty, the line counts as 0.
- Room total = sum of the line values in the room.
- Grand total = sum of all room totals.

Enter the price of one unit and set the quantity separately. For four chairs at 85 each, type 85 and quantity 4. Typing 340 with quantity 4 would count 1,360.

## Worked example

| Room | Item | Qty | Purchase price | Replacement value | Line value |
|---|---|---|---|---|---|
| Living room | TV | 1 | 800 | 700 | 700 |
| Living room | Sofa | 1 | 950 | none | 950 |
| Kitchen | Dining chairs | 4 | 85 | none | 340 |
| Kitchen | Blender | 1 | 60 | 90 | 90 |

- Living room: 700 + 950 = 1,650
- Kitchen: 340 + 90 = 430
- Grand total: 1,650 + 430 = 2,080

The TV counts at 700 because it has a replacement value, and its purchase price of 800 is ignored. The blender counts at 90 for the same reason, and its 60 is ignored.

## What the calculator leaves out

- It does not depreciate anything. The app keeps a depreciation note as plain text on each item.
- It does not know your policy limits, deductible or whether your insurer pays replacement cost or depreciated value. Check the policy wording.
- It holds six rows. The app holds your whole home, with photos, a receipt photo and a serial-number photo per item.
- The app shows a subtotal per room in the insurer PDF and the same totals on the home screen and widget.
- Currency in the app follows your phone's locale. This page shows plain numbers.

An interactive calculator is on the web page: https://apps.schimpf.es/home-inventory-claims/home-inventory-total-calculator/
