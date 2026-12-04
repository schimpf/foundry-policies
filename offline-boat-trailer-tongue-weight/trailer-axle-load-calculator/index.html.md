# Trailer Axle Load Calculator for Boat Trailers

> Trailer axle load calculator: find the load on each boat trailer axle from total weight and tongue weight, and compare it with the axle rating.

- Web: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/trailer-axle-load-calculator/
- App: Tongue Weight: Boat Trailer, https://apps.schimpf.es/offline-boat-trailer-tongue-weight/index.md
## How the answer is worked out

The hitch carries the tongue weight. The axles carry everything else. The calculator takes the total trailer weight, subtracts the tongue weight and divides the rest by the number of axles.

- Load per axle = (total trailer weight - tongue weight) / number of axles
- Share of rating = load per axle / rating of one axle

The result is Pass below 90 percent of the rating, Warn from 90 percent up to 100 percent, and Fail above 100 percent. The app uses the same limits. The 90 percent warning band is the app's own margin and no legal rule.

Enter the rating of one axle, as printed on the trailer VIN plate or certification label. If the label shows only a combined figure, divide it by the number of axles.

## Worked example

A tandem trailer with hull, engine, fuel and gear weighs 3,794 lb. The tongue weight is 307 lb (8.1 percent). Each axle is rated 2,000 lb.

| Step | Value |
| --- | --- |
| Weight on the axles | 3,794 - 307 = 3,487 lb |
| Load per axle | 3,487 / 2 = 1,743.5 lb |
| Share of rating | 1,743.5 / 2,000 = 87.2 percent |

The result is Pass, with 256.5 lb left on each axle. Add 300 lb of water ballast over the axles and each axle carries 150 lb more, which brings it to 94.7 percent and a Warn.

## What the calculator leaves out

- It assumes the axles share the load equally. A tandem trailer with unequal spring rates or a tilted frame can load one axle more.
- It does not check tire load ratings. Compare the load per axle with the tire sidewall rating as well.
- It does not check the trailer GVWR, the hitch rating, the tow rating of the vehicle or the load on the rear axle of the tow vehicle.
- It does not estimate the tongue weight. Without a measured value, the app works it out from the weight and position of the hull, engine, fuel, water and gear.

The Android app runs all these checks for a saved rig, shows the dry and loaded trailer side by side, and works offline at the ramp. This page is a planning aid and does not replace a certified scale.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/trailer-axle-load-calculator/
