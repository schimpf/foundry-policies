# Tow Vehicle Rear Axle Load Calculator (GAWR)

> Rear axle load calculator for towing a boat trailer: add tongue weight, hitch overhang and cargo, then compare with the rear GAWR on the door sticker.

- Web: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/tow-vehicle-rear-axle-load-calculator/
- App: Tongue Weight: Boat Trailer, https://apps.schimpf.es/offline-boat-trailer-tongue-weight/index.md
## How the answer is worked out

The tongue weight does more than add its own weight to the rear axle. The hitch sits behind the axle, so the tongue weight acts on a lever around the front axle. The front of the vehicle gets lighter and the rear axle carries more than the tongue weight alone.

- Hitch lever factor = (wheelbase + hitch overhang) / wheelbase
- Rear axle load = rear axle weight of the empty vehicle + tongue weight x lever factor + half of the passengers and cargo

The app counts half of the passengers and cargo on the rear axle. This is an assumption, and it is high if most of the load sits in the front seats.

The rear GAWR is on the door jamb sticker. The result is Pass below 90 percent of it, Warn from 90 to 100 percent and Fail above 100 percent. The 90 percent warning band is the app's own margin.

## Worked example

A pickup has a 120 in wheelbase, the hitch ball sits 45 in behind the rear axle, and the empty rear axle weighs 2,800 lb. Two adults and gear add 400 lb. The tongue weight is 307 lb. The rear GAWR is 3,600 lb.

| Step | Value |
| --- | --- |
| Lever factor | (120 + 45) / 120 = 1.375 |
| Tongue weight on the rear axle | 307 x 1.375 = 422.1 lb |
| Half of the cargo | 200 lb |
| Rear axle load | 2,800 + 422.1 + 200 = 3,422.1 lb |
| Share of GAWR | 3,422.1 / 3,600 = 95.1 percent |

The result is Warn. The tongue weight adds 115 lb more than its own weight because of the lever.

## What the calculator leaves out

- You need the rear axle weight of the empty vehicle. A certified scale gives it. Owner manuals rarely do.
- It does not check the hitch rating, payload, vehicle GVWR, GCWR or tow rating.
- It does not check the front axle or tire load ratings.
- Weight-distribution hitches shift load between axles, and the app does not calculate them.

The Android app checks the rear GAWR together with all other ratings for each saved rig. When an input is missing, it shows the rear axle check as not checked instead of passing it. It works offline at the ramp. This page is a planning aid and does not replace a certified scale.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/tow-vehicle-rear-axle-load-calculator/
