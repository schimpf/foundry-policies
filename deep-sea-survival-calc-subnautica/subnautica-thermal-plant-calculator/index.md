# Subnautica thermal plant and bioreactor calculator

> Find how many thermal plants, bioreactors or nuclear reactors your base needs at its water temperature.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/subnautica-thermal-plant-calculator/
- App: Deep Dive Calc: Base Power, https://werkalio.com/deep-sea-survival-calc-subnautica/index.md
## How the answer is worked out

A thermal plant makes nothing at 25 °C or below and its full 1.65 energy per second at 100 °C. In between, output rises in a straight line.

`one thermal plant = 1.65 × (temperature − 25) ÷ 75`

A running bioreactor makes 0.84 and a running nuclear reactor 4.16, at any temperature. The calculator adds up your devices, divides by the output of one unit and rounds up. The figures are the same for the original game and Below Zero.

## Worked example

Your base has a water filtration machine, a scanning scanner room and a power cell charger in 50 °C water.

1. The devices use 0.85 + 0.50 + 1.25 = 2.60 per second.
2. One thermal plant makes 1.65 × (50 − 25) ÷ 75 = 0.55.
3. 2.60 ÷ 0.55 = 4.73, so you need 5 thermal plants. They make 2.75.
4. 2.60 ÷ 0.84 = 3.10, so you would need 4 bioreactors instead. They make 3.36.
5. One nuclear reactor makes 4.16 and is enough alone.

## Thermal plant or bioreactor?

Per unit, a thermal plant makes more than a bioreactor from about 64 °C. Below that the bioreactor makes more, but it needs fuel.

| Water temperature | One thermal plant | Plants for 2.60 per second |
|---|---|---|
| 30 °C | 0.11 | 24 |
| 40 °C | 0.33 | 8 |
| 50 °C | 0.55 | 5 |
| 70 °C | 0.99 | 3 |
| 100 °C | 1.65 | 2 |

## What this leaves out

Each answer uses one kind of source. The calculator does not work out how long bioreactor fuel or a reactor rod lasts.

The figures are the tables built into Deep Dive Calc (data version 1). They come from community testing and may change with game updates. This is an unofficial fan tool, not affiliated with or endorsed by Unknown Worlds Entertainment or KRAFTON.

The Android app lets you combine sources, add your own figures and keep several named bases. To combine sources here, use the [base power calculator](../subnautica-base-power-calculator/).

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/subnautica-thermal-plant-calculator/
