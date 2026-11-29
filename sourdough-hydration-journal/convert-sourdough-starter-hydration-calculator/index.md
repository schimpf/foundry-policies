# Swap Sourdough Starter Hydration Without Changing Dough

> Sourdough hydration calculator for swapping a 100 % starter for a stiff one. Get the new flour and water that keep true hydration the same.

- Web: https://apps.schimpf.es/sourdough-hydration-journal/convert-sourdough-starter-hydration-calculator/
- App: Sourdough Journal: Hydration, https://apps.schimpf.es/sourdough-hydration-journal/index.md
## How the answer is worked out

A recipe written for a 100 % starter gives the dough more water than the same weight of stiff starter would. To keep the dough the same, the calculator holds three things fixed: the starter weight, the total flour and the total water. Only the split between recipe and starter changes.

1. Old starter flour = starter weight / (1 + old hydration / 100). Old starter water = starter weight - old starter flour.
2. Total flour = recipe flour + old starter flour. Total water = recipe water + old starter water.
3. New starter flour = starter weight / (1 + new hydration / 100). New starter water = starter weight - new starter flour.
4. New recipe flour = total flour - new starter flour.
5. New recipe water = total water - new starter water.

Results are rounded to 1 g.

## Worked example

The recipe has 450 g of flour, 350 g of water and 100 g of starter at 100 % hydration. You want to use a stiff starter at 50 %.

| Step | Result |
|---|---|
| Old starter | 50 g flour, 50 g water |
| Total flour | 450 + 50 = 500 g |
| Total water | 350 + 50 = 400 g |
| New starter | 66.7 g flour, 33.3 g water |
| New recipe flour | 500 - 66.7 = 433.3 g |
| New recipe water | 400 - 33.3 = 366.7 g |

Use 433 g of flour, 367 g of water and 100 g of the stiff starter. True hydration stays at 400 / 500 = 80.0 %, and the dough still weighs 900 g without salt.

## What changes and what stays

- True hydration and dough weight stay the same.
- The recipe water goes up by 16.7 g and the recipe flour goes down by 16.7 g.
- Formula hydration moves from 350 / 450 = 77.8 % to 367 / 433 = 84.8 %, because the recipe flour is smaller and the starter now carries less water.
- The starter share of the flour rises from 10 % to 13.3 %.

If the new recipe flour or water would be below zero, the calculator tells you that the starter is too large for this recipe.

## What the calculator leaves out

Stiff and liquid starters ferment at different speeds, so the timing of bulk and proof can shift even when the numbers match. Salt, extras and several flours are not in this form.

Sourdough Hydration Journal stores a hydration for each starter and a rise timer for each bake. Each bake in the journal keeps a snapshot of its recipe with hydration, timings, a 1 to 5 rating and notes, so you can look back at how the stiff starter bake went.

An interactive calculator is on the web page: https://apps.schimpf.es/sourdough-hydration-journal/convert-sourdough-starter-hydration-calculator/
