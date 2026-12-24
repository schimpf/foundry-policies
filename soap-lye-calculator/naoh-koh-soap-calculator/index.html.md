# NaOH and KOH Soap Calculator: Lye Amounts Compared

> How much NaOH or KOH a soap recipe needs, how KOH purity and dual lye change the amount, with a worked example using the same oils.

- Web: https://werkalio.com/soap-lye-calculator/naoh-koh-soap-calculator/
- App: Soap Lye Calculator, https://werkalio.com/soap-lye-calculator/index.md
Sodium hydroxide (NaOH) and potassium hydroxide (KOH) both turn oils into soap, but they need different weights. This page explains how to switch a recipe between them, what KOH purity does to the number, and how a dual lye recipe splits the amount.

## Why the weights differ

Each oil has two saponification values (SAP values): grams of NaOH and grams of KOH that fully react with 1 gram of oil. The KOH value is larger because a KOH unit weighs more than a NaOH unit. The molar masses are about 56.11 g/mol for KOH and 40.00 g/mol for NaOH, which gives a ratio of 1.403. The app uses that ratio when you add a custom oil and fill in only one of the two values. Typical oil values follow it closely. Olive oil is 0.135 for NaOH and 0.190 for KOH.

NaOH is used for bar soap. KOH is used for soft and liquid soap.

## The formulas

For one lye type:

1. Add up oil weight × SAP value for every oil, using the NaOH column or the KOH column.
2. Multiply by (1 minus the superfat percentage ÷ 100).
3. For KOH, divide by the purity as a fraction. KOH at 90% purity needs the amount divided by 0.9.

For a dual lye recipe, pick the NaOH share. The NaOH amount is the full NaOH figure × superfat factor × NaOH share. The KOH amount is the full KOH figure × superfat factor × (1 minus NaOH share) ÷ purity.

## KOH purity

Flaked KOH is sold with some water and carbonate in it, so the label states a purity. The app starts at 90% and lets you set any value above 0 and up to 100. Use the figure on your supplier's label or safety data sheet. A wrong purity changes the lye weight directly: at 90% purity you need 11% more flakes than at 100%.

NaOH is treated as 100% pure in the app, as it is in most soap calculators. If your NaOH is below that, check the supplier's data.

## Worked example

The recipe has 700 g olive oil and 300 g coconut oil (76°), a 5% superfat, and water at 33% of the oils (330 g).

Full lye with no superfat:

- NaOH: 700 × 0.135 + 300 × 0.183 = 149.4 g
- KOH: 700 × 0.190 + 300 × 0.257 = 210.1 g

| Lye choice | Calculation | Lye | Water | Concentration |
| --- | --- | --- | --- | --- |
| NaOH only | 149.4 × 0.95 | 141.9 g | 330 g | 30.1% |
| KOH only, 90% pure | 210.1 × 0.95 ÷ 0.9 | 221.8 g | 330 g | 40.2% |
| 80% NaOH, 20% KOH | 113.5 g NaOH + 44.4 g KOH | 157.9 g | 330 g | 32.4% |

The same water amount gives a stronger lye solution with KOH, because the lye weight is higher. Many soapmakers choose water by lye concentration for this reason. In the app you can switch between water as a percentage of oils and water as lye concentration. With concentration, water = lye × (100 − concentration) ÷ concentration.

## Ranges the app checks

The app shows a caution when the lye concentration is below 20% or above 50%, and when water is below 25% or above 50% of the oils. The example with KOH only, at 40.2%, is inside the range.

If an oil has no SAP value for the lye you picked, the app stops and names the oil. Custom oils accept NaOH values from 0.05 to 0.30 and KOH values from 0.07 to 0.42, so a typing error such as 1.35 instead of 0.135 is caught before it is saved.

## Safety

Both NaOH and KOH are corrosive to skin and eyes (see the sodium hydroxide and potassium hydroxide entries in the NIOSH Pocket Guide to Chemical Hazards). Wear gloves and goggles, add lye to water, and test a small batch when you change lye type. SAP values vary between suppliers, so compare the results with your supplier's data.

The basics of the calculation are on the [soap lye calculator](../soap-lye-calculator/) page, which has a calculator. The role of the superfat factor is covered in [superfat calculator for soap](../superfat-calculator-soap/).

## Use it in the app

Soap Lye Calculator for Android has a lye type switch with NaOH, KOH and dual lye, a field for KOH purity and a field for the NaOH share. It includes NaOH and KOH SAP values for 55 oils and butters, works without a signal, and keeps your recipes on your phone.
