# Pallet Weight Calculator: Total Weight with Tare

> How to calculate the total weight of a loaded pallet from case weights, case counts and pallet tare, with an example and metric conversion.

- Web: https://werkalio.com/pallet-freight-estimator/pallet-weight-calculator/
- App: Pallet Freight Estimator, https://werkalio.com/pallet-freight-estimator/index.md
## What counts toward pallet weight

The weight a carrier bills is the gross weight of the shipment: every case on the pallet plus the pallet itself plus anything else that travels with it, such as straps, corner boards, stretch wrap and a slip sheet. The pallet and packaging are the tare.

A pallet weight calculator needs three inputs for each product:

- The weight of one packed case (the case, the units and the inner packaging).
- The number of cases on the pallet.
- The tare weight of the empty pallet.

## The formula

Total weight = (cases of SKU A x weight per case) + (cases of SKU B x weight per case) + ... + pallet tare.

The case weight is the weight of a closed, packed case. If you only know the weight of one unit, multiply it by the units per case and add the weight of the carton. Weigh one packed case on a scale when you can. Supplier data sheets often list net weight, which leaves out the carton.

## Example with two SKUs

You ship on a 48 x 40 in pallet with a tare of 40 lb.

| SKU | Cases | Weight per case | Line weight |
|---|---|---|---|
| Ceramic mugs, 12 per case | 10 | 26 lb | 260 lb |
| Glass jars, 6 per case | 8 | 22 lb | 176 lb |

Case weight total: 260 + 176 = 436 lb. Add the 40 lb tare and the pallet weighs 476 lb.

In kilograms, multiply pounds by 0.45359237. That gives 215.9 kg for this pallet.

## Typical tare weights

Tare depends on the pallet. The app creates a preset called Standard with a 48 x 40 in footprint and a tare of 40 lb, and you can change it. A used or heavy-duty wood pallet, a plastic pallet and a block pallet can all weigh differently, so weigh your own pallet once and store that number. Add the wrap and any boards on top of it if you want the total to match what the carrier sees on the scale.

## Check the load against limits

Weight alone does not tell you whether the pallet is ready:

- Check the pallet's rated load capacity from its maker.
- Check the maximum height your carrier accepts. The app warns when the stacked height is above the max height of the selected preset (72 in on the Standard preset).
- Check that the total fits the carrier's weight limit per pallet or per shipment.

Weight also feeds the freight class. Dividing it by the cube gives the density, which sets the class. See the [freight class calculator](../freight-class-calculator/) for the table, and the [pallet cube calculator](../pallet-cube-calculator/) for the volume side.

## Why your number and the carrier's differ

Carriers weigh the loaded pallet on a dock scale and may reweigh it at terminals. Small gaps come from:

- Packaging weight that is not in your case weight.
- Pallets that are heavier than your tare because of moisture or repairs.
- Wrap, labels and banding.
- Rounding in scales and in your data.

Round up when you quote. An estimate that is a few pounds low can move a shipment into the next weight break.

## Calculate it in the app

In Pallet Freight Estimator you store each SKU once: name, case length, width and height, case weight, units per case and whether it can be stacked. To build a pallet, pick SKUs from the library, enter the case count for each one and choose a preset. The total weight appears right away, together with cube, density, freight class, linear feet and pallet spots.

You can switch between pounds and kilograms in Settings. The app stores everything in pounds and inches and converts for display, so switching units does not change your data. The base version holds 10 SKUs, and Pro, a one-time purchase, removes that limit and adds CSV import and export and PDF export of a pallet result.

The app keeps the 20 newest saved results in History, and you can share a result as text or copy it. It works offline and needs no account. Results are estimates, and the carrier may reweigh your freight.
