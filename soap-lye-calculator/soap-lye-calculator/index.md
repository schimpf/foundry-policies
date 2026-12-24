# Soap Lye Calculator: Lye and Water for Your Recipe

> Work out how much lye and water a cold process soap recipe needs from your oils, SAP values and superfat. Formulas, a worked example and a calculator.

- Web: https://werkalio.com/soap-lye-calculator/soap-lye-calculator/
- App: Soap Lye Calculator, https://werkalio.com/soap-lye-calculator/index.md
A cold process soap recipe needs three amounts worked out before you mix anything: the weight of lye, the weight of water, and the oils they react with. This page shows the formulas a soap lye calculator uses, a worked example, and a small calculator you can use right here.

## The calculator

An interactive calculator is on the web page: https://werkalio.com/soap-lye-calculator/soap-lye-calculator/

The oil list in this calculator is a short selection. The app has 55 oils and butters. Values are in grams, and the lye is sodium hydroxide (NaOH) unless you choose potassium hydroxide (KOH) or a mix of both.

## How a soap lye calculator works

Every oil has a saponification value, or SAP value. It is the weight of lye that fully reacts with 1 gram of that oil. Olive oil needs 0.135 g of NaOH per gram, coconut oil (76°) needs 0.183 g.

The steps are the same in every soap recipe calculator:

1. Multiply each oil weight by its SAP value.
2. Add the results. This is the lye that would use up every drop of oil.
3. Multiply by (1 minus the superfat). A 5% superfat means you use 95% of that lye, so 5% of the oil stays unreacted in the bar.
4. Work out the water from your chosen water amount.

For the water you have two common choices.

- Water as a percentage of oils: water = oil weight × percentage ÷ 100. At 33% water and 1000 g of oils, you use 330 g of water.
- Lye concentration: water = lye × (100 − concentration) ÷ concentration. At 30% concentration, 100 g of lye needs 233.3 g of water.

Lye concentration is lye ÷ (lye + water) × 100. The app shows it for every recipe, whichever method you pick.

## Worked example

The recipe has 700 g olive oil and 300 g coconut oil (76°), a 5% superfat, NaOH, and water at 33% of the oils.

| Step | Calculation | Result |
| --- | --- | --- |
| Olive oil | 700 × 0.135 | 94.5 g |
| Coconut oil | 300 × 0.183 | 54.9 g |
| Lye for zero superfat | 94.5 + 54.9 | 149.4 g |
| Lye with 5% superfat | 149.4 × 0.95 | 141.9 g |
| Water | 1000 × 33 ÷ 100 | 330 g |
| Lye concentration | 141.9 ÷ (141.9 + 330) | 30.1% |
| Batch weight | 1000 + 141.9 + 330 | 1471.9 g |

## Oil percentages instead of weights

If your recipe lists percentages, enter the total oil weight and each oil's share. The weight of each oil is the total × its percentage ÷ 100. The percentages need to add up to 100. The app accepts a difference of up to 0.05 and shows a warning above that.

## Checks the app makes

The app warns you before a wrong number reaches the pot.

- A superfat below 0% shows an error, because the soap would contain more lye than the oils can use.
- A superfat above 30% shows a caution.
- A lye concentration outside 20% to 50% shows a caution.
- Water outside 25% to 50% of the oils shows a caution.
- Total oil weight above 20,000 g or at 0 g is rejected as implausible.
- An oil with a missing SAP value for the lye you chose stops the calculation and names the oil.

## Oil blend quality

Each oil in the app has values for hardness, cleansing, bubbly, creamy and INS. The app averages them by weight. For the example above the result is hardness 35.6, cleansing 20.1, bubbly 20.1, creamy 15.5 and INS 153.7.

The app compares them with the ranges that SoapCalc (soapcalc.net) publishes: hardness 29 to 54, cleansing 12 to 22, bubbly 14 to 46, creamy 16 to 48 and INS 136 to 170. In the example, creamy at 15.5 sits just below its range. These numbers describe the oils, and they do not predict how a particular bar will feel.

## Safety and accuracy

Sodium hydroxide is corrosive to skin and eyes (see the sodium hydroxide entry in the NIOSH Pocket Guide to Chemical Hazards). Wear gloves and goggles, add lye to water and never the other way round, and make a small test batch before you scale up.

SAP values differ between suppliers and between batches of the same oil. If your supplier prints a SAP value on the label or data sheet, use it. The app lets you add your own oils with your supplier's values.

For the difference between NaOH and KOH, see [NaOH and KOH soap calculator](../naoh-koh-soap-calculator/). For the superfat step in detail, see [superfat calculator for soap](../superfat-calculator-soap/).

## Use it in the app

Soap Lye Calculator for Android does this math for every recipe you save. It keeps the oils, superfat, water and lye type together, converts between grams, ounces and pounds, and works without a signal in the workshop. It has no account, and your recipes stay on your phone.
