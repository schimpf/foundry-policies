# Sling Tension Calculator for 2, 3 and 4 Leg Lifts

> Calculate sling tension per leg for a 4 leg sling calculator check or an unequal leg lift. Worked examples and a small calculator.

- Web: https://apps.schimpf.es/sling-angle-calc/sling-tension-calculator/
- App: Slingr: Sling Angle Calculator, https://apps.schimpf.es/sling-angle-calc/index.md
This page calculates the tension in each leg of a lifting sling and checks it against the limit of the sling. It uses the same formulas as the Sling Angle Calc app.

## Sling tension calculator

Enter the load, the number of legs, the angle from horizontal and the limit of one leg (the working load limit, WLL, for your hitch). Values are in kg.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/sling-tension-calculator/

The calculator handles equal legs. Unequal legs and an off-center load are covered below.

## Equal legs: the formula

**Tension per leg = load / (legs carrying x sin(angle))**

- The angle is measured from the horizontal. A vertical leg is 90 degrees.
- 2 and 3 leg slings count all their legs.
- A 4 leg sling counts as 3 legs carrying the load. This is the conservative rule from ASME B30.9 practice, and the app always applies it.
- The load is the full weight, plus any shock factor you add.

The leg passes when its tension is at or below its limit. The percentage in the app is tension divided by limit.

## 4 leg sling calculator example

A 3000 kg load is lifted with a 4 leg chain sling, grade 80, at 60 degrees from horizontal.

1. Legs carrying: 3.
2. sin(60) = 0.866.
3. Tension per leg = 3000 / (3 x 0.866) = 1155 kg.

Compare with the EN grade 8 chain table in the app, vertical hitch:

| Chain size | WLL | Tension as % of WLL | Result |
|---|---|---|---|
| 6 mm | 1.12 t | 103 % | Over limit |
| 7 mm | 1.5 t | 77 % | OK |
| 8 mm | 2.0 t | 58 % | OK |

The 6 mm chain is over its limit by 3 %. The 7 mm chain is the smallest that passes.

## Warnings at low angles

- Under 45 degrees the app warns about a low angle.
- Under 30 degrees the app reads DO NOT LIFT. A leg at 30 degrees carries twice its vertical share, and the number grows quickly below that.
- The result card names the worst leg and its percentage of the limit. The details list every leg.

## Unequal leg sling calculator

With unequal legs, or a center of gravity that is not in the middle, each leg has its own share of the load and its own angle. The formula per leg becomes:

**Tension = share x load x shock factor / sin(leg angle)**

For 2 legs the share comes from a lever balance. For pick points at x1 and x2 and a center of gravity at cx:

- Share of leg 1 = (x2 - cx) / (x2 - x1)
- Share of leg 2 = 1 minus that

The hook sits directly above the center of gravity. The leg angle follows from the leg length L and the horizontal reach r from the center of gravity to the pick point: the hook height is the square root of L squared minus r squared, and the angle is the arc sine of height divided by L.

### Worked example

A 4000 kg load hangs on 2 legs. The pick points are 2 m apart, at -1 m and +1 m. The center of gravity is at -0.5 m, closer to the left point. The hook is 2 m above the pick points.

1. Left share = (1 - (-0.5)) / 2 = 0.75. Right share = 0.25.
2. Left reach 0.5 m, so the left leg is 2.06 m long and sits at 76 degrees.
3. Right reach 1.5 m, so the right leg is 2.5 m long and sits at 53 degrees.
4. Left tension = 0.75 x 4000 / sin(76) = 3092 kg.
5. Right tension = 0.25 x 4000 / sin(53) = 1250 kg.

The short leg carries almost 2.5 times the tension of the long leg. Sizing both legs for 2000 kg would not be safe.

In Sling Angle Calc, Pro handles this for 2, 3 and 4 legs. For 4 legs the shares cannot be solved from balance alone, so the app assumes a rigid load on four equally stiff legs, and then applies the 4 legs as 3 rule. If the leg lengths do not agree on one hook height, the app warns that the load will tilt.

## Shock factor

Pro also takes a shock factor from 1.00 to 3.00. It multiplies the load before the calculation. A factor of 1.5 on the first example raises 1155 kg to 1732 kg per leg.

## Check the sling size

The limit to enter above comes from the sling tag or the table. The [sling WLL calculator guide](../sling-wll-calculator/) shows how choker and basket hitches change it. For a quick look-up of the tension factor at a given angle, use the [sling angle tension chart](../sling-angle-chart/).

## Sources

- ASME B30.9, Slings (ASME), for the 4 leg practice.
- EN 818-4, Short link chain for lifting purposes. Safety. Chain slings. Grade 8, for the chain limits shown.

The calculator is a planning aid. A competent person must check the lift on site.
