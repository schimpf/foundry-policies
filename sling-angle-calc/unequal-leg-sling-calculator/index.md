# Unequal Leg Sling Calculator: Tension per Leg

> Unequal leg sling calculator for a load with an off-center center of gravity. Shows the tension in each leg and checks it against the WLL.

- Web: https://apps.schimpf.es/sling-angle-calc/unequal-leg-sling-calculator/
- App: Slingr: Sling Angle Calculator, https://apps.schimpf.es/sling-angle-calc/index.md
## How the answer is worked out

This calculator covers a 2 leg sling on a hook that hangs straight above the center of gravity. Pick points sit on a line, centered on 0. The center of gravity is entered as an offset from that center (negative is toward the left point).

- Share of the left leg = (right point - center of gravity) / (right point - left point). The right leg takes the rest.
- Reach of a leg = horizontal distance from the center of gravity to its pick point.
- Hook height of a leg = square root of (leg length squared - reach squared).
- Leg angle from horizontal = arc sine of (hook height / leg length).
- Tension = share x load x shock factor / sin(leg angle).

A leg passes when its tension is at or below the limit you enter. Below 45 degrees the result warns about a low angle. Below 30 degrees it reads do not lift. If the two hook heights differ by more than 5 %, the load will hang out of level and the result says so.

## Worked example

A 4000 kg load hangs on 2 legs. The pick points are 2 m apart, at -1 m and +1 m. The center of gravity is at -0.5 m. The legs are 2.06 m and 2.5 m long. The limit is 3000 kg per leg.

1. Left share = (1 - (-0.5)) / 2 = 0.75. Right share = 0.25.
2. Left reach 0.5 m, hook height 2.0 m, angle 76 degrees.
3. Right reach 1.5 m, hook height 2.0 m, angle 53 degrees.
4. Left tension = 0.75 x 4000 / sin(76) = 3092 kg, which is 103 % of 3000 kg.
5. Right tension = 0.25 x 4000 / sin(53) = 1250 kg, or 42 %.

The short leg carries almost 2.5 times the tension of the long leg and is over its limit. Two legs rated for half the load each would not be enough.

## What the calculator leaves out

The app handles more than a line of two pick points.

- 3 leg triangles and 4 leg rectangles, with the center of gravity offset in both directions.
- The rule that counts 4 legs as 3, applied on top of the shares from a rigid load on four equally stiff legs.
- Sling sizes and hitch factors from the ASME B30.9 and EN 13414 tables, so you pick a size instead of typing a limit.
- Saved plans and a PDF export.

Source: ASME B30.9, Slings, and EN 13414-1, Steel wire rope slings. The calculator is a planning aid. A competent person must check the lift on site.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/unequal-leg-sling-calculator/
