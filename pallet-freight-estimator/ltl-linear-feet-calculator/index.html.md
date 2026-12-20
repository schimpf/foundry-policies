# LTL Linear Feet Calculator: Linear Feet and Pallet Spots

> Estimate the linear feet and pallet spots your pallets take in an LTL trailer, from pallet size, load height and stackability.

- Web: https://werkalio.com/pallet-freight-estimator/ltl-linear-feet-calculator/
- App: Pallet Freight Estimator, https://werkalio.com/pallet-freight-estimator/index.md
## Why carriers ask for linear feet

Some LTL carriers price or limit a shipment by the floor space it takes in the trailer, not only by weight and class. This is common for long or bulky loads and for volume quotes. Two numbers matter, linear feet and pallet spots.

## How the numbers are worked out

The calculator follows the app's rules:

- Linear feet = length (in) x width (in) / (96 x 12). The 96 stands for a trailer 96 in (8 ft) wide, so the result is the length of trailer floor the pallet footprint takes. Multiply by the number of pallets for the total.
- Pallet spots are 0.5 per pallet when every case on it is stackable and the total height is 48 in or less. In every other case a pallet counts as 1 spot.

The metric value is the linear feet times 0.3048 meters per foot.

## Worked example

Four pallets of 48 x 40 in, each 44 in tall with stackable cases:

- One pallet: 48 x 40 / 1,152 = 1.67 linear feet
- Four pallets: 1.67 x 4 = 6.7 linear feet
- Each pallet is stackable and 44 in is under 48 in, so each counts as 0.5 spots, 2 spots in total

With a load height of 54 in the same four pallets count as 4 spots, because they are over 48 in.

## What the calculator leaves out

These are planning numbers. The carrier's own rules decide the billed figure: how it treats stacking, double stacking, minimum charges and the pallet overhang. Confirm them when you ask for a quote.

The app covers the rest of the pallet:

- It builds the pallet from your saved SKUs and takes the stackable flag from each SKU, so one non-stackable SKU makes the whole pallet count as 1 spot.
- It works out the height from the case counts and warns when the load is above the preset's maximum height.
- It shows weight, cube, density and freight class next to linear feet and pallet spots.

For how height and cube are found, see the [pallet cube calculator](../pallet-cube-calculator/) page. To see the class for the same pallet, use the [freight class calculator](../freight-class-calculator/).

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/ltl-linear-feet-calculator/
