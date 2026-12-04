# Fuel Tank Tongue Weight Calculator for Boats

> See how a full or empty fuel tank changes boat trailer tongue weight and the tongue weight percentage, from tank size, level and position.

- Web: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/fuel-tank-tongue-weight-calculator/
- App: Tongue Weight: Boat Trailer, https://apps.schimpf.es/offline-boat-trailer-tongue-weight/index.md
## How the answer is worked out

Fuel adds weight to the trailer and adds a moment about the axle. A tank behind the axle pushes the tongue up. A tank ahead of the axle pushes it down.

1. Fuel weight = tank size x level x weight per gallon
2. New tongue weight = tongue weight with an empty tank + fuel weight x tank position / coupler-to-axle distance
3. New trailer weight = trailer weight with an empty tank + fuel weight
4. Tongue weight % = new tongue weight / new trailer weight

Positions are in inches from the axle, positive toward the coupler and negative toward the stern. The app uses 6.1 lb per US gallon for gasoline and 7.1 lb for diesel.

The result is Pass from 7 to 10 percent, Warn from 5 to under 7 and over 10 to 15 percent, and Fail outside 5 to 15 percent. The 7 to 10 percent range is a rule of thumb for boat trailers, and your hitch and trailer manuals have the final word.

## Worked example

A tandem trailer is 168 in from coupler to axle. With an empty tank it weighs 3,550 lb and has 365 lb on the tongue. The 40 gal gasoline tank sits 40 in behind the axle.

| Tank level | Fuel (lb) | Tongue weight (lb) | Tongue weight (%) |
| --- | --- | --- | --- |
| 0 % | 0 | 365.0 | 10.3 |
| 50 % | 122 | 336.0 | 9.1 |
| 100 % | 244 | 306.9 | 8.1 |

A full tank takes 58 lb off the tongue. The empty tank gives 10.3 percent (Warn). The full tank gives 8.1 percent (Pass). If you launch with a full tank and load out with a nearly empty one, check both.

## What the calculator leaves out

- It uses one tank. A boat with two tanks needs one run per tank, or the app, which handles all items together.
- Fuel sloshes and the tank rarely sits at one point. Use the center of the tank for the position.
- It starts from a tongue weight with an empty tank. The app works that value out from the hull, engine, water and gear, each with a weight and a position.
- It does not check hitch rating, axle load or tow rating.

The Android app keeps a fuel slider for each rig and shows the dry and loaded trailer side by side. It works offline at the ramp. This page is a planning aid and does not replace a certified scale.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/fuel-tank-tongue-weight-calculator/
