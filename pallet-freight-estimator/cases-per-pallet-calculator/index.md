# Cases per Pallet Calculator: Layers, Height, Weight

> Work out how many cases fit on a pallet for a maximum load height, with cases per layer, layers, total weight and cube.

- Web: https://werkalio.com/pallet-freight-estimator/cases-per-pallet-calculator/
- App: Pallet Freight Estimator, https://werkalio.com/pallet-freight-estimator/index.md
## How the count is worked out

The calculator uses the same layer rule as the app:

1. Cases per layer: it tries the case both ways round on the pallet footprint. For each way it takes how many whole cases fit along the length times how many fit along the width. It keeps the better result, and never less than one case per layer.
2. Layers: the pallet deck takes 6 in of the maximum height. The rest is divided by the case height and rounded down to whole layers.
3. Total cases = cases per layer x layers.

The weight is cases x case weight plus the pallet tare. The cube uses the real stack height (layers x case height plus the 6 in deck), then density = weight / cube.

## Worked example

A 48 x 40 in pallet with a maximum load height of 72 in, and cases of 20 x 16 x 12 in weighing 30 lb. The tare is 40 lb.

- One way round: 2 cases fit along 48 in and 2 along 40 in, so 4 per layer.
- Turned: 3 cases fit along 48 in (16 in side) and 2 along 40 in (20 in side), so 6 per layer.
- The better fit is 6 per layer.
- Layers: (72 - 6) / 12 = 5.5, so 5 full layers.
- Total: 6 x 5 = 30 cases.

The load is 5 x 12 + 6 = 66 in tall and weighs 30 x 30 + 40 = 940 lb. The cube is 48 x 40 x 66 / 1,728 = 73.3 cu ft and the density 12.8 pcf, class 85.

## What the calculator leaves out

This page fills one pallet with one case size to the height limit. The app works the other way and covers more:

- You enter the case count for each SKU, mix several SKUs on one pallet and the height follows from the tallest stack.
- It keeps your SKUs, with units per case and a stackable flag, and your pallet presets.
- It warns when the load goes over the preset's maximum height.
- It shows freight class, linear feet and pallet spots as you change the counts.

Cases are not rotated to other faces and no interlocking pattern is tried. A real pallet may take more or fewer cases, and overhang or a loose wrap changes the height the carrier measures. See the [pallet cube calculator](../pallet-cube-calculator/) page for how height decides the cube.

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/cases-per-pallet-calculator/
