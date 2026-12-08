# Lawn Square Footage Calculator for Fertilizer Rates

> Add up rectangles, circles, triangles and trapezoids, subtract beds and drives, and get the lawn area to use in a fertilizer rate calculator.

- Web: https://apps.schimpf.es/lawn-fertilizer-spreader/lawn-square-footage-calculator/
- App: Lawn Spreader Settings, https://apps.schimpf.es/lawn-fertilizer-spreader/index.md
Every fertilizer rate starts with the lawn area. This calculator splits a lawn into simple shapes, adds them up and subtracts the parts you do not fertilize. Measure in feet or in meters.

## How the answer is worked out

Each part uses one formula:

| Shape | Measurements | Area |
|---|---|---|
| Rectangle | length, width | length × width |
| Circle | diameter | 3.1416 × (diameter ÷ 2)² |
| Triangle | base, height | base × height ÷ 2 |
| Trapezoid | two parallel sides, height | (side 1 + side 2) ÷ 2 × height |

Lawn area = sum of the parts − cutouts. A blank or negative size counts as zero, and the result never goes below zero.

## Worked example

A front lawn made of three parts, with a bed and a walkway to subtract.

1. Rectangle, 60 ft × 40 ft = 2,400 sq ft.
2. Circle, 10 ft across: 3.1416 × 5 × 5 = 78.5 sq ft.
3. Triangle, 20 ft base × 10 ft height ÷ 2 = 100 sq ft.
4. Cutouts: 300 sq ft.
5. Lawn: 2,400 + 78.5 + 100 − 300 = 2,278.5 sq ft.

That is 211.7 m², or 0.052 acres. At 3.125 lb of product per 1,000 sq ft, this lawn needs 2.2785 × 3.125 = 7.1 lb.

## Tips for measuring

- Pace or tape the long sides first, then the short ones.
- Treat a curved edge as a straight line that cuts off about as much as it adds.
- Measure beds, patios and the house once and enter them as one cutout total.
- Do not count areas you will not spread on.

## What the calculator leaves out

- It has 4 part rows. The app takes up to 8 parts per lawn.
- It does not save the lawn. The app stores the parts and cutouts with each property, so the area is ready next visit.
- It does not turn the area into a rate or a bag count. Use the [fertilizer rate calculator](../fertilizer-rate-calculator/) for that.
- It does not look up a dial number. The [spreader settings chart](../spreader-settings-chart/) has starting settings.

An interactive calculator is on the web page: https://apps.schimpf.es/lawn-fertilizer-spreader/lawn-square-footage-calculator/
