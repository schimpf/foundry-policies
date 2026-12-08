# Sling Angle Calculator: Angle and Sling Tension

> Sling angle calculator. Enter leg length and reach to get the angle, the sling tension per leg and the smallest angle your WLL allows.

- Web: https://apps.schimpf.es/sling-angle-calc/sling-angle-calculator/
- App: Slingr: Sling Angle Calculator, https://apps.schimpf.es/sling-angle-calc/index.md
## How the answer is worked out

The sling angle is measured from the horizontal. A vertical leg is 90 degrees. You enter the leg length and the horizontal reach from the point below the hook to the pick point.

- Hook height = square root of (leg length squared - reach squared).
- Angle = arc sine of (hook height / leg length).
- Tension per leg = load x shock factor / (legs carrying x sin(angle)).
- Legs carrying = the number of legs, except that 4 legs count as 3.
- Smallest angle = arc sine of (load x shock factor / (legs carrying x WLL)).

Below 45 degrees the result warns about a low angle. Below 30 degrees it reads do not lift, whatever the percentage says. The app accepts angles from 5 to 90 degrees.

## Worked example

A 3000 kg load hangs on a 4 leg sling. Each leg is 2.5 m long and the reach is 1.25 m. One leg is rated 2000 kg.

1. Hook height = square root of (2.5 squared - 1.25 squared) = 2.17 m.
2. Angle = arc sine of (2.17 / 2.5) = 60 degrees.
3. Tension per leg = 3000 / (3 x sin(60)) = 1155 kg, which is 58 % of 2000 kg.
4. Smallest angle = arc sine of (3000 / (3 x 2000)) = 30 degrees.

The lift passes. Shortening the legs to 1.8 m with the same reach gives an angle of 46 degrees and a tension factor of 1.39. At 1.5 m of leg length the angle drops to 34 degrees, and the tension rises to 1809 kg per leg.

| Angle | Tension factor (1 / sin) |
|---|---|
| 90 | 1.00 |
| 60 | 1.15 |
| 45 | 1.41 |
| 30 | 2.00 |

## What the calculator leaves out

- Different leg lengths and an off-center load, where every leg has its own angle and share.
- 3 leg triangles and 4 leg rectangles with real pick point positions.
- Sling sizes, choker and basket hitch factors from the ASME B30.9 and EN 13414 tables.
- Saved plans and a PDF export.

Source: ASME B30.9, Slings, and EN 13414-1, Steel wire rope slings. The calculator is a planning aid. A competent person must check the lift on site.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/sling-angle-calculator/
