# Density to Freight Class Calculator for LTL Pallets

> Turn a pallets weight and size into density and an NMFC freight class, and see how much weight or height moves it to the next class.

- Web: https://werkalio.com/pallet-freight-estimator/density-to-freight-class-calculator/
- App: Pallet Freight Estimator, https://werkalio.com/pallet-freight-estimator/index.md
## How the class is found

LTL carriers class most general freight by density: the weight of the shipment divided by the space it takes up.

1. Cube in cubic feet = length (in) x width (in) x height (in) / 1,728. The height is the tallest point of the load, pallet deck included.
2. Density in pounds per cubic foot (pcf) = total weight in pounds / cube.
3. The density is matched to one of 18 classes, from 50 to 500. Each class starts at a lower density bound: 50 at 50 pcf, 55 at 35, 60 at 30, 65 at 22.5, 70 at 15, 77.5 at 13.5, 85 at 12, 92.5 at 10.5, 100 at 9, 110 at 8, 125 at 7, 150 at 6, 175 at 5, 200 at 4, 250 at 3, 300 at 2, 400 at 1 and 500 below that.

A denser pallet gets a lower class number, which usually means a lower rate.

## Worked example

A pallet of 48 x 40 in weighs 760 lb including the pallet and stands 54 in tall.

- Cube = 48 x 40 x 54 / 1,728 = 60 cu ft
- Density = 760 / 60 = 12.67 pcf
- 12.67 falls between 12 and 13.5, so the class is 85

Class 85 at this size covers 720 lb up to 810 lb. At 810 lb the density reaches 13.5 and the class drops to 77.5. Below 720 lb it rises to 92.5. The calculator shows these edges for your own numbers.

## What the calculator leaves out

This page takes the weight and height as you measured them. The app works them out for you:

- It adds up the weight of every SKU on the pallet plus the pallet tare.
- It finds how many cases fit in each layer, tries both orientations and takes the tallest stack plus a 6 in deck.
- It lets you set a stack height, and never uses one lower than the computed height.
- It works in imperial or metric and keeps the result live while you change case counts.

See the [freight class calculator](../freight-class-calculator/) page to start from case sizes, and the [pallet cube calculator](../pallet-cube-calculator/) page for how the height is built up.

## Limits of a density class

The class here comes from density alone. Some goods have an item-specific NMFC class that overrides density, and the app does not cover those. Carriers may also remeasure and reweigh, so treat the result as an estimate and confirm the class with your carrier.

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/density-to-freight-class-calculator/
