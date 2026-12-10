# Double Cabinet Door Size Calculator: Width of Each Door

> Cabinet door size for a pair of doors: enter the opening, overlay, reveal and center gap to get the width and height of each door.

- Web: https://apps.schimpf.es/cabinet-door-size-calculator/double-cabinet-door-size-calculator/
- App: Cabinet Door Calculator, https://apps.schimpf.es/cabinet-door-size-calculator/index.md
## How the width of each door is worked out

Two doors share one opening, so the calculator first sizes a single door that would cover the whole opening and then splits it.

1. Single door width = opening width + overlay on both sides - reveal on both sides.
2. Each door = (single door width - center gap) / 2.
3. Height = opening height + overlay on both sides - reveal on both sides.

The center gap is the space between the two doors. It is separate from the reveal around the outside. The starting gap is 1/8" (3 mm in the metric example). An odd result is rounded down in the app's integer math, then shown to 1/32" or 0.5 mm.

## Worked example

Opening 31" x 28 3/4", full overlay (1/2" per side), reveal 1/16", center gap 1/8".

- Single door width: 31 + 1/2 + 1/2 - 1/16 - 1/16 = 31 7/8"
- Minus the gap: 31 7/8 - 1/8 = 31 3/4"
- Each door: 31 3/4 / 2 = 15 7/8" wide
- Height: 28 3/4 + 1 - 1/8 = 29 5/8"

The cut list line is 2 doors of 15 7/8" x 29 5/8". Check: 15 7/8 + 15 7/8 + 1/8 = 31 7/8", the single door width.

## Overlay on a pair

With full overlay each door covers 1/2" of the frame on its outer sides. The doors meet in the middle with only the gap between them. With inset doors the overlay is 0, so each door is narrower by the overlay amount.

## Common mistakes

- Taking half of the opening width and forgetting the overlay and the gap.
- Using the reveal for the center instead of the gap. They are two different values.
- Cutting two doors by hand-rounding each one. Work from the exact single door width, then round once.

## What the calculator leaves out

This tool sizes one pair in one opening. The Cabinet Door Calculator app saves the pair as an opening in a project with a quantity, so ten matching pairs become one cut list row with a count of 20. It also sets reveals and the custom lip per side, sizes drawer fronts, and splits shaker doors into stiles, rails and panel. Cut lists export to PDF and CSV.

An interactive calculator is on the web page: https://apps.schimpf.es/cabinet-door-size-calculator/double-cabinet-door-size-calculator/
