# Superfat Calculator for Soap: Lye at Each Percentage

> How superfat changes the lye in a soap recipe. Formula, a table from 0% to 30% for one recipe, and the limits a soap calculator should warn about.

- Web: https://werkalio.com/soap-lye-calculator/superfat-calculator-soap/
- App: Soap Lye Calculator, https://werkalio.com/soap-lye-calculator/index.md
Superfat is the share of the oils that the lye does not use up. It is set when you calculate the recipe, by using less lye than the oils could react with. This page shows the formula and how the lye weight changes for one example recipe.

## The formula

1. Calculate the lye that would react with all the oils: add up oil weight × SAP value for every oil.
2. Multiply by (1 minus superfat ÷ 100).

With a 5% superfat the factor is 0.95. With 0% the factor is 1, so the lye matches the oils exactly. Water does not enter this calculation. It changes the concentration but not the lye weight.

SAP values are in grams of lye per gram of oil and vary between suppliers. The superfat figure is only as exact as those values. A superfat of 5% on paper can be a little more or less in the bar.

## One recipe at different superfats

The recipe has 700 g olive oil and 300 g coconut oil (76°) and uses NaOH. The full lye is 700 × 0.135 + 300 × 0.183 = 149.4 g.

| Superfat | Factor | NaOH |
| --- | --- | --- |
| 0% | 1.00 | 149.4 g |
| 3% | 0.97 | 144.9 g |
| 5% | 0.95 | 141.9 g |
| 8% | 0.92 | 137.4 g |
| 10% | 0.90 | 134.5 g |
| 20% | 0.80 | 119.5 g |
| 30% | 0.70 | 104.6 g |

Each extra percent of superfat removes about 1.5 g of lye in this recipe. Going from 5% to 8% changes the lye by 4.5 g, which is easy to get wrong on a kitchen scale that reads whole grams. Weigh lye on a scale that reads to 0.1 g.

## What the app checks

The app starts a new recipe at 5% and applies these rules.

- Below 0% the app shows an error. A negative superfat means more lye than the oils can react with, and the soap would stay caustic.
- At 100% or above the input is rejected.
- Above 30% the app shows a caution, because a large share of the oil stays unreacted in the bar.
- Any value between 0% and 30% is accepted, and you decide.

Superfat applies to dual lye recipes too. The reduction is applied to both the NaOH and the KOH part.

## Reading the result

After you set the superfat, check the other numbers on the result screen. The lye concentration shows lye ÷ (lye + water), and the app warns when it falls outside 20% to 50%. For the example at 5% superfat and 33% water, the concentration is 30.1%. At 30% superfat the lye drops to 104.6 g, and the same 330 g of water gives 24.1%. A change in superfat moves the concentration even when the water stays the same, so look at both numbers when you compare versions of a recipe.

The oil quality values (hardness, cleansing, bubbly, creamy, INS) do not depend on the superfat. They are weighted averages of the oils you picked.

## Setting superfat for each recipe

Superfat is a setting of each recipe, so two saved recipes can use different values. When you scale a recipe to a new batch size, every oil weight scales by the same factor, and the lye follows from the new weights at the same superfat percentage. A 1000 g batch scaled to 1500 g multiplies every amount by 1.5.

## Safety and accuracy

Lye is caustic (see the sodium hydroxide entry in the NIOSH Pocket Guide to Chemical Hazards). Wear gloves and goggles, add lye to water, and make a small test batch after changing the superfat or any oil. If the supplier gives SAP values for an oil, use them in place of the bundled ones.

For the full lye and water calculation with a working calculator, see [soap lye calculator](../soap-lye-calculator/). For the NaOH and KOH difference, see [NaOH and KOH soap calculator](../naoh-koh-soap-calculator/).

## Use it in the app

Soap Lye Calculator for Android has a superfat field in every recipe. Change it and the lye, water, batch weight and concentration update at once. It works offline, includes NaOH and KOH SAP values for 55 oils and butters, and lets you add your own oils.
