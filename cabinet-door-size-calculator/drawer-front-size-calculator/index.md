# Drawer Front Size Calculator: Heights for 1 to 8 Drawers

> Find drawer front size for a stack of drawers from the opening, overlay, reveal and gap. Formula, worked example and how the bottom drawer takes the remainder.

- Web: https://apps.schimpf.es/cabinet-door-size-calculator/drawer-front-size-calculator/
- App: Cabinet Door Calculator, https://apps.schimpf.es/cabinet-door-size-calculator/index.md
## How to calculate drawer front size

A stack of drawer fronts fills one opening. All fronts share the same width, and the heights add up to the full door height minus the gaps between fronts. Three steps give the drawer front size:

1. Door size. Width = opening width + overlay on both sides - reveal on both sides. Height works the same way. See the [cabinet door size calculator](../cabinet-door-size-calculator/) for this step.
2. Stack height. Door height - (gap x (number of drawers - 1)).
3. Each front. Stack height / number of drawers, rounded to your cutting step.

The width of every front is the door width from step 1.

## Worked example: three equal drawers

The opening is 15 1/2" wide and 28 3/4" high. Overlay is 1/2" (full), reveal is 1/16" on every side, and the gap between fronts is 1/8".

1. Door width = 15 1/2 + 1/2 + 1/2 - 1/16 - 1/16 = 16 3/8
2. Door height = 28 3/4 + 1/2 + 1/2 - 1/16 - 1/16 = 29 5/8
3. Two gaps of 1/8" take off 1/4", so the stack height is 29 5/8 - 1/4 = 29 3/8
4. 29 3/8 / 3 = 9.7917", which rounds to 9 25/32" at a 1/32" step

The top two fronts are 16 3/8" x 9 25/32". The bottom front takes the remainder: 29 3/8 - 9 25/32 - 9 25/32 = 9 13/16".

Check the sum: 9 25/32 + 9 25/32 + 9 13/16 + 1/8 + 1/8 = 29 5/8, which equals the door height.

## Why the bottom drawer takes the remainder

Rounding each front to 1/32" or 1/16" leaves a small error. If all three fronts were rounded alike, the stack could end up a hair taller or shorter than the opening allows. The app rounds drawers 1 to n-1 and gives the last front whatever is left, so the sum always matches the stack height. In the example the bottom front is 1/32" taller than the others.

## Drawer front sizes for common stacks

The same opening (door 16 3/8" x 29 5/8", gap 1/8") with equal fronts, rounded to 1/32":

| Drawers | Stack height | Upper fronts | Bottom front |
|---|---|---|---|
| 1 | 29 5/8" | none | 29 5/8" |
| 2 | 29 1/2" | 14 3/4" | 14 3/4" |
| 3 | 29 3/8" | 9 25/32" | 9 13/16" |
| 4 | 29 1/4" | 7 5/16" | 7 5/16" |
| 5 | 29 1/8" | 5 13/16" | 5 7/8" |

The width is 16 3/8" for every row. The app supports 1 to 8 drawers in one stack.

## Custom drawer heights

A kitchen base cabinet often has one shallow top drawer and two deep ones below. Enter the heights of the upper drawers and the app puts the remainder on the bottom drawer. For example, with a 6" top drawer and a 9" second drawer in the 3-drawer example, the bottom front is 29 3/8 - 6 - 9 = 14 3/8".

If the heights you enter use up the whole stack, the bottom drawer comes out at zero or less and the app tells you to lower the other heights.

## Choosing the gap

The gap between fronts is a separate value from the reveal. The app starts it at 1/8". Keep the same gap between every pair of fronts so the lines look even. The reveal around the outside of the stack stays at its own value.

## Use the app for drawer stacks

The Cabinet Door Calculator app has a drawer front stack type. Pick the number of drawers, choose equal or custom heights, and read each front from top to bottom. Each drawer front lands in the cut list with its size, and fronts of equal size in several cabinets merge into one row with a quantity. Rounding is set to 1/16" or 1/32", or 1, 0.5 or 0.1 mm.
