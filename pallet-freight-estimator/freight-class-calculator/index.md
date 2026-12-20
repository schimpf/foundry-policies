# Freight Class Calculator: Density to NMFC Class

> Work out pallet density and the LTL freight class from weight and size. Includes the 18-class density table and a worked example.

- Web: https://werkalio.com/pallet-freight-estimator/freight-class-calculator/
- App: Pallet Freight Estimator, https://werkalio.com/pallet-freight-estimator/index.md
## How density sets the freight class

LTL carriers price a pallet by its freight class. For goods that are classed by density, the class comes from one number: pounds per cubic foot (pcf). You divide the total weight of the pallet by its volume and look the result up in a table.

The National Motor Freight Classification (NMFC), published by the National Motor Freight Traffic Association (NMFTA), defines the classes. Many commodities also have an item-specific class in the NMFC that does not depend on density. Check the NMFC listing or ask your carrier whether your product has one before you rely on a density result.

## The formula

1. Total weight = (number of cases x case weight) + pallet tare.
2. Height = the stacked height of the cases plus the pallet deck (the app uses 6 in for the deck).
3. Cube in cubic feet = length x width x height in inches, divided by 1,728.
4. Density = total weight in pounds divided by cube in cubic feet.
5. Look up the density in the table.

Use the outer size of the whole pallet, including any overhang, and the tallest point of the load.

## Density to freight class table

A pallet falls into a class when its density is at least the lower value and below the next higher one.

| Density (lb per cu ft) | Class |
|---|---|
| 50 or more | 50 |
| 35 to under 50 | 55 |
| 30 to under 35 | 60 |
| 22.5 to under 30 | 65 |
| 15 to under 22.5 | 70 |
| 13.5 to under 15 | 77.5 |
| 12 to under 13.5 | 85 |
| 10.5 to under 12 | 92.5 |
| 9 to under 10.5 | 100 |
| 8 to under 9 | 110 |
| 7 to under 8 | 125 |
| 6 to under 7 | 150 |
| 5 to under 6 | 175 |
| 4 to under 5 | 200 |
| 3 to under 4 | 250 |
| 2 to under 3 | 300 |
| 1 to under 2 | 400 |
| under 1 | 500 |

A lower class number means a lower rate. Dense, heavy freight lands in class 50 to 70. Light, bulky freight lands in class 200 to 500.

## Worked example

A pallet is 48 x 40 in with a tare of 40 lb. Each case measures 20 x 16 x 12 in and weighs 30 lb. You load 24 cases.

- The footprint 48 x 40 in fits 6 cases per layer when the cases are turned so the 16 in side runs along the 48 in edge (3 x 2). The other direction fits only 4.
- 24 cases make 4 layers of 12 in, which is 48 in. With the 6 in deck the height is 54 in.
- Weight: 24 x 30 lb + 40 lb = 760 lb.
- Cube: 48 x 40 x 54 / 1,728 = 60 cu ft.
- Density: 760 / 60 = 12.67 pcf.

12.67 pcf is in the 12 to under 13.5 band, so the estimate is class 85.

## Try it

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/freight-class-calculator/

The calculator above uses the same layer fit, deck height and class table as the app. It handles one SKU. The app combines several SKUs on one pallet.

## Why the carrier may change your class

The result is an estimate. The carrier can reweigh and remeasure the pallet and reclassify it, and a difference of one inch in height can move a pallet across a class boundary. Measure the pallet after it is wrapped, and add a small margin when you quote.

If the density is close to a boundary, check what happens at the next height up. A pallet at 13.4 pcf is class 85, and at 13.5 pcf it is class 77.5.

## Do it from your phone

Pallet Freight Estimator keeps the case size, case weight and units per case of each SKU in a library. You pick SKUs, enter case counts, choose a pallet preset, and the weight, cube, density and freight class update as you type. The app also shows linear feet and pallet spots for LTL quotes, and warns when the load is taller than the preset's maximum height.

It works offline, needs no account and has no internet permission. Values can be shown in inches and pounds or in centimeters and kilograms. One pound per cubic foot is 16.02 kilograms per cubic meter.

For the weight side of the calculation, see the [pallet weight calculator](../pallet-weight-calculator/). For cube, height and linear feet, see the [pallet cube calculator](../pallet-cube-calculator/).
