# Pallet Cube Calculator: Cubic Feet, Density, Linear Feet

> Calculate pallet cube in cubic feet or cubic meters, the density it gives, and the linear feet and pallet spots an LTL carrier may use for quotes.

- Web: https://werkalio.com/pallet-freight-estimator/pallet-cube-calculator/
- App: Pallet Freight Estimator, https://werkalio.com/pallet-freight-estimator/index.md
## What pallet cube is

Cube is the volume a pallet takes up, measured as a box around the whole load: pallet length times width times the height of the tallest point. LTL carriers use cube to work out density, and density sets the freight class. A light pallet that is tall and wide has a low density and a high class number.

## The formula

Cube in cubic feet = length (in) x width (in) x height (in) / 1,728.

There are 1,728 cubic inches in a cubic foot (12 x 12 x 12). In metric, one cubic foot is 0.0283168 cubic meters, so a pallet of 60 cu ft is 1.70 cubic meters.

Density in pounds per cubic foot = total weight in pounds / cube in cubic feet. One pound per cubic foot is 16.02 kilograms per cubic meter. The class table is written in pounds per cubic foot, see the [freight class calculator](../freight-class-calculator/).

## How the height is found

Height decides most of the cube. The app works it out like this:

1. For each SKU on the pallet, it checks how many cases fit in one layer. It tries the case both ways round on the pallet footprint and keeps the better fit, with at least one case per layer.
2. It divides the case count by the cases per layer, rounds up to full layers, and multiplies by the case height.
3. It takes the tallest SKU stack and adds 6 in for the pallet deck.
4. If you enter a stack height yourself and it is larger than the computed height, the app uses your number. It never uses a value smaller than the computed height.

Example: a 48 x 40 in pallet with cases of 20 x 16 x 12 in. Turned with the 16 in side along the 48 in edge, 3 x 2 = 6 cases fit per layer. The other direction fits 2 x 2 = 4. So 24 cases make 4 layers, 48 in of cases plus 6 in deck, a height of 54 in.

Cube = 48 x 40 x 54 / 1,728 = 60 cu ft.

If you wrap the load and it bulges, measure the real height and enter it as the stack height.

## Linear feet and pallet spots

Some carriers quote by the floor space a shipment uses in the trailer.

- Linear feet in the app = length x width / (96 x 12), with pallet size in inches. The 96 stands for a trailer 96 in (8 ft) wide. For a 48 x 40 in pallet that is 1,920 / 1,152 = 1.7 linear feet.
- Pallet spots are 0.5 when every SKU on the pallet is marked stackable and the total height is 48 in or less. Otherwise the pallet counts as 1 spot.

These are planning numbers. Your carrier's rules for stackability, double stacking and minimum charges decide the billed figure, so confirm them when you request a quote.

## Cube mistakes that change the class

- Measuring the cases and forgetting the deck. A 6 in deck on a 48 in load adds 12.5 percent to the cube.
- Using the footprint of the cases instead of the pallet. Overhang counts, because the carrier measures the widest points.
- Mixing inches with centimeters. Convert first, or use an app that stores one unit and converts at the edge.
- Rounding too early. Keep the decimals until you have the density.

The density from the example is 760 lb / 60 cu ft = 12.67 pcf, which is class 85. Add a fifth layer for 30 cases in total and the height becomes 66 in, so the cube is 48 x 40 x 66 / 1,728 = 73.3 cu ft. The weight is 940 lb and the density 12.82 pcf, which is still class 85. Both cube and weight change with every layer, so recalculate the whole pallet each time. The [pallet weight calculator](../pallet-weight-calculator/) page covers the weight half.

## Calculate it in the app

Pallet Freight Estimator shows the cube in cubic feet or cubic meters, along with density, total weight and freight class, as you change the case counts. You store case dimensions once per SKU and pick the pallet from presets. The first start creates a Standard preset of 48 x 40 in with a 72 in maximum height, and you can add your own pallet sizes and set a default.

If the stacked height goes over the preset's maximum height, the result shows a warning. Results can be saved, shared as text and shown on a home-screen widget. The app works offline with no account.

The numbers are estimates. The carrier may remeasure the pallet and change the class.
