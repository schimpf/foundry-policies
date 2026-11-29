# Sourdough Hydration Calculator: Water for Target %

> Sourdough hydration calculator that gives the water in grams for a target true or formula hydration, with the starter counted.

- Web: https://apps.schimpf.es/sourdough-hydration-journal/water-for-target-sourdough-hydration-calculator/
- App: Sourdough Journal: Hydration, https://apps.schimpf.es/sourdough-hydration-journal/index.md
## How the answer is worked out

You choose a target and the calculator solves for the recipe water. Two targets are possible.

- Formula hydration is recipe water over recipe flour. The starter is left out. Water = flour x target / 100.
- True hydration is all the water over all the flour, starter included. The flour and water in the starter count on both sides.

For true hydration:

1. Starter flour = starter weight / (1 + starter hydration / 100).
2. Starter water = starter weight - starter flour.
3. Total flour = recipe flour + starter flour.
4. Total water = total flour x target / 100.
5. Recipe water = total water - starter water.

The result is rounded to 1 g.

## Worked example

You use 500 g of flour and 100 g of starter at 100 % hydration. The target is 75 % true hydration.

| Step | Result |
|---|---|
| Starter flour | 100 / 2 = 50 g |
| Starter water | 100 - 50 = 50 g |
| Total flour | 500 + 50 = 550 g |
| Total water | 550 x 0.75 = 412.5 g |
| Recipe water | 412.5 - 50 = 362.5 g |

The recipe needs about 363 g of water. Its formula hydration is 362.5 / 500 = 72.5 %, so a recipe that quotes 75 % without counting the starter would call for 375 g.

## When the target is too low

A starter holds water already. If the starter alone is wetter than your target, the recipe water would drop below zero. The calculator says so and shows the hydration you get with no added water. With 100 g of a 100 % starter and 500 g of flour, that floor is 50 / 550 = 9.1 %, far below any bread dough, so this only matters for very stiff doughs or very large starter amounts.

## What the calculator leaves out

Milk and other liquids that count as water are not in this form. Salt and extras such as seeds do not change the result for flour and water.

Sourdough Hydration Journal does the same math in its calculator. You add several flours and extras, mark an extra as counting as water, and read total flour, total water, true hydration and formula hydration side by side with baker's percentages. You can switch between grams and ounces and save the setup as a recipe.

An interactive calculator is on the web page: https://apps.schimpf.es/sourdough-hydration-journal/water-for-target-sourdough-hydration-calculator/
